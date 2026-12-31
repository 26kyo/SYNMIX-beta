# `synmix readprep pmd --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix readprep pmd — compute Skoglund PMD scores and filter/split BAM reads

USAGE:
  synmix readprep pmd -i <file> [OPTIONS]

EXAMPLES:
  # Score and split a single-stranded library while excluding CpG sites
  synmix readprep pmd -i calmd.bam -r ref.fa --ss --nocpg --threshold 3.0 \
    --min-mapq 30 --min-baseq 30 --dam-out dam.bam --nodam-out nodam.bam \
    --scores-out pmd_scores.tsv

  # Range filter reads with 1.0 <= PMD < 5.0 into a single BAM
  synmix readprep pmd -i calmd.bam -r ref.fa --threshold 1.0 --upper-threshold 5.0 -o mid.bam

INPUT & OUTPUT:
  -i, --in <file>               (required) Input BAM
  -r, --ref <file>              Reference FASTA (optional if BAM already has MD:Z)
  -o, --out <file>              Keep reads with lower <= PMD < upper. No PMD bounds by default.
  --dam-out <file>              PMD-positive reads (PMD >= threshold, default 1.0).
  --nodam-out <file>            PMD-negative reads (PMD < threshold, default 1.0).
  --scores-out <file>           Write per-read TSV (QNAME, FLAG, MAPQ, PMD_SCORE, CLASS)

METHOD & FILTERS:
  --ss                          Single-stranded library mode (default: double-stranded)
  --threshold <float>           Sets both the -o lower bound and the split threshold
                                (default: unbounded for -o; 1.0 for --dam-out/--nodam-out)
  --upper-threshold <float>     Upper PMD score cutoff for -o only
  --cpg | --nocpg | --udg-half  Site filter: CpG-only (full-UDG), exclude CpG, or UDG-half
  -m, --min-mapq <N>            Minimum mapping quality (default: 0)
  -q, --min-baseq <N>           Minimum base quality (default: 0)
  --write-ds-tag                Write PMD score (DS:Z tag) into output BAM
  --write-index                 Also create .bai index for each output BAM

RUNTIME:
  -t, --threads <N>             Worker threads (default: 1)
  -v, --version                 Show version
  -h, --help                    Show help

NOTES:
  * --upper-threshold applies only to -o, never to the split outputs.
  * Unscored reads (unmapped, length < 2, missing QUAL, MAPQ < --min-mapq, missing MD:Z
    without -r/--ref, or no ACGT reference bases) are EXCLUDED: they are not written to
    -o, --dam-out, or --nodam-out, and appear as `NA\tEXCLUDED` in --scores-out.
  * PMD-negative reads are not proof of modern contamination (short or undamaged ancient
    fragments can also score below threshold).
  * Flag order differs from `call`: pmd uses -m/--min-mapq and -q/--min-baseq, whereas
    call uses -q/--min-mq and -Q/--min-bq. Prefer long flags in scripts.
  * Select one context filter (--cpg, --nocpg, or --udg-half); if several are supplied,
    the last one wins. With no output file, only the summary is printed.
```
