# `synmix fstat dstat --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix fstat dstat|f4 — D- and f4-statistics

USAGE:
  synmix fstat dstat -i <prefix|file> (--popfile <file> | --poplist <file>) [OPTIONS]
  synmix fstat f4    -i <prefix|file> (--popfile <file> | --poplist <file>) [OPTIONS]
  synmix fstat dstat -p <file> [OPTIONS]
  synmix fstat f4    -p <file> [OPTIONS]

EXAMPLES:
  # quartets.txt (no header, whitespace-separated): PopA PopB PopC PopD
  synmix -t 8 fstat dstat -i panel.bed --popfile quartets.txt -o dstat.out
  synmix -t 8 fstat f4    -i panel.bed --popfile quartets.txt -o f4.out

  # Drop-in AdmixTools qpDstat parfile mode
  synmix fstat dstat -p qpdstat.par

INPUT & OUTPUT:
  -i, --in <prefix|file>          (required unless -p) Dataset prefix or file (.bed/.geno/.snp/.bim/.ind/.fam)
  -p, --par <file>                (replaces -i) Parameter file (genotypename/snpname/indivname/popfilename/
                                  poplistname/output/badsnpname/id2pops/blgsize/numchrom/chrom/nochrom/noxdata/
                                  inbreed/familynames/hashcheck/f4mode/printsd/gfromp/xmode; CLI overrides parfile)
  --geno-file, --bed-file <file>  Override genotype file (.bed / .geno)
  --snp-file, --bim-file <file>   Override SNP/BIM file (.snp / .bim)
  --ind-file, --fam-file <file>   With -i panel.bed and its original .fam, align a .ind by ID.
                                  Replacement .fam, text EIGENSTRAT and explicit three-file
                                  input without -i use genotype-column order.
  --popfile <file>                (required unless --poplist or -p) 4-pop tuple file (whitespace or ':'; no header)
                                  Example row: PopA PopB PopC PopD
  --poplist <file>                (required unless --popfile or -p) Population list (all 4-pop combinations x 3 topologies)
  -o, --out <file>                Write output copy to <file> (always prints to stdout)
  -L <N> / -H <N>                 1-based line range [L, H] for --popfile

METHOD & FILTERS:
  --f4                            Compute unnormalized f4 instead of D (default in f4)
  --dstat                         Compute normalized D instead of f4 (default in dstat)
  --printsd / --no-sd             Print or omit standard error (default: on)
  --skip-low-blocks               Warn and skip <5 nonzero-block quartets (default)
  --strict-low-blocks             Stop on first <5 nonzero-block quartet (exit non-zero in dstat/f4; legacy qpdstat exits 0)
  --inbreed                       Legacy no-op; emits a warning
  --xmode                         Legacy option; male X always counts as one copy
  --id2pops <id1:id2:...>         Assign sample ID as its own population label
  --full-precision                Machine-readable IEEE-754 %.15e output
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
  * Formulas (order A B C D): D = (BABA - ABBA) / (BABA + ABBA); f4 = (pA - pB)(pC - pD).
    `popgen fd` and `popgen scan` use the opposite D sign: (ABBA - BABA) / (ABBA + BABA).
    Values are exact opposites only under identical quartet order, filtering, and counts;
    D reflects relative allele sharing and cannot infer gene-flow direction alone.
  * Sites with missing population frequencies in any of the 4 populations are skipped.
  * --no-sd does not disable the 5-block check. --inbreed is a legacy no-op (emits a warning).
    Under --strict-low-blocks in dstat/f4, check stderr and result rows when early stop triggers.
```
