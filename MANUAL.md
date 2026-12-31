# `synmix-beta-1.0.2` 中文使用手册

[返回下载页](README.md) · [古 DNA 实战上手](QUICKSTART.md) · [总帮助](help/synmix.md) · [格式矩阵](help/io-matrix.md) · [命令列表](help/list.md) · [版本](help/version.md)

`synmix-beta-1.0.2`（`--version` 输出 `synmix v1.0.2-beta`）的核心计算引擎与论文正式版 `SYNMIX v2.5.5` 保持一致，同时合入了完整的 `--help` 文本修订、两处 `fstat` 命令行校验与退出码修正，以及 1.0.2 新增的三项接口修复（`call --input-tsv` 保留可选尾列空值并拒绝冲突参数、`pca qc` 按 `#eigvals:` 兼容数字群体名、以及短 IID 歧义回退报错）。本手册基于安装包内 `example/` 合成数据，按常规古 DNA 分析顺序演示全部 8 个核心命令的基本用法与关键边界条件。

## 运行约定与示例数据说明

解压后从 `synmix-beta-1.0.2/` 进入 `example/` 目录，第 1–6 节示例默认在同一目录内按顺序执行。如需重复运行，建议重新解压一份新的 `example/` 目录，以避免旧输出文件混入。

```bash
cd example
../synmix --help
../synmix popgen fst --help
```

说明如下：

- 命令中的 `../synmix` 指向父目录中的可执行文件；配置至 `PATH` 后可直接写为 `synmix`。线程参数 `-t 2` 可按实际计算资源调整。
- `panel.geno`、`panel.snp` 与 `panel.ind` 为一套文本 EIGENSTRAT 格式数据（25 个体、5 群体、1,200 SNP），位点行与个体列顺序严格对应。PACKED 格式常复用相同后缀，但 `.geno` 为二进制文件。
- `raw.bam` 为单条模拟比对读段，独立于 `panel` 面板，仅用于验证 BAM 预处理与基因型分型命令。
- 逗号分隔的列表参数（如 `--pair A,B`）中不得包含空格。

## 使用前须知：默认语义与常见边界

### 1. `.fam` 与外部 `.ind` 样本顺序规则

| 命令 | 默认群体来源 | 处理建议 |
| :--- | :--- | :--- |
| `convert`、`pca`、`pca qc`、`fstat` | 第 6 列（表型）：`1→Control`、`2→Case`，`0/-9/9` 标记为 `Ignore`；若全文件均为 `0/-9/9`，则全部样本统一归入 `???`。默认样本 ID 为 `FID:IID`。 | 若群体标签位于第 1 列（FID），显式添加 `--group-from-fid`。 |
| `popgen` | 第 1 列（FID），忽略第 6 列。当 FID 与 IID 不同时默认拼接为 `FID:IID`，可加 `--no-familynames` 去除前缀。 | 确保 FID 列为真实群体标签。 |
| `kin` | 第 1 列（FID），默认仅保留 IID。 | 需留意不同家系间是否存在同名样本。 |

使用自有 PLINK 数据前，应先核查 `.fam` 文件各列含义：**部分数据集中 FID 仅为家系编号或流水号**。若第 1 列与第 6 列均不含正确群体标签，应提供包含准确分组的 `.ind` 文件并通过 `--ind-file` 传入。运行 `pca` 与 `pca qc` 时，双方在分组、样本 ID、染色体筛选及 `--malexhet` 设置上须保持一致。

传入外部 `--ind-file` 时，不同输入格式的对齐方式如下：

- **PLINK BED 保留原配套 `.fam` 并以 `-i panel.bed` 加载、另传外部三列 `.ind`**（`pca`、`pca qc`、`kin`、`fstat`、`popgen`）：按样本 ID 对齐（`FID:IID` 或无歧义短 IID）。
- **直接替换 `.fam` 本身，或省略 `-i` 显式传入 BED/BIM/IND 三文件**（`kin`、`pca`、`fstat`）：按位置读取，须保持与原基因型列一致的样本顺序。
- **文本 EIGENSTRAT 与 `convert` 读取 PLINK BED**：沿用原版 `convertf`/`mcio.c` 规范，三列 `.ind`（或外部个体表）按基因型列顺序**逐行替换**，替换前须逐行核对样本顺序。
- **`popgen` 两列映射与伪单倍体名单**：优先使用无表头的两列 `<样本ID> <群体名>` 映射，该格式在所有输入类型下均按样本 ID 对齐；完整 ID 匹配失败并触发短 IID 回退时，若发生跨家系重名歧义将报错拒绝（使用完整 `FID:IID` 可正常匹配）。
- **PACKED 格式**：默认通过文件头哈希校验个体顺序；请勿为绕过顺序错配而关闭校验（`--no-hashcheck`）。

### 2. 染色体命名与筛选范围

SYNMIX 不内置物种预设，也不会默认将非人物种截断至人类 22 条常染色体。面对非标准 contig 名称（如 `CM027690.1`、`chrI`），可先使用 [`--list-chroms`](help/list-chroms.md) 导出名称模板：

```bash
../synmix --list-chroms -i panel.geno > chroms.tsv
```

编辑第 2 列为目标名称后，除 `readprep` 外的 7 个命令均可通过 `--chrom-map chroms.tsv` 载入。若同一前缀下存在多种元数据文件，应显式指定 `.snp`、`.bim` 或 `.map` 路径。各命令默认范围如下：

- `popgen` 在省略 `--numchrom` 时保留全部 contig；显式指定 `--numchrom N` 后仅保留 `1..N`。
- `pca`、`kin` 与 `fstat` 默认排除已识别的性染色体、线粒体（MT）与拟常染色体区（PAR）。当 `N=32` 时，数字编码 `33/34` 存在 X/Y 与 Z/W 歧义，须显式使用 `X`/`Y` 或 `Z`/`W` 标签。

### 3. 全局参数的适用例外

`-t`/`--threads`、`--numchrom` 与 `--chrom-map` 通常可置于子命令之前或之后，但存在两项例外：

- `merge` 不使用多线程：前置 `-t` 会被忽略，后置 `-t` 会报未知参数错误。
- `readprep` 不使用 `--numchrom` 与 `--chrom-map`：其中 `--numchrom` 前置会被忽略、后置报错；`--chrom-map` 前置与后置**均报错**。

## 常用上游工具对照

| 上游工具 | 对应命令 | 主要说明 |
| :--- | :--- | :--- |
| `samtools calmd` | `readprep calmd` | 多线程刷新 `MD:Z` 与 `NM:i` 标签 |
| `PMDtools 0.60` | `readprep pmd` | 修正单链 `--ss` 似然翻倍与 `--noCpG` 失效问题 |
| `bamUtil trimBam` | `readprep trim` | 支持原始末端与 `--skip-softclip` 比对末端修剪 |
| `pileupCaller` | `call` | 支持 `--input-tsv` 直读 BAM 与 `mpileup` 流输入 |
| `AdmixTools mergeit` | `merge` | 支持链方向对齐、重复样本检查与输出文件原子重命名 |
| `convertf` / `PLINK` 过滤 | `convert` | VCF 仅作输入；集成样本/位点过滤、抽稀与 LD pruning |
| `VCFtools` / `VCF2Dis` / `Dsuite` | `popgen` | 并行解析 `VCF.gz`，倍性感知 $\pi$/$F_{ST}$/PBS/$f_d$ |
| `READv2` | `kin` | 严格遵循染色体边界、修正末尾区块及加权 jackknife SE |
| `EIGENSOFT smartpca` | `pca` + `pca qc` | 兼容 LSQ 投影与 Rank-2 收缩，解析估计投影不确定性 |
| `qpDstat` / `qp3Pop` / `qpF4ratio` / `qpfstats` | `fstat` | 兼容常用参数文件，支持导出 `##fbasis.` 基底 |

---

## 1. BAM 预处理

[readprep](help/readprep.md) · [calmd](help/readprep-calmd.md) · [trim](help/readprep-trim.md) · [pmd](help/readprep-pmd.md)

以下命令依次为 `raw.bam` 刷新 `MD:Z`/`NM:i` 标签并构建索引，随后分别执行末端碱基屏蔽与 PMD 评分分流：

```bash
../synmix -t 2 readprep calmd -i raw.bam -r ref.fa -o md.bam --write-index
../synmix -t 2 readprep trim -i md.bam -o trimmed.bam --trim 2 --calmd -r ref.fa
../synmix -t 2 readprep pmd -i md.bam -r ref.fa --threshold 3 --dam-out dam.bam --nodam-out other.bam --scores-out scores.tsv
```

执行完成后将生成 `md.bam.bai`、`trimmed.bam` 与 `scores.tsv`（示例中的单条模拟读段归入 `NODAM`）。

**注意事项**：
- `calmd` 在缺少 `.fai` 索引文件时会在内存中自动构建索引。
- `trim --clip`（软剪切）会改变比对起始坐标，**不得**与 `--write-index` 同时使用；如需索引，请先按坐标重排序。
- `readprep pmd` 中 `-q` 表示最小碱基质量，而 `call` 中 `-q` 表示最小比对质量；在自动化脚本中建议统一使用长参数名。多个上下文选项（`--cpg`/`--nocpg`/`--udg-half`）同时指定时，以最后出现者为准。

## 2. 基因型分型与面板合并

[call](help/call.md) · [merge](help/merge.md)

`samples.tsv` 为制表符分隔的 8 列表头表格（`bam  sample  group  sex  mode  trim  trim5  trim3`）。以下分别演示表格输入与单 BAM 输入，随后合并为统一面板：

```bash
../synmix -t 2 call --snp sites.snp --input-tsv samples.tsv --to eigenstrat -o called
../synmix -t 2 call --snp sites.snp --bam md.bam --samples S2 --pop Test --mode majority --seed 42 --to packed -o second
../synmix merge -i called.geno second.geno --to eig -o joined
```

为演示两种输入方式，上述示例将同一条读段分别命名为 `S1` 与 `S2`，因此合并结果 `joined.geno` 中两行均为 `22`（实际分析中请勿重复计入同一个体）。

**注意事项**：
- `--input-tsv` 表格中可选尾部列允许留空（或填 `.`）以取默认值；不得与 `--samples`、`--sample-name-file`、`--pops`、`--sexes` 混用（会报错拒绝），但仍可用 `--pop`、`--sex`、`--mode`、`--trim` 设置空单元格的全局默认值。
- `majority` 模式在出现等票平局时默认随机抽取（`--tie-break random`，种子默认 `42`）；如需置缺失，请显式指定 `--tie-break missing`。
- 使用 `--mpileup`（包括默认标准输入）时，**必须**同时指定 `--samples` 或 `--sample-name-file`。
- 若 BAM 使用 `=` 字符编码参考匹配碱基（如 `samtools calmd -e` 产物），须同时提供 `--ref`。
- `merge` 默认检查链方向并剔除 `A/T`、`C/G` 歧义位点，完成后应核查 `joined.merge.qc.tsv`。此外，`--allowdups YES` 仅保留最先出现的样本记录，**不会**利用后续同名记录回填缺失基因型。

## 3. 格式转换与染色体检查

[convert](help/convert.md) · [--list-chroms](help/list-chroms.md)

```bash
../synmix -t 2 convert -i panel.geno --to bed -o plink
../synmix -t 2 --list-chroms -i plink.bed
```

该命令生成 `plink.bed`/`plink.bim`/`plink.fam`。由于转换后的 `.fam` 文件中 FID 变为流水编号且第 6 列均为 `2`，原有群体标签 `A/B/C/D/X` 未被保留，因此后续小节继续以原始 `panel.geno` 作为输入。

**注意事项**：
- `convert` 的 `--to` 参数可省略：未指定时默认输出 `packed`，或依据 `-o` 后缀自动推断（如 `-o out.bed`）。在生产脚本中仍建议显式指定 `--to`。
- `VCF`/`VCF.gz` 仅支持作为输入，不支持输出 VCF（原始 `VCF -> VCF` 过滤应先使用 `bcftools`）。
- 当遗传图谱数值落在 `(5, 100]` 区间时，直接 CLI `auto` 模式会报错拦截（退出码 `1`）；使用 `-p` 参数文件且未通过 CLI 覆盖单位时，仅输出警告并按 Morgan 保留（退出码 `0`）。已知单位时应显式指定 `--genpos-unit morgans` 或 `--genpos-unit cm`。
- 导出 BED 时若需在 `.fam` 第 1 列与第 6 列保留群体名，可同时指定 `--familypopnames YES --outputgroup YES`（须留意其他外部工具可能仍要求第 6 列为数值表型）。

## 4. 亲缘推断、PCA 与投影误差评估

[kin](help/kin.md) · [pca](help/pca.md) · [pca qc](help/pca-qc.md)

```bash
../synmix -t 2 kin -i panel.geno -o relatives
../synmix -t 2 pca -i panel.geno --poplist refs.txt --lsqproject YES -k 2 -o proj
../synmix -t 2 pca qc -i panel.geno --evec proj.evec --poplist refs.txt -k 2 --ploidy 2 -o check
```

`refs.txt` 指定 `A/B/C/D` 为参考群体（20 个体），`X` 群体的 5 个体作为投影目标。

**注意事项**：
- `kin` 仅在同时指定 `-o` 与 `--prune-ind` 时才写出 `<out>.prune.tsv`；指定 `--norm-method value` 时须同时提供正的有限值 `--norm-val`。
- 仅设置 `--lsqproject YES` 时程序可正常运行并将全部非 Ignore 样本联合拟合；需要划分参考样本与投影样本时，须配合 `--poplist`、`--ref-pops` 或 `--project-pops` 之一使用。
- **使用 `pca -p smartpca.par` 时，参数文件中必须显式写入 `numoutlieriter: 0`**；若省略该键，将按上游默认值 `5` 解析并被拒绝。
- `pca qc` 默认将参考样本视为二倍体、投影样本视为单倍体。本示例中的投影样本同为二倍体，故显式传入 `--ploidy 2`。
- 运行 `pca qc` 后应首先检查 `check.audit.json` 中的 `compat_status`。该字段共有三种状态：`PASS_LSQ_COMPATIBLE`（本例预期状态，`n_target_audited` 为 `5`）、`COMPAT_FAIL_NON_LSQ`（上游坐标与本次 LSQ 重建不相容，未传 `--force` 时以非零状态码退出；该状态**不能单凭自身推断上游采用了非 LSQ 算法**，样本顺序、参考群定义、过滤条件、坐标精度或过严阈值均可能触发；`--force` 仅允许写出文件，不改变诊断结论），以及 **`NO_TARGET_COORDS_IN_EVEC`**（无可审计投影样本时仍以退出码 `0` 结束并照常写出两张 TSV，不得视作审计通过）。

## 5. 群体遗传统计

[popgen](help/popgen.md) · [dist](help/popgen-dist.md) · [pi](help/popgen-pi.md) · [fst](help/popgen-fst.md) · [pbs](help/popgen-pbs.md) · [fd](help/popgen-fd.md) · [scan](help/popgen-scan.md)

```bash
../synmix -t 2 popgen dist -i panel.geno --metric pdist -o dist
../synmix -t 2 popgen pi -i panel.geno --pops A,B -o diversity
../synmix -t 2 popgen fst -i panel.geno --pair A,B --windowed -o diff
../synmix -t 2 popgen pbs -i panel.geno --triple A,B,D -o branch
../synmix -t 2 popgen fd -i panel.geno --quartet A,B,C,D -o intro
../synmix -t 2 popgen scan -i panel.geno --pi-pops A,B --pair A,B --triple A,B,D --quartet A,B,C,D -o combined
```

输出分别对应 `dist.mat`、`diversity.pi.genome.tsv`、`diff.fst.genome.tsv` / `diff.fst.tsv` 等文件：

- `pi_per_site` 仅在分离位点上汇总配对；稀疏 SNP 面板的物理窗口跨度不能等价于真实可调用碱基长度。省略 `--pops` 时自动评估全部可用群体；`fst` 省略群体对时自动枚举全部可用群体对。
- PBS 的三群体顺序为“目标群、姐妹群、外群”；`fd` 为 `P1、P2、P3、外群`。分母无效时输出 `NA`。
- `scan` 在单次读取中同时计算多项统计量；面对低覆盖伪单倍体样本，建议显式指定 `--ploidy pseudohaploid` 或 `--pseudohaploid-list`，而非完全依赖自动判定。

## 6. $D$ 与 $f$ 统计量

[fstat](help/fstat.md) · [dstat](help/fstat-dstat.md) · [f4](help/fstat-f4.md) · [f3](help/fstat-f3.md) · [outgroup-f3](help/fstat-outgroup-f3.md) · [f4ratio](help/fstat-f4ratio.md) · [fstats](help/fstat-fstats.md)

```bash
../synmix -t 2 fstat dstat -i panel.geno --popfile quartets.txt -o dstat.out
../synmix -t 2 fstat f4 -i panel.geno --popfile quartets.txt -o f4.out
../synmix -t 2 fstat f3 -i panel.geno --popfile triples.txt -o f3.out
../synmix -t 2 fstat outgroup-f3 -i panel.geno --outgroup-pop D --sources sources.txt -o of3.out
../synmix -t 2 fstat f4ratio -i panel.geno --popfile ratios.txt -o ratio.out
../synmix -t 2 fstat fstats -i panel.geno --poplist refs.txt -o basis.fstats
```

所有群体列表文件均不含表头。四元组顺序为 `A B C D`，`f4` 计算 `(pA - pB)(pC - pD)`；三元组第 3 列在 `f3` 中为目标群体，在 `outgroup-f3` 中为外群（外群 `f3` 报告值为原始值的 1,000 倍）。

**注意事项**：
- **`D` 统计量符号约定**：`fstat dstat` 定义为 `(BABA - ABBA) / (BABA + ABBA)`，`popgen fd` 与 `scan` 定义为 `(ABBA - BABA) / (ABBA + BABA)`。仅在四元组顺序、过滤与计数完全一致时二者互为相反数，不可仅凭正负号直接推断基因流方向。
- **`fstat f3 --outgroup-pop` 与近交参数校验**：单独向 `fstat f3` 传入 `--outgroup-pop` 会直接返回错误；外群 $f_3$ 须使用 `fstat outgroup-f3` 或显式加 `--outgroup`。默认模式下，`f3`/`outgroup-f3` 检查第三群体杂合度，`fstats` 检查基群杂合度；遇无杂合报错时，应先核验分型方式、倍性与统计模型。`--inbreed` 会改变估计量（近交杂合度校正）；`--inbreed-override` **仅 `f3`/`outgroup-f3` 支持**（`fstats` 不接受），且仅跳过无杂合检查、不改变估计量，不可替代 `--inbreed`。`fstats` 的 `inbreed` 默认跟随 `--allsnps`，显式指定或通过 `--inbreedlist` 按群体设置时另行核对。
- **`--strict-low-blocks` 退出码**：默认跳过非零区块数 `<5` 的四元组并退出 `0`；仅显式启用 `--strict-low-blocks` 时，`dstat`/`f4` 在触发提前终止后打印 `enough!` 并以非零状态码退出（旧兼容入口 `qpdstat` 仍保留退出码 `0`）。
- **`fstat fstats` 输出配置**：参数文件中必须使用 `fstatsoutname:`，不得使用 `output:`（该键会被拒绝）。省略 `--poplist` 时按非忽略样本首次出现顺序确定群体及基群；仅当 `-o` 与参数文件 `fstatsoutname:` 均缺省时不写出基底文件，指定任一路径时按原始路径写出且不自动追加 `.fstats` 后缀。
