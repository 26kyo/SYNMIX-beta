# `synmix readprep trim --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix readprep trim — trim read ends (mask bases or soft-clip CIGAR)

USAGE:
  synmix readprep trim -i <file> -o <file> [OPTIONS]

EXAMPLES:
  # Mask 2 bp from both biological ends and refresh MD:Z / NM:i inline
  synmix readprep trim -i raw.bam -o trimmed.bam --trim 2 --calmd -r ref.fa --write-index

  # Asymmetric soft-clip: 5 bp from 5' end, 2 bp from 3' end
  synmix readprep trim -i raw.bam -o clipped.bam -L 5 -R 2 --clip

INPUT & OUTPUT:
  -i, --in <file>            (required) Input BAM
  -o, --out <file>           (required) Output BAM file (writes .bai if --write-index is set)

METHOD & FILTERS:
  --trim <N>                 Trim N bp from both read ends
  -L <N> / -R <N>            Asymmetric 5' / 3' trim lengths (bp)
  --ignore-strand            Use genomic left/right instead of biological 5'/3' ends
  --skip-softclip            Trim inside aligned bases (default: raw read ends)
  -c, --clip                 Soft-clip CIGAR instead of masking bases to N / Q=0
  --calmd -r <file>          Refresh MD:Z and NM:i tags after trimming
  --write-index              Also create <out>.bai index for output BAM

RUNTIME:
  -t, --threads <N>          Worker threads (default: 1)
  -v, --version              Show version
  -h, --help                 Show help

NOTES:
  * Do not combine --clip with --write-index (soft-clipping shifts alignment POS; sort
    the clipped BAM by coordinate before indexing). --calmd requires -r <file>.
```
