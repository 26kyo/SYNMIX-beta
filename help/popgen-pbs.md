# `synmix popgen pbs --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix popgen pbs — three-population Population Branch Statistic (PBS) scan

USAGE:
  synmix popgen pbs -i <prefix|file> -o <prefix> (--triple <t,s,o> | --triples-file <file>) [OPTIONS]

EXAMPLES:
  synmix -t 8 popgen pbs -i panel.bed --triple Target,Sister,Out --window-bp 50000 --step-bp 10000 -o pbs_out

INPUT & OUTPUT:
  -i, --in <prefix|file>        (required) Dataset prefix or file (.bed/.geno/.vcf[.gz])
  -o, --out <prefix>            (required) Output prefix (<out>.pbs.tsv)
  --geno-file <file>            Override input genotype file
  --snp-file <file>             Override input .snp/.bim file
  --ind-file <file>             External 3-col .ind or 2-col <id> <pop> map (2-col map & BED+.fam
                                align by ID; short IID fallback requires a unique IID).
                                Replacement .fam and text EIGENSTRAT .ind use column order.

METHOD & FILTERS:
  --triple <target,sister,out>  (required unless --triples-file) Population triple (repeatable, no spaces)
  --triples-file <file>         (required unless --triple) File listing population triples
  --estimator <mode>            hudson | wc (default: hudson)
  --max-fst <float>             Cap FST before PBS log transform (default: 0.999999)
  --window-bp <N>               Fixed window size in bp (default: 50000)
  --step-bp <N>                 Fixed step size in bp (default: 10000)
  --window-snps <N>             Fixed window size in SNPs
  --step-snps <N>               Fixed step size in SNPs
  --min-sites <N>               Minimum valid sites per window (default: 1)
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
  * Requires valid `weighted_fst` for all 3 pairs; each is clamped to [0, --max-fst] before
    T = -ln(1 - FST). Final PBS = 0.5 * (T_ab + T_ac - T_bc) may be negative.
  * Do not mix bp and SNP window/step options. If only window size is set, step = window;
    if only --step-snps is set, window defaults to 100 SNPs.
```
