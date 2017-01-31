Freesurfer is an open source software suite for processing and analyzing human brain MRI images: https://surfer.nmr.mgh.harvard.edu/

For a structural MRI scan, Freesurfer can:
* perform skull stripping
* segment gray matter from white matter
* label cortical and subcortical structures

This functionality is a gear on [Flywheel](https://flywheel.io/). 

# Freesurfer download and installation
Follow instructions on the [Freesurfer wiki] (https://surfer.nmr.mgh.harvard.edu/fswiki)

# Freesurfer integration with vistasoft
To check if Freesurfer was downloaded successfully, open Matlab and type the following in the command window:
<br>
`getenv('FREESURFER_HOME')` <br>
`getenv('SUBJECTS_DIR')`
<br>

If Freesurfer installation was successful, these Matlab calls should return paths, not empty vectors: <br>
`/Applications/freesurfer` <br>
`/Volumes/server/Freesurfer_subjects`
<br>