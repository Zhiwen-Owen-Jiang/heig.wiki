Before getting started, make sure you have successfully built the environment and installed all dependencies for HEIG. To check it, nevigate to the directory and type
```
python heig.py -h
```
This tutorial will compute voxel-level GWAS results. To replicate the analysis, you will use the preprocessed LDR GWAS summary statistics of the superior fronto-occipital fasciculus (refer to [Preprocessing GWAS summary statistics](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Preprocessing-GWAS-summary-statistics) for details) at `example/output/sumstats/FA_SFO_phase123_white_unrel0.05.*`, as well as the functional bases at `example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy` and the inner product of projected LDRs at `example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy`. The total file size is 140 MB.

## Scenario 1: screening the whole genome for all voxels
The first typical scenario of voxel-level GWAS is to capture all the significant variants across all voxels. We run the following command:
```
heig.py \
--voxel-gwas  \
--out example/output/voxelgwas/FA_SFO_phase123_white_unrel0.05_all_voxels_whole_genome \
--n-ldrs 19 \
--ldr-sumstats example/output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--bases example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy \
--inner-ldr example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy \
--sig-thresh 5.450185e-09 \
```
`--voxel-gwas` is the main flag for voxel-level GWAS and `--out` specifies the prefix of output.

`--n-ldrs` specifies the number of LDRs included in the analysis. Since only the summary statistics for the top 19 LDRs are available, we set it as `19`.

`--ldr-sumstats` specifies the prefix of processed LDR GWAS summary statistics; `--bases` specifies the bases estimated in functional PCA; `--inner-ldr` specifies the inner product of projected LDRs. Refer to [Kernel smoothing and functional PCA](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Kernel-smoothing-and-functional-PCA) for details.

`--sig-thresh` specifies the significance threshold, which can either be a decimal `0.000000005450185` or in scientific notation `5.450185e-09`. This flag is required for this scenario as storing all voxel-level GWAS results are impossible for most cases.

The log file is self-contained.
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
--voxel-gwas  \
--out example/output/voxelgwas/FA_SFO_phase123_white_unrel0.05_all_voxels_whole_genome \
--n-ldrs 19 \
--ldr-sumstats example/output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--bases example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy \
--inner-ldr example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy \
--sig-thresh 5.450185e-09 \

Read inner product of LDRs from example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy
39 bases read from example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy
432153 SNPs read from LDR summary statistics example/output/sumstats/FA_SFO_phase123_white_unrel0.05            
Keep the top 19 components.

Analyzing all SNPs.
Recovering voxel-level GWAS results ...
Save the output to example/output/voxelgwas/FA_SFO_phase123_white_unrel0.05_all_voxels_whole_genome.txt

Analysis finished at Wed Apr 24 17:04:41 2024
Total time elapsed: 9.01s
```
We show a snapshot of the output 
```
INDEX   CHR POS SNP A1  A2  N   BETA    SE  Z   P                                                                  
1   2   203708307   rs934287    A   G   33295   2.88801e-03 3.92772e-04 7.35289e+00 1.93966e-13
1   2   203745885   rs6725887   C   T   33272   3.58623e-03 4.57850e-04 7.83275e+00 4.77309e-15
1   2   203765756   rs35212307  C   T   33263   3.57065e-03 4.57733e-04 7.80072e+00 6.15559e-15
1   2   203880992   rs2351524   T   C   33305   3.67208e-03 4.58297e-04 8.01243e+00 1.12459e-15
2   2   203708307   rs934287    A   G   33295   2.86511e-03 4.05337e-04 7.06845e+00 1.56672e-12
2   2   203745885   rs6725887   C   T   33272   3.59747e-03 4.72493e-04 7.61382e+00 2.66119e-14
2   2   203765756   rs35212307  C   T   33263   3.57359e-03 4.72373e-04 7.56519e+00 3.87311e-14
```
where `INDEX` is the one-based index of voxel. Only associations passed the significance threshold are saved. The file size is 31 KB.

## Scenario 2: recovering whole-genome associations for a single voxel.
We may be interested in whole-genome associations for voxels in a small region. We run the following command:
```
heig.py \
--voxel-gwas  \
--out example/output/voxelgwas/FA_SFO_phase123_white_unrel0.05_whole_genome \
--n-ldrs 19 \
--ldr-sumstats example/output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--bases example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy \
--inner-ldr example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy \
--voxel 6 \
```
The only differences from scenario 1 are that we used the flag `--voxel` to specify the one-based voxel index and we removed `--sig-thresh`. But you can still specify any threshold if you wish.

The log file is self-contained.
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
--voxel-gwas  \
--out example/output/voxelgwas/FA_SFO_phase123_white_unrel0.05_whole_genome \
--n-ldrs 19 \
--ldr-sumstats example/output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--bases example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy \
--inner-ldr example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy \
--voxel 6 \

Read inner product of LDRs from example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy
39 bases read from example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy
432153 SNPs read from LDR summary statistics example/output/sumstats/FA_SFO_phase123_white_unrel0.05            
Keep the top 19 components.

Keep the voxel 6.
Analyzing all SNPs.
Recovering voxel-level GWAS results ...
Save the output to example/output/voxelgwas/FA_SFO_phase123_white_unrel0.05_whole_genome_voxel6.txt

Analysis finished at Wed Apr 24 17:07:00 2024
Total time elapsed: 6.63s
```
We show a snapshot of the output 
```
INDEX   CHR POS SNP A1  A2  N   BETA    SE  Z   P
6   1   761147  rs3115850   T   C   31844   9.18256e-04 4.88055e-04 1.88146e+00 5.99094e-02
6   1   801536  rs79373928  G   T   33327   1.35991e-03 1.36829e-03 9.93873e-01 3.20284e-01
6   1   835499  rs4422948   G   A   32711   -6.62967e-05    3.87209e-04 -1.71217e-01    8.64053e-01
6   1   838555  rs4970383   A   C   33265   6.57312e-05 3.81634e-04 1.72236e-01 8.63252e-01
6   1   840753  rs4970382   C   T   33285   9.16485e-05 3.35096e-04 2.73499e-01 7.84469e-01
6   1   849998  rs13303222  A   G   33271   7.58082e-05 4.26413e-04 1.77781e-01 8.58895e-01
6   1   850780  rs6657440   C   T   33282   1.38952e-04 3.35804e-04 4.13788e-01 6.79029e-01
```
The file size is 35 MB.

## Scenario 3: Generating an atlas of associations for a few SNPs across all voxels.
The last common scenario is generating an atlas of associations for a few SNPs. We use the following command:
```
heig.py \
--voxel-gwas  \
--out example/output/voxelgwas/FA_SFO_phase123_white_unrel0.05 \
--n-ldrs 19 \
--ldr-sumstats example/output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--bases example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy \
--inner-ldr example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy \
--range 13:81000000,13:82000000 \
```
In this case, we used the flag `--range` to specify a segment of chromosome, which means from position `81000000` to `82000000` on the `chromosome 13`. All SNPs included in the segment were analyzed. Note that the start chromosome and end chromosome must be the same. Alternatively, we can use flag `--extract` to specify a list of SNPs by rsID. Refer to [Basic options and input formats](https://github.com/Zhiwen-Owen-Jiang/heig/wiki/Basic-options-and-input-formats) for details.

The log file is self-contained.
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
--voxel-gwas  \
--out example/output/voxelgwas/FA_SFO_phase123_white_unrel0.05 \
--n-ldrs 19 \
--ldr-sumstats example/output/sumstats/FA_SFO_phase123_white_unrel0.05 \
--bases example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy \
--inner-ldr example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy \
--range 13:81000000,13:82000000 \

Read inner product of LDRs from example/input/misc/FA_SFO_phase123_white_unrel0.05_proj_innerldr_top39.npy
39 bases read from example/input/misc/FA_SFO_phase123_white_unrel0.05_bases_top39.npy
432153 SNPs read from LDR summary statistics example/output/sumstats/FA_SFO_phase123_white_unrel0.05            
Keep the top 19 components.

Keep SNPs on chromosome 13 from 81000000 to 82000000.
Recovering voxel-level GWAS results ...
Save the output to example/output/voxelgwas/FA_SFO_phase123_white_unrel0.05_chr13_start81000000_end82000000.txt

Analysis finished at Wed Apr 24 17:08:22 2024
Total time elapsed: 1.77s
```
We show a snapshot of the output 
```
INDEX   CHR POS SNP A1  A2  N   BETA    SE  Z   P                                                                  
1   13  81011715    rs521011    G   A   32934   2.34583e-04 3.09910e-04 7.56938e-01 4.49087e-01
1   13  81017946    rs73228611  A   G   33231   -2.70081e-05    3.98076e-04 -6.78465e-02    9.45908e-01
1   13  81019687    rs12866803  A   C   33318   -5.23985e-04    6.48727e-04 -8.07714e-01    4.19255e-01
1   13  81036394    rs73228619  G   A   33270   1.50568e-04 7.73485e-04 1.94662e-01 8.45658e-01
1   13  81036784    rs9574655   A   G   33215   6.31266e-05 3.08408e-04 2.04685e-01 8.37818e-01
1   13  81039096    rs118180670 G   A   33244   -1.68602e-03    9.71943e-04 -1.73469e+00    8.27949e-02
1   13  81040240    rs12584846  G   A   33249   -5.00538e-04    3.17764e-04 -1.57519e+00    1.15213e-01
1   13  81055496    rs78941728  T   G   33294   3.87001e-03 1.18069e-03 3.27776e+00 1.04633e-03
```
The file size is 1.5 MB.