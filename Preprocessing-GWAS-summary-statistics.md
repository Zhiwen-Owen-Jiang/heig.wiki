Before getting started, make sure you have successfully built the environment and installed all dependencies for HEIG. 

This tutorial will introduce how to preprocess GWAS summary statistics of LDRs and non-imaging traits. The main purpose of this step is to avoid repetitively reading and processing raw data in following analyses. And more importantly, to get the standard file format and reduce file size then we can share the summary statistics to the community. To replicate the results, you will use GWAS summary statistics of 19 LDRs for the superior fronto-occipital fasciculus. Each file contains summary statistics of approximately 460,000 genotype array SNPs that were estimated by using the UK Biobank data (n=33,000). These files are under the diretory `example/input/ldr_sumstats/` (253 MB). Additionally, a subset of GWAS summary statistics of ADHD obtained from [link](https://pgc.unc.edu/for-researchers/download-results/) will be used as an example of non-imaging traits. The file is placed at `example/input/misc/ADHD2022_iPSYCH_deCODE_PGC_subset.meta` (25 MB).

### Doing analysis
We run the following command for preprocessing LDR GWAS summary statistics:
```
heig.py \
--sumstats  \
--out example/output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--ldr-gwas example/input/ldr_sumstats/FA_SFO_phase123_white_unrel0.05.{0:18}.glm.linear.gz \
--n-col N \
--chr-col CHR \
--pos-col BP \
--snp-col SNP \
--a1-col A1 \
--a2-col A2 \
--effect-col BETA,0 \
--se-col SE \
```
`--sumstats` is the main flag for preprocessing summary statistics and `--out` specifies the prefix of output.

`--ldr-gwas` specifies all LDR GWAS summary statistic files using the shortcut `{0:18}`, which means from `FA_SFO_phase123_white_unrel0.05.0.glm.linear.gz` up to `FA_SFO_phase123_white_unrel0.05.18.glm.linear.gz`, 19 files in total.

`--n-col` specifies the sample size column; `--chr-col` speficies the chromosome column; `--pos-col` specifies the position column; `--a1-col` speficies the effective allele column; `--a2-col` speficies the non-effective allele column; `--effect-col` specifies the genetic effect column along with the null value. Since imaging data is always continuous, then the null values is always 0. `--se-col` speficies the standard error column. ALL above columns except for `--n-col` are required. An alternative way to provide sample size is using flag `--n`, which directly tells HEIG the sample size.

Addtionally (not shown in this example), `--fast_sumstats` is a flag for the fast vertion of preprocessing LDR summary statistics, where only the first LDR GWAS file will be checked, and HEIG will directly extract valid SNPs from the following files. 

We run the following command for preprocessing ADHD GWAS summary statistics:
```
heig.py \
--sumstats  \
--out example/output/sumstats/adhd \
--y2-gwas example/input/misc/ADHD2022_iPSYCH_deCODE_PGC_subset.meta \
--n-col N \
--snp-col SNP \
--a1-col A1 \
--a2-col A2 \
--effect-col OR,1 \
--se-col SE \
```
Again `--sumstats` is the main flag for preprocessing summary statistics and `--out` specifies the prefix of output.

`--y2-gwas` specifies the GWAS summary statistic file for a non-imaging trait.

The following flags are slightly different from above. Non-imaging traits will only be used in cross-trait genetic correlation analysis. Therefore, only `SNP`, `A1`, `A2`, `N` and `Z` are required. There are three different ways to get `Z`:
* Using `--z-col` to specify the Z score column.
* Using `--effect-col` and `--se-col` to specify the genetic effect and standard error columns, respectively. If the effect is `BETA` or `logOR`, then the null value is 0; if it is `OR`, then the null value is 1. `--se-col` must be the standard error of `BETA` or `logOR`.
* Using `--effect-col` and `--p-vol` to specify the genetic effect and p-value columns, respectively. Note the p-value must not be the -log10 p-value.

Additional flags include `--maf-col` for the minor allele frequency (MAF) column, `--maf-min` for the minimum MAF, `--info-col` for the INFO score column, and `--info-min` for the minimum INFO score.

### Reading the log
We first look at the log for LDR GWAS summary statistics. The first section is the masthead and the arguments we specified.
```
******************************************************************************                                  
* Highly-Efficient Imaging Genetics (HEIG)
* Version 1.0.0
* Zhiwen Jiang and Hongtu Zhu
* Department of Biostatistics, University of North Carolina at Chapel Hill
* GNU General Public License v3
* Correspondence: owenjf@live.unc.edu, zhiwenowenjiang@gmail.com
******************************************************************************

heig.py \
--sumstats  \
--out example/output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--ldr-gwas example/input/ldr_sumstats/FA_SFO_phase123_white_unrel0.05.{0:18}.glm.linear.gz \
--n-col N \
--chr-col CHR \
--pos-col BP \
--snp-col SNP \
--a1-col A1 \
--a2-col A2 \
--effect-col BETA,0 \
--se-col SE \
```
The following sections printed the detailed steps of processing each file. Specifically, duplicated SNPs (usually multi-allelic SNPs), SNPs with missing and infinite values, strand-ambiguous SNPs, SNPs with abnormal alleles, and those with too small sample size were removed. Usually identical list of SNPs are left across different LDRs. 
```
Reading and processing 19 LDR GWAS summary statistics files ...

GWAS file 1
Median value of EFFECT is -0.0, which is reasonable.
Pruning SNPs for example/input/ldr_sumstats/FA_SFO_phase123_white_unrel0.05.0.glm.linear.gz ...
461488 SNPs in the raw data.
Removed 0 duplicated SNPs.
Removed 0 SNPs with any missing or infinite values.
Removed 29335 non SNPs and strand-ambiguous SNPs.
Removed 0 SNPs with N < 22214.
432153 SNPs remaining after pruning.
```
We move on to the end of the log file. The processed summary statistics were saved in `.sumstats` and the meta data was saved in `.snpinfo`. The total file size is 140 MB.
```
Save the processed summary statistics to example/output/sumstats/FA_SFO_phase123_white_unrel0.05.sumstats and example/output/sumstats/FA_SFO_phase123_white_unrel0.05.snpinfo

Analysis finished at Fri May 31 00:21:44 2024
Total time elapsed: 23.57s
```
Similarly, for ADHD summary statistics, we have the log
```
******************************************************************************                                  
* Highly-Efficient Imaging Genetics (HEIG)
* Version 1.0.0
* Zhiwen Jiang and Hongtu Zhu
* Department of Biostatistics, University of North Carolina at Chapel Hill
* GNU General Public License v3
* Correspondence: owenjf@live.unc.edu, zhiwenowenjiang@gmail.com
******************************************************************************

heig.py \
--sumstats  \
--out example/output/sumstats/adhd \
--y2-gwas example/input/misc/ADHD2022_iPSYCH_deCODE_PGC_subset.meta \
--n-col N \
--snp-col SNP \
--a1-col A1 \
--a2-col A2 \
--effect-col OR,1 \
--se-col SE \

Reading and processing the non-imaging GWAS summary statistics file ...

Median value of EFFECT is 0.9999, which is reasonable.
Pruning SNPs for example/input/misc/ADHD2022_iPSYCH_deCODE_PGC_subset.meta ...
339626 SNPs in the raw data.
Removed 0 duplicated SNPs.
Removed 0 SNPs with any missing or infinite values.
Removed 19227 non SNPs and strand-ambiguous SNPs.
Removed 11061 SNPs with N < 150356.
309338 SNPs remaining after pruning.

Save the processed summary statistics to example/output/sumstats/adhd.sumstats and example/output/sumstats/adhd.snpinfo

Analysis finished at Fri May 31 00:20:52 2024
Total time elapsed: 1.95s 
```
The total file size is 8.8 MB.