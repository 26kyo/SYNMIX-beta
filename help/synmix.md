# `synmix --help`

[手册](../MANUAL.md) · [下载](../README.md)

```text
synmix v1.0.2-beta — integrated aDNA toolkit

USAGE:
  synmix [GLOBAL OPTIONS] <command> [OPTIONS]
  synmix <command> --help       Show detailed help for a command

GLOBAL OPTIONS:
  --chrom-map <file>          Source and target names (plain/gzip, except readprep)
  --numchrom <N>              Optional autosome count (scope varies by command)
  -t, --threads <N>           Worker threads
  -v, --version               Show version
  -h, --help                  Show help

DATA PREPARATION:
  readprep    Read preprocessing for BAM files (calmd, pmd, trim)
  call        Pseudo-haploid & diploid genotyping from BAM/BAI or mpileup
  merge       EIGENSTRAT/PACKED panel merge
  convert     Genotype format converter & panel filter (VCF cannot be an output)

POPGEN ANALYSIS:
  popgen      Population genetics & selection/introgression scans (dist, pi, fst, pbs, fd, scan)
  kin         PMR-based kinship inference & relatedness pruning
  pca         PCA with least-squares projection, shrinkage & pca qc
  fstat       f-statistics engine (dstat, f4, f3, outgroup-f3, f4ratio, fstats)

UTILITY COMMANDS:
  --list-chroms -i <input>    Print a reusable chromosome map and exit (see --list-chroms --help)
  list        Print the 8 core command names
  io-matrix   Supported formats and external tools

QUICK EXAMPLES:
  synmix -t 8 readprep pmd -i sample.bam -r ref.fa --threshold 3.0 --dam-out dam.bam
  synmix -t 8 call --snp panel.snp --input-tsv samples.tsv -o called --to packed
  synmix merge -i panelA.geno panelB.geno -o merged --to packed
  synmix -t 8 convert -i raw.vcf.gz -o panel --to bed --maf 0.01 --geno 0.1
  synmix -t 8 popgen fst -i panel.bed --pair PopA,PopB --windowed -o fst_out
  synmix -t 8 kin -i panel.bed -o kin_out --prune-ind pruned.ind
  synmix -t 8 pca -i panel.bed --poplist ref.pops -o pca_out
  synmix pca qc --evec pca_out.evec -i panel.bed --poplist ref.pops -o pca_qc
  synmix -t 8 fstat f4 -i panel.bed --popfile quartets.txt
  synmix -t 8 fstat fstats -i panel.bed --poplist pops.txt -o basis.fstats

NOTES:
  * No species preset. Chromosome filters depend on the command (e.g., human --numchrom 22,
    horse --numchrom 31). Popgen keeps all contigs unless N restricts it to 1..N.
  * PCA, kin and fstat exclude sex chromosomes and MT/PAR by default. Use explicit
    X/Y or Z/W for N=32. Legacy numbering requires N in 1..87.
  * Options that take a value also accept --flag=value.
  * Global -t/--threads does not apply to merge. Neither --numchrom nor --chrom-map applies
    to readprep. Examples use independently prepared inputs with matching group labels.
```
