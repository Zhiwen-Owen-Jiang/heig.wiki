Before getting started, make sure you have successfully built the environment and installed all dependencies for HEIG. The current tutoral is compatible with HEIG (v.1.1.0).

To replicate the analysis in this step, you will use the 1000 simulated images of the cingulum (cingulate gyrus) at `input/images/`. The total file size is 248 MB.

## Doing analysis
We run the following command:
```
heig.py \
--read-image \
--out output/images/example \
--threads 4 \
--image-dir input/images/ \
--image-suffix _example_image.nii.gz \
--coord-dir input/images/s1000_example_image.nii.gz \
```
`--read-image` is the main flag for reading images and `--out` specifies the prefix of output. 

`--image-dir` is to specify the directory(s) and flag `--image-suffix` to specify the suffix(s). HEIG supports images in `NIFTI`, `CIFTI2`, and FreeSurfer morphometry data format. Prior to loading into HEIG, all images should be appropriately registered/projected to the same template. Images can be placed under one or more directories. Separate multiple directories by comma, such as `data/image_folder1,data/image_folder2,data/image_folder3`. The naming convention of image file is `<ID><suffix>`. For example, images in this tutorial were named as `sxxxx_example_image.nii.gz`, where `sxxxx` (e.g., s1001) is the ID and `_example_image.nii.gz` is the suffix. If images are from different directories, the suffix must be separated by comma, such as `suffix1,suffix2,suffix3`. Using the flag `--image-dir` to specify the directory(s) and flag `--image-suffix` to specify the suffix(s).

`--coord-dir` is to specify the coordinate file. For `NIFTI` images, it should also be a `NIFTI` image; for `CIFTI2` images, it should be a `GIFTI` image; for FreeSurfer morphometry data, it should be a FreeSurfer surface mesh file.

HEIG also supports images in tabular data. Using `--image-txt` and `--coord-txt` to read images and coordinates, respectively. Refer to Refer to [Basic options and input formats](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Basic-options-and-input-formats) for detailed format.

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
--read-image \
--out output/images/example \
--threads 4 \
--image-dir input/images/ \
--image-suffix _example_image.nii.gz \
--coord-dir input/images/s1000_example_image.nii.gz \
```
The next section prints out the sample size and resolution of images.
```
Using 4 thread(s) in analysis.
Reading NIFTI images.
1000 subjects and 594 voxels (vertices) in the imaging data.
Reading images ...
Done.

Save the images to output/images/example_images.h5

Analysis finished at Mon Sep 16 20:56:30 2024
Total time elapsed: 2.0m:16.840000000000003s
```


