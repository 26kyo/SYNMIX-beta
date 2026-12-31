# `synmix popgen scan --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix popgen scan — single-pass combined scan (pi + fst + pbs + fd)

USAGE:
  synmix popgen scan -i <prefix|file> -o <prefix> [OPTIONS]

EXAMPLES:
  synmix -t 8 popgen scan -i panel.bed --pi-pops PopA,PopB --pair PopA,PopB \
    --triple PopA,PopB,Out --quartet PopA,PopB,PopC,Out -o scan_out

INPUT & OUTPUT:
  -i, --in <prefix|file>        (required) Dataset prefix or file (.bed/.geno/.vcf[.gz])
  -o, --out <prefix>            (required) Output prefix (writes TSVs for requested metrics only)
  --geno-file <file>            Override input genotype file
  --snp-file <file>             Override input .snp/.bim file
  --ind-file <file>             External 3-col .ind or 2-col <id> <pop> map (2-col map & BED+.fam
                                align by ID; short IID fallback requires a unique IID).
                                Replacement .fam and text EIGENSTRAT .ind use column order.

METHOD & FILTERS:
  --pi-pops <pop1,pop2,...>     Populations for pi (no spaces)
  --pair <pop1,pop2>            Population pair for FST (repeatable, no spaces)
  --pairs-file <file>           File listing population pairs
  --triple <target,sister,out>  Population triple for PBS (repeatable, no spaces)
  --triples-file <file>         File listing population triples
  --quartet <P1,P2,P3,O>        Population quartet for fd (repeatable, no spaces)
  --quartets-file <file>        File listing population quartets
  --estimator <mode>            hudson | wc (default: hudson; for FST/PBS)
  --max-fst <float>             Cap FST before PBS log transform (default: 0.999999)
  --fixed-outgroup              Skip non-fixed outgroup sites for fd (default: off)
  --window-bp <N>               Fixed window size in bp (default: 100000)
  --step-bp <N>                 Fixed step size in bp (default: 20000)
  --window-snps <N>             Fixed window size in SNPs
  --step-snps <N>               Fixed step size in SNPs
  --fd-window-snps <N>          Override SNP window size for fd only (defaults to 100 if only --fd-step-snps set)
  --fd-step-snps <N>            Override SNP step size for fd only (defaults to fd window size)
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
  * For pi, --min-sites counts segregating records. See popgen pi --help for pair counts.
  * At least one metric (--pi-pops, --pair/--pairs-file, --triple/--triples-file, or
    --quartet/--quartets-file) must be specified; scan does NOT run all combinations automatically.
  * D column uses D = (ABBA - BABA) / (ABBA + BABA), opposite in sign to `fstat dstat`.
  * Do not mix bp and SNP window/step options for the same window. If only a window size is
    specified, the step equals the window size; if only --step-snps is set, window defaults to 100.
```
