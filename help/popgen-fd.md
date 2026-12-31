# `synmix popgen fd --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix popgen fd — sliding-window ABBA-BABA D / fd / fdM scan

USAGE:
  synmix popgen fd -i <prefix|file> -o <prefix> (--quartet <P1,P2,P3,O> | --quartets-file <file>) [OPTIONS]

EXAMPLES:
  # Default bp windows (100 kb / 20 kb)
  synmix -t 8 popgen fd -i panel.bed --quartet P1,P2,P3,O -o fd_out

  # SNP windows matching Dsuite Dinvestigate defaults (50 SNPs / step 25)
  synmix -t 8 popgen fd -i panel.bed --quartet P1,P2,P3,O --window-snps 50 --step-snps 25 -o fd_snp

INPUT & OUTPUT:
  -i, --in <prefix|file>        (required) Dataset prefix or file (.bed/.geno/.vcf[.gz])
  -o, --out <prefix>            (required) Output prefix (<out>.fd.tsv and <out>.fd.genome.tsv)
  --geno-file <file>            Override input genotype file
  --snp-file <file>             Override input .snp/.bim file
  --ind-file <file>             External 3-col .ind or 2-col <id> <pop> map (2-col map & BED+.fam
                                align by ID; short IID fallback requires a unique IID).
                                Replacement .fam and text EIGENSTRAT .ind use column order.

METHOD & FILTERS:
  --quartet <P1,P2,P3,O>        (required unless --quartets-file) Population quartet (repeatable, no spaces)
  --quartets-file <file>        (required unless --quartet) File listing population quartets
  --fixed-outgroup              Skip non-fixed outgroup sites (default: keep both polarizations)
  --window-bp <N>               Fixed window size in bp (default: 100000)
  --step-bp <N>                 Fixed step size in bp (default: 20000)
  --window-snps <N>             Fixed window size in SNPs (50 matches Dsuite Dinvestigate)
  --step-snps <N>               Fixed step size in SNPs (25 matches Dsuite Dinvestigate)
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
  * Sign convention (order P1,P2,P3,O): D = (ABBA - BABA) / (ABBA + BABA), opposite in sign
    to `fstat dstat` D = (BABA - ABBA) / (BABA + ABBA). Exact opposites only under identical
    quartet order, filtering, and counts; D reflects relative sharing, not migration direction.
  * Invalid/edge values: D is NA if ABBA+BABA <= eps; fd is NA when D <= 0 or denominator <= eps
    (capped at 1.0); fdM is NA if denominator <= eps (clamped to [-1.0, 1.0]).
  * Do not mix bp and SNP window/step options. If only window size is set, step = window;
    if only --step-snps is set, window defaults to 100 SNPs.
```
