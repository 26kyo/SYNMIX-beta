# SYNMIX Beta · `synmix-beta-1.0.2`

SYNMIX 将常规古 DNA 与群体遗传学分析整合为单个静态链接的 Linux x86_64 可执行文件，项目自有 Rust 代码禁用 `unsafe`（`unsafe_code = "forbid"`），无需编译或配置外部运行时依赖。

本仓库提供面向试用与评估的独立版本 **`synmix-beta-1.0.2`**（核心计算逻辑和正式版保持一致），不含源码。

**[下载试用包（tar.gz）](https://github.com/26kyo/SYNMIX-beta/releases/download/v1.0.2-beta/synmix-beta-1.0.2-linux-x86_64.tar.gz)**　·　[古 DNA 实战上手（推荐先看）](QUICKSTART.md)　·　[详细手册](MANUAL.md)　·　[命令行 `--help` 参考](help/synmix.md)　·　[校验值](https://github.com/26kyo/SYNMIX-beta/releases/download/v1.0.2-beta/SHA256SUMS)

## 下载与校验

请在新建目录中执行以下命令（若通过网页下载，请同时下载压缩包与 `SHA256SUMS`，再从 `sha256sum` 步骤开始）：

```bash
curl -fLO https://github.com/26kyo/SYNMIX-beta/releases/download/v1.0.2-beta/synmix-beta-1.0.2-linux-x86_64.tar.gz
curl -fLO https://github.com/26kyo/SYNMIX-beta/releases/download/v1.0.2-beta/SHA256SUMS
sha256sum -c SHA256SUMS && tar -xzf synmix-beta-1.0.2-linux-x86_64.tar.gz
cd synmix-beta-1.0.2
./synmix --version
./synmix list
```

预期输出为 `synmix v1.0.2-beta` 及 8 个核心命令名称。解压后可将 `synmix` 单独复制至用户环境变量路径（如 `~/bin`）或集群共享目录中调用。

## 快速验证

示例目录 `example/` 包含一套 25 个体、5 群体、1,200 个位点的合成数据。可执行如下 $F_{ST}$ 计算以确认运行环境正常：

```bash
./synmix -t 2 popgen fst -i example/panel.geno --pair A,B -o demo
cat demo.fst.genome.tsv
```

预期结果中 `n_sites` 为 `1200`，`weighted_fst` 为 `0.285577`。该数值仅用于验证程序安装与运行一致性，不具生物学意义。

## 模块与常用工具对照

| 命令 | 主要功能 | 对应上游工具 | `--help` 参考 |
| :--- | :--- | :--- | :--- |
| `readprep` | BAM 序列 `MD/NM` 刷新、PMD 评分与分流、末端修剪 | `samtools calmd`、`PMDtools`、`bamUtil` | [readprep](help/readprep.md) |
| `call` | 基于 BAM 或 `mpileup` 的伪单倍体与二倍体分型 | `pileupCaller` | [call](help/call.md) |
| `merge` | 多面板 EIGENSTRAT / PACKED 合并与链方向校验 | `mergeit` | [merge](help/merge.md) |
| `convert` | 单向格式转换（VCF 仅作输入）、过滤与 LD pruning | `convertf`、`PLINK` | [convert](help/convert.md) |
| `popgen` | 遗传距离、$\pi$、$F_{ST}$、PBS 及滑窗 $D/f_d$ 扫描 | `VCFtools`、`VCF2Dis`、`Dsuite` | [popgen](help/popgen.md) |
| `kin` | 归一化 $P_0$ 亲缘推断与去亲缘样本筛选 | `READv2` | [kin](help/kin.md) |
| `pca` | 主成分分析、最小二乘投影、收缩及投影误差评估 | `smartpca` | [pca](help/pca.md) · [pca qc](help/pca-qc.md) |
| `fstat` | $D$、$f_3$、外群 $f_3$、$f_4$、$f_4$-ratio 及 `.fstats` 基底预计算 | `ADMIXTOOLS` | [fstat](help/fstat.md) |

## 使用前须知

初次上手建议直接查阅 [QUICKSTART.md](QUICKSTART.md)（按 5 类真实古 DNA 场景给出完整模板与结果解读）。

在实际数据上运行前，请参阅 [MANUAL.md](MANUAL.md)，重点确认以下事项：PLINK `.fam` 文件在不同命令中对第 1 列与第 6 列的默认解析差异、外部 `.ind`/`.fam` 文件的样本顺序规则（保留原 `.fam` 并以 `-i` 加载、另传三列 `.ind` 时按 ID 对齐；替换 `.fam` 本身、文本 EIGENSTRAT 与 `convert` 读 BED 按行替换；`popgen` 两列映射按 ID 对齐并拒绝歧义短名）、非人物种的 `--chrom-map` 与 `--numchrom` 配置，以及若干关键命令行约定（如 `pca -p` 需显式指定 `numoutlieriter: 0`；`fstat fstats` 参数文件须使用 `fstatsoutname:` 而非 `output:`；`--inbreed` 与 `--inbreed-override` 不可互换；`fstat f3 --outgroup-pop` 未开启外群模式时会直接报错；`dstat`/`f4 --strict-low-blocks` 在低区块提前终止时返回非零退出码）。

[试用说明](NOTICE.txt) · [第三方组件许可](THIRD_PARTY.txt)
