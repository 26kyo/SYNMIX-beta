# `synmix pca qc --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix pca qc — Estimate uncertainty of projected PCA coordinates analytically without recomputing PCA.

USAGE:
  synmix pca qc --evec <file> -i <prefix|file> [--ind-file <file>]
                (--poplist <file> | --ref-list <file> | --meta <file>) -o <prefix> [OPTIONS]
  synmix pca qc --evec <file> --bfile <prefix> [--ind-file <file>]
                (--poplist <file> | --ref-list <file> | --meta <file>) -o <prefix> [OPTIONS]
  synmix pca qc --evec <file> --geno-file <file> --snp-file <file> --ind-file <file>
                (--poplist <file> | --ref-list <file> | --meta <file>) -o <prefix> [OPTIONS]

EXAMPLES:
  # Using reference population list (unified .fam col 6 semantics; pass --group-from-fid for PLINK FID)
  synmix pca qc --evec pca_out.evec -i panel.bed --poplist ref.pops -o pca_qc

  # Using explicit reference sample ID list (matches FID:IID when --familynames YES)
  synmix pca qc --evec pca_out.evec --bfile panel --ref-list ref_ids.txt -o pca_qc

  # Using per-sample metadata TSV (cols: iid pop is_ref ploidy; covers all non-ignored samples)
  synmix pca qc --evec pca_out.evec --bfile panel --meta samples_meta.tsv -o pca_qc

INPUT & OUTPUT:
  --evec <file>                   (required) Input .evec file (smartpca / synmix pca / PLINK2)
  -i, --in <prefix|file>          (required unless --bfile or 3-file input) Dataset prefix or file (.bed/.geno)
  --bfile <prefix>                PLINK prefix (alternative to -i / 3-file input)
  --geno-file <file>              Genotype file (.geno; with --snp-file & --ind-file)
  --snp-file <file>               SNP file (.snp; with --geno-file & --ind-file)
  --ind-file <file>               With BED and its original .fam, align a .ind by ID.
                                  Replacement .fam and text EIGENSTRAT tables use column order.
  --poplist <file>                Reference population labels (one per line)
  --ref-list <file>               Reference sample IDs (exact match against loaded IDs)
  --meta <file>                   4-col TSV: iid pop is_ref ploidy (is_ref 0/1, ploidy 1/2;
                                  one unique ID per row, covering all non-ignored samples)
  -o, --out <prefix>              (required) Output prefix

METHOD & FILTERS:
  -k <N>                          Number of PCs to evaluate
  --norm-mode <mode>              eigensoft | plink (default: eigensoft; sqrt(p(1-p)) vs sqrt(2p(1-p)))
  --altnormstyle [YES|NO]         Use empirical allele frequencies (eigensoft only, default: YES)
  --fancynorm [YES|NO]            Scale by sqrt(p(1-p)) (eigensoft only, default: YES)
  --ploidy <1|2|file.tsv>         Override ploidy (default: ref=2, proj=1; scalar overrides proj only)
  --chrom-map <FILE>              Rename input chromosomes before filtering (source/target TSV)
  --numchrom <N>                  Autosome count 1..87 (default: include numeric and unclassified contigs)
  --noxdata [YES|NO]              Exclude X (default: YES unless --chrom selects X)
  --malexhet [YES|NO]             Retain known male X heterozygotes (default: NO)
  --chrom <label> / --nochrom <label>  Restrict to or exclude by number or recognized label
  --lopos <N> / --hipos <N>       Physical position bounds for --chrom
  --minallelecnt <N>              Min minor allele count in ref (default: 1)
  --maxmissing <N>                Max missing count in ref (default: 9999999)
  --badsnp <file>                 Excluded SNP IDs file
  --familynames [YES|NO]          Prepend FID: for .fam (default: YES; alias: --no-familynames)
  --group-from-fid [YES|NO]       Use .fam col 1 (FID) as group and ignore phenotype (default: NO)
  --max-audit-nrmse <float>       Max LSQ self-audit NRMSE threshold (default: 0.05)
  --force                         Continue and write outputs even if audit fails

RUNTIME:
  -t, --threads <N>               Worker threads (default: auto)
  -v, --version                   Show version
  -h, --help                      Show help

OUTPUT FILES:
  <out>.errbar.tsv    Per-sample PC coords, SEs, ell95_a/b/angle, r95, m_eff, ploidy, status
  <out>.cov.tsv       Per-sample k x k PC covariance matrices
  <out>.audit.json    LSQ self-audit summary (PASS_LSQ_COMPATIBLE / COMPAT_FAIL_NON_LSQ / NO_TARGET_COORDS_IN_EVEC)

NOTES:
  * Match PCA chromosome filters and --malexhet. PCA QC uncertainty uses
    sample-wide ploidy. X uncertainty is not calibrated for site-specific ploidy.
  * .fam semantics match `synmix pca`: col 6 phenotype by default (1->Control, 2->Case,
    0/-9/9->Ignore; all-ignored resets to '???'). Pass --group-from-fid to use col 1 FID.
  * --ref-list, --meta, and --ploidy files match exact loaded IDs (FID:IID for PLINK unless
    --familynames NO). Only --evec lookup falls back to a unique short IID.
  * Ploidy order: --meta (or --poplist/--ref-list defaults: ref=2, proj=1) is applied first,
    then --ploidy (scalar 1/2 overrides non-ref only; file overrides listed IDs).
  * 95% ellipses describe sampling uncertainty of projected PC1-PC2 coordinates under LSQ
    projection (assuming the same normalization/filtering options used to build the .evec).
    Check `compat_status` in `<out>.audit.json`: `NO_TARGET_COORDS_IN_EVEC` means no projected
    sample could be audited (not a pass; exits 0 with TSVs); `COMPAT_FAIL_NON_LSQ` stops TSV
    output unless --force is passed. The audit tests coordinate agreement, not how the PCA
    was generated. When multiple reference sources are given, precedence is: --meta, --poplist,
    --ref-list.
```
