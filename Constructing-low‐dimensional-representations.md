Before getting started, make sure you have successfully built the environment and installed all dependencies for HEIG. The current tutoral is compatible with HEIG (v.1.1.0).

To replicate the analysis in this step, you will use the organized images of the cingulum (cingulate gyrus) at `output/images/example_images.h5`. Refer to [Reading images](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Reading-images) for detail. You will need bases at `output/fpca/example_bases_top594.npy`. Refer to [Kernel smoothing and functional PCA](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Kernel-smoothing-and-functional-PCA/_edit) for detail. Additionally, a covariate file at `example/input/misc/covar.txt` is required. The total file size is 5 MB.


## Doing analysis
We run the following command for constructing LDRs:
```
heig.py \
--make-ldr \
--out output/ldr/example \
--image output/images/example_images.h5 \
--n-ldrs 23 \
--bases output/fpca/example_bases_top594.npy \
--covar input/misc/covar.txt \
--cat-covar-list sex,imaging_site \
--threads 4 \
```
`--make-ldr` is the main flag for constructing LDRs and `--out` specifies the prefix of output.

`--image` specifies the organized image file.

`--n-ldrs` specifies the number of LDRs.

`--bases` specifies the bases. HEIG suggests the potential number of LDRs in `output/fpca/example_ldrs_prop_var.txt` returned by `--fpca`.

`--covar` specifies the covariate file that will be used in following genome-wide association analysis (GWAS). It should be a space or tab-delimited file with headers, where the headers for the first two columns must be `FID` and `IID`. Intercept should not be included in the file. `--cat-covar-list` specifies categorical covariates each separated by comma.

Additional flags include `--keep`, which speficies IDs of subjects to include in the analysis. Refer to [Basic options and input formats](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Basic-options-and-input-formats) for details.

## Reading the log
This first section is the masthead and the arguments we specified.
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
--make-ldr \
--out output/ldr/example \
--image output/images/example_images.h5 \
--n-ldrs 23 \
--bases output/fpca/example_bases_top594.npy \
--covar input/misc/covar.txt \
--cat-covar-list sex,imaging_site \
--threads 4 \
```
HEIG read the raw images and covariates, removed missing/infinite values, got common subjects in raw images and in covariates. Then HEIG constructed 23 LDRs, and reconstructed images using varying numbers of LDRs and calculated the correlation with raw images.
```
Using 4 thread(s) in analysis.
594 bases of 594 voxels (vertices) read from output/fpca/example_bases_top594.npy
Read raw images from output/images/example_images.h5
Read covariates from input/misc/covar.txt
Removed 0 duplicated subjects.
Removed 0 row(s) with missing or infinite values.
1000 common subjects in these files.
Constructing 23 LDRs ...
Mean correlation between reconstructed images and raw images using varying numbers of LDRs:
13    16    18    20    23
0.66  0.68  0.69  0.7   0.71
Using 23 LDRs can achieve a correlation coefficient of 0.71, which might be too low, consider increasing LDRs.
```
HEIG converted categorical variables to indicator variables (i.e., dummy variables), and added the intercept. The covariate effects were removed from LDRs and the variance-covariance matrix was computed.
```
2 categorical variables provided by --cat-covar-list.
15 fixed effects in the covariates (including the intercept).
Removed covariate effects from LDRs and computed variance-covariance matrix.
```
The output includes the LDRs and the variance-covariance matrix. The LDRs can be used as traits in external GWAS software, such as `PLINK2` and `REGENIE`. Keep in mind that the covariates used in GWAS should be identical to those in `--make-ldr`.
```
Save the raw LDRs to output/ldr/example_ldr_top23.txt
Save the variance-covariance matrix of covariate-effect-removed LDRs to output/ldr/example_ldr_cov_top23.npy

Analysis finished at Mon Sep 16 21:27:41 2024
Total time elapsed: 0.97s
```
