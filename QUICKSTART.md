# SYNMIX 古 DNA 实战上手指南

[返回下载页](README.md) · [详细手册与边界参考](MANUAL.md) · [命令行 `--help` 参考](help/synmix.md)

本页面向日常古 DNA 分析，按真实分析场景给出可直接替换路径运行的命令模板与结果解读要点。参数细节与特殊边界请查阅 [MANUAL.md](MANUAL.md) 或对应子命令 `--help`。

## 0. 按手头文件选择入口

| 手头文件 | 常见任务 | 跳转场景 |
| :--- | :--- | :--- |
| 古人 / 古动物 `.bam` | 预处理、伪单倍体分型、合并参考面板并做亲缘 / PCA / $f$ 统计 | [场景 1](#case-1) |
| 污染偏高或低覆盖 `.bam` | 按末端脱氨损伤（PMD）分流内源读段 | [场景 2](#case-2) |
| 非人物种 `.bed` / `.bam` / `VCF.gz` | 处理 38 染古犬或 `CM027690.1`、`chrI` 等非标准 contig 名 | [场景 3](#case-3) |
| 现有 `.bed` / `.geno` / `VCF.gz` | 直接计算遗传距离、$\pi$、$F_{ST}$、PBS 与滑窗 $f_d$ | [场景 4](#case-4) |
| 已有 `smartpca.evec` 或下游建模 | 补算 PCA 投影误差棒，或导出 `qpAdm` / `ADMIXTURE` / `DATES` 输入 | [场景 5](#case-5) |

以下命令假设 `synmix` 已加入 `PATH`；若直接在解压目录运行，请替换为 `./synmix`。

---

<a id="case-1"></a>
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

- `ref_pops.txt`：现代参考群体，每行 1 个（`pca` 与 `pca qc` 共用同一份列表）。
- `sources.txt`：待测群体列表，每行 1 个（用于 `outgroup-f3`）。
- `quartets.txt`：每行 4 个群体名 `P1 P2 P3 P4`（用于 `f4`）。

### 执行命令（5 步主线）

```bash
# 1) 刷新 MD:Z / NM:i 标签（若跳过此步，须将 samples.tsv 中的路径同步改为原始 .bam 文件名）
for s in Anc_UDGhalf Anc_nonUDG Anc_HighCov; do
  synmix -t 8 readprep calmd -i ${s}.bam -r hg19.fa -o ${s}.calmd.bam --write-index
done

# 2) 按 samples.tsv 批量分型，输出 PACKED 以保留群体标签
synmix -t 8 call --snp aadr_1240k.snp --input-tsv samples.tsv --to packed -o called

# 3) 与 AADR 参考面板合并（全程保持 packed，避免 BED 重写 .fam 群体列）
synmix merge -i called.geno aadr_1240k.geno --to packed -o merged --qc-out merge_qc

# 4) 亲缘推断并导出去亲缘后的 .ind（将需剔除的近亲标为 Ignore）
synmix -t 8 kin -i merged.geno -o kin_out --prune-ind merged_pruned.ind

# 5) PCA 投影、投影误差评估、外群 f3 与 f4（pca 与 pca qc 共用同一份 --poplist）
synmix -t 8 pca -i merged.geno --ind-file merged_pruned.ind --poplist ref_pops.txt --lsqproject YES -k 10 -o pca_out
synmix -t 8 pca qc --evec pca_out.evec -i merged.geno --ind-file merged_pruned.ind --poplist ref_pops.txt -o pca_qc
synmix -t 8 fstat outgroup-f3 -i merged.geno --ind-file merged_pruned.ind --outgroup-pop Mbuti --sources sources.txt -o of3.out
synmix -t 8 fstat f4 -i merged.geno --ind-file merged_pruned.ind --popfile quartets.txt -o f4.out
```

**独立示例（`samtools mpileup` 管道输入）**：若上游直接提供 `mpileup` 文本流，可单独采用下述调用（该入口不接受非零虚拟修剪、无法复现 `samples.tsv` 的逐样本分型配置，且 `*.qc.tsv` 中末端损伤列输出为 `NA`）：

```bash
samtools mpileup -s -B -q30 -Q30 -f hg19.fa s1.bam s2.bam | \
  synmix call --snp aadr_1240k.snp --mpileup - --samples S1,S2 --pop AncientTarget --mode random-haploid --to packed -o called_mp
```

### 重点查看哪些输出列

| 输出文件 | 关键字段 | 判读要点 |
| :--- | :--- | :--- |
| `called.qc.tsv` | `called_snps`、`call_rate`、`damage_5p_ct`、`damage_3p_ga` | 确认有效位点数及未修剪前的末端 C>T、G>A 损伤率 |
| `kin_out.kin.tsv` | `P0_Norm`、`Rel` | 核对 1–2 级近亲对；实际剔除记录见 `kin_out.prune.tsv` |
| `pca_qc.audit.json` | `compat_status`、`n_target_audited` | 须为 `PASS_LSQ_COMPATIBLE` 且目标人数符合预期 |
| `pca_qc.errbar.tsv` | `r95`、`ell95_a`、`ell95_b`、`ell95_angle_deg` | 用于绘制投影样本 95% 置信椭圆与误差棒 |
| `of3.out` / `f4.out` | `result:` 行（无通用 `est`/`z` 表头） | 从 `result:` 行读取估计值与 Z 值；外群 `f3` 第三群体列表头仍写 `Target`（代表外群）且报告值为原始值的 1,000 倍；`f4` 关注 `abs(Z) >= 3` |

---

<a id="case-2"></a>
## 2. 高污染古样本：按末端损伤分流内源读段（PMD）

**场景**：低覆盖或疑似受现代 DNA 污染的古样本 BAM，需要筛选具有末端脱氨损伤特征（`PMD >= 3.0`）的读段重新分型验证。以下按双链与单链文库分为两组独立示例，避免复用同一文件名时互相覆盖。

### 双链文库（默认模式）

```bash
synmix -t 8 readprep calmd -i contam.bam -r ref.fa -o contam.calmd.bam --write-index
synmix -t 8 readprep pmd -i contam.calmd.bam -r ref.fa --threshold 3.0 \
  --min-mapq 30 --min-baseq 30 --dam-out dam_ds.bam --nodam-out nodam_ds.bam --scores-out pmd_ds.tsv
synmix -t 8 call --snp target.snp --bam dam_ds.bam --samples S001 --pop AncientDam --mode random-haploid --to packed -o dam_ds_called
```

### 单链文库（排除 CpG 位点）

```bash
synmix -t 8 readprep calmd -i contam_ss.bam -r ref.fa -o contam_ss.calmd.bam --write-index
synmix -t 8 readprep pmd -i contam_ss.calmd.bam -r ref.fa --ss --nocpg --threshold 3.0 \
  --min-mapq 30 --min-baseq 30 --dam-out dam_ss.bam --nodam-out nodam_ss.bam --scores-out pmd_ss.tsv
# readprep pmd --ss 不会自动传递给 call；如需单链分型，须在 call 中另传 --ss
synmix -t 8 call --snp target.snp --bam dam_ss.bam --samples S001 --pop AncientDam --mode random-haploid --ss --to packed -o dam_ss_called
```

> 分流后应先检查 `pmd_*.tsv` 中的 `DAM` 读段数，并在分型后核查 `*.qc.tsv` 的 `called_snps`——即使 `dam_*.bam` 中为 0 条读段，`call` 仍会正常退出并写出全缺失面板。另需注意 `nodam_*.bam` 中可能包含较短或未受损的古 DNA 片段，不宜直接等价为现代污染。

---

<a id="case-3"></a>
## 3. 非人物种 / 古动物分析（古犬 38 染与非标准 contig 名）

**场景**：公共库下载的古犬 PLINK `.bed`（38 条常染色体、cM 遗传图谱、FID 列存放品种/群体名），或使用 `CM027690.1`、`chrI` 等非标准序列名的古动物 BAM / VCF。

### 非标准染色体名映射

先从待转换输入导出名称模板，再编辑第 2 列为目标名称：

```bash
synmix --list-chroms -i dog_raw.bed > chroms.tsv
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

# 3) 滑窗群体遗传统计（多项指标共享一轮扫描：pi / FST / PBS / fd）
synmix -t 8 popgen scan -i dog_clean.geno --numchrom 38 \
  --pi-pops VillageDog,ArcticDog --pair VillageDog,ArcticDog \
  --triple ArcticDog,VillageDog,Wolf --quartet ArcticDog,VillageDog,Coyote,Jackal \
  --window-bp 100000 --step-bp 20000 -o dog_scan
```

---

<a id="case-4"></a>
## 4. 已有面板或 `VCF.gz`：30 秒起手跑群体遗传

**场景**：手里已有整理好的 `.bed`、`.geno` 或 `VCF.gz`，不涉及 BAM 预处理，希望快速计算距离矩阵、全基因组/滑窗 $\pi$、$F_{ST}$、PBS 或 ABBA-BABA $f_d$。

```bash
# 起手自检（PLINK 输入）：看 .fam 第 1 列还是第 6 列存放群体名
head -n 3 panel.fam

# 1) 样本两两遗传距离（默认 pdist；也可 --metric ibs）
synmix -t 8 popgen dist -i panel.bed --metric pdist -o dist

# 2) 联合扫描示例（低覆盖伪单倍体面板加 --ploidy pseudohaploid；二倍体面板可改为 --ploidy diploid 或省略）
#    若输入为 VCF.gz，样本默认全归入 ALL，按群体分析时传两列映射 --ind-file groups.tsv
synmix -t 8 popgen scan -i panel.bed --ploidy pseudohaploid \
  --pi-pops PopA,PopB --pair PopA,PopB --triple PopA,PopB,Out \
  --quartet PopA,PopB,PopC,Out --window-snps 50 --step-snps 25 -o scan_out
```

**关键输出列解读**：

- `FST` 同时报告 `weighted_fst`（各有效位点分子之和除以分母之和，常用）与 `mean_fst`（各有效位点比值的算术平均），负值原样保留。
- $\pi$ 输出中 `pi_per_bp` 为窗口碱基归一化值，`pi_per_site` 仅汇总分离位点。
- **`D` 符号方向**：`popgen fd` 与 `scan` 定义为 `(ABBA - BABA) / (ABBA + BABA)`，`fstat dstat` 定义为 `(BABA - ABBA) / (BABA + ABBA)`，仅在四元组顺序、过滤与计数完全一致时互为相反数。

---

<a id="case-5"></a>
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
3. **慎改样本行序，重名用完整 ID**：替换 `.fam` 本身、文本 EIGENSTRAT 三列 `.ind` 及 `convert` 读 BED 均沿用原版规范按行替换，须保持原始顺序；仅保留原 `.fam`（`-i panel.bed`）并外挂三列 `.ind` 或 `popgen` 两列映射时才按 ID 对齐，跨家系重名短 IID 须使用完整 `FID:IID`（歧义短名回退会被拒绝）。
4. **伪单倍体注意两个开关**：`popgen` 低覆盖面板显式加 `--ploidy pseudohaploid`；`fstat f3`/`fstats` 遇到无杂合报错时先核查模型，`--inbreed-override` 不能代替 `--inbreed`。
5. **非人物种先跑 `--list-chroms`**：遇到非标准序列名先生成 `--chrom-map`，遇到遗传图谱单位歧义显式加 `--genpos-unit cm` 或 `morgans`。

更多参数组合、参数文件（`-p`）约定与边界说明见 [MANUAL.md](MANUAL.md)。
