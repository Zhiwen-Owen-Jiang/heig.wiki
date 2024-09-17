Before getting started, make sure you have successfully built the environment and installed all dependencies for HEIG. The current tutoral is compatible with HEIG (v.1.1.0).

To replicate the analysis in this step, you will use the organized images of the cingulum (cingulate gyrus) at `output/images/example_images.h5`. Refer to [Reading images](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Reading-images) for detail. The total file size is 2.4 MB.

## Doing analysis
We run the following command:
```
heig.py \
--fpca \
--out output/fpca/example \
--image output/images/example_images.h5 \
--threads 4 \
--all-pc \
```
`--fpca` is the main flag for functional PCA and `--out` specifies the prefix of output. 

`--image` specifies the organized image file.

`--all-pc` is a flag to compute all PCs.

Additional flags include `--bw-opt`, `--keep`, and `--n-ldrs`. `--bw-opt` tells HEIG the optimal bandwidth so that HEIG can skip the bandwidth selection procedure and significantly speed up the analysis. For images with any dimension, just specify a single positive number (e.g. `--bw-opt 0.5`), since we assume that the bandwidths for all dimensions are the same. `--keep` speficies IDs of subjects to include in the analysis. Refer to [Basic options and input formats](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Basic-options-and-input-formats) for details. `--n-ldrs` specifies the specific number of PCs to compute, which is useful when computing only top PCs.

## Reading the log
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
--fpca \
--out output/fpca/example \
--image output/images/example_images.h5 \
--threads 4 \
--all-pc \
```
The next section prints out the bandwidth candidates (each row is a candidate), from which HEIG selected the optimal one using generalized cross validation (GCV). Note that we used a 3D bandwidth since the images were 3D.
```
Using 4 thread(s) in analysis.
WARNING: computing all principal components might be very time and memory consuming when images are of high resolution.
1000 subjects and 594 voxels (vertices) read from output/images/example_images.h5
Using 1000 subjects.

Doing kernel smoothing ...
Selecting the optimal bandwidth from
[[0.201 0.201 0.201]
 [0.402 0.402 0.402]
 [0.803 0.803 0.803]
 [1.205 1.205 1.205]
 [2.008 2.008 2.008]
 [4.016 4.016 4.016]].
```
The following section shows the verbose results for bandwidth selection. Some bandwidth may produce a `NA` because the bandwidth is too small for this case. HEIG selected the bandwidth with the smallest GCV score and then did kernel smoothing.
```
Doing generalized cross-validation (GCV) for bandwidth [0.201 0.201 0.201] ...
The GCV score for bandwidth [0.201 0.201 0.201] is 6339.876.
Doing generalized cross-validation (GCV) for bandwidth [0.402 0.402 0.402] ...
The GCV score for bandwidth [0.402 0.402 0.402] is 646.130.
Doing generalized cross-validation (GCV) for bandwidth [0.803 0.803 0.803] ...
The GCV score for bandwidth [0.803 0.803 0.803] is 407.304.
Doing generalized cross-validation (GCV) for bandwidth [1.205 1.205 1.205] ...
The GCV score for bandwidth [1.205 1.205 1.205] is 368.232.
Doing generalized cross-validation (GCV) for bandwidth [2.008 2.008 2.008] ...
The GCV score for bandwidth [2.008 2.008 2.008] is 364.327.
Doing generalized cross-validation (GCV) for bandwidth [4.016 4.016 4.016] ...
The GCV score for bandwidth [4.016 4.016 4.016] is 393.791.
The optimal bandwidth is [2.008 2.008 2.008] with GCV score 364.327.
```
The smoothed images were subjected to functional PCA. HEIG processed images in batch to save memory. Uncomputed eigenvalues were imputed using a B-spline with degree 1. HEIG provided the number of LDRs for preserving varying proportions of image variance for reference. HEIG also calcuated the effective number of independent voxels for multiple hypothesis testing.
```
Doing functional PCA ...
Computing the top 594 components.
The smoothed images are split into 1 batch(es), with batch size 1000.
Imputing uncomputed eigenvalues using a B-spline (degree=1).
The number of LDRs for preserving varying proportions of image variance:
0.7   0.75  0.8   0.85  0.9   0.95
6     8     11    15    23    41  
The effective number of independent voxels (vertices) is 7.578, which can be used in the Bonferroni p-value threshold (e.g., 0.05/7.578) across all voxels (vertices).
```
The output includes the bases, eigenvalues, and a table for the number of LDRs.
```
Save the top 594 bases to output/fpca/example_bases_top594.npy
Save the eigenvalues to output/fpca/example_eigenvalues.npy
Save the number of LDRs table to output/fpca/example_ldrs_prop_var.txt

Analysis finished at Mon Sep 16 21:24:47 2024
Total time elapsed: 9.59s
```