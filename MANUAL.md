# SYNMIX v2.5.5 使用手册

[下载与安装](README.md) · [总帮助](help/synmix.md) · [格式支持](help/io-matrix.md) · [命令列表](help/list.md) · [版本](help/version.md)

## 运行约定

解压后从 `SYNMIX-v2.5.5/` 进入示例目录。以下代码块按顺序执行，均使用同一工作目录。再次运行请使用新的示例副本，以免沿用旧输出。

```bash
cd example
../synmix --help
../synmix popgen fst --help
```

- `../synmix` 指上一级目录的程序。安装到 PATH 后，可替换成 `synmix`。把线程数 `-t 2` 改成实际分配的核数。
- 帮助中的尖括号表示需替换的值，方括号表示可选项。群体列表用英文逗号分隔，中间不加空格。输入文件名区分大小写。
- `panel.geno`、`panel.snp`、`panel.ind` 是同一套文本 EIGENSTRAT 数据。行对应位点，列对应个体，顺序必须匹配。PACKED 也可用相同后缀，内容为二进制。
- 示例中的 `raw.bam` 是单条模拟读段，与群体分析的 `panel` 相互独立。所有数据仅用于验证文件和命令，不能据此解释真实亲缘或群体历史。

## 换用自己的数据

| 使用 PLINK 三件套时 | 群体来源与样本名 |
|---|---|
| convert、pca、pca qc、fstat | 默认读 .fam 第 6 列。1、2 对应 Control、Case，0、-9、9 对应 Ignore。若全部被忽略，会重置成活动组 ???。群体确实写在第 1 列时加 `--group-from-fid`。默认样本名为 FID:IID。 |
| popgen | 读第 1 列 FID，忽略表型。FID 和 IID 不同时通常加 FID 前缀，可用 `--no-familynames`。 |
| kin | 读第 1 列 FID，默认只用 IID，留意跨家系重名。 |

先检查 .fam 和原始分组表。**FID 可能是家系或流水号**。如果两列都没有正确的群体信息，应使用带正确分组的 .ind，或按目标命令的 `--ind-file` 规则提供映射。PCA 和 QC 的分组、样本名、染色体和过滤条件要相同。

没有默认物种。可用 [--list-chroms](help/list-chroms.md) 检查命名，将输出保存为 TSV 后修改第二列，再用 `--chrom-map` 载入。readprep 不使用该选项。popgen 默认保留全部 contig，显式指定 `--numchrom N` 后只保留 1 到 N。PCA、kin 和 fstat 默认排除性染色体和 MT/PAR，具体见各命令。N 为 32 时请显式使用 X、Y 或 Z、W 名称。

## 1. 处理 BAM

[readprep](help/readprep.md) · [calmd](help/readprep-calmd.md) · [trim](help/readprep-trim.md) · [pmd](help/readprep-pmd.md)

用带 .fai 的参考序列刷新 MD 和 NM 标签，同时生成索引。后两条分别从 md.bam 做末端处理和 PMD 评分，互不依赖。这里的 `-q` 是碱基质量，call 的 `-q` 是比对质量。跨命令建议使用长参数。

```bash
../synmix -t 2 readprep calmd -i raw.bam -r ref.fa -o md.bam --write-index
../synmix -t 2 readprep trim -i md.bam -o trimmed.bam --trim 2 --calmd -r ref.fa
../synmix -t 2 readprep pmd -i md.bam -r ref.fa --threshold 3 --dam-out dam.bam --nodam-out other.bam --scores-out scores.tsv
```

检查 `md.bam.bai` 和 `scores.tsv`。示例只有一条读段，归入 NODAM。末端处理结果为 `trimmed.bam`。

## 2. 分型与合并

[call](help/call.md) · [merge](help/merge.md)

BAM 需按坐标排序并准备索引。示例的 `samples.tsv` 使用制表符分隔，首行是列名，路径相对运行目录。列依次为 bam、sample、group、sex、mode、trim、trim5、trim3。帮助中显示的 `\t` 表示真实制表符。默认模式为 random-haploid，本例两次都指定 majority。多数表决平票默认随机，种子默认 42，需设为缺失时用 `--tie-break missing`。

```bash
../synmix -t 2 call --snp sites.snp --input-tsv samples.tsv --to eigenstrat -o called
../synmix -t 2 call --snp sites.snp --bam md.bam --samples S2 --pop Test --mode majority --seed 42 --to packed -o second
../synmix -t 2 merge -i called.geno second.geno --to eig -o joined
```

为演示两种输入方式，同一条读段以 S1、S2 两个名字分型。合并后的 `joined.geno` 有两行，每行均为 `22`。实际分析请勿重复计入同一个体。merge 默认检查链方向并丢弃 A/T、C/G 模糊位点，核对 `joined.merge.qc.tsv`。

## 3. 转换与染色体检查

[convert](help/convert.md) · [--list-chroms](help/list-chroms.md)

```bash
../synmix -t 2 convert -i panel.geno --to bed -o plink
../synmix -t 2 --list-chroms -i plink.bed
```

输出为 plink.bed、plink.bim 和 plink.fam。这个例子的 FID 是流水号，第 6 列是 2，原群体 A、B、C、D、X 的标签没有保留。所以下面的分析继续读取原始 `panel.geno`。转换时显式指定 `--to`，例如 bed、eig 或 packed。VCF 可作为输入，不能作为转换目标。已知遗传图谱单位时可指定 `--genpos-unit morgans` 或 `--genpos-unit cm`。

## 4. 亲缘与 PCA 投影

[kin](help/kin.md) · [pca](help/pca.md) · [pca qc](help/pca-qc.md)

```bash
../synmix -t 2 kin -i panel.geno -o relatives
../synmix -t 2 pca -i panel.geno --poplist refs.txt --lsqproject YES -k 2 -o proj
../synmix -t 2 pca qc -i panel.geno --evec proj.evec --poplist refs.txt -k 2 --ploidy 2 -o check
```

- `relatives.kin.tsv` 给出样本对、重叠位点和亲缘分类。检视覆盖量与归一化基线后再决定是否筛除样本。上面的 PCA 未进行亲缘剔除。
- `refs.txt` 每行一个参考群体，A、B、C、D 共 20 人，X 的 5 人投影。仅设置 `--lsqproject YES` 不会自动划分参考和投影样本。
- `proj.evec` 为坐标，`proj.eval` 为特征值。QC 默认参考二倍体、投影单倍体。本例投影也是二倍体，故传 `--ploidy 2`。混合倍性应按样本提供。
- 先看 `check.audit.json`。本例应为 `PASS_LSQ_COMPATIBLE`，审计 5 个投影样本。再看 `check.errbar.tsv` 和 `check.cov.tsv`。联合 PCA 或收缩结果不应直接用作普通 LSQ 投影误差估计。

## 5. 群体统计

[popgen](help/popgen.md) · [dist](help/popgen-dist.md) · [pi](help/popgen-pi.md) · [fst](help/popgen-fst.md) · [pbs](help/popgen-pbs.md) · [fd](help/popgen-fd.md) · [scan](help/popgen-scan.md)

```bash
../synmix -t 2 popgen dist -i panel.geno --metric pdist -o dist
../synmix -t 2 popgen pi -i panel.geno --pops A,B -o diversity
../synmix -t 2 popgen fst -i panel.geno --pair A,B --windowed -o diff
../synmix -t 2 popgen pbs -i panel.geno --triple A,B,D -o branch
../synmix -t 2 popgen fd -i panel.geno --quartet A,B,C,D -o intro
../synmix -t 2 popgen scan -i panel.geno --pi-pops A,B --pair A,B --triple A,B,D --quartet A,B,C,D -o combined
```

- 距离矩阵见 `dist.mat`。π 汇总见 `diversity.pi.genome.tsv`，其中 pi_per_site 只汇总分离位点。稀疏 SNP 面板的物理跨度不能代表可测序碱基数。
- `diff.fst.genome.tsv` 汇总全局 FST，`diff.fst.tsv` 给出窗口值。PBS 的顺序为目标、姐妹群、外群。fd 的顺序为 P1、P2、P3、外群。分母无效时保留 NA。
- scan 可一次读入计算多种统计量。已知低覆盖伪单倍体时，应明确指定 `--ploidy pseudohaploid` 或提供 `--pseudohaploid-list`，避免自动判断所需位点不足。

## 6. f 统计与 D

[fstat](help/fstat.md) · [dstat](help/fstat-dstat.md) · [f4](help/fstat-f4.md) · [f3](help/fstat-f3.md) · [outgroup-f3](help/fstat-outgroup-f3.md) · [f4ratio](help/fstat-f4ratio.md) · [fstats](help/fstat-fstats.md)

```bash
../synmix -t 2 fstat dstat -i panel.geno --popfile quartets.txt -o dstat.out
../synmix -t 2 fstat f4 -i panel.geno --popfile quartets.txt -o f4.out
../synmix -t 2 fstat f3 -i panel.geno --popfile triples.txt -o f3.out
../synmix -t 2 fstat outgroup-f3 -i panel.geno --outgroup-pop D --sources sources.txt -o of3.out
../synmix -t 2 fstat f4ratio -i panel.geno --popfile ratios.txt -o ratio.out
../synmix -t 2 fstat fstats -i panel.geno --poplist refs.txt -o basis.fstats
```

群体文件不加表头。四元组顺序为 A B C D，f₄ 使用 (pA − pB)(pC − pD)。三元组的第三列为目标群体，外群 f₃ 模式下为外群。外群 f₃ 报告值按原始值的 1,000 倍输出。比值文件的冒号与双冒号请参照 `ratios.txt`。最后一条生成 `basis.fstats`。

**D 的符号**　fstat dstat 用 BABA − ABBA，popgen fd 和 scan 用 ABBA − BABA。仅在顺序、过滤与计数一致时数值才严格互为相反数。不能单凭正负号判定基因流方向。

**结果缺行**　dstat 和 f4 默认开启标准误，少于 5 个非零区块的四元组默认跳过。先检查群体是否匹配、共享位点数、图谱单位和 stderr 提示。不要把缺行当成零。
