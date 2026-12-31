# `synmix popgen fst --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix popgen fst — pairwise Hudson or Weir-Cockerham FST

USAGE:
  synmix popgen fst -i <prefix|file> -o <prefix> [OPTIONS]

EXAMPLES:
  synmix -t 8 popgen fst -i panel.bed --pair PopA,PopB --estimator hudson --windowed -o fst_out

INPUT & OUTPUT:
  -i, --in <prefix|file>        (required) Dataset prefix or file (.bed/.geno/.vcf[.gz])
  -o, --out <prefix>            (required) Output prefix (<out>.fst.genome.tsv [+ <out>.fst.tsv])
  --geno-file <file>            Override input genotype file
  --snp-file <file>             Override input .snp/.bim file
  --ind-file <file>             External 3-col .ind or 2-col <id> <pop> map (2-col map & BED+.fam
                                align by ID; short IID fallback requires a unique IID).
                                Replacement .fam and text EIGENSTRAT .ind use column order.

METHOD & FILTERS:
  --pair <pop1,pop2>            Population pair (repeatable, no spaces; default: all eligible pairs)
  --pairs-file <file>           File listing population pairs
  --estimator <mode>            hudson | wc (default: hudson)
  --windowed                    Also output sliding-window FST (auto-enabled by --window-* or --step-*)
  --window-bp <N>               Fixed window size in bp (default: 100000)
  --step-bp <N>                 Fixed step size in bp (default: 100000)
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
  * Outputs both `weighted_fst` (ratio-of-averages) and `mean_fst` (average-of-ratios).
    Negative estimates are preserved unclamped.
  * Do not mix bp and SNP window/step options. If only window size is set, step = window;
    if only --step-snps is set, window defaults to 100 SNPs.
```
