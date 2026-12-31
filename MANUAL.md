# `synmix-beta-1.0.0` 中文实战手册

[返回下载页](README.md) · [总帮助](help/synmix.md) · [格式矩阵](help/io-matrix.md) · [命令列表](help/list.md) · [版本](help/version.md)

`synmix-beta-1.0.0`（`--version` 显示 `synmix v1.0.0-beta`）的核心计算引擎对齐 `SYNMIX v2.5.5`，已同步合入全量 `--help` 勘误和两处 `fstat` CLI 校验/退出码修复。这份手册用包里自带的 `example/` 数据，带你把 8 个命令按平时做古 DNA 的顺序走一遍。

## 准备与示例数据说明

解压后从 `synmix-beta-1.0.0/` 进入 `example/` 目录，下面第 1–6 节的命令默认按顺序跑在同一个目录里。如果想重跑一遍，建议重新解压一份干净的 `example/`，免得混进上一轮生成的文件。

```bash
cd example
../synmix --help
../synmix popgen fst --help
```

几个约定：

- 命令里的 `../synmix` 指上一级目录的可执行文件；装到 `PATH` 后直接写 `synmix` 就行。`-t 2` 可以改成你实际申请的核数。
- `panel.geno`、`panel.snp`、`panel.ind` 是一套文本 EIGENSTRAT 数据（25 人、5 群体、1,200 SNP），行和列顺序一一对应。PACKED 格式也常复用这组后缀，只是 `.geno` 是二进制。
- `raw.bam` 是单独准备的 1 条模拟读段，和 `panel` 没关系，用来跑通 BAM 预处理和分型命令。
- 列表参数（比如 `--pair A,B`）用英文逗号分隔，中间别加空格。

## 换用自己数据前必看的 3 个坑

### 1. 同一个 `.fam`，不同命令读的列不一样

| 你在跑的命令 | 默认读哪一列当群体 | 怎么处理 |
| :--- | :--- | :--- |
| `convert`、`pca`、`pca qc`、`fstat` | 第 6 列（表型）：`1→Control`、`2→Case`，`0/-9/9` 会被标成 `Ignore`；如果全文件都是 `0/-9/9`，程序会把所有人统一归为 `???`。默认样本名是 `FID:IID`。 | 群体名确实写在第 1 列时，直接加 `--group-from-fid`。 |
| `popgen` | 第 1 列（FID），忽略第 6 列。FID 和 IID 不同时通常拼成 `FID:IID`，加 `--no-familynames` 可去掉前缀。 | 不用额外改表，确保 FID 是群体名即可。 |
| `kin` | 第 1 列（FID），默认只用 IID。 | 注意跨家系有没有重名样本。 |

动手前先 `head` 一眼 `.fam`：**很多数据的 FID 只是家系号或流水号**。如果两列都不是群体名，就准备一份带正确分组的 `.ind` 用 `--ind-file` 传进去。跑 `pca` 和 `pca qc` 时，两边的分组、样本名、染色体筛选和 `--malexhet` 设置要保持一致。

### 2. 染色体命名和范围

程序没有内置物种预设，也不会默认把动物截断在 22 条常染色体上。遇到非标准命名（比如 `CM027690.1`、`chrI`），先用 [`--list-chroms`](help/list-chroms.md) 导出名称表：

```bash
../synmix --list-chroms -i panel.geno > chroms.tsv
```

打开把第 2 列改成目标名字，后面除 `readprep` 外的 7 个命令都可以用 `--chrom-map chroms.tsv` 载入。如果同一个前缀下同时存在多种元数据文件，请显式指定 `.snp`、`.bim` 或 `.map` 文件。几个命令的默认范围要注意：

- `popgen` 不传 `--numchrom` 时保留全部 contig；显式传了 `--numchrom N` 之后，只保留 `1..N`。
- `pca`、`kin`、`fstat` 默认排除已识别的性染色体、MT 和 PAR；`N=32` 时，数字 `33/34` 有 X/Y 与 Z/W 歧义，请显式使用 `X`/`Y` 或 `Z`/`W`。

### 3. 几个全局参数的例外

`-t`/`--threads`、`--numchrom`、`--chrom-map` 通常放在命令前后都行，但有两个例外：

- `merge` 不用多线程：前置 `-t` 会被忽略，放在 `merge` 后面会直接报未知参数。
- `readprep` 不使用 `--numchrom` 和 `--chrom-map`：前置会被忽略，放在子命令后面会报错。

## 常用老工具速换表

| 老工具 | 直接换成 | 说明 |
| :--- | :--- | :--- |
| `samtools calmd` | `readprep calmd` | 多线程刷新 `MD:Z` / `NM:i` |
| `PMDtools 0.60` | `readprep pmd` | 修复单链 `--ss` 似然翻倍和 `--noCpG` 失效 |
| `bamUtil trimBam` | `readprep trim` | 支持原始末端与 `--skip-softclip` 切端 |
| `pileupCaller` | `call` | 支持 `--input-tsv` 直读 BAM 和 `mpileup` 管道 |
| `AdmixTools mergeit` | `merge` | 先翻链再查重，输出临时文件原子重命名 |
| `convertf` / `PLINK` 过滤 | `convert` | VCF 只能当输入；集成过滤、抽稀与 LD pruning |
| `VCFtools` / `VCF2Dis` / `Dsuite` | `popgen` | 并行扫 `VCF.gz`、倍性感知 $\pi$/$F_{ST}$/PBS/$f_d$ |
| `READv2` | `kin` | 严格按染色体分窗、修正末块和加权 jackknife SE |
| `EIGENSOFT smartpca` | `pca` + `pca qc` | 兼容 LSQ 投影与 Rank-2 收缩，事后解析误差棒 |
| `qpDstat` / `qp3Pop` / `qpF4ratio` / `qpfstats` | `fstat` | 兼容常用 parfile，可导出 `##fbasis.` 基底 |

---

## 1. BAM 预处理

[readprep](help/readprep.md) · [calmd](help/readprep-calmd.md) · [trim](help/readprep-trim.md) · [pmd](help/readprep-pmd.md)

下面三条先给 `raw.bam` 补齐 `MD:Z`/`NM:i` 并建索引，再分别做末端屏蔽和 PMD 评分：

```bash
../synmix -t 2 readprep calmd -i raw.bam -r ref.fa -o md.bam --write-index
../synmix -t 2 readprep trim -i md.bam -o trimmed.bam --trim 2 --calmd -r ref.fa
../synmix -t 2 readprep pmd -i md.bam -r ref.fa --threshold 3 --dam-out dam.bam --nodam-out other.bam --scores-out scores.tsv
```

跑完会看到 `md.bam.bai`、`trimmed.bam` 和 `scores.tsv`（这 1 条模拟读段会被分到 `NODAM`）。

**注意点**：
- `calmd` 没有 `.fai` 索引也能跑，程序会在内存里现建。
- `trim` 用 `--clip`（软剪切）会改变比对起点，**不能**同时加 `--write-index`；需要索引请先排序再建。
- `readprep pmd` 里 `-q` 是碱基质量，而 `call` 里 `-q` 是比对质量；写批处理脚本建议都用长参数。多个上下文选项（`--cpg`/`--nocpg`/`--udg-half`）同时传时按最后一个生效。

## 2. 分型与合并

[call](help/call.md) · [merge](help/merge.md)

`samples.tsv` 是制表符分隔的 8 列表头（`bam  sample  group  sex  mode  trim  trim5  trim3`），下面同时演示 TSV 和单 BAM 两种写法，再合并成一套面板：

```bash
../synmix -t 2 call --snp sites.snp --input-tsv samples.tsv --to eigenstrat -o called
../synmix -t 2 call --snp sites.snp --bam md.bam --samples S2 --pop Test --mode majority --seed 42 --to packed -o second
../synmix -t 2 merge -i called.geno second.geno --to eig -o joined
```

这里故意用同一条读段起了 `S1`、`S2` 两个名字，所以 `joined.geno` 里两行都是 `22`（自己数据别把同一个体算两次）。

**注意点**：
- `majority` 模式遇上等票平局时**默认随机抽**（种子默认 `42`），想置缺失请加 `--tie-break missing`。
- 从 `--mpileup` 管道读入时**必须**传 `--samples` 或 `--sample-name-file`。
- 如果你的 BAM 用 `=` 符号编码参考匹配碱基（如 `samtools calmd -e` 产物），记得加 `--ref`。
- `merge` 默认检查链方向并丢掉 `A/T`、`C/G` 歧义位点，合并完顺手看一眼 `joined.merge.qc.tsv`；另外 `--allowdups YES` 只保留最先出现的样本记录，**不会**用后面的同名记录补齐缺失位点。

## 3. 格式转换与染色体检查

[convert](help/convert.md) · [--list-chroms](help/list-chroms.md)

```bash
../synmix -t 2 convert -i panel.geno --to bed -o plink
../synmix -t 2 --list-chroms -i plink.bed
```

这会生成 `plink.bed`/`plink.bim`/`plink.fam`。因为转出的 `.fam` 里 FID 变成了流水号、第 6 列都是 `2`，原来的 `A/B/C/D/X` 群体名没留下来，所以下面几节继续直接用 `panel.geno`。

**注意点**：
- `convert` 的 `--to` 其实可以省略：不写时默认输出 `packed`，或者按 `-o` 后缀自动推断（如 `-o out.bed`）。平时脚本里还是建议显式写上 `--to`。
- `VCF`/`VCF.gz` 只能做输入，不能输出 VCF（纯 VCF 过滤请先用 `bcftools`）。
- 遗传图谱数值落在 `(5, 100]` 区间时会被拦截提示单位歧义，显式加 `--genpos-unit morgans` 或 `--genpos-unit cm` 即可。

## 4. 亲缘分析、PCA 与投影误差评估

[kin](help/kin.md) · [pca](help/pca.md) · [pca qc](help/pca-qc.md)

```bash
../synmix -t 2 kin -i panel.geno -o relatives
../synmix -t 2 pca -i panel.geno --poplist refs.txt --lsqproject YES -k 2 -o proj
../synmix -t 2 pca qc -i panel.geno --evec proj.evec --poplist refs.txt -k 2 --ploidy 2 -o check
```

`refs.txt` 里列了 `A/B/C/D` 四个参考群（20 人），`X` 群的 5 人会被投影到参考轴上。

**注意点**：
- `kin` 只有同时传了 `-o` 和 `--prune-ind` 才会写出 `<out>.prune.tsv`；用 `--norm-method value` 时必须同时提供正的有限 `--norm-val`。
- 单写 `--lsqproject YES` 不会自动划分参考和投影样本，必须同时给 `--poplist`、`--ref-pops` 或 `--project-pops` 之一。
- **如果用 `pca -p smartpca.par`，必须在 parfile 里显式写 `numoutlieriter: 0`**；省略的话会按上游默认值 `5` 解析，然后直接被程序拒绝。
- `pca qc` 默认参考为二倍体、投影样本为单倍体。这套示例里的投影样本也是二倍体，所以加了 `--ploidy 2`。
- 跑完 `pca qc` **先看 `check.audit.json`**：状态共有三种——`PASS_LSQ_COMPATIBLE`（本例应得此状态，`n_target_audited` 为 5）、`COMPAT_FAIL_NON_LSQ`（非 LSQ 输入，除非加 `--force` 否则非零退出），以及 **`NO_TARGET_COORDS_IN_EVEC`**（没有可审计的投影样本时退出码仍是 `0` 且照样写出两张 TSV，别误以为审计过了）。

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

结果对应 `dist.mat`、`diversity.pi.genome.tsv`、`diff.fst.genome.tsv` / `diff.fst.tsv` 等。几个容易看错的地方：

- `pi_per_site` 只汇总分离位点；稀疏 SNP 面板的物理窗口跨度不能当成真实可测序碱基数。省略 `--pops` 会自动评估全部可用群体；`fst` 省略群体对会自动枚举全部群体对。
- PBS 的三群体顺序是“目标、姐妹群、外群”；`fd` 是 `P1、P2、P3、外群`。分母无效时输出 `NA`。
- `scan` 一次读盘可以同时算多组指标；遇上低覆盖伪单倍体样本，建议显式传 `--ploidy pseudohaploid` 或 `--pseudohaploid-list`，别全靠自动判定。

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

群体文件都不带表头。四元组顺序是 `A B C D`，`f4` 计算 `(pA - pB)(pC - pD)`；三元组第 3 列在 `f3` 里是目标群体，在 `outgroup-f3` 里是外群（外群 `f3` 输出值已乘 1,000）。

**4 个高频踩坑点**：
- **`D` 符号相反**：`fstat dstat` 用 `BABA - ABBA`，`popgen fd` 和 `scan` 用 `ABBA - BABA`。顺序和过滤完全一致时两者互为相反数，别只看正负号直接猜基因流方向。
- **`fstat f3 --outgroup-pop` 现在会直接报错**：想算外群 $f_3$ 请用 `fstat outgroup-f3` 或显式加 `--outgroup`。另外在默认模式下，如果第三群体（`f3`/`outgroup-f3`）或基群（`fstats`）是纯伪单倍体、没有任何观测到的杂合位点，程序会报错（需按实际数据设置 `--inbreed` / `--inbreed-override`）。
- **`dstat`/`f4 --strict-low-blocks` 提前停止现在返回非零退出码**：遇 `<5` 非零区块的四元组会打印 `enough!` 并以非零码退出（仅旧兼容入口 `qpdstat` 保留退出码 `0`）。
- **`fstat fstats` 的 parfile 写 `fstatsoutname:`，不要写 `output:`**（程序会直接报错拒绝）。省略 `--poplist` 也能跑，但基群会取决于样本在输入里的出现顺序；省略 `-o` 不会写文件，传 `-o` 时按原路径写、不自动补 `.fstats`。
