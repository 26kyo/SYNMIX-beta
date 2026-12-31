# `synmix io-matrix`

[手册](../MANUAL.md) · [下载](../README.md)

```text
SYNMIX Supported formats and external tools
========================================================================

1. ACTIVE CORE I/O (Reads & Writes Directly):
   Genotypes   : VCF / VCF.gz (input-only in convert -> panel formats)
                 PLINK BED (.bed/.bim/.fam), PED/MAP, TPED/TFAM,
                 EIGENSTRAT (.geno/.snp/.ind), PACKEDANCESTRYMAP, ANCESTRYMAP
                 (convert enforces unidirectional/same-tier flow: no panel -> VCF)
   Alignments  : BAM (read-write in `readprep` pmd/calmd/trim; read-only in `call`);
                 reference FASTA where required; .bai/.fai only where indexed access is needed
                 or written with --write-index
   PCA         : EIGENSOFT smartpca / PLINK2 .evec / .eval (written by `pca`; external .evec
                 imported for post-PCA uncertainty & non-LSQ audit in `pca qc`)
   f-stats     : ADMIXTOOLS qpDstat / qp3Pop / qpF4ratio / qpfstats .par & .fstats (##fbasis.)

2. EXTERNAL TOOLS (Excluded from SYNMIX Core -> Use Original Tools via Standard I/O):
   Raw VCF QC/Filt  -> run `bcftools view/filter` on raw VCFs before `synmix convert`
   Damage profiles  -> run `mapDamage2` / `DamageProfiler` / `MultiQC` on BAMs
   qpAdm / qpWave   -> feed `synmix convert --to packed` or `synmix fstat fstats -o out.fstats`
                       (alias: `qpfstats`) to original ADMIXTOOLS / ADMIXTOOLS 2
   qpGraph          -> feed `synmix convert --to packed` or `.fstats` to original qpGraph / ADMIXTOOLS 2
   TreeMix / OAG    -> export PLINK BED via `synmix convert --to bed`
   Struct-f4 / AB   -> export standard EIG / PACKED via `synmix convert --to eig`
   ADMIXTURE        -> export PLINK BED via `synmix convert --to bed` for original `admixture`
   DATES            -> export EIG / PACKED via `synmix convert --to eig` for original `dates`
   AuthentiCT       -> run original `AuthentiCT` on BAMs (deterministic PMD splitting lives in `synmix readprep`)
```
