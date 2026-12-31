# `synmix fstat fstats --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix fstat fstats — precompute .fstats file for qpAdm / qpGraph (alias: qpfstats)

USAGE:
  synmix fstat fstats -i <prefix|file> [--poplist <file>] [-o <file>] [OPTIONS]
  synmix fstat fstats -p <file> [OPTIONS]

EXAMPLES:
  # pops.txt (no header, one population per line; first pop is basepop for qpGraph)
  synmix -t 8 fstat fstats -i panel.bed --poplist pops.txt -o basis.fstats

INPUT & OUTPUT:
  -i, --in <prefix|file>          (required unless -p) Dataset prefix or file (.bed/.geno/.snp/.bim/.ind/.fam)
  -p, --par <file>                (replaces -i) Parameter file (genotypename/snpname/indivname/poplistname/
                                  inbreedlist/fstatsoutname/badsnpname/blgsize/numchrom/chrom/nochrom/
                                  noxdata/gfromp/allsnps/inbreed/hires/scale/lambdascale/outpop/details/
                                  familynames/hashcheck; CLI overrides parfile; `output:` is rejected)
  --geno-file, --bed-file <file>  Override genotype file (.bed / .geno)
  --snp-file, --bim-file <file>   Override SNP/BIM file (.snp / .bim)
  --ind-file, --fam-file <file>   With -i panel.bed and its original .fam, align a .ind by ID.
                                  Replacement .fam, text EIGENSTRAT and explicit three-file
                                  input without -i use genotype-column order.
  --poplist <file>                Population list (1 pop/line; first = basepop; optional, defaults to
                                  active populations in first-seen order)
  --inbreedlist <file>            Per-pop inbreed YES list (unlisted pops use inbreed: NO)
  -o, --out, --fstatsout <file>   Output .fstats file written at exact path (no auto suffix; optional)

METHOD & FILTERS:
  --allsnps / --no-allsnps        Use per-fstat valid SNPs instead of full intersection (default: NO)
  --inbreed / --no-inbreed        Unbiased heterozygosity correction (default: follows --allsnps)
  --hires / --no-hires            High-precision %12.6f output + PD check (default: YES)
  --full-precision                Machine-readable IEEE-754 %.15e output
  --scale / --no-scale            Fst-regression lambda scaling (default: YES)
  -l, --lambdascale <float>       Override lambda scale explicitly
  --outpop <NULL|NONE|POP>        SNP weighting mode (NULL=1.0, NONE=pooled, POP=single-pop het)
  --details                       Print raw f-stat table before basis fit
  --chrom-map <FILE>              Rename input chromosomes before filtering (source/target TSV)
  --numchrom <N>                  Autosomes 1..N (N 1..87); omitted: autosomes and other contigs
  --blgsize <float>               Jackknife block size in Morgans (default: 0.05)
  --gfromp                        Compute genetic distance from physical position / 1e8
  --xdata / --noxdata              Include or exclude X (excluded by default)
  --chrom <CHR> / --nochrom <CHR>  Select or exclude a number or X (chr prefix allowed)
  --badsnp <file>                 Exclude SNP IDs listed in <file>
  --group-from-fid                Use .fam FID (col 1) as group and ignore phenotype (default: off)
  --no-familynames                Use bare IID instead of FID:IID for .fam
  --no-hashcheck                  Disable PACKED header hash check

RUNTIME:
  -t, --threads <N>               Worker threads (default: auto up to 8)
  -v, --version                   Show version
  -h, --help                      Show help

NOTES:
  * X homozygotes in males contribute one copy; X heterozygotes in males are missing.
  * With --numchrom 32, use X or chrX on input; numeric 33/34 are ambiguous and excluded.
  * Explicit Y, Z, W, MT, and XY/PAR are excluded. Selecting X with --chrom includes it.
  * In a parameter file, use `fstatsoutname:` (the `output:` key is rejected). Basis
    statistics are not written to disk only when both -o and parfile `fstatsoutname:` are
    omitted. Under default `inbreed: NO`, a base population with no observed heterozygotes
    triggers an error.

OUTPUT FILES:
  <file>          Explicit path from -o or `fstatsoutname:` (no automatic `.fstats` suffix).
                  Standard `##fbasis.` basis consumed via `fstatsname:` by original qpAdm,
                  qpWave, qpGraph, and ADMIXTOOLS 2.
```
