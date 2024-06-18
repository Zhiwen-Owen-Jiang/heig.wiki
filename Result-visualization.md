Before getting started, make sure you have successfully built the environment and installed all dependencies for HEIG. To check it, nevigate to the directory and type
```
python heig.py -h
```
This panel introduces visualization for voxelwise results. To replicate the procedure, you will use files under `example/input/visualization` and code under [visualization_code](https://github.com/Zhiwen-Owen-Jiang/heig/tree/pub/misc/visualization_code). The total file size is 2.7 MB.

## Visualization in VTK
For surface data, we visualize the results in VTK. We run the following command
```
python visualize_vtk.py \
--vtk example/input/visualization/Hipp_L.vtk \
--res example/input/visualization/hipp_left_f1_white_unrel0.05_adhd_overlap_gc.txt \
--col-name image_heri,image_y2_gc \
--out example/output/visualization/hipp_left \
```
`--vtk` specifies the VTK template for the image, which can be generated using many software/packages, such as [FreeSurfer](https://surfer.nmr.mgh.harvard.edu).

`--res` specifies the white space-delimited file with a header line. All HEIG outputs in `.txt` are compatible. Each  row (except for the header line) must represent one vertex. 

`--col-names` specifies the column name(s) to visualize. Multiple column names are separated by comma.

`--out` specifies the prefix of output.

Both columns will be saved in a single VTK file at `example/output/visualization/hipp_left.vtk`. Using [ParaView](https://www.paraview.org), we can easily visualize the vertexwise results. For example:

<img src="https://github.com/Zhiwen-Owen-Jiang/heig/blob/pub/img/example_hipp_left.png" width="400">
<img src="https://github.com/Zhiwen-Owen-Jiang/heig/blob/pub/img/example2_hipp_left.png" width="400">


## Visualization in NIfTI
An alternative visualization format is NIfTI. We run the following command
```
python visualize_nifti.py \
--coord example/input/visualization/coord_FA_SFO.txt \
--mask example/input/visualization/SFO.nii.gz \
--res example/input/visualization/FA_SFO_phase123_white_unrel0.05_heri.txt \
--col-name heri \
--out example/output/visualization/SFO_heri \
```
`--coord` specifies the coordinates of the image. It should be a white space-delimited file without header:
```
67  123 91                                                                                              
67  124 91
67  124 92
67  125 91
67  125 92
67  126 91
67  126 92
```
Alternatively, we can use `--coord-h5` which specifies an image file produced in kernel smoothing ([tutorial](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Kernel-smoothing-and-functional-PCA)). The program will extract coordinates from it.

`--mask` specifies the mask in NIfTI format.

`--res` specifies the white space-delimited file with a header line. All HEIG outputs in `.txt` are compatible. Each  row (except for the header line) must represent one voxel. 

`--col-name` specifies the column name to visualize. Only one column is accepted.

`--out` specifies the prefix of output.

This program uses the nearest neighborhood algorithm to impute missing values in the mask. That is, the voxels with value 1 in the mask but were skipped in the image. To facilitate future use, the program will generate a `.dat` file that stores the nearest neighborhood information. In our case, the file is saved at `example/output/visualization/SFO_heri_nn.dat`. Then the next time if we want to visualize results for the same ROI, we can use the flag `--nn` to specify the `.dat` file (`--nn example/output/visualization/SFO_heri_nn.dat`). The program will skip the procedure looking for the nearest neighborhood for each missing voxel but directly use the information to do imputation.

The result will be saved in NIfTI format at `example/output/visualization/SFO_heri.nii.gz`. We can visualize it by using [BrainNetViewer](https://www.nitrc.org/frs/?group_id=504) or [Mango](https://www.nitrc.org/projects/mango/). For example:

<img src="https://github.com/Zhiwen-Owen-Jiang/heig/blob/pub/img/SFO_heri_S.png" width="400">


