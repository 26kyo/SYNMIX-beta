# SYNMIX · v2.5.5

古 DNA 与群体遗传学命令行工具。这个仓库提供 **Linux x86_64 试用版**、中文手册和合成数据。单文件静态程序，可在 Linux 服务器或 x86_64 WSL2 中运行，无需安装 Rust、Python 或 Conda。

**[下载试用包 · tar.gz](https://github.com/26kyo/SYNMIX-beta/raw/main/SYNMIX-v2.5.5-linux-x86_64.tar.gz)**　·　[中文手册](MANUAL.md)　·　[完整命令行帮助](help/synmix.md)　·　[校验值](SHA256SUMS)

## 开始试用

在空目录运行。若已从上方下载压缩包和校验文件，可跳过前两行。

```bash
curl -fLO https://raw.githubusercontent.com/26kyo/SYNMIX-beta/main/SYNMIX-v2.5.5-linux-x86_64.tar.gz
curl -fLO https://raw.githubusercontent.com/26kyo/SYNMIX-beta/main/SHA256SUMS
sha256sum -c SHA256SUMS && tar -xzf SYNMIX-v2.5.5-linux-x86_64.tar.gz
cd SYNMIX-v2.5.5
./synmix --version
./synmix list
```

应显示 `synmix v2.5.5` 和八个命令。解压后可单独复制 `synmix`。离线手册在 `MANUAL.md`，全部示例输入在 `example/`。

### 第一次分析

从解压目录运行。示例含 25 个模拟个体、5 个群体、1,200 个位点。

```bash
./synmix -t 2 popgen fst -i example/panel.geno --pair A,B -o demo
cat demo.fst.genome.tsv
```

结果应有 A、B 两个群体的比较，`n_sites` 为 1200，`weighted_fst` 为 0.285577。这个数值只用于检查示例运行结果。

## 按任务查找

| 任务 | 参数与输入输出 |
|---|---|
| BAM 标签、损伤评分、末端处理 | [readprep](help/readprep.md) |
| 从 BAM 或 mpileup 分型 | [call](help/call.md) |
| 合并 EIGENSTRAT 或 PACKED 面板 | [merge](help/merge.md) |
| 格式转换、筛选与 LD 剪枝 | [convert](help/convert.md) |
| 遗传距离、π、FST、PBS、D、fd | [popgen](help/popgen.md) |
| 亲缘推断与样本筛选 | [kin](help/kin.md) |
| 主成分分析、投影和不确定性 | [pca](help/pca.md) · [pca qc](help/pca-qc.md) |
| D、f₃、f₄、f₄-ratio 与统计量预计算 | [fstat](help/fstat.md) |

**自带数据上手前**，请先看[手册](MANUAL.md)中的 PLINK 分组、染色体范围和投影倍性。不同命令对同一个 `.fam` 的默认解释有差别。

## 反馈

请附程序版本、运行命令、输入格式、预期结果和实际报错。请替换个人路径、样本编号等敏感信息，尽量用合成数据复现。

[试用说明](NOTICE.txt) · [第三方组件](THIRD_PARTY.txt)
