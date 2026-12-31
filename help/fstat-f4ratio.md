# `synmix fstat f4ratio --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix fstat f4ratio — ancestry f4-ratio estimation

USAGE:
  synmix fstat f4ratio -i <prefix|file> --popfile <file> [OPTIONS]
  synmix fstat f4ratio -p <file> [OPTIONS]

EXAMPLES:
  # ratios.txt (no header): A O : X C :: A O : B C
  synmix -t 8 fstat f4ratio -i panel.bed --popfile ratios.txt -o f4ratio.out

INPUT & OUTPUT:
  -i, --in <prefix|file>          (required unless -p) Dataset prefix or file (.bed/.geno/.snp/.bim/.ind/.fam)
  -p, --par <file>                (replaces -i) Parameter file (genotypename/snpname/indivname/popfilename/
                                  output/badsnpname/blgsize/numchrom/chrom/nochrom/noxdata/gfromp/diffmode/
                                  fancyf4/familynames/hashcheck; CLI overrides parfile)
  --geno-file, --bed-file <file>  Override genotype file (.bed / .geno)
  --snp-file, --bim-file <file>   Override SNP/BIM file (.snp / .bim)
  --ind-file, --fam-file <file>   With -i panel.bed and its original .fam, align a .ind by ID.
                                  Replacement .fam, text EIGENSTRAT and explicit three-file
                                  input without -i use genotype-column order.
  --popfile <file>                (required unless -p) 8-pop ratio list (no header)
                                  Example row: A O : X C :: A O : B C
  -o, --out <file>                Write output copy to <file> (always prints to stdout)
  -L <N> / -H <N>                 1-based line range [L, H] for --popfile

METHOD & FILTERS:
  --diffmode                      Compute difference between top half and bottom half ratio pairs
  --fancyf4 / --no-fancyf4        Approximate 0 when one pop is missing and other pair tied (default: YES)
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
  * Row layout `A O : X C :: A O : B C` estimates alpha = f4(A,O;X,C) / f4(A,O;B,C), where
    X is the admixed target population, numerator is `A O : X C`, and denominator is `A O : B C`.
  * NULL is forbidden in the numerator; setting the denominator to `NULL NULL : NULL NULL`
    outputs the numerator f4 directly.
  * --diffmode requires an even number of rows (at least two): row i in the first half is
    paired with row i in the second half. Zero denominator outputs NA.
```
