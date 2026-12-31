# SYNMIX Beta · `synmix-beta-1.0.0`

`SYNMIX` 是一个用 Rust 写的古 DNA 与群体遗传学命令行工具，打成了单个静态二进制。直接解压就能在 Linux x86_64 服务器或 WSL2 里跑，不用装 Rust、Python 或 Conda。

这是面向公测体验的独立版本线（**核心计算引擎对齐 `v2.5.5`**，已同步合入全部 `--help` 勘误和两处 `fstat` CLI 校验/退出码修复）。这个仓库只放编译好的试用包、中文手册和一套合成小数据（不含源码）。

**[下载试用包（tar.gz）](https://github.com/26kyo/SYNMIX-beta/raw/main/synmix-beta-1.0.0-linux-x86_64.tar.gz)**　·　[中文实战手册](MANUAL.md)　·　[命令行 `--help` 原文](help/synmix.md)　·　[校验值](SHA256SUMS)

## 下载与校验

找一个空目录执行（如果已经在网页上点过下载，直接从 `sha256sum` 那一行开始）：

```bash
curl -fLO https://raw.githubusercontent.com/26kyo/SYNMIX-beta/main/synmix-beta-1.0.0-linux-x86_64.tar.gz
curl -fLO https://raw.githubusercontent.com/26kyo/SYNMIX-beta/main/SHA256SUMS
sha256sum -c SHA256SUMS && tar -xzf synmix-beta-1.0.0-linux-x86_64.tar.gz
cd synmix-beta-1.0.0
./synmix --version
./synmix list
```

正常会打印 `synmix v1.0.0-beta` 和 8 个命令名。解压后把 `synmix` 单独拷到你自己的 `~/bin` 或集群路径里也能直接用。

## 10 秒跑通第一次分析

包里的 `example/` 目录带了一套 25 人、5 群体、1,200 个位点的模拟数据，先跑个 $F_{ST}$ 确认环境没问题：

```bash
./synmix -t 2 popgen fst -i example/panel.geno --pair A,B -o demo
cat demo.fst.genome.tsv
```

输出里 `n_sites` 应该是 `1200`，`weighted_fst` 应该是 `0.285577`。这只是用来核对程序有没有跑歪的合成数，没有生物学含义。

## 8 个命令与常见老工具对照

| 命令 | 平时拿它做什么 | 对应的老工具 | `--help` 原文 |
| :--- | :--- | :--- | :--- |
| `readprep` | 刷新 `MD/NM` 标签、PMD 评分与分流、切末端 | `samtools calmd`、`PMDtools`、`bamUtil` | [readprep](help/readprep.md) |
| `call` | 从 BAM 或 `mpileup` 做伪单倍体/二倍体分型 | `pileupCaller` | [call](help/call.md) |
| `merge` | 合并多套 EIGENSTRAT / PACKED 面板并查链方向 | `mergeit` | [merge](help/merge.md) |
| `convert` | 转格式（VCF 只能当输入）、过滤、LD pruning | `convertf`、`PLINK` | [convert](help/convert.md) |
| `popgen` | 遗传距离、$\pi$、$F_{ST}$、PBS、滑窗 $D/f_d$ | `VCFtools`、`VCF2Dis`、`Dsuite` | [popgen](help/popgen.md) |
| `kin` | 归一化 $P_0$ 亲缘推断与去亲缘样本表 | `READv2` | [kin](help/kin.md) |
| `pca` | PCA 计算、LSQ 投影、收缩与投影误差评估 | `smartpca` | [pca](help/pca.md) · [pca qc](help/pca-qc.md) |
| `fstat` | $D$、$f_3$、外群 $f_3$、$f_4$、$f_4$-ratio、`.fstats` 基底 | `ADMIXTOOLS` | [fstat](help/fstat.md) |

## 上手之前

**换用自己的数据前，建议先花 3 分钟读完 [MANUAL.md](MANUAL.md)**——特别是 `.fam` 第 1 列和第 6 列的区别、非人物种的 `--chrom-map`/`--numchrom` 写法，以及几个常见约定（例如 `pca -p` 必须显式写 `numoutlieriter: 0`、`fstat fstats` 写 `fstatsoutname:` 而不是 `output:`；`fstat f3 --outgroup-pop` 单独用现在会直接报错拦截，`dstat`/`f4 --strict-low-blocks` 提前停止现在会返回非零退出码）。

[试用说明](NOTICE.txt) · [第三方组件许可](THIRD_PARTY.txt)
