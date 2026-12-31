# `synmix kin --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix kin — PMR-based kinship inference & relatedness pruning

USAGE:
  synmix kin -i <prefix|file> [OPTIONS]

EXAMPLES:
  # Infer kinship and export a pruned .ind file (marks removed relatives as Ignore)
  synmix -t 8 kin -i panel.bed -o kin_out --prune-ind pruned.ind

  # Downstream handoff to PCA and pca qc using the pruned .ind
  synmix -t 8 pca -i panel.bed --ind-file pruned.ind --poplist ref.pops -o pca_out
  synmix pca qc --evec pca_out.evec -i panel.bed --ind-file pruned.ind --poplist ref.pops -o pca_qc

INPUT & OUTPUT:
  -i, --in <prefix|file>      (required) Dataset prefix or file (.bed/.bim/.fam/.geno/.snp/.ind)
  --geno-file <file>          Override genotype file
  --snp-file <file>           Override .snp or .bim file
  --ind-file <file>           With -i panel.bed and its original .fam, align a .ind by ID.
                              Replacement .fam, text EIGENSTRAT and explicit three-file
                              input without -i use genotype-column order.
  -o, --out <prefix>          Output prefix (<prefix>.kin.tsv [+ <prefix>.prune.tsv]; default: stdout)

FILTERING & NAMING:
  --chrom-map <FILE>          Rename input chromosomes before filtering (source/target TSV)
  --numchrom <N>              Autosome count 1..87 (default: include numeric and unclassified contigs)
  --chrom <label>             Restrict to a numbered chromosome, or X with --noxdata NO
  --nochrom <label>           Exclude a chromosome by number or recognized label
  --noxdata <YES|NO>          Exclude X (default: YES)
  --badsnp <file>             Excluded SNP IDs file
  --keep-pops <pop1,pop2,...>     Keep only specified populations (no spaces)
  --exclude-pops <pop1,pop2,...>  Exclude specified populations (no spaces)
  --familynames <YES|NO>      Prepend FID: for .fam when FID != IID (default: NO)
  --hashcheck <YES|NO>        Validate EIG/PACKED hashes (default: YES)

METHOD & PRUNING:
  -n, --norm-method <mode>    Baseline method: median | mean | max | value (default: median)
  --norm-val <float>          Explicit normalization P0 (implies --norm-method value)
  --norm-by-pop               Normalize within-pop pairs by per-population baseline
  --window-size <N>           Jackknife block size in bp (default: 5000000)
  --window-size-1st <N>       1st-degree PO/FS window size in bp (default: 20000000)
  --2pow                      Use 2^-k classification thresholds
  --min-overlap <N>           Min overlapping SNPs for classification (default: 100)
  --min-eff-3rd <float>       Min NSNPs*Norm for 3rd-degree call (default: 3000)
  --min-eff-1st <float>       Min NSNPs*Norm for PO/FS call (default: 10000)
  --prune-ind <file>          Export pruned .ind marking related samples Ignore
                              (exact for components <=64 nodes; greedy fallback above)
  --prune-degree <deg>        Max relatedness to prune: twin | 1st | 2nd | 3rd (default: 2nd)

RUNTIME:
  -t, --threads <N>           Worker threads (default: auto <= 16)
  --max-cache-gib <float>     Single-pass RAM budget in GiB before 2-pass streaming (default: 16)
  -v, --version               Show version
  -h, --help                  Show help

OUTPUT FILES:
  <out>.kin.tsv    Pairwise P0, normalized P0, jackknife SE, and kinship class
  <out>.prune.tsv  Relatedness pruning decisions (written only when both -o and --prune-ind are set)
  <prune-ind>      Explicit .ind file with removed individuals set to group `Ignore`

NOTES:
  * Explicit Y, Z, W, MT, and PAR/XY are excluded. With --numchrom 32,
    label X explicitly because numeric 33/34 are ambiguous and omitted.
  * --noxdata NO includes X in ordinary PMR without calibration for sex and ploidy.
  * .fam uses col 1 (FID) as population and ignores phenotype (never drops samples).
    Sample IDs default to bare IID; --familynames YES prepends FID: only when FID != IID.
  * --min-overlap filters classification only; baseline normalization uses all pairs with
    >= 1 overlapping SNP.
  * --norm-method value requires a positive finite --norm-val.
```
