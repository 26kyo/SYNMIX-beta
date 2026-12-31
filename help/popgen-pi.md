# `synmix popgen pi --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix popgen pi — sliding-window & genome-wide nucleotide diversity (pi)

USAGE:
  synmix popgen pi -i <prefix|file> -o <prefix> [OPTIONS]

EXAMPLES:
  synmix -t 8 popgen pi -i panel.bed --pops PopA,PopB --window-bp 100000 --step-bp 50000 -o pi_out

INPUT & OUTPUT:
  -i, --in <prefix|file>        (required) Dataset prefix or file (.bed/.geno/.vcf[.gz])
  -o, --out <prefix>            (required) Output prefix (<out>.pi.tsv and <out>.pi.genome.tsv)
  --geno-file <file>            Override input genotype file
  --snp-file <file>             Override input .snp/.bim file
  --ind-file <file>             External 3-col .ind or 2-col <id> <pop> map (2-col map & BED+.fam
                                align by ID; short IID fallback requires a unique IID).
                                Replacement .fam and text EIGENSTRAT .ind use column order.

METHOD & FILTERS:
  --pops <pop1,pop2,...>        Populations to evaluate (default: all eligible; no spaces)
  --window-bp <N>               Fixed window size in bp (default: 100000)
  --step-bp <N>                 Fixed step size in bp (default: 100000)
  --window-snps <N>             Fixed window size in SNPs
  --step-snps <N>               Fixed step size in SNPs
  --min-sites <N>               Minimum segregating sites per window (default: 1)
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
  * For diploid biallelic data, bp windows follow unmasked VCFtools --window-pi.
    n_sites counts segregating records. Windows without them are omitted.
    pi_per_bp pools ordered mismatches over called pairs at segregating records
    plus full population pairs at each remaining base (n_monomorphic).
  * pi_per_site pools mismatches over called pairs at segregating records only.
    The genome summary reports n_sites, n_mismatches, pi_per_site and n_pairs.
  * SNP windows count segregating records. Pseudo-haploid samples contribute
    one chromosome to the full population count. These are SYNMIX extensions.
    Physical span alone cannot recover callable sequence from a variant panel.
  * Do not mix bp and SNP window/step options. If only window size is set, step = window;
    if only --step-snps is set, window defaults to 100 SNPs.
```
