# SYNMIX 古 DNA 实战上手指南

[返回下载页](README.md) · [详细手册与边界参考](MANUAL.md) · [命令行 `--help` 参考](help/synmix.md)

本页面向日常古 DNA 分析，按真实分析场景给出可直接替换路径运行的命令模板与结果解读要点。参数细节与特殊边界请查阅 [MANUAL.md](MANUAL.md) 或对应子命令 `--help`。

## 0. 按手头文件选择入口

| 手头文件 | 常见任务 | 跳转场景 |
| :--- | :--- | :--- |
| 古人 / 古动物 `.bam` | 预处理、伪单倍体分型、合并参考面板并做亲缘 / PCA / $f$ 统计 | [场景 1](#1-bam--1240k--pcaf-) |
| 污染偏高或低覆盖 `.bam` | 按末端脱氨损伤（PMD）分流内源读段 | [场景 2](#2-pmd-) |
| 非人物种 `.bed` / `.bam` / `VCF.gz` | 处理 38 染古犬或 `CM027690.1`、`chrI` 等非标准 contig 名 | [场景 3](#3--38--contig-) |
| 现有 `.bed` / `.geno` / `VCF.gz` | 直接计算遗传距离、$\pi$、$F_{ST}$、PBS 与滑窗 $f_d$ | [场景 4](#4--vcfgz-30-) |
| 已有 `smartpca.evec` 或下游建模 | 补算 PCA 投影误差棒，或导出 `qpAdm` / `ADMIXTURE` / `DATES` 输入 | [场景 5](#5-) |

以下命令假设 `synmix` 已加入 `PATH`；若直接在解压目录运行，请替换为 `./synmix`。

---

## 1. 古人类 BAM → 合并 1240K/AADR → 亲缘、PCA 与 $f$ 统计

**场景**：已比对完成 3 份古人类 BAM（分别对应 UDG-half 双链文库、未修末端双链文库与高覆盖样本），需要统一分型并合并至 AADR 1240K/HO 参考面板，完成去亲缘、PCA 投影、误差棒评估与 $f$ 统计。

### 准备输入文件

`samples.tsv`（制表符分隔，首行为表头；`.` 或留空表示取默认值，`trim5`/`trim3` 会覆盖 `trim`）：

```tsv
bam	sample	group	sex	mode	trim	trim5	trim3
Anc_UDGhalf.calmd.bam	S001	AncientTarget	M	randomhap	2	.	.
Anc_nonUDG.calmd.bam	S002	AncientTarget	F	randomhap	.	10	10
Anc_HighCov.calmd.bam	S003	AncientTarget	M	maj+min-depth=3	2	.	.
```

辅助列表文件（均不含表头）：

- `ref_pops.txt`：现代参考群体，每行 1 个（用于 `pca` 与 `pca qc`）。
- `sources.txt`：待测群体列表，每行 1 个（用于 `outgroup-f3`）。
- `quartets.txt`：每行 4 个群体名 `P1 P2 P3 P4`（用于 `f4`）。

### 执行命令（5 步主线）

```bash
# 1) 刷新 MD:Z / NM:i 标签（若 BAM 已有准确 MD 标签可跳过）
for s in Anc_UDGhalf Anc_nonUDG Anc_HighCov; do
  synmix -t 8 readprep calmd -i ${s}.bam -r hg19.fa -o ${s}.calmd.bam --write-index
done

# 2) 按 samples.tsv 批量分型，输出 PACKED 以保留群体标签
synmix -t 8 call --snp aadr_1240k.snp --input-tsv samples.tsv --to packed -o called

# 3) 与 AADR 参考面板合并（全程保持 packed，避免 BED 重写 .fam 群体列）
synmix merge -i called.geno aadr_1240k.geno --to packed -o merged --qc-out merge_qc

# 4) 亲缘推断并导出去亲缘后的 .ind（将需剔除的近亲标为 Ignore）
synmix -t 8 kin -i merged.geno -o kin_out --prune-ind merged_pruned.ind

# 5) PCA 投影、投影误差评估、外群 f3 与 f4
synmix -t 8 pca -i merged.geno --ind-file merged_pruned.ind --ref-pops ModernRef --lsqproject YES -k 10 -o pca_out
synmix -t 8 pca qc --evec pca_out.evec -i merged.geno --ind-file merged_pruned.ind --poplist ref_pops.txt -o pca_qc
synmix -t 8 fstat outgroup-f3 -i merged.geno --ind-file merged_pruned.ind --outgroup-pop Mbuti --sources sources.txt -o of3.out
synmix -t 8 fstat f4 -i merged.geno --ind-file merged_pruned.ind --popfile quartets.txt -o f4.out
```

> 若上游仍使用 `samtools mpileup`，可将第 2 步替换为：`samtools mpileup -s -B -q30 -Q30 -f hg19.fa s1.bam s2.bam | synmix call --snp aadr_1240k.snp --mpileup - --samples S1,S2 --mode random-haploid --to packed -o called`。

### 重点查看哪些输出列

| 输出文件 | 关键字段 | 判读要点 |
| :--- | :--- | :--- |
| `called.qc.tsv` | `called_snps`、`call_rate`、`damage_5p_ct`、`damage_3p_ga` | 确认有效位点数及未修剪前的末端 C>T、G>A 损伤率 |
| `kin_out.kin.tsv` | `Normalized_P0`、`Relationship` | 核对 1–2 级近亲对；实际剔除记录见 `kin_out.prune.tsv` |
| `pca_qc.audit.json` | `compat_status`、`n_target_audited` | 须为 `PASS_LSQ_COMPATIBLE` 且目标人数符合预期 |
| `pca_qc.errbar.tsv` | `r95`、`ell95_a`、`ell95_b`、`ell95_angle_deg` | 用于绘制投影样本 95% 置信椭圆与误差棒 |
| `of3.out` / `f4.out` | `est`、`z` | 外群 `f3` 报告值为原始值的 1,000 倍；`f4` 关注 `|Z| >= 3` |

---

## 2. 高污染古样本：按末端损伤分流内源读段（PMD）

**场景**：低覆盖或疑似受现代 DNA 污染的古样本 BAM，需要筛选具有末端脱氨损伤特征（`PMD >= 3.0`）的读段重新分型验证。

```bash
# 1) 刷新 MD:Z / NM:i 标签
synmix -t 8 readprep calmd -i contam.bam -r ref.fa -o contam.calmd.bam --write-index

# 2) 计算 PMD 并分流（以下二选一）
# 双链文库（默认模式）
synmix -t 8 readprep pmd -i contam.calmd.bam -r ref.fa --threshold 3.0 \
  --min-mapq 30 --min-baseq 30 --dam-out dam.bam --nodam-out nodam.bam --scores-out pmd_scores.tsv

# 单链文库（排除 CpG 位点）
synmix -t 8 readprep pmd -i contam.calmd.bam -r ref.fa --ss --nocpg --threshold 3.0 \
  --min-mapq 30 --min-baseq 30 --dam-out dam.bam --nodam-out nodam.bam --scores-out pmd_scores.tsv

# 3) 对损伤富集读段重新分型
synmix -t 8 call --snp target.snp --bam dam.bam --samples S001 --pop AncientDam --mode random-haploid --to packed -o dam_called
```

> `pmd_scores.tsv` 包含 `QNAME`、`FLAG`、`MAPQ`、`PMD_SCORE` 与 `CLASS` 列；`dam.bam` 保留损伤读段，但 `nodam.bam` 中同样可能混有较短或未受损的古 DNA 片段，不宜直接等价为现代污染。

---

## 3. 非人物种 / 古动物分析（古犬 38 染与非标准 contig 名）

**场景**：公共库下载的古犬 PLINK `.bed`（38 条常染色体、cM 遗传图谱、FID 列存放品种/群体名），或使用 `CM027690.1`、`chrI` 等非标准序列名的古动物 BAM / VCF。

### 非标准染色体名映射

先导出名称模板并编辑第 2 列为目标名称：

```bash
synmix --list-chroms -i ancient_sample.vcf.gz > chroms.tsv
```

编辑后的 `chroms.tsv` 示例（两列空白分隔，无表头；未列出的序列保持原名）：

```tsv
CM027690.1	1
CM027691.1	2
CM027692.1	3
```

### 转换、$f_4$ 与滑窗扫描

```bash
# 1) 转成 PACKED：加载改名表、用 FID 作群体名、显式声明遗传图谱单位为 cM
synmix -t 8 convert -i dog_raw.bed --chrom-map chroms.tsv --group-from-fid \
  --familynames NO --genpos-unit cm --to packed -o dog_clean

# 2) 下游指定常染色体上限 38（默认不会截断至人类 22 条，显式指定更清晰）
synmix -t 8 fstat f4 -i dog_clean.geno --numchrom 38 --popfile dog_quartets.txt -o dog_f4.out

# 3) 滑窗群体遗传统计（单次读盘同时算 pi / FST / PBS / fd）
synmix -t 8 popgen scan -i dog_clean.geno --numchrom 38 \
  --pi-pops VillageDog,ArcticDog --pair VillageDog,ArcticDog \
  --triple ArcticDog,VillageDog,Wolf --quartet ArcticDog,VillageDog,Coyote,Jackal \
  --window-bp 100000 --step-bp 20000 -o dog_scan
```

---

## 4. 已有面板或 `VCF.gz`：30 秒起手跑群体遗传

**场景**：手里已有整理好的 `.bed`、`.geno` 或 `VCF.gz`，不涉及 BAM 预处理，希望快速计算距离矩阵、全基因组/滑窗 $\pi$、$F_{ST}$、PBS 或 ABBA-BABA $f_d$。

```bash
# 起手自检：看 .fam 第 1 列还是第 6 列存放群体名
head -n 3 panel.fam

# 1) 样本两两遗传距离（默认 pdist；也可 --metric ibs）
synmix -t 8 popgen dist -i panel.bed --metric pdist -o dist

# 2) 单次读盘联合扫描（低覆盖伪单倍体面板建议显式加 --ploidy pseudohaploid）
synmix -t 8 popgen scan -i panel.bed --ploidy pseudohaploid \
  --pi-pops PopA,PopB --pair PopA,PopB --triple PopA,PopB,Out \
  --quartet PopA,PopB,PopC,Out --window-snps 50 --step-snps 25 -o scan_out
```

**关键输出列解读**：

- `FST` 同时报告 `weighted_fst`（比值均值，常用）与 `mean_fst`（均值比），负值原样保留。
- $\pi$ 输出中 `pi_per_bp` 为窗口碱基归一化值，`pi_per_site` 仅汇总分离位点。
- **`D` 符号方向**：`popgen fd` 与 `scan` 定义为 `(ABBA - BABA) / (ABBA + BABA)`，`fstat dstat` 定义为 `(BABA - ABBA) / (BABA + ABBA)`，仅在四元组顺序与过滤完全一致时互为相反数。

---

## 5. 不改老流程：单步加速与下游建模交接

无需重写既有流水线，可单独抽取单个步骤替换或衔接外部原版软件：

```bash
# A) 已有 smartpca.evec：1 条命令补算投影误差棒与 95% 置信椭圆
#    注：默认参考样本为二倍体、投影样本为单倍体；若投影样本同为二倍体请加 --ploidy 2
synmix -t 8 pca qc --evec smartpca.evec --bfile panel --poplist ref_pops.txt -o pca_qc

# B) 为原版 qpAdm / qpWave / qpGraph 预计算 .fstats 基底
synmix -t 8 fstat fstats -i merged.geno --poplist pops.txt -o basis.fstats
# 原版 qpAdm / qpGraph 参数文件中只需添加：
#   fstatsname: basis.fstats

# C) 导出给 ADMIXTURE（执行 LD pruning 后导出 BED）
synmix -t 8 convert -i merged.geno --indep-pairwise 50 5 0.2 --to bed -o adm_in
# admixture --cv adm_in.bed 4 -j8

# D) 导出给 DATES（直接导出 PACKED）
synmix -t 8 convert -i merged.geno --to packed -o dates_in
```

---

## 只记 5 条铁律就够用

1. **中间面板全程用 `packed`**：从 `call` 到 `merge`、`convert`、`kin`、`pca`、`fstat` 都保留 `packed`，避免导出 `BED` 时 `.fam` 群体标签被改写。
2. **读 `.bed` 先看 `.fam` 列**：`popgen`/`kin` 默认读第 1 列（FID）；`convert`/`pca`/`pca qc`/`fstat` 默认读第 6 列，若群体在第 1 列须加 `--group-from-fid`。
3. **别随意打乱文本 `.ind` 行序**：文本 EIGENSTRAT 替换三列 `.ind`（及 `convert` 读 BED）沿用原版规范按行替换；仅给 `popgen` 改群体名时优先用无表头两列 `<ID> <群体名>` 映射。
4. **伪单倍体注意两个开关**：`popgen` 低覆盖面板显式加 `--ploidy pseudohaploid`；`fstat f3`/`fstats` 遇到无杂合报错时先核查模型，`--inbreed-override` 不能代替 `--inbreed`。
5. **非人物种先跑 `--list-chroms`**：遇到非标准序列名先生成 `--chrom-map`，遇到遗传图谱单位歧义显式加 `--genpos-unit cm` 或 `morgans`。

更多参数组合、参数文件（`-p`）约定与边界说明见 [MANUAL.md](MANUAL.md)。
