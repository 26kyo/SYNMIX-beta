# `synmix readprep --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix readprep — ancient DNA BAM read preprocessing toolkit (calmd | pmd | trim)

USAGE:
  synmix readprep <subcommand> [OPTIONS]
  synmix readprep <subcommand> --help   Show options for a subcommand

SUBCOMMANDS:
  calmd       Refresh MD:Z and NM:i tags in BAM against reference FASTA
  pmd         Compute Skoglund PMD scores, filter or split DAM/NODAM reads
  trim        Trim read ends (mask bases or soft-clip CIGAR)

GLOBAL OPTIONS:
  -t, --threads <N>     Worker threads (default: 1)
  -v, --version         Show version
  -h, --help            Show help

NOTES:
  * Deterministic processing only (no MCMC/HMM damage modeling). For damage profiling
    or base-quality rescaling, use mapDamage2 or AuthentiCT directly on BAMs.
  * In `readprep pmd`, -m is --min-mapq and -q is --min-baseq (opposite of `call`,
    where -q is --min-mq and -Q is --min-bq). Prefer long flags in shared scripts.
```
