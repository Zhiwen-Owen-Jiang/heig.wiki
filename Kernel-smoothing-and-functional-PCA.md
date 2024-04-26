Before getting started, make sure you have successfully built the environment and installed all dependencies for HEIG. To check it, nevigate to the directory and type
```
python heig.py -h
```

# Kernel smoothing
The first step in HEIG is using kernel smoothing to remove noise in images. To replicate the analysis in this step, you will use the 1000 simulated images of the cingulum (cingulate gyrus) under directory `example/input/images/` (all tutorial data can be downloaded here). The total file size is 248 MB.

## Doing analysis
We run the following command for kernel smoothing:
```
heig.py \
--kernel-smooth  \
--out example/output/images/example \
--image-dir example/input/images/ \
--image-suffix _example_image.nii.gz \
```
`--kernel-smooth` is the main flag for kernel smoothing and `--out` specifies the prefix of output. 

Prior to loading into HEIG, all images should be appropriately preprocessed such that they are registered to the same template. HEIG will NOT check this. All images can be placed under one or more directories. Separate multiple directories by comma, such as `data/image_folder1,data/image_folder2,data/image_folder3`. The naming convention of image is `<ID><suffix>`. For example, images in this tutorial were named as `sxxxx_example_image.nii.gz`, where `sxxxx` (e.g., s1001) is the ID and `_example_image.nii.gz` is the suffix. If images are from different directories, the suffix must be separated specified by comma, such as `suffix1,suffix2,suffix3`. Using the flag `--image-dir` to specify the directory(s) and flag `--image-suffix` to specify the suffix(s).

HEIG supports all commonly used image formats that can be loaded using `nibabel.load()`, including `NIfTI`, `MGZ`, and `GIFTI`, etc. HEIG also supports FreeSurfer morphometry data that can be loaded using `nibabel.freesurfer.read_morph_data()`, for which an additional FreeSurfer surface mesh data is required for coordinates, specified by `--surface-mesh`.

Additional flags for kernel smoothing include `--bw-opt` and `--keep`. `--bw-opt` tells HEIG the optimal bandwidth so that HEIG can skip the bandwidth selection procedure and significantly speed up the analysis. For images with any dimension, just specify a single positive number (e.g. `--bw-opt 0.5`), since we assume that the bandwidths for all dimensions are the same. `--keep` speficies IDs of subjects to include in the analysis. Refer to [Basic options and input formats](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Basic-options-and-input-formats) for details.

## Reading the log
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
--kernel-smooth  \
--out example/output/images/example \
--image-dir example/input/images/ \
--image-suffix _example_image.nii.gz \
```
The next section prints out the sample size and resolution of images which is the number of voxels with non-zero values. And the bandwidth candidates (each row is a candidate), for which HEIG will select the optimal one using generalized cross validation (GCV). Note that we used a 3D bandwidth since the images were 3D.
```
1000 subjects and 594 voxels are included in the imaging data.
Doing kernel smoothing using the local linear method ...
Selecting the optimal bandwidth from
[[0.08  0.08  0.08 ]
 [0.201 0.201 0.201]
 [0.402 0.402 0.402]
 [0.803 0.803 0.803]
 [2.008 2.008 2.008]
 [4.016 4.016 4.016]].
```
The following section shows the verbose results for bandwidth selection. Some bandwidth may produce a `NA` because the bandwidth is too small for this case. HEIG selected the bandwidth with the smallest GCV score and then doing kernel smoothing.
```
Doing generalized cross-validation (GCV) for bandwidth [0.08 0.08 0.08] ...
The GCV score for bandwidth [0.08 0.08 0.08] is nan.
Doing generalized cross-validation (GCV) for bandwidth [0.201 0.201 0.201] ...
The GCV score for bandwidth [0.201 0.201 0.201] is 6339.877.
Doing generalized cross-validation (GCV) for bandwidth [0.402 0.402 0.402] ...
The GCV score for bandwidth [0.402 0.402 0.402] is 646.13.
Doing generalized cross-validation (GCV) for bandwidth [0.803 0.803 0.803] ...
The GCV score for bandwidth [0.803 0.803 0.803] is 407.304.
Doing generalized cross-validation (GCV) for bandwidth [2.008 2.008 2.008] ...
The GCV score for bandwidth [2.008 2.008 2.008] is 364.327.
Doing generalized cross-validation (GCV) for bandwidth [4.016 4.016 4.016] ...
The GCV score for bandwidth [4.016 4.016 4.016] is 393.791.
The optimal bandwidth is [2.008 2.008 2.008] with GCV score 364.327.                                       
Doing kernel smoothing using the optimal bandwidth.
```
Finally, the both the raw images and smoothed images will be save in `HDF5` format along with the ID and coordinates. Specifically, each ID has two components `FID` and `IID` and for most cases, they are the same. The saved images are of size 4.8 MB and will be used in functional PCA.
```
Save the raw images to example/output/images/example_raw_images.h5
Save the smoothed images to example/output/images/example_raw_images.h5

Analysis finished at Wed Apr 24 14:44:02 2024
Total time elapsed: 3.0m:11.469999999999999s  
```

# Functional PCA
The next step is using functional PCA to construct low-dimensional representations (LDRs). To replicate the analysis in this step, you will use the raw and smoothed images produced in the previous step, and an additional covariate file at `example/input/misc/covar.txt`. The total file size is 5 MB.

## Doing analysis
We run the following command for functional PCA:
```
heig.py \
--fpca  \
--out example/output/ldr/example_all \
--image example/output/images/example_raw_images.h5 \
--sm-image example/output/images/example_sm_images.h5 \
--covar example/input/misc/covar.txt \
--cat-covar-list sex,imaging_site \
--prop 0.9 \
--all  \
```
`--fpca` is the main flag for functional PCA and `--out` specifies the prefix of output.

`--image` and `--sm-image` specify the directory to the raw image file and smoothed image file, respectively. 

`--covar` specifies the covariate file that will be used in following genome-wide association analysis (GWAS). It should be a space or tab-delimited file with headers, where the headers for the first two columns must be `FID` and `IID`. Intercept should not be included in the file. `--cat-covar-list` specifies categorical covariates each separated by comma.

`--prop 0.9` tells HEIG to capture the top components that cumulatively contribute more than 90% of variance from computed  components. In practice, we suggest preserving at least 80% of variance. `--all` is a flag for computing all components, which is `min(n_subjects, n_voxels)` in the smoothed images. This is the standard procedure to determine the number of LDRs. However, computing all components might be extremely memory and time consuming in some cases. If we have known that the eigenvalues decay fast, it is advisable to compute only a proportion of components and then select the top ones according to `--prop`. To implement this idea, we can either manually specify the number of components to compute using `--n-ldrs` or not raise the flag `--all`. For the latter, HEIG will compute `min(n_subjects, n_voxels) // 2` components for 3D images.

If we do not specify `--prop`, HEIG will output all computed components as the LDRs. For example,
```
heig.py \
--fpca  \
--out example/output/ldr/example_part \
--n-ldrs 15 \
--image example/output/images/example_raw_images.h5 \
--sm-image example/output/images/example_sm_images.h5 \
--covar example/input/misc/covar.txt \
--cat-covar-list sex,imaging_site \
```
where we computed 15 components and all of them are LDRs.

Additional flag for `--fpca` is `--keep`, which speficies IDs of subjects to include in the analysis. Refer to [Basic options and input formats](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Basic-options-and-input-formats) for details.

## Reading the log
This first section is the masthead and the arguments we specified.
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
--fpca  \
--out example/output/ldr/example_all \
--image example/output/images/example_raw_images.h5 \
--sm-image example/output/images/example_sm_images.h5 \
--covar example/input/misc/covar.txt \
--cat-covar-list sex,imaging_site \
--prop 0.9 \
--all  \
```
In the next section, HEIG read the smoothed images (actually they were not loaded into RAM) and determined the number of components to compute. The whole imaging data was split into batches for which the batch size was adaptively determined to balance memory usage and accuracy. Since our dataset is small, we used all subjects to do PCA. The 23 components captured 90.4% of variance.
```
WARNING: computing all principal components might be very time and memory consuming when images are huge.
Read smoothed images from example/output/images/example_sm_images.h5
Doing functional PCA ...
Computing the top 594 components.
The smoothed images are split into 1 batch(es), with batch size 1000.
Approximately 90.4% variance is captured by the top 23 components.
```
After obtained the functional bases for 23 components, HEIG read the raw images and constructed 23 LDRs. Subsequently, HEIG read covariates, removed missing/infinite values, got common subjects in raw images and in covariates, converted categorical variables to indicator variables (i.e., dummy variables), and added the intercept. The covariate effects were removed from LDRs and the inner product was computed.
```
Read raw images from example/output/images/example_raw_images.h5 and construct 23 LDRs.
Read covariates from example/input/misc/covar.txt
0 row(s) with missing or infinite values were removed.
1000 common subjects in these files.
2 categorical variables provided by --cat-covar-list.
15 fixed effects in the covariates (including the intercept).
Removed covariate effects from LDRs and computed inner product.
```
Finally, HEIG calculated the effective number by using eigenvalues estimated in PCA. The outputs include the raw LDRs, projected inner product of LDRs, functional bases, and all estimated eigenvalues.
```
The effective number of independent voxels is 7.578, which can be used in the Bonferroni p-value threshold (e.g., 0.05/7.578) across all voxels.
Save the raw LDRs to example/output/ldr/example_all_ldr_top23.txt
Save the projected inner product of LDRs to example/output/ldr/example_all_innerldr_top23.npy
Save the top 23 bases to example/output/ldr/example_all_bases_top23.npy
Save the top 594 eigenvalues to example/output/ldr/example_all_eigenvalues_top594.npy

Analysis finished at Thu Apr 25 14:47:21 2024
Total time elapsed: 0.35s 
```
The raw LDR file is tab-delimited with the first two columns `FID` and `IID`, and the following columns the LDRs. It can be used as traits in external GWAS software, such as `PLINK` and `REGENIE`. Keep in mind that the subjects and covariates used in GWAS should be identical to those included in the PCA.

The projected inner product of LDRs and the bases will be used in secondary analyses for voxel-level GWAS, heritability and (cross-trait) genetic correlation. 