Before getting started, make sure you have successfully built the environment and installed all dependencies for HEIG. The current tutoral is compatible with HEIG (v.1.1.0).

## Heritability and genetic correlation in images
HEIG can estimate heritability for each voxel and genetic correlation between a pair of voxels, which displays an atlas of heritability and shared genetic basis between any regions of interest (ROIs). To replicate the analysis, you will use the preprocessed LDR GWAS summary statistics of the superior fronto-occipital fasciculus (refer to [Preprocessing GWAS summary statistics](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Preprocessing-GWAS-summary-statistics) for details) at `output/sumstats/FA_SFO_phase123_white_unrel0.05.*`, the bases at `input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy`, and the variance-covariance matrix of LDRs at `input/misc/FA_SFO_phase123_white_unrel0.05_ldr_cov_top39.npy`. Additionally, LD matrix with regularization 85% at `input/ld_regu8580/rand_10ksub_chr{1:22}_unrel_ld_prop85` and LD inverse matrix with regularization 80% at `input/ld_regu8580/rand_10ksub_chr{1:22}_unrel_ld_inv_prop80`. The total file size is 540 MB.

Note that computing heritability requires less restrictive regularization. Here, we use {85%,80%} for genotype array SNPs. 

### Doing analysis
We run the following command:
```
heig.py \
--heri-gc \
--out output/herigc/FA_SFO_phase123_white_unrel0.05 \
--n-ldrs 19 \
--ldr-sumstats output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--bases input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy \
--ldr-cov input/misc/FA_SFO_phase123_white_unrel0.05_ldr_cov_top39.npy \
--threads 4 \
--ld-inv input/ld_regu8580/rand_10ksub_chr{1:22}_unrel_ld_inv_prop80 \
--ld input/ld_regu8580/rand_10ksub_chr{1:22}_unrel_ld_prop85 \
```
`--heri-gc` is the main flag for heritability and genetic correlation analysis and `--out` specifies the prefix of output.

`--n-ldrs` specifies the number of LDRs included in the analysis. Since only the summary statistics for the top 19 LDRs are available, we set it as `19`.

`--ldr-sumstats` specifies the prefix of processed LDR GWAS summary statistics; `--bases` specifies the bases estimated in functional PCA; `--ldr-cov` specifies the variance-covariance matrix of LDRs. Refer to [Kernel smoothing and functional PCA](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Kernel-smoothing-and-functional-PCA) for details.

`--ld-inv` specifies the prefix of LD inverse matrix. Usually the LD matrix is separately estimated for each chromosome. Use the syntax `rand_10ksub_chr{1:22}_unrel_ld_inv_prop80` to represent `rand_10ksub_chr1_unrel_ld_inv_prop80` to `rand_10ksub_chr22_unrel_ld_inv_prop80`, 22 files in total. Similarly `--ld` specifies the prefix of LD matrix.

Addtionally (not shown in this example), `--extract` can specify a list of SNPs saved in a text file. Refer to [Basic options and input formats](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Basic-options-and-input-formats) for details. `--heri-only` is a flag that tells HEIG only estimates heritability and skips genetic correlation.

### Reading the log
The first section is the masthead and the arguments we specified.
```
******************************************************************************                                                                            
* Highly Efficient Imaging Genetics (HEIG)
* Version 1.1.0
* Zhiwen Jiang and Hongtu Zhu
* Department of Biostatistics, University of North Carolina at Chapel Hill
* GNU General Public License v3
* Correspondence: owenjf@live.unc.edu, zhiwenowenjiang@gmail.com
******************************************************************************

heig.py \
--heri-gc \
--out output/herigc/FA_SFO_phase123_white_unrel0.05 \
--n-ldrs 19 \
--ldr-sumstats output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--bases input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy \
--ldr-cov input/misc/FA_SFO_phase123_white_unrel0.05_ldr_cov_top39.npy \
--threads 4 \
--ld-inv input/ld_regu8580/rand_10ksub_chr{1:22}_unrel_ld_inv_prop80 \
--ld input/ld_regu8580/rand_10ksub_chr{1:22}_unrel_ld_prop85 \
```
The next section shows the basic information of each input as well as merging and aligning SNPs.
```
Using 4 thread(s) in analysis.
Read LD matrix from input/ld_regu8580/rand_10ksub_chr{1:22}_unrel_ld_prop85
Read LD inverse matrix from input/ld_regu8580/rand_10ksub_chr{1:22}_unrel_ld_inv_prop80
455996 SNPs read from LD matrix (and its inverse).
39 bases read from input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy
Read variance-covariance matrix of LDRs from input/misc/FA_SFO_phase123_white_unrel0.05_ldr_cov_top39.npy
432153 SNPs read from LDR summary statistics output/sumstats/FA_SFO_phase123_white_unrel0.05
Keep the top 19 LDRs.
427257 SNPs are common in these files with identical alleles. Extracting them from each file ...
Aligned genetic effects of summary statistics to the same allele.
```
The final section shows the summarized results of heritability and genetic correlation.
```
Computing heritability and/or genetic correlation ...
Removed out-of-bound results (if any)

Heritability of the image
-------------------------
Mean heritability: 0.1816 (0.0161)
Median heritability: 0.1824
Max heritability: 0.2428
Min heritability: 0.1216

Save the heritability results to output/herigc/FA_SFO_phase123_white_unrel0.05_heri.txt

Genetic correlation of the image
--------------------------------
Mean genetic correlation: 0.5449 (0.0514)
Min genetic correlation: -0.0412

Save the genetic correlation results to output/herigc/FA_SFO_phase123_white_unrel0.05_gc.h5

Analysis finished at Mon Sep 16 22:00:41 2024
Total time elapsed: 13.01s
```
We show a snapshot of the heritability results
```
INDEX   H2  SE  CHISQ   P                                                                                       
1   2.08840e-01 1.61340e-02 1.67551e+02 2.53571e-38
2   1.94232e-01 1.60903e-02 1.45717e+02 1.49675e-33
3   1.97271e-01 1.60995e-02 1.50142e+02 1.61439e-34
4   1.85939e-01 1.60652e-02 1.33958e+02 5.57978e-31
5   1.90220e-01 1.60782e-02 1.39971e+02 2.70170e-32
6   1.82382e-01 1.60543e-02 1.29058e+02 6.58755e-30
7   1.87655e-01 1.60704e-02 1.36354e+02 1.66971e-31
```
where `INDEX` are one-based indices for voxels; `H2` are heritability estimates; `SE` are standard errors of estimates; `CHISQ` are chisq statistics and `P` are p-values.


## Cross-trait genetic correlation between images and non-imaging traits
HEIG is also able to investigate shared genetic architecture between images and non-imaging traits. To replicate the analysis, you will use the preprocessed LDR GWAS summary statistics of the superior fronto-occipital fasciculus (refer to [Preprocessing GWAS summary statistics](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Preprocessing-GWAS-summary-statistics) for details) at `output/sumstats/FA_SFO_phase123_white_unrel0.05.*`, the bases at `input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy`, and the inner product of projected LDRs at `input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy`. Additionally, LD matrix with regularization 75% at `input/ld_regu7570/rand_10ksub_chr{1:22}_unrel_ld_prop75` and LD inverse matrix with regularization 70% at `input/ld_regu7570/rand_10ksub_chr{1:22}_unrel_ld_inv_prop70`. The total file size is 420 MB.

Note that computing cross-trait genetic correlation requires more restrictive regularization. Here, we use {75%,70%} for genotype array SNPs. 

### Doing analysis
We run the following command:
```
heig.py \
--heri-gc \
--out output/herigc/FA_SFO_phase123_white_unrel0.05_adhd_overlap \
--n-ldrs 19 \
--ldr-sumstats output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--bases input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy \
--ldr-cov input/misc/FA_SFO_phase123_white_unrel0.05_ldr_cov_top39.npy \
--threads 4 \
--ld-inv input/ld_regu7570/rand_10ksub_chr{1:22}_unrel_ld_inv_prop70 \
--ld input/ld_regu7570/rand_10ksub_chr{1:22}_unrel_ld_prop75 \
--y2-sumstats output/sumstats/adhd \
--overlap \
```
`--y2-sumstats` specifies the prefix of GWAS summary statistics for non-imaging traits. The flag `--overlap` indicates potential sample overlap between two studies. HEIG will introduce the intercept of cross-trait LDSC into estimation. If there is no evidence of sample overlap, do not raise this flag.

### Reading the log
The first section is the masthead and the arguments we specified.
```
******************************************************************************                                  
* Highly-Efficient Imaging Genetics (HEIG)
* Version 1.1.0
* Zhiwen Jiang and Hongtu Zhu
* Department of Biostatistics, University of North Carolina at Chapel Hill
* GNU General Public License v3
* Correspondence: owenjf@live.unc.edu, zhiwenowenjiang@gmail.com
******************************************************************************

heig.py \
--heri-gc \
--out output/herigc/FA_SFO_phase123_white_unrel0.05_adhd_overlap \
--n-ldrs 19 \
--ldr-sumstats output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--bases input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy \
--ldr-cov input/misc/FA_SFO_phase123_white_unrel0.05_ldr_cov_top39.npy \
--threads 4 \
--ld-inv input/ld_regu7570/rand_10ksub_chr{1:22}_unrel_ld_inv_prop70 \
--ld input/ld_regu7570/rand_10ksub_chr{1:22}_unrel_ld_prop75 \
--y2-sumstats output/sumstats/adhd \
--overlap \
```
The next section shows the basic information of each input as well as merging and aligning SNPs.
```
Using 4 thread(s) in analysis.
Read LD matrix from input/ld_regu7570/rand_10ksub_chr{1:22}_unrel_ld_prop75
Read LD inverse matrix from input/ld_regu7570/rand_10ksub_chr{1:22}_unrel_ld_inv_prop70
455996 SNPs read from LD matrix (and its inverse).
39 bases read from input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy
Read variance-covariance matrix of LDRs from input/misc/FA_SFO_phase123_white_unrel0.05_ldr_cov_top39.npy
432153 SNPs read from LDR summary statistics output/sumstats/FA_SFO_phase123_white_unrel0.05
Keep the top 19 LDRs.
309338 SNPs read from non-imaging summary statistics output/sumstats/adhd
305652 SNPs are common in these files with identical alleles. Extracting them from each file ...
Aligned genetic effects of summary statistics to the same allele.
```
The final section shows the summarized results of heritability of the image, heritabiliyt of non-imaging trait, and cross-trait genetic correlation with sample overlap. Note that the heritability estimates might be downward biased as we used restrictive regularization.
```
Computing heritability and/or genetic correlation ...
Removed out-of-bound results (if any)

Heritability of the image
-------------------------
Mean heritability: 0.1761 (0.0110)
Median heritability: 0.1758
Max heritability: 0.2357
Min heritability: 0.1400

Heritability of the non-imaging trait
-------------------------------------
Total observed scale heritability: 0.0864 (0.0020)
Chi^2: 1949.5649
P: 0.0000

Genetic correlation (with sample overlap)
-----------------------------------------
Mean genetic correlation: -0.0222 (0.0438)
Median genetic correlation: -0.0212
Max genetic correlation: 0.0370
Min genetic correlation: -0.0843

Save the genetic correlation results to output/herigc/FA_SFO_phase123_white_unrel0.05_adhd_overlap_gc.txt

Analysis finished at Mon Sep 16 21:58:40 2024
Total time elapsed: 12.13s
```
We show a snapshot of the output where `GC` means genetic correlation.
```
INDEX   H2  H2_SE   H2_CHISQ    H2_P    GC  GC_SE   GC_CHISQ    GC_P                                            
1   1.93808e-01 1.11149e-02 3.04041e+02 4.33980e-68 -1.60406e-02    3.97948e-02 1.62475e-01 6.86888e-01
2   1.76960e-01 1.10402e-02 2.56919e+02 8.05430e-58 -1.68881e-02    4.08298e-02 1.71084e-01 6.79150e-01
3   1.83245e-01 1.10683e-02 2.74096e+02 1.45305e-61 -1.41602e-02    4.13615e-02 1.17204e-01 7.32087e-01
4   1.65779e-01 1.09895e-02 2.27562e+02 2.02790e-51 -2.08445e-02    4.28498e-02 2.36637e-01 6.26645e-01
5   1.72582e-01 1.10205e-02 2.45239e+02 2.83418e-55 -1.47910e-02    4.28872e-02 1.18944e-01 7.30183e-01
6   1.61205e-01 1.09685e-02 2.16004e+02 6.72981e-49 -2.79059e-02    4.48125e-02 3.87789e-01 5.33464e-01
7   1.67836e-01 1.09989e-02 2.32846e+02 1.42754e-52 -1.77393e-02    4.46517e-02 1.57833e-01 6.91160e-01
```
The total file size is less than 1 MB.
