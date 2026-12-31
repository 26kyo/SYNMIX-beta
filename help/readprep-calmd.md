# `synmix readprep calmd --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix readprep calmd — refresh MD:Z and NM:i tags in BAM

USAGE:
  synmix readprep calmd -i <file> -r <file> -o <file> [OPTIONS]

EXAMPLES:
  synmix readprep calmd -i raw.bam -r ref.fa -o calmd.bam --write-index

INPUT & OUTPUT:
  -i, --in <file>       (required) Input BAM
  -r, --ref <file>      (required) Reference FASTA (builds index in memory if .fai is absent)
  -o, --out <file>      (required) Output BAM file (writes .bai if --write-index is set)
  --write-index         Also create <out>.bai index for output BAM

RUNTIME:
  -t, --threads <N>     Worker threads (default: 1)
  -v, --version         Show version
  -h, --help            Show help

NOTES:
  * Writes NM as BAM integer type `i` (matching samtools calmd).
  * Input and output paths must be disjoint.
```
