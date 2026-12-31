# `synmix fstat outgroup-f3 --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix fstat f3|outgroup-f3 — admixture & outgroup f3-statistics

USAGE:
  synmix fstat f3 -i <prefix|file> --popfile <file> [OPTIONS]
  synmix fstat f3 -i <prefix|file> --target <pop> --sources <file> [OPTIONS]
  synmix fstat outgroup-f3 -i <prefix|file> --popfile <file> [OPTIONS]
  synmix fstat outgroup-f3 -i <prefix|file> --outgroup-pop <pop> --sources <file> [OPTIONS]
  synmix fstat f3 -p <file> [OPTIONS]

EXAMPLES:
  # triples.txt (no header, whitespace or ':'): Source1 Source2 Target
  synmix -t 8 fstat f3 -i panel.bed --popfile triples.txt -o f3.out

  # Outgroup f3 (col 3 is Outgroup; reported value = unscaled f3 * 1000)
  synmix -t 8 fstat outgroup-f3 -i panel.bed --outgroup-pop Mbuti --sources pops.txt -o of3.out

INPUT & OUTPUT:
  -i, --in <prefix|file>          (required unless -p) Dataset prefix or file (.bed/.geno/.snp/.bim/.ind/.fam)
  -p, --par <file>                (replaces -i) Parameter file (genotypename/snpname/indivname/popfilename/
                                  output/badsnpname/blgsize/numchrom/chrom/nochrom/noxdata/inbreed/outgroupmode/
                                  gfromp/familynames/hashcheck; CLI overrides parfile)
  --geno-file, --bed-file <file>  Override genotype file (.bed / .geno)
  --snp-file, --bim-file <file>   Override SNP/BIM file (.snp / .bim)
  --ind-file, --fam-file <file>   With -i panel.bed and its original .fam, align a .ind by ID.
                                  Replacement .fam, text EIGENSTRAT and explicit three-file
                                  input without -i use genotype-column order.
  --popfile <file>                (required unless --sources or -p) 3-pop tuple file (no header; ':' allowed)
                                  Example row: Source1 Source2 Target  (or Pop1 Pop2 Outgroup)
  --target <pop>                  Target population for admixture f3 (pair with --sources)
  --outgroup-pop <pop>            Outgroup population for outgroup-f3 (requires outgroup mode)
  --sources <file>                Population list to generate all pairs (S_i, S_j, target/outgroup)
  -o, --out <file>                Write output copy to <file> (always prints to stdout)
  -L <N> / -H <N>                 1-based line range [L, H] for --popfile

METHOD & FILTERS:
  --outgroup                      Enable outgroup mode (default in outgroup-f3/of3; denom = 0.001)
  --admix                         Disable outgroup mode (default in f3; denom = 2*h1)
  --inbreed                       Enable inbreeding heterozygosity correction
  --inbreed-override              Skip third-pop heterozygosity check only (does NOT apply --inbreed correction)
  --full-precision                Machine-readable IEEE-754 %.15e output
  --chrom-map <FILE>              Rename input chromosomes before filtering (source/target TSV)
  --numchrom <N>                  Autosomes 1..N (N 1..87); omitted: autosomes and other contigs
  --blgsize <float>               Jackknife block size in Morgans (default: 0.05)
  --gfromp                        Accepted no-op in f3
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
  * Column 3 is the admixed Target in `f3` and the Outgroup in `outgroup-f3`.
  * Under --outgroup, the per-SNP denominator is fixed at 0.001 with no post-rescaling,
    so reported values are 1000x the unscaled f3 (e.g., reported 50.0 => unscaled 0.050).
  * Use `outgroup-f3` or pass `--outgroup` for outgroup scaling; passing `--outgroup-pop`
    to `fstat f3` without outgroup mode returns an error. By default, a third population with
    no observed heterozygotes triggers an error in both modes. `--inbreed-override` only skips
    this check and is not interchangeable with `--inbreed`.
```
