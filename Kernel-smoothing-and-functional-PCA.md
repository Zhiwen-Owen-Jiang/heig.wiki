Before getting started, make sure you have successfully built the environment and installed all dependencies for HEIG. To check it, nevigate to the directory and type
```
python heig.py -h
```

# Kernel smoothing
The first step in HEIG is using kernel smoothing to remove noise in images. To replicate the analysis in this step, you will use the 1000 simulated images of the cingulum (cingulate gyrus) under directory `example/input/images/` (all tutorial data can be downloaded here). The total size is 248 MB.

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

Additional flags for kernel smoothing include `--bw-opt` and `--keep`. `--bw-opt` tells HEIG the optimal bandwidth so that HEIG can skip the bandwidth selection procedure and significantly speed up the analysis. For images with any dimension, just specify a single positive number (e.g. `--bw-opt 0.5`), since we assume that the bandwidths for all dimensions are the same. `--keep` speficies IDs of subjects to include in the analysis. Refer to basic options for details.

## Reading the log
The first section is the masthead and the arguments you specified.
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
The next step is using functional PCA to construct low-dimensional representations (LDRs). To replicate the analysis in this step, you will use the raw and smoothed images produced in the previous step, and an additional covariate file under directory `example/input/misc/covar.txt`. The total size is 5 MB.

