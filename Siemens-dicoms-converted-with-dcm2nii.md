1. If you convert Siemens dcm using dcm2nii, you need to fix the conversion 
you need to input:

    `>> ni = readFileNifti(yourniftiFile)` 

in MATLAB to check whether some parameters have the correct dimensions. In particular `freq_dim`, `phase_dim`,`slice_dim`, `slice_start` and `slice_end`. If values of these items are 0, you need to modify them, which you can refer to in the [nifti standard](http://nifti.nimh.nih.gov/nifti-1/documentation/nifti1fields/nifti1fields_pages/dim_info.html). 

After you change these values, remeber to write back these changes to your nifti files with the command    

    >> writeFileNifti(ni).

2. A preferred way to solve this issue is to try other tools. Some find dinifti and MRIConvert to perform well.