# `synmix fstat --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix fstat — streaming f-statistics engine

USAGE:
  synmix fstat <subcommand> [OPTIONS]
  synmix fstat <subcommand> --help   Show options for a subcommand

SUBCOMMANDS:
  dstat        Normalized D-statistic (SE on; skips <5-block quartets)
  f4           Unnormalized f4-statistic (SE on; skips <5-block quartets)
  f3           Admixture f3(Source1, Source2; Target)
  outgroup-f3  Outgroup f3 (alias: of3; default: --outgroup)
  f4ratio      Ancestry f4-ratio estimation
  fstats       Precompute .fstats file for qpAdm / qpGraph (alias: qpfstats)

GLOBAL OPTIONS:
  -t, --threads <N>     Worker threads (default: auto up to 8)
  -v, --version         Show version
  -h, --help            Show help

NOTES:
  * .fam default uses col 6 phenotype (1->Control, 2->Case, 0/-9/9->Ignore; all-ignored resets
    to active '???') and FID:IID sample IDs (--no-familynames for bare IID; --ind-file to override).
  * All subcommands accept --group-from-fid to use .fam FID as group and ignore col 6.
    Sample IDs are unchanged. External --ind-file labels take precedence.
  * Sign convention: `fstat dstat` uses D = (BABA - ABBA) / (BABA + ABBA), which is opposite
    in sign to `popgen fd` / `popgen scan` D = (ABBA - BABA) / (ABBA + BABA).
  * By default, `dstat` and `f4` skip <5-block quartets and exit 0; passing
    `--strict-low-blocks` terminates early with a non-zero exit code. The legacy `qpdstat`
    entry point defaults to no SE column and stops at the first low-block quartet (exit 0).
```
