# `synmix popgen --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix popgen — streaming population genetics & selection/introgression scans

USAGE:
  synmix popgen <subcommand> [OPTIONS]
  synmix popgen <subcommand> --help   Show options for a subcommand

SUBCOMMANDS:
  dist        Pairwise genetic distance matrix (p-distance or 1-IBS)
  pi          Sliding-window & genome-wide nucleotide diversity (pi)
  fst         Pairwise Hudson or Weir-Cockerham FST
  pbs         Three-population Population Branch Statistic (PBS) scan
  fd          Sliding-window ABBA-BABA D / fd / fdM scan
  scan        Single-pass combined scan (pi + fst + pbs + fd in one disk pass)

GLOBAL OPTIONS:
  -t, --threads <N>     Worker threads (default: auto)
  -v, --version         Show version
  -h, --help            Show help

NOTES:
  * .fam uses col 1 (FID) as population and ignores phenotype (never drops samples).
    Sample IDs prepend FID: only when FID != IID (pass --no-familynames for bare IID).
  * --ploidy auto: explicit --pseudohaploid-list always takes priority. Non-VCF zero-het
    candidates require >=50 valid calls and >=10 polymorphic probe SNPs (verified on full
    data when needed). VCF treats only all-haploid GT as auto pseudohaploid; zero-het
    diploid VCFs stay diploid with a stderr warning. Pass --ploidy pseudohaploid or
    --pseudohaploid-list explicitly for low-coverage known pseudohaploids.
  * Sign convention: `popgen fd` / `scan` uses D = (ABBA - BABA) / (ABBA + BABA), opposite
    in sign to `fstat dstat` D = (BABA - ABBA) / (BABA + ABBA).
```
