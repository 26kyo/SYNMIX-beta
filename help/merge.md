# `synmix merge --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix merge — EIGENSTRAT/PACKED panel merge

USAGE:
  synmix merge -i <ds1> <ds2> [ds3 ...] -o <prefix> [OPTIONS]
  synmix merge --in-list <file> -o <prefix> [OPTIONS]
  synmix merge -p <file> [-f]

EXAMPLES:
  # Merge two PACKED panels with strand checking and default QC reports
  synmix merge -i panelA.geno panelB.geno -o merged --to packed

  # Drop-in AdmixTools mergeit parfile mode
  synmix merge -p mergeit.par

DATASET SPEC (<ds>):
  Prefix path (auto-expands .geno/.snp/.ind)      path/to/Sample
  Single file path (auto-strips extension)        path/to/Sample.geno
  Comma-triple <geno>,<snp>,<ind>                 Sample.geno,Sample_mod.snp,Sample_pop.ind

INPUT & OUTPUT:
  -i, --in <ds1> <ds2>...   (required unless --in-list or -p) Two or more datasets
  --in-list <file>          (required unless -i or -p) One dataset spec per line (# comments allowed)
  -o, --out <prefix>        (required unless -p or explicit outputs) Output prefix (<prefix>.geno/.snp/.ind)
  -p, --par <file>          (replaces -i/--in-list/-o) Parameter file
  --geno<N>-file <file>     Override .geno path for N-th dataset (1-based, e.g. --geno1-file)
  --snp<N>-file <file>      Override .snp path for N-th dataset (1-based, e.g. --snp1-file)
  --ind<N>-file <file>      Override .ind path for N-th dataset (1-based, e.g. --ind1-file)
  --genoout <file>          Explicit output .geno path (overrides -o)
  --snpout <file>           Explicit output .snp path (overrides -o)
  --indout <file>           Explicit output .ind path (overrides -o)
  --to, --format <fmt>      Output format: packed | eig (default: packed)
  --qc-out <prefix>         QC TSV prefix (default: -o, else geno output path without known suffix;
                            writes <prefix>.sample.qc.tsv and <prefix>.merge.qc.tsv)

METHOD & FILTERS:
  --strandcheck <YES|NO>    Check strand flips & drop A/T, C/G SNPs (default: YES)
  --docheck <YES|NO>        Check allele order & flip 0<->2 (default: YES)
  --polarmode <YES|NO>      Assume polarized alleles (forces --strandcheck NO)
  --allowdups <YES|NO>      Allow duplicate sample IDs across inputs (default: NO)
  --hapdipcheck <YES|NO>    Reject haploid/diploid mismatch on duplicate IDs (default: YES)
  --testmismatch <YES|NO>   Reject same-ID SNPs with different chrom/pos (default: YES)
  --strict-snp-match        Alias for --testmismatch YES
  --hashcheck <YES|NO>      Verify PACKEDANCESTRYMAP header hashes (default: YES)
  --chrom-map <file>        2-column source-to-target map for every input dataset
  --numchrom <N>            Set legacy X/Y numbers (1..87); preserve all contigs
  --chrom <CHR>             Restrict output to a number or X/Y/Z/W/MT/XY/PAR
  --malexhet <YES|NO>       Keep male X heterozygotes (default: NO)
  -f                        Enable phased mode (alias for --phasedmode YES)
  --phasedmode <YES|NO>     Phased mode (implies --malexhet YES when enabled)

RUNTIME:
  -v, --version             Show version
  -h, --help                Show help

OUTPUT FILES:
  <out>.geno, <out>.snp, <out>.ind   Merged panel (atomic temp-file rename)
  <qc>.sample.qc.tsv                 Per-sample retention/drop status
  <qc>.merge.qc.tsv                  SNP intersection, flip, strand, and duplicate summary

NOTES:
  * Output keeps first-panel labels by default. Explicit N writes legacy X/Y and MT/PAR
    codes where unambiguous, rejects collisions and preserves other named contigs.
  * With --numchrom 32, numeric 33/34 are ambiguous and rejected when masking male X
    heterozygotes. Use explicit X/Y or Z/W labels in the input.
  * SNPs are matched strictly by SNP ID across all inputs (intersection), using the first
    panel as the allele-orientation reference. Same coordinates with different IDs are NOT
    auto-matched.
  * Same-ID coordinate conflicts trigger --testmismatch (default: YES, fatal error).
  * Duplicate IDs within a single input always fail (`dup ind`). With --allowdups YES, an
    active ID already seen in an earlier input is retained as-is and the later occurrence
    enters duplicate checking (genotypes are NOT merged to backfill missing calls).
```
