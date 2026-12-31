# `synmix popgen dist --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix popgen dist — pairwise genetic distance matrix (p-distance or 1-IBS)

USAGE:
  synmix popgen dist -i <prefix|file> -o <prefix> [OPTIONS]

EXAMPLES:
  synmix -t 8 popgen dist -i panel.bed --metric pdist -o dist_out --write-overlap
  synmix -t 8 popgen dist -i panel.vcf.gz --metric ibs -o ibs_dist

INPUT & OUTPUT:
  -i, --in <prefix|file>        (required) Dataset prefix or file (.bed/.geno/.vcf[.gz])
  -o, --out <prefix>            (required) Output prefix (<out>.mat [+ <out>.overlap.tsv])
  --geno-file <file>            Override input genotype file
  --snp-file <file>             Override input .snp/.bim file
  --ind-file <file>             External 3-col .ind or 2-col <id> <pop> map (2-col map & BED+.fam
                                align by ID; short IID fallback requires a unique IID).
                                Replacement .fam and text EIGENSTRAT .ind use column order.

METHOD & FILTERS:
  --metric <mode>               pdist | ibs (default: pdist; ibs outputs 1 - IBS distance)
  --min-overlap <N>             Minimum overlapping SNPs per pair (default: 1)
  --write-overlap               Also write pairwise overlap-count matrix
  --ploidy <mode>               auto | diploid | pseudohaploid (default: auto)
  --pseudohaploid-list <file>   File listing pseudo-haploid sample IDs
  --keep-pops <pop1,pop2,...>     Keep only listed populations (no spaces)
  --exclude-pops <pop1,pop2,...>  Exclude listed populations (no spaces)
  --chrom-map <file>     Rename chromosome labels before filters and windowing.
  --chrom <chr>                 Restrict to single chromosome/contig
  --nochrom <chr>               Exclude chromosome/contig (repeatable / comma-separated)
  --numchrom <N>                Keep only 1..N (optional chr prefix). Default: all contigs
  --no-familynames              Use bare IID instead of FID:IID for .fam
  --no-hashcheck                Disable EIGENSTRAT/PACKED hash check
  --include-filtered            Include non-PASS VCF records

RUNTIME:
  -t, --threads <N>             Worker threads (default: auto)
  -v, --version                 Show version
  -h, --help                    Show help

NOTES:
  * Both metrics output distance (0 = identical). Under `pdist`, het vs het counts 0.5;
    under `ibs` (`1 - IBS`, ignoring phase and allele order), het vs het counts 0.0 and het vs hom
    counts 0.5.
  * Heterozygotes in designated pseudohaploid samples count as missing.
  * VCF2Dis comparison assumes canonical diploid GT order. Haploid calls are read as one allele.
```
