# `synmix call --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix call — pseudo-haploid & diploid genotyping from BAM/BAI or mpileup

USAGE:
  synmix call --snp <file> -o <prefix> [INPUT] [OPTIONS]
  synmix call --snp <file> --freqsum [INPUT] [OPTIONS]

EXAMPLES:
  # Direct BAM calling via headered sample TSV (per-sample sex/mode/trim)
  synmix -t 8 call --snp panel.snp --input-tsv samples.tsv -o called --to packed

  # Majority call from samtools mpileup with reproducible tie-breaking
  samtools mpileup -s -B -q30 -Q30 -f ref.fa s1.bam s2.bam | \
    synmix call --snp panel.snp --mpileup - --samples S1,S2 --mode majority \
      --tie-break random --seed 42 --to bed -o called

INPUT (mutually exclusive; defaults to stdin mpileup if omitted):
  --bam <file> [<file>...]      Coordinate-sorted BAM file(s)
  -b, --bam-file-list <file>    Plain 1-column list of BAM paths
  -I, --input-tsv <file>        Sample table TSV (bam [sample [group]], or headered for per-sample sex/mode/trim)
  --mpileup <file|->            samtools mpileup text stream ('-' for stdin)

PANEL & OUTPUT:
  --snp, -f, --snpFile <file>   (required) Target SNP panel (.snp, .bim, .vcf[.gz], or 4-col TSV)
  -o, --out <prefix>            (required unless --freqsum writes to stdout) Output prefix
  --to <fmt>                    Output format: bed | packed | eigenstrat | freqsum (default: bed)
  -p, --plinkOut <prefix>       Write PLINK BED/BIM/FAM
  -e, --eigenstratOut <prefix>  Write EIGENSTRAT GENO/SNP/IND
  --freqsum                     Write FreqSum (stdout if -o omitted)
  -z, --zip                     GZip output genotype and SNP/BIM files
  --popNameAsPhenotype          PLINK FAM: DummyFamily in col 1, pop in col 6
  --popNameAsBoth               PLINK FAM: pop in both col 1 and col 6
  --qc-out <file>               QC TSV output path (default: <out>.qc.tsv; omitted on --freqsum stdout unless set)

SAMPLES & METADATA:
  --samples <S1,S2,...>         Sample IDs (comma-separated)
  --sample-name-file <file>     1-column sample ID file (alias: --sampleNameFile)
  --pop <pop>                   Default population label (default: Unknown)
  --pops <pop1,pop2,...>        Per-sample population labels (comma-separated, no spaces)
  --sex <U|M|F>                 Default sex (default: U)
  --sexes <U,M,...>             Per-sample sex labels

CALLING MODE:
  --mode <mode>                 random-haploid | majority | random-diploid (default: random-haploid)
  --random-haploid              Alias for --mode random-haploid
  --majority-call               Alias for --mode majority
  --random-diploid              Alias for --mode random-diploid
  -d, --min-depth <N>           Minimum depth to call (default: 1)
  --downsampling                Downsample to --min-depth in majority mode
  --tie-break <policy>          Majority-call tie policy: random | missing (default: random)

DAMAGE HANDLING:
  --trim <N>                    Virtual trim on both read ends (bp; soft-clips counted)
  --trim5 <N> / --trim3 <N>     Asymmetric 5' / 3' virtual trim (bp, default: 0)
  --ss, --single-strand-mode    Single-stranded mode (filter C/T forward & G/A reverse reads)
  --ds                          Double-stranded mode (default)
  --pe-ss-policy <policy>       Paired-end policy under --ss: error | flip-r2 | ignore (default: error)
  --transitions-missing         Output missing (9) at C/T and G/A SNPs
  --skip-transitions            Drop C/T and G/A SNPs from output (alias: --tv-only)

READ & SITE FILTERING:
  -q, --min-mq <N>              Minimum mapping quality (default: 30)
  -Q, --min-bq <N>              Minimum base quality (default: 30)
  --exclude-flags <N>           BAM exclude bitmask (default: 3844 = 0x0F04)
  -A, --count-orphans           Keep paired reads without PROPER_PAIR (default: skip)
  --keep-incongruent-reads      Keep non-panel A/C/G/T bases in calling pool
  --no-dedup-overlap            Disable paired-end overlap deduplication
  --chrom-map <file>            2-column source-to-target map for the panel and BAM/mpileup
  --numchrom <N>                Optional autosome count, 1..87 (default: all contigs)
  --ref <file>                  Reference FASTA (required for BAM reads with '=' bases)

RUNTIME:
  --seed <N>                    Deterministic PRNG seed (default: 42)
  -t, --threads <N>             Worker threads (default: auto <= 16)
  --max-mem-gib <float>         Memory cap in GiB before chunking (default: 16)
  -v, --version                 Show version
  -h, --help                    Show help

INPUT TSV FORMAT (headered; empty or '.' uses default; trim5/trim3 override trim):
  bam	sample	group	sex	mode	trim	trim5	trim3
  s1.bam	S1	Anc	M	randomhap+ss+tv	2	.	.
  s2.bam	S2	Mod	F	maj+downsample+min-depth=3	2	5	1
  * Set sample IDs, groups and sexes in the TSV. Do not combine --input-tsv with
    --samples, --sample-name-file, --pops or --sexes. Empty optional fields inherit
    defaults such as --pop, --sex, --mode and --trim. Check called_snps in the QC table.
  * Mode tokens: base (randomhap|maj|randomdip) + optional +ss (single-stranded),
    +ds (double-stranded), +tv (skip transitions), +ts-missing (mask transitions to 9),
    +downsample, +ds=<N> (enable downsample AND set min-depth=N), +min-depth=<N> (depth only).

QC TSV COLUMNS (<out>.qc.tsv, or --qc-out <file>):
  sample..panel_snps            sample, pop, sex, mode, trim5, trim3, panel_snps
  covered_snps                  Sites with >=1 read after mapq/BQ/trim
  called_snps                   Non-missing genotypes
  call_rate                     called_snps / panel_snps
  mean_depth                    total_depth / panel_snps (uncovered sites count as 0)
  ts_called, tv_called          Called transition / transversion SNPs
  incongruent_reads             Non-ref/alt ACGT observations
  damage_5p_ct, damage_3p_ga    Pre-trim terminal C>T / G>A rates (soft-clips unobservable)

NOTES:
  * PLINK FAM default: col 1 = pop, col 6 = -9. Use --popNameAsPhenotype (DummyFamily / pop)
    or --popNameAsBoth (pop / pop) to override.
  * Transitions: global --skip-transitions or ALL samples using +tv drops transition SNP rows.
    If only SOME samples use +tv, shared rows are kept and transitions are set to missing (9)
    for those +tv samples (same as +ts-missing).
  * random-diploid: diploid regions sample 2 observations without replacement and require
    depth >= max(2, --min-depth); haploid regions use effective sex ploidy.
  * Sex chromosome ploidy: explicit labels (X/Y/Z/W/MT/XY/PAR, case-insensitive, optional
    chr prefix) take priority over numeric codes. With --numchrom 32 and known sex,
    numeric 33/34 require explicit X/Y or Z/W labels. All modes mask female Y and male W.
  * Flag order differs from `readprep pmd`: call uses -q/--min-mq and -Q/--min-bq.
  * MPILEUP: --samples or --sample-name-file is required (including default stdin).
    --min-mq applies only when mpileup includes mapping quality (-s). On plain
    3-column-per-sample mpileup, default 30 is ignored and explicit --min-mq errors (use
    upstream samtools mpileup -q or pass --min-mq 0). --trim/--trim5/--trim3, non-default
    --exclude-flags, --pe-ss-policy, and --no-dedup-overlap are rejected on mpileup text.
    Each line must have 3+3*N or 3+4*N tab columns; declared depth must match parsed records.
  * BAM input is recommended for full filtering support.
```
