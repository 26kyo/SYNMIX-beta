# `synmix --list-chroms --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix --list-chroms -i|--input <input> [--chrom-map FILE] [--numchrom N]
Print a TSV to stdout. Edit column 2 and reuse the file with --chrom-map.
BAM and VCF dictionaries may include unused contigs. Without a VCF dictionary,
scan record names. BED/PED and EIG/PACKED/TGENO use their variant metadata.
If a prefix has multiple metadata files, specify the .snp, .bim or .map file explicitly.
in_1_to_N describes numbered scope only. No site counts or genotype analysis.
```
