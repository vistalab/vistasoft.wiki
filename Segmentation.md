A standard step is to segment our high resolution anatomical images into different types of tissue.  In particular, we are interested in the grey matter as we wish to restrict our data analysis to where the cortical neurons are, and the gray-white boundary which can be used to create the representation of the cortical surface we use for visualizations.  We use [Freesurfer's](http://surfer.nmr.mgh.harvard.edu/fswiki) automated segmentation procedure to create the labels (and other files).  This is usually pretty good, but additional hand editing can be done using [ITKSnap](http://www.itksnap.org/pmwiki/pmwiki.php).

To start you need the path to your T1 anatomies and to have sourced your Freesurfer distribution.  Information about setting up Freesurfer can be found here:



Instructions from segmenting anatomical images. First, use the Freesurfer reconstruction to register anatomies and label white and gray matter. If needed, edit resulting segmentation with ITK Snap. Finally, install the segmentation in mrVista to allow opening a gray view.

    Freesurfer autosegmentation: register multiple anatomies to one another, strip the skull, segment white and gray matter, and label different regions. Depending on the brain resolution and number of anatomies, the autosegmentation takes anywhere from a few hours to a full day. You then need to convert the files to t1_class.nii.gz files.
    (optional) Manually editing segmentation: in case of major errors, using ITK Snap to edit the automatic segmentation can be useful
    Install segmentation: Connect the files to mrVista, which allows for opening the Gray view and building 3D meshes, where the bulk of visualizations occur. Installing the segmentation can be done via script or GUI.

Freesurfer is used to register multiple T1 anatomies (at NYU CBI, MPRAGEs) and then segmented.

    Set up environment
    Run auto-segmentation
        (1) Check Freesurfer directory
        (2) Find T1 raw files
        (3) Run it!
    Create nifti files
        (1) Open Matlab from terminal
        (2) Set up
        (3) Convert T1 from .mgz to .nii.gz (compressed nifti)
        (4) Convert ribbon from .mgz to nifti class file
    Check segmentation in itkSnap
        (1) Open t1 and segmentation in itkSnap
        (2) Inspect each hemisphere 
        (3) Consider manually editing mesh
    Using a defaced MRI

Set up environment

Instructions for downloading and installing freesurfer can be found on the New Computer Setup page. If you environment is not set up correctly, Freesurfer will crash or you will lose your files somewhere. Freesurfer will also crash if you don't have the correct license file.
Run auto-segmentation

The autosegmentation is relatively straightforward as all the steps are bundled together in a single function. The only tricky part is making sure the paths are correct.
(1) Check Freesurfer directory

Open a terminal window and check where the freesurfer files will wind up. All the freesurfer files should go to /Volumes/server/Freesurfer_subjects.
mesaverde:~ winawerlab$ echo $SUBJECTS_DIR
/Volumes/server/Freesurfer_subjects
(2) Find T1 raw files

There should be one or more T1 files in the subject's anatomy directory, named something like "sf_16_t1mprage.nii." You will want to get the absolute path to each T1 anatomy, which will look something like "/Volumes/server/Projects/Anatomy/wl_subjXXX/raw/YY+t1mprage/sf+YY+t1mprage.nii". Or for example:
#First T1
/Volumes/server/Projects/Anatomy/wl_subj007/raw/16+t1mprage/sf+16+t1mprage.nii
 
#Second T1
/Volumes/server/Projects/Anatomy/wl_subj007/raw/18+t1mprage/sf+18+t1mprage.nii
(3) Run it!

In the terminal window, start the freesurfer autosegmentation.
recon-all -i path_to_T1 -subjid wl_subjXX -all

If there are multiple T1s, add another -i and list the path. For example, for an example subject with two T1s, we would call:
recon-all -i /Volumes/server/Projects/Anatomy/wl_subj007/raw/16+t1mprage/sf+16+t1mprage.nii -i /Volumes/server/Projects/Anatomy/wl_subj007/raw/18+t1mprage/sf+18+t1mprage.nii -subjid wl_subj007 -all

The terminal window will start spitting stuff out. Periodically check on it in case it crashed. The process can take up to 24 hours depending on number of T1s and resolution.
Create nifti files

The Freesurfer algorithm creates a number of files which will be located in /Volumes/server/Freesurfer_subjects/wl_subjXXX. The only two that we want are in the mri directory: T1.mgz and ribbon.mgz. The first is the registered T1 anatomy, and the second is the segmentation file. These files need to be converted into nifti format, and the segmentation file needs to be converted in an ITK Gray classification file. A matlab script that automatically does these two steps is located in /Projects/Anatomy/Code.
(1) Open Matlab from terminal

 Converting the files uses Freesurfer functions and as such requires opening Matlab from terminal so that it will have access to Freesurfer.
#In terminal
/Applications/MATLAB8.0.app/bin/matlab
(2) Set up

Move the subject's freesurfer directory to Projects/Anatomy/FreesurferSubjects. You don't really have to do this, but if you do, then you can just automatically run the anatF2Nii.m function in the code directory without changing anything except the subject number. Set paths and create directories if needed.

 
cd /Volumes/server/Projects/Anatomy;
 
% Check if already a subject directory. If not, create one.
if ~exist('subjid', 'dir')
    mkdir('subjid');
end

 
(3) Convert T1 from .mgz to .nii.gz (compressed nifti)

Create T1 nifti with registered anatomies.
% Path to T1.mgz file created by FreeSurfer
T1.mgz = sprintf('FreesurferSubjects/wl_subj%03d/mri/T1.mgz', subj);
 
% Path to t1.nii.gz to be output by conversion
T1.nii = sprintf('wl_subj%03d/nifti/t1.nii.gz', subj);
 
% do it
str = sprintf('mri_convert --resample_type nearest -i %s -o %s', T1.mgz, T1.nii);
system(str)

Check readout from system(str) to make sure conversion for successful.
(4) Convert ribbon from .mgz to nifti class file

Create T1 class nifti with anatomical labels
% Convert the ribbon from .mgz to a nifti class file
subjID      = sprintf('FreesurferSubjects/wl_subj%03d/mri/ribbon.mgz', subj);
outfile     = sprintf('wl_subj%03d/nifti/t1_class.nii.gz', subj);
fillWithCSF = true;
alignTo     = T1.nii;
resample_type = [];
 
fs_ribbon2itk(subjID, outfile, fillWithCSF, alignTo, resample_type)
Check segmentation in itkSnap
(1) Open t1 and segmentation in itkSnap

    Open the itkSnap app from the finder window
    In the window that pops up, select "Open Image" and then select the t1.nii.gz file you just created. Click "Next" and then "Finish."
        This will open the itkSnap GUI, made up of four windows: three showing the axial, coronal, and sagittal views, and one showing a 3d mesh
    Load the segmentation (class) file: Segmentation --> Open Segmentation. Select the t1_class.nii.gz file you just created

(2) Inspect each hemisphere 

    First, turn off all the labels except the gray and white matter labels from the hemisphere you are inspecting
        In the toolbox on the left, select the "Label Inspector", which looks like a weird polygon.
        Below, open the Label Editor
        Select labels to turn off, and then check "hide label"
    Scroll through the slices in each of the three windows using either the arrow keys or the mouse wheel. Check that the white matter label generally only covers the white matter, and that the gray matter is of reasonable thickness (couple mm).


    Check the 3D mesh. In the 3D window (bottom left), click 'update' to see the 3D mesh. 
        Annoyingly, sometimes the labels that you turned off show up here. If that's the case, open the label editor and set the unwanted labels' opacity to 0.
        Inspect mesh for holes, strange protrusions, and areas where white matter pokes through the gray matter

(3) Consider manually editing mesh

The autosegmentation is frequently used as is. Sometimes, however, it makes mistakes particularly around the occipital pole. You may wish to manually edit the segmentation; this process is time consuming and painful. Instructions and guidelines can be found here.


%% script that will call freesurfer command and
%% convert the ribbon file into a nifti class file

clear all; close all; clc

%% modify here

% last name of the subject
% assumes that is a directory in the shared anatomy directory of this name
% assumes that we want the freesurfer ouputs to be in a directory of this name
lastName = 'Maya';


%% define things and run freesurfer
% path T1 - make sure acpc'd aligned!
pathT1 = fullfile('/biac4/wandell/data/anatomy', lastName, 't1.nii.gz');

% directory name for freesurfer outputs
% at the moment, not sure if it accepts full path name
% TODO: look into this later, and just specify directory name
dirNameFreesurfer = lastName;

% recon-all -i <PATH_TO_YOUR_T1_NIFTI_FILE> -subjid <SUBJECT_ID> -all
% <SUBJECT_ID> is the folder name

% subject's anatomy directory
dirAnat         = fileparts(pathT1);

% what and where we want the class file to be saved (with extension)
outputClassNii  = fullfile(dirAnat, 't1_class_pretouchup.nii.gz');

% where freesurfer will automatically store segmentations
dirFS           = '/biac4/wandell/data/reading_prf/anatomy/';
dirFSsubject    = fullfile(dirFS, dirNameFreesurfer);

% input ribbon file
inputRibbonFile = fullfile(dirFSsubject, 'mri','ribbon.mgz');

% run freesurfer
eval(['! recon-all -i ' pathT1 ' -subjid ' dirNameFreesurfer ' -all'])

% fs_ribbon2itk(<subjid>, <outfile>, [], <PATH_TO_YOUR_T1_NIFTI_FILE>)
fs_ribbon2itk(inputRibbonFile, outputClassNii, [], pathT1, [])