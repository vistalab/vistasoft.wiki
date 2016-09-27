This page describes how to align a T1-weighted anatomical volume into AC-PC space, providing a common orientation for visualizing the brain. AC (anterior commissure) and PC (posterior commissure) are 2 anatomical landmarks in the brain. For a brain that has been AC-PC aligned, the AC and PC are in the same axial plane.

http://web.stanford.edu/group/vista/cgi-bin/wiki/index.php/Anatomical-Processing

The mrAnatAverageAcPcNifti function is used to perform this step. This function:
(a) Aligns the T1-weighted scans to the first scan (if more than 1 T1-weighted scan is provided)
(b) Reslices each scan to 1mm isotropic voxels
(c) Averages the scans
(d) Saves out the averaged resliced acpc'd nifti file.

A GUI will launch for you to select the landmarks.

<<<<<<< HEAD

=======
>>>>>>> origin/master
![](images/acpcalign/acpcaligngui.png)

In the GUI:
- Place cursor on the AC > Click "Set AC"

![](images/acpcalign/acCrosshairs.png)


insert ac image here
- Place cursor on the PC > Click "Set PC"

insert pc image here
- Place cursor on the mid-sagittal slice
 (making sure to choose a superior point on the sagittal slice, this helps the algorithm)

 insert midsag choic image here

  > Click "Set MidSag"
- Click "Finish"



**Example:**

     mrAnatAverageAcPcNifti(fileNameList, outFileName)

where `fileNameList` is a cell array of T1w volumes and `outFileName` is something like 't1.nii.gz'.
