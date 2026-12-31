# `synmix pca --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix pca — PCA with least-squares projection & shrinkage

USAGE:
  synmix pca -i <prefix|file> [OPTIONS]
  synmix pca -p <file> [OPTIONS]
  synmix pca qc --help            Show options for post-PCA error bars & audit

EXAMPLES:
  # Joint PCA (fits all non-Ignore samples together)
  synmix -t 8 pca -i panel.bed --group-from-fid -k 10 -o joint_pca

  # Project ancient/target samples onto modern reference populations (LSQ)
  synmix -t 8 pca -i panel.bed --ref-pops ModernRef --lsqproject YES -k 10 -o proj_pca

  # Pruned-panel workflow: kin -> pca -> pca qc
  synmix -t 8 kin -i panel.bed -o kin_out --prune-ind pruned.ind
  synmix -t 8 pca -i panel.bed --ind-file pruned.ind --poplist ref.pops -o pca_out
  synmix pca qc --evec pca_out.evec -i panel.bed --ind-file pruned.ind --poplist ref.pops -o pca_qc

INPUT & OUTPUT:
  -i, --in <prefix|file>          (required unless -p) Dataset prefix or file (.bed/.bim/.fam/.geno/.snp/.ind)
  -p, --par <file>                (replaces -i) Parameter file (supports DIR: macro; rejects unsupported keys)
  --geno-file <file>              Override genotype file
  --snp-file <file>               Override .snp or .bim file
  --ind-file <file>               With -i panel.bed and its original .fam, align a .ind by ID.
                                  Replacement .fam, text EIGENSTRAT and explicit three-file
                                  input without -i use genotype-column order.
  -o, --out <prefix>              Output prefix (<prefix>.evec and <prefix>.eval)
  --evec <file>                   Output .evec path (default: stdout unless -o set)
  --eval <file>                   Output .eval path

PROJECTION & SHRINKAGE:
  --poplist <file>                Reference population list file (one pop per line)
  --ref-pops <pop1,pop2,...>      Reference populations (all others projected; no spaces)
  --project-pops <pop1,pop2,...>  Projected populations (all other non-Ignore pops = reference; no spaces)
  --lsqproject [YES|NO]           Least-squares projection (default: YES; does not split ref/proj alone)
  --shrinkmode [YES|NO]           Leave-one-out perturbation shrinkage (default: NO; flag alone implies YES)
  --newshrink [YES|NO]            Joint-axis shrinkage (default: NO; implies --shrinkmode YES and forces altnormstyle YES)
  -k, --numoutevec <N>            Number of PCs to output (default: 10)
  --truncate-rank [YES|NO]        Clamp -k to numeric rank instead of failing on lam <= 1e-12 (default: NO)

METHOD & FILTERS:
  --altnormstyle <YES|NO>         Allele-freq scaling formula (default: YES)
  --fancynorm <YES|NO>            Standardize SNPs by sqrt(p(1-p)) (default: YES)
  --minallelecnt <N>              Min minor allele count in ref (default: 1)
  --maxmissing <N>                Max missing count in ref (default: 9999999)
  --chrom-map <FILE>              Rename input chromosomes before filtering (source/target TSV)
  --numchrom <N>                  Autosome count 1..87 (default: include numeric and unclassified contigs)
  --chrom <label>                 Restrict to a numbered chromosome or X
  --nochrom <label>               Exclude a chromosome by number or recognized label
  --noxdata [YES|NO]              Exclude X (default: YES unless --chrom selects X)
  --malexhet <YES|NO>             Retain het on male X chrom (default: NO)
  --badsnp <file>                 Excluded SNP IDs file
  --id2pops <id1:id2:...>         Map sample IDs to own populations
  --familynames <YES|NO>          Prepend FID: for .fam (default: YES)
  --group-from-fid [YES|NO]       Use .fam col 1 (FID) as group and ignore phenotype (default: NO)
  --hashcheck <YES|NO>            Validate EIG/PACKED hashes (default: YES)

RUNTIME:
  -t, --threads <N>               Worker threads (default: auto <= 16)
  --max-cache-gib <float>         2-bit RAM cache budget in GiB before streaming Pass 2 (default: 16)
  -v, --version                   Show version
  -h, --help                      Show help

NOTES:
  * Explicit Y, Z, W, MT, and PAR/XY are excluded. Use --numchrom for diploid
    autosomes and numeric sex chromosome codes. For --numchrom 32, label X
    explicitly because numeric 33/34 are ambiguous and omitted.
  * Without --poplist, --ref-pops, or --project-pops, all non-Ignore samples are fitted
    jointly (ancient vs modern samples are NOT auto-detected).
  * .fam default uses col 6 phenotype (1->Control, 2->Case, 0/-9/9->Ignore; all-ignored resets
    to active '???'). Pass --group-from-fid to use col 1 FID (matching `pca qc` and `convert`).
  * Without -o or --evec, .evec is written to stdout.
  * In a parameter file (-p), set `numoutlieriter: 0` explicitly (the upstream default of 5
    is unsupported and rejected). For PLINK groups stored in FID, pass --group-from-fid to
    both `pca` and `pca qc` unless an external --ind-file supplies the labels.
```
