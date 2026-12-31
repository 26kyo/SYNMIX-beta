# `synmix convert --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix convert — genotype format converter & panel filter

USAGE:
  synmix convert -i <prefix|file> -o <prefix> [--to <fmt>] [OPTIONS]
  synmix convert -p <file>

EXAMPLES:
  # VCF.gz to PLINK BED with MAF and site-missingness filtering
  synmix -t 8 convert -i raw.vcf.gz -o panel_bed --to bed --pass-only --maf 0.01 --geno 0.1

  # PLINK BED to PACKED keeping FID as group, LD pruning, and exporting a TV-only copy
  synmix -t 8 convert -i panel.bed -o panel_clean --to packed \
    --familynames NO --group-from-fid --indep-pairwise 200kb 1 0.2 \
    --write-prune-lists --emit-tv panel_tv

INPUT & OUTPUT:
  -i, --in <prefix|file>    (required unless -p) Dataset prefix or file (.geno/.bed/.ped/.tped/.vcf[.gz])
  --geno-file / --bed-file / --ped-file / --tped-file <file>    Override input genotype file
  --snp-file / --bim-file / --map-file <file>                   Override input SNP/map file
  --ind-file / --fam-file / --pedind-file / --tfam-file <file>  Override input individual file
                                (replaces sample table by position; keep genotype-column order)
  -o, --out <prefix>        (required unless -p or explicit outputs) Output prefix
  --to <fmt>                Output format: packed | eig | anc | bed | ped | tped (default: packed;
                            without --to, synmix infers format from -o suffix .bed/.ped/.tped/.eig/.packed;
                            VCF/VCF.gz is input-only; * -> vcf is rejected)
  -p, --par <file>          (replaces -i/-o/--to) Parameter file
  --emit-tv <prefix>        Also write transversion-only (TV) dataset in the same run
  --genoout <file>          Explicit output genotype/TPED path (overrides -o)
  --snpout <file>           Explicit output SNP/map path (.snp/.bim/.map)
  --indout <file>           Explicit output indiv path (.ind/.fam/.pedind/.tfam)
  --qc-out <prefix>         QC TSV prefix (default: -o, else main output path without known suffix;
                            writes <prefix>.sample.qc.tsv and <prefix>.convert.qc.tsv)

SAMPLE FILTERS (run before site filters):
  --poplistname <file>      Keep only populations listed in <file>
  --usesamples <a:b:...>    Colon-separated sample IDs to retain
  --keep-pops <pop1,pop2,...>     Keep only listed populations (repeatable, no spaces)
  --exclude-pops <pop1,pop2,...>  Exclude listed populations (repeatable, no spaces)
  --keep, --keep-ind <file> Keep listed individuals (1-col IID or 2-col FID IID)
  --remove, --remove-ind <file>  Remove listed individuals
  --drop-ignore             Drop samples marked Ignore in .ind
  --mind <float>            Max per-sample missing rate [0,1] (runs before --geno/--maf)

SITE FILTERS:
  --geno <float>            Max per-SNP missing rate in [0,1] (use --geno-file <file> to override input file)
  --min-called <N>          Min called samples per SNP
  --maf <float> / --max-maf <float>  Min / max minor allele frequency [0,0.5]
  --mac <N>                 Min minor allele count
  --polymorphic             Drop monomorphic sites (MAC == 0)
  --tv-only                 Keep ACGT transversions only (drop A<->G, C<->T)
  --no-ambiguous            Drop strand-ambiguous A/T and C/G SNPs
  --biallelic-acgt          Keep only biallelic A/C/G/T sites
  --deletedup <YES|NO>      Drop adjacent duplicate positions (default: YES; --dedup-pos enables YES)
  --chrom-map <file>        Rename labels in genotype and BED inputs before filters
  --chrom <chr,...>         Keep listed chromosomes/contigs
  --nochrom <chr,...>       Exclude listed chromosomes/contigs
  --lopos <N> --hipos <N>   Physical position bounds (when --chrom is set)
  --extract <file>          Keep listed SNP IDs
  --exclude, --badsnp, --badsnpname <file>  Exclude listed SNP IDs
  --include-bed <file>      Keep sites overlapping 0-based half-open BED intervals
  --exclude-bed <file>      Exclude sites overlapping 0-based half-open BED intervals
  --exchet <float>          Drop sites with one-sided exact Excess Heterozygosity p < float
  --pass-only               VCF input: keep only FILTER=PASS or '.' variants
  --keep-monomorphic        VCF input: keep monomorphic sites (ALT='.')

THINNING & LD PRUNING:
  --thin-bp <N>             Minimum physical spacing per chromosome (bp)
  --thin-cm <float>         Minimum genetic spacing per chromosome (cM)
  --thin-prob <float>       Deterministic per-SNP keep probability (0..1)
  --thin-count <N>          Deterministic exact random subset of N SNPs
  --seed <N>                PRNG seed for thinning (default: 42)
  --indep-pairwise <win[kb|mb]> <step> <r2>  Sliding-window LD pruning
  --ld-pops <pop1,pop2,...>   Compute LD only on listed populations (no spaces)
  --ld-ind <file>           Compute LD only on listed individuals
  --min-ld-samples <N>      Min jointly non-missing samples for r2 (default: 10)
  --ld-method <pearson|em>  LD r2 metric (default: pearson; opt-in em)
  --write-prune-lists       Write <out>.prune.in and <out>.prune.out

FORMAT & RUNTIME OPTIONS:
  --numchrom <N>               Optional autosome count, 1..=87 (default: all contigs)
  --autosomes-only, --noxdata  Keep autosomes 1..=numchrom only (requires --numchrom)
  --familynames <YES|NO>       Prepend FID: to PLINK sample IDs (default: YES; alias: --no-familynames)
  --group-from-fid             PLINK input: use FID (col 1) as group and ignore phenotype
  --genpos-unit <unit>         Genetic map unit: auto | morgans | cm (default: auto)
  --zerodistance <YES|NO>      Zero out genetic distances (default: NO)
  --hashcheck <YES|NO>         Verify PACKED header hashes (default: YES; alias: --no-hashcheck)
  -t, --threads <N>            Worker threads (default: auto)
  -v, --version                Show version
  -h, --help                   Show help

OUTPUT FILES:
  Panel files matching --to, plus default <qc>.sample.qc.tsv and <qc>.convert.qc.tsv.
  Optional: <emit-tv>.*, <out>.prune.in, <out>.prune.out.

NOTES:
  * .fam default uses col 6 phenotype (1->Control, 2->Case, 0/-9/9->Ignore; all-ignored resets
    to active '???'). Pass --group-from-fid to use col 1 FID instead.
  * Passing --numchrom N alone does NOT enable --autosomes-only.
  * With --numchrom 32, use explicit X/Y or Z/W labels. Numeric 33/34 stay numeric.
  * VCF MAC/MAF counts one allele per haploid GT. Output formats encode these calls
    as homozygous dosages and do not record the original GT ploidy.
  * All-contig mode keeps numeric and named contigs distinct. With --numchrom,
    colliding numeric/named codes are rejected. Use one label spelling per code.
  * Duplicate-position removal (--deletedup YES, default; --dedup-pos enables; --deletedup NO
    disables) keeps the shorter ID, or the lexicographically larger ID on ties (e.g. rs001 vs
    rs002 keeps rs002). BED/EIG/PACKED/PED sort before dedup when pordercheck is NO; streaming
    VCF/TPED does NOT sort and only compares adjacent kept records.
  * Genetic map unit ambiguity (max value in (5, 100]): direct CLI `auto` mode fails (exit 1),
    whereas `-p` without CLI --genpos-unit warns and treats values as Morgans (exit 0). Pass
    --genpos-unit morgans|cm explicitly when the unit is known.
  * Legacy convertf flags (--minchrom/--maxchrom/--maxmissfrac/--maxmissing/--outputall/
    --familypopnames/--outputgroup/--sevencolumnped/--malexhet/--phasedmode/--badpedignore/
    --pordercheck) are still accepted; see the online manual for details.
```
