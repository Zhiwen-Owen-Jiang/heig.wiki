Before getting started, make sure you have successfully built the environment and installed all dependencies for HEIG.

## Heritability and genetic correlation within images
HEIG can estimate heritability for each voxel and genetic correlation between a pair of voxels, which displays an atlas of heritability and shared genetic basis between any regions of interest (ROIs). To replicate the analysis, you will use the preprocessed LDR GWAS summary statistics of the superior fronto-occipital fasciculus (refer to [Preprocessing GWAS summary statistics](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Preprocessing-GWAS-summary-statistics) for details) at `example/output/sumstats/FA_SFO_phase123_white_unrel0.05.*`, the bases at `example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy`, and the inner product of projected LDRs at `example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy`. Additionally, LD matrix with regularization 85% at `example/input/ldmatrix8580/rand_10ksub_chr{1:22}_unrel_ld_prop85` and LD inverse matrix with regularization 80% at `example/input/ldmatrix8580/rand_10ksub_chr{1:22}_unrel_ld_inv_prop80`. The total file size is 973 MB.

Note that computing heritability requires less restrictive regularization. Here, we use {85%,80%} for genotype array SNPs. 

### Doing analysis
We run the following command:
```
heig.py \
--heri-gc  \
--out example/output/herigc/FA_SFO_phase123_white_unrel0.05 \
--n-ldrs 19 \
--ldr-sumstats example/output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--bases example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy \
--inner-ldr example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy \
--ld-inv example/input/ldmatrix8580/rand_10ksub_chr{1:22}_unrel_ld_inv_prop80 \
--ld example/input/ldmatrix8580/rand_10ksub_chr{1:22}_unrel_ld_prop85 \
```
`--heri-gc` is the main flag for heritability and genetic correlation analysis and `--out` specifies the prefix of output.

`--n-ldrs` specifies the number of LDRs included in the analysis. Since only the summary statistics for the top 19 LDRs are available, we set it as `19`.

`--ldr-sumstats` specifies the prefix of processed LDR GWAS summary statistics; `--bases` specifies the bases estimated in functional PCA; `--inner-ldr` specifies the inner product of projected LDRs. Refer to [Kernel smoothing and functional PCA](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Kernel-smoothing-and-functional-PCA) for details.

`--ld-inv` specifies the prefix of LD inverse matrix. Usually the LD matrix is separately estimated for each chromosome. Use the syntax `rand_10ksub_chr{1:22}_unrel_ld_inv_prop80` to represent `rand_10ksub_chr1_unrel_ld_inv_prop80` to `rand_10ksub_chr22_unrel_ld_inv_prop80`, 22 files in total. Similarly `--ld` specifies the prefix of LD matrix.

Addtionally (not shown in this example), `--extract` can specify a list of SNPs saved in a text file. Refer to [Basic options and input formats](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Basic-options-and-input-formats) for details. `--heri-only` is a flag that tells HEIG only estimates heritability and skips genetic correlation.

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
--heri-gc  \
--out example/output/herigc/FA_SFO_phase123_white_unrel0.05 \
--n-ldrs 19 \
--ldr-sumstats example/output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--bases example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy \
--inner-ldr example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy \
--ld-inv example/input/ldmatrix8580/rand_10ksub_chr{1:22}_unrel_ld_inv_prop80 \
--ld example/input/ldmatrix8580/rand_10ksub_chr{1:22}_unrel_ld_prop85 \
```
The next section shows the basic information of each input as well as merging and aligning SNPs.
```
Read LD matrix from example/input/ldmatrix8580/rand_10ksub_chr{1:22}_unrel_ld_prop85
Read LD inverse matrix from example/input/ldmatrix8580/rand_10ksub_chr{1:22}_unrel_ld_inv_prop80
455996 SNPs read from LD matrix (and its inverse).
39 bases read from example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy
Read inner product of LDRs from example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy
432153 SNPs read from LDR summary statistics example/output/sumstats/FA_SFO_phase123_white_unrel0.05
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
Mean h^2: 0.1819 (0.0161)
Median h^2: 0.1827
Max h^2: 0.2431
Min h^2: 0.1217

Save the heritability results to example/output/herigc/FA_SFO_phase123_white_unrel0.05_heri.txt

Genetic correlation of the image
--------------------------------
Mean genetic correlation: 0.544 (0.0515)
Median genetic correlation: 0.5487
Min genetic correlation: -0.0415

Save the genetic correlation results to example/output/herigc/FA_SFO_phase123_white_unrel0.05_gc.npz

Analysis finished at Thu May 30 23:44:18 2024
Total time elapsed: 9.92s
```
We show a snapshot of the heritability results
```
INDEX   H2  SE  CHISQ   P                                                                                       
1   2.09127e-01 1.61348e-02 1.67994e+02 2.02935e-38
2   1.94513e-01 1.60912e-02 1.46124e+02 1.21975e-33
3   1.97556e-01 1.61004e-02 1.50561e+02 1.30737e-34
4   1.86218e-01 1.60660e-02 1.34346e+02 4.58904e-31
5   1.90505e-01 1.60791e-02 1.40375e+02 2.20393e-32
6   1.82687e-01 1.60552e-02 1.29474e+02 5.34147e-30
7   1.87956e-01 1.60713e-02 1.36776e+02 1.34953e-31
```
where `INDEX` are one-based indices for voxels; `H2` are heritability estimates; `SE` are standard errors of estimates; `CHISQ` are chisq statistics and `P` are p-values.

The genetic correlation estimates are saved as the lower triangle part of the full matrix which can be recovered by using the code:
```python
import numpy as np

def get_2d_matrix(n_voxels, tril, gc=True):
    """
    Recovering the full matrix from the lower triangle part w/o the diagonal
    
    Parameters:
    ____________
    n_voxels: the number of voxels in the original image
    tril: the lower triangle part w/o the diagonal
    gc: True: it is a genetic correlation matrix; False: it is a standard error matrix

    Returns:
    _________
    matrix: a n_voxels by n_voxels symmetric matrix of genetic correlation between voxels

    """
    matrix = np.zeros((n_voxels, n_voxels))
    matrix[np.tril_indices(n_voxels, k = -1)] = tril
    matrix = matrix + matrix.T
    if gc:
        np.fill_diagonal(matrix, 1)
    else:
        np.fill_diagonal(matrix, 0)
    return matrix

data = np.load('example/output/herigc/FA_SFO_phase123_white_unrel0.05_gc.npz')
gc = get_2d_matrix(193, data['gc'], gc=True) # in total 193 voxels
se = get_2d_matrix(193, data['se'], gc=False) # in total 193 voxels
```
The total file size is less than 1 MB.

## Cross-trait genetic correlation between images and non-imaging traits
HEIG is also able to investigate shared genetic architecture between images and non-imaging traits. To replicate the analysis, you will use the preprocessed LDR GWAS summary statistics of the superior fronto-occipital fasciculus (refer to [Preprocessing GWAS summary statistics](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Preprocessing-GWAS-summary-statistics) for details) at `example/output/sumstats/FA_SFO_phase123_white_unrel0.05.*`, the bases at `example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy`, and the inner product of projected LDRs at `example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy`. Additionally, LD matrix with regularization 75% at `example/input/ldmatrix7570/rand_10ksub_chr{1:22}_unrel_ld_prop75` and LD inverse matrix with regularization 70% at `example/input/ldmatrix7570/rand_10ksub_chr{1:22}_unrel_ld_inv_prop70`. The total file size is 747 MB.

Note that computing cross-trait genetic correlation requires more restrictive regularization. Here, we use {75%,70%} for genotype array SNPs. 

### Doing analysis
We run the following command:
```
heig.py \
--heri-gc  \
--out example/output/herigc/FA_SFO_phase123_white_unrel0.05_adhd_overlap \
--n-ldrs 19 \
--ldr-sumstats example/output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--bases example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy \
--inner-ldr example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy \
--ld-inv example/input/ldmatrix7570/rand_10ksub_chr{1:22}_unrel_ld_inv_prop70 \
--ld example/input/ldmatrix7570/rand_10ksub_chr{1:22}_unrel_ld_prop75 \
--y2-sumstats example/output/sumstats/adhd \
--overlap  \
```
`--y2-sumstats` specifies the prefix of GWAS summary statistics for non-imaging traits. The flag `--overlap` indicates potential sample overlap between two studies. HEIG will introduce the intercept of cross-trait LDSC into the estimation. If there is no evidence of sample overlap, do not raise this flag.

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
--heri-gc  \
--out example/output/herigc/FA_SFO_phase123_white_unrel0.05_adhd_overlap \
--n-ldrs 19 \
--ldr-sumstats example/output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--bases example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy \
--inner-ldr example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy \
--ld-inv example/input/ldmatrix7570/rand_10ksub_chr{1:22}_unrel_ld_inv_prop70 \
--ld example/input/ldmatrix7570/rand_10ksub_chr{1:22}_unrel_ld_prop75 \
--y2-sumstats example/output/sumstats/adhd \
--overlap  \
```
The next section shows the basic information of each input as well as merging and aligning SNPs.
```
Read LD matrix from example/input/ldmatrix7570/rand_10ksub_chr{1:22}_unrel_ld_prop75
Read LD inverse matrix from example/input/ldmatrix7570/rand_10ksub_chr{1:22}_unrel_ld_inv_prop70
455996 SNPs read from LD matrix (and its inverse).
39 bases read from example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy
Read inner product of LDRs from example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy
432153 SNPs read from LDR summary statistics example/output/sumstats/FA_SFO_phase123_white_unrel0.05
Keep the top 19 LDRs.
309338 SNPs read from non-imaging summary statistics example/output/sumstats/adhd
305652 SNPs are common in these files with identical alleles. Extracting them from each file ...
Aligned genetic effects of summary statistics to the same allele.
```
The final section shows the summarized results of heritability of the image, heritabiliyt of non-imaging trait, and cross-trait genetic correlation with sample overlap. Note that the heritability estimates might be downward biased as we used restrictive regularization.
```
Computing heritability and/or genetic correlation ...
Removed out-of-bound results (if any)

Heritability of the image
-------------------------
Mean h^2: 0.1763 (0.011)
Median h^2: 0.176
Max h^2: 0.2359
Min h^2: 0.1403

Heritability of the non-imaging trait
-------------------------------------
Total observed scale h^2: 0.0864 (0.002)
Chi^2: 1949.5646
P: 0.0

Genetic correlation (with sample overlap)
--------------------------------------------
Mean genetic correlation: -0.0223 (0.0438)
Median genetic correlation: -0.0213
Max genetic correlation: 0.0369
Min genetic correlation: -0.0843

Save the genetic correlation results to example/output/herigc/FA_SFO_phase123_white_unrel0.05_adhd_overlap_gc.txt

Analysis finished at Thu May 30 23:43:43 2024
Total time elapsed: 7.94s
```
We show a snapshot of the output where `GC` means genetic correlation.
```
INDEX   H2  H2_SE   H2_CHISQ    H2_P    GC  GC_SE   GC_CHISQ    GC_P                                            
1   1.94012e-01 1.11158e-02 3.04633e+02 3.22454e-68 -1.60478e-02    3.97782e-02 1.62757e-01 6.86631e-01
2   1.77171e-01 1.10412e-02 2.57488e+02 6.05449e-58 -1.68888e-02    4.08128e-02 1.71239e-01 6.79013e-01
3   1.83453e-01 1.10692e-02 2.74671e+02 1.08864e-61 -1.41632e-02    4.13440e-02 1.17353e-01 7.31923e-01
4   1.65997e-01 1.09905e-02 2.28121e+02 1.53169e-51 -2.08409e-02    4.28305e-02 2.36770e-01 6.26549e-01
5   1.72797e-01 1.10215e-02 2.45808e+02 2.13002e-55 -1.47885e-02    4.28690e-02 1.19004e-01 7.30117e-01
6   1.61431e-01 1.09696e-02 2.16570e+02 5.06483e-49 -2.79023e-02    4.47895e-02 3.88085e-01 5.33308e-01
7   1.68060e-01 1.09999e-02 2.33426e+02 1.06738e-52 -1.77352e-02    4.46313e-02 1.57904e-01 6.91094e-01
```
The total file size is less than 1 MB.
