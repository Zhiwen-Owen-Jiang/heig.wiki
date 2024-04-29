Before getting started, make sure you have successfully built the environment and installed all dependencies for HEIG. To check it, nevigate to the directory and type
```
python heig.py -h
```
This tutorial introduces making an LD matrix and its inverse using genotype array data or imputed genotype data. Currently, HEIG includes only common SNPs (minor allele frequency (MAF) > 0.01) in LD matrix. For subjects with European ancestry, we have estimated LD matrices including 460,000 genotype array SNPs (link) and 1,120,000 HapMap3 SNPs (link), respectively, using the UK Biobank data. If you want to apply HEIG to other populations, you may want to follow this tutorial to make LD matrices.

## Data preparation
Due to privacy issue, we cannot share individual level genetic data for this tutorial. Suppose we have two genetic datasets in `PLINK` triplets: `data1.bed`, `data1.bim`, `data1.fam`, and `data2.bed`, `data2.bim`, `data2.fam`. The subjects should be unrelated and not overlapped in two datasets. Each dataset cannot be too small. We recommend that the sample size is at least 10 times the largest LD block. In our case, we used 8,400 subjects for genotype array SNPs and 42,000 for HapMap3 SNPs. Additionally, we need an annotation file for LD blocks:
```
1   10583   1892607                                                                                             
1   1892607 3582736
1   3582736 4380811
1   4380811 5913893
1   5913893 7247335
1   7247335 9365199
1   9365199 10806984
``` 
where the first column is chromosome, the second column is start position and the third column is end position. Note that the annotation file and the genotype data should use the same assembly (e.g. GRCh37). If not, try to use [this tool](https://useast.ensembl.org/info/website/tutorials/grch37.html#:~:text=GRCh38%20is%20an%20improved%20representation,corrected%20and%20centromere%20sequences%20modelled.) to convert coordinates. This [website](https://bitbucket.org/nygcresearch/ldetect-data/src/master/) provides annotation files under GRCh 37 for European, African and Asian populations. This [paper](https://www.biorxiv.org/content/10.1101/2022.03.04.483057v1) provides LD blocks under GRCh 38 for European populations. 

## Quality control
Quality control is important for the performance of estimator. We removed SNPs using `PLINK2`:
* with an MAF less than 0.01 (`--maf 0.01`);
* with a p-value of Hardy–Weinberg equilibrium (HWE) test less than 10^-7 (`--hwe 0.0000001`);
* with a missing call rate greater than 10% (`--geno 0.1`);
* in major histocompatibility complex (MHC, GRCh37: chr6 28.5M - 33.5M) (`--exclude <a file contains SNPs in MHC>`)

For imputed SNPs, we selected HapMap3 SNPs for good imputation quality. Alternatively, we can remove SNPs with an INFO score less than 0.95. Finally, we split the QCed datasets by chromosome (`--chr <chr>`).

## Estimation
We run the following command for estimating an LD matrix and its inverse for chromosome 8 using genotype array SNPs
```
heig.py \
--ld-matrix  \
--out /work/users/o/w/owenjf/image_genetics/methods/package_pub/test_output/ldmatrix/rand_10ksub_chr8_unrel \
--maf-min 0.01 \
--bfile /work/users/o/w/owenjf/image_genetics/methods/real_data_analysis/bfiles/external_LD/ld_score/bfiles_460ksnp_10k_unrel/rand_10ksub_1_chr8_unrel,/work/users/o/w/owenjf/image_genetics/methods/real_data_analysis/bfiles/external_LD/ld_score/bfiles_460ksnp_10k_unrel/rand_10ksub_2_chr8_unrel \
--partition /work/users/o/w/owenjf/image_genetics/methods/real_data_analysis/bfiles/external_LD/genome_ld_partition.txt \
--ld-regu 0.75,0.70 \
```
`--ld-matrix` is the main flag for making LD matrix and `--out` specifies the prefix of output.

`--maf-min` specifies the minimum MAF. Rarer SNPs will be removed.

`--bfile` specifies the prefixes for two genetic datasets separated by comma. The first one will be used for estimating the LD matrix and the second one will be used for estimating the LD inverse matrix.

`--partition` specifies the annotation file for LD blocks.

`--ld-regu` specifies regularization levels. For genotype array SNPs, we recommend using `0.85,0.80` for heritability and genetic correlation, and `0.75,0.70` for cross-trait genetic correlation. For imputed SNPs, we recommend using `0.98,0.95` for heritability and genetic correlation, and `0.90,0.85` for cross-trait genetic correlation. 

Additional flags include `--keep` for specifying a list of subjects and `--extract` for specifying a list of SNPs. Refer to [Basic options and input formats](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Basic-options-and-input-formats) for details.

### Reading the log
The first section is the masthead and the arguments we specified.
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
--ld-matrix  \
--out /work/users/o/w/owenjf/image_genetics/methods/package_pub/test_output/ldmatrix/rand_10ksub_chr8_unrel \
--maf-min 0.01 \
--bfile /work/users/o/w/owenjf/image_genetics/methods/real_data_analysis/bfiles/external_LD/ld_score/bfiles_460ksnp_10k_unrel/rand_10ksub_1_chr8_unrel,/work/users/o/w/owenjf/image_genetics/methods/real_data_analysis/bfiles/external_LD/ld_score/bfiles_460ksnp_10k_unrel/rand_10ksub_2_chr8_unrel \
--partition /work/users/o/w/owenjf/image_genetics/methods/real_data_analysis/bfiles/external_LD/genome_ld_partition.txt \
--ld-regu 0.75,0.70 \
```
The next section shows reading and processing SNP lists. HEIG kept identical SNPs in terms of A1 and A2 in two datasets, and removed SNPs based on the MAF threshold for each dataset (we did not pre-exclude rare SNPs in this case). The final list of SNPs were read from `.bed` files. 
```
Read SNP list from /work/users/o/w/owenjf/image_genetics/methods/real_data_analysis/bfiles/external_LD/ld_score/bfiles_460ksnp_10k_unrel/rand_10ksub_1_chr8_unrel.bim and remove duplicated SNPs.
24120 SNPs remaining after removing duplicated SNPs.
Read SNP list from /work/users/o/w/owenjf/image_genetics/methods/real_data_analysis/bfiles/external_LD/ld_score/bfiles_460ksnp_10k_unrel/rand_10ksub_2_chr8_unrel.bim and remove duplicated SNPs.
24120 SNPs remaining after removing duplicated SNPs.
24120 SNPs are common in two bfiles with identical A1 and A2.
Removing SNPs with MAF < 0.01 ...
24038 SNPs remaining.
Read bfile from /work/users/o/w/owenjf/image_genetics/methods/real_data_analysis/bfiles/external_LD/ld_score/bfiles_460ksnp_10k_unrel/rand_10ksub_1_chr8_unrel with selected SNPs and individuals.
Read bfile from /work/users/o/w/owenjf/image_genetics/methods/real_data_analysis/bfiles/external_LD/ld_score/bfiles_460ksnp_10k_unrel/rand_10ksub_2_chr8_unrel with selected SNPs and individuals.
```
The final section shows the LD block information and the directories to outputs.
```
Read genome partition from /work/users/o/w/owenjf/image_genetics/methods/real_data_analysis/bfiles/external_LD/genome_ld_partition.txt
1703 genome blocks to partition.
1609 blocks with no SNP are skipped.
24038 SNPs partitioned into 94 blocks, with the biggest one 601 SNPs.
Regularization 0.75 for LD matrix, and 0.7 for LD inverse matrix.
Making LD matrix and its inverse ...

Save LD matrix to /work/users/o/w/owenjf/image_genetics/methods/package_pub/test_output/ldmatrix/rand_10ksub_chr8_unrel_ld_regu75.ldmatrix
Save LD matrix info to /work/users/o/w/owenjf/image_genetics/methods/package_pub/test_output/ldmatrix/rand_10ksub_chr8_unrel_ld_regu75.ldinfo
Save LD inverse matrix to /work/users/o/w/owenjf/image_genetics/methods/package_pub/test_output/ldmatrix/rand_10ksub_chr8_unrel_ld_inv_regu70.ldmatrix
Save LD inverse matrix info to /work/users/o/w/owenjf/image_genetics/methods/package_pub/test_output/ldmatrix/rand_10ksub_chr8_unrel_ld_inv_regu70.ldinfo

Analysis finished at Thu Apr 25 22:41:30 2024
Total time elapsed: 29.12s
```
We show a snapshot of the `.ldinfo` file. For easier presentation, we annotated column names
```
CHR   SNP   CM   POS   A1   A2   MAF   BLOCK_IDX   BLOCK_IDX2   LD_SCORE
8   rs11780869  0   164984  A   G   0.0773  0   0   4.5176                                                      
8   rs2003497   0   176818  A   G   0.3742  0   1   4.4166
8   rs10488368  0   190568  G   A   0.0891  0   2   2.7095
8   rs2240379   0   193585  A   G   0.0687  0   3   2.7464
8   rs62486593  0   194836  T   C   0.0633  0   4   3.9922
8   rs2906332   0   194943  T   C   0.2341  0   5   4.0943
8   rs2906345   0   205505  T   C   0.4702  0   6   5.1785
```