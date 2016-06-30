The documentation of mrTrix tractography is here: [version 2](http://jdtournier.github.io/mrtrix-0.2/), [version 3](https://github.com/MRtrix3/mrtrix3).

These notes here refer to **version 2**. Notes for version 3 will follow. 

mrTrix provides three different tractography algorithms (DT_STREAM, SD_STREAM, and SD_PROB). DT stands for diffusion tensor, SD stands for spherical deconvolution, STREAM means the algorithm is deterministic, PROB means the algorithm is probabilistic. 

We specify several parameters when running mrTrix tractography. 

**-seed** and **-mask**. Identify the seed voxels and the white-matter mask, respectively. For running whole-brain tractography, we typically use white-matter regions defined by the Freesurfer segmentation procedure as both the seed and the mask. The white matter mask can be defined in a nifti (.nii.gz) in a binary format (1: white matter: 0, other). To convert from nifti into .mif (the format the mrtrix uses), we can use the command (mrconvert or mrtrix_mrconvert in MATLAB).

-curvature

-num