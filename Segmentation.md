A standard step is to segment our high resolution anatomical images into different types of tissue.  In particular, we are interested in the grey matter as we wish to restrict our data analysis to where the cortical neurons are, and the gray-white boundary which can be used to create the representation of the cortical surface we use for visualizations.  We use [Freesurfer's](http://surfer.nmr.mgh.harvard.edu/fswiki) automated segmentation procedure to create the labels (and other files).  This is usually pretty good, but additional hand editing can be done using [ITKSnap](http://www.itksnap.org/pmwiki/pmwiki.php).

Information about setting up Freesurfer can be found here:

To start you need the path to your T1 anatomies and to have installed and sourced your Freesurfer distribution.  

An easy way to have Freesurfer ready to go is to add some lines to your resource file.  So for example the .bashrc file in a user's home directory might contain the following lines which define the directory where Freesurfer segmentations end up as well as the location of our Freesurfer code, and then executes a command to setup Freesurfer in your shell.  In some situations you can log in and the resource file will not execute, you can always get it to run using the source command (eg source .bashrc).  

    export SUBJECTS_DIR=/biac2/kgs/3Danat/FreesurferSegmentations > /dev/null
    export FREESURFER_HOME=/white/local/freesurfer/v5.1.0 > /dev/null
    source $FREESURFER_HOME/SetUpFreeSurfer.sh > /dev/null

`
 
   rdt = RdtClient('isetbio');
   rdt.crp('/resources/data/istim');

`
% Print out the files in this directory
rdt.listArtifacts('type', 'mat','print',true);



Script that will call freesurfer command and convert the ribbon file into a nifti class file</a></li><li><a href="#2">modify here define things and run freesurfer % path T1 - make sure acpc'd aligned!</a></li></ul></div><h2>script that will call freesurfer command and %% convert the ribbon file into a nifti class file<a name="1"></a></h2><pre class="codeinput">clear <span class="string">all</span>; close <span class="string">all</span>; clc
</pre><h2>modify here<a name="2"></a></h2><pre class="codeinput"><span class="comment">% last name of the subject % assumes that is a directory in the shared anatomy directory of this name</span>
<span class="comment">% assumes that we want the freesurfer ouputs to be in a directory of this name</span>

lastName = <span class="string">'Maya'</span>;
</pre><h2>define things and run freesurfer % path T1 - make sure acpc'd aligned!<a name="3"></a></h2><pre class="codeinput">pathT1 = fullfile(<span class="string">'/biac4/wandell/data/anatomy'</span>, lastName, <span class="string">'t1.nii.gz'</span>);

<span class="comment">% directory name for freesurfer outputs % at the moment, not sure if it accepts full path name % TODO: look into this later, and just specify directory name dirNameFreesurfer = lastName;</span>

<span class="comment">% recon-all -i -subjid -all % is the folder name</span>

<span class="comment">% subject's anatomy directory</span>

dirAnat = fileparts(pathT1);

<span class="comment">% what and where we want the class file to be saved (with extension)</span>

outputClassNii = fullfile(dirAnat, <span class="string">'t1_class_pretouchup.nii.gz'</span>);

<span class="comment">% where freesurfer will automatically store segmentations</span>

dirFS = <span class="string">'/biac4/wandell/data/reading_prf/anatomy/'</span>; dirFSsubject = fullfile(dirFS, dirNameFreesurfer);

<span class="comment">% input ribbon file</span>

inputRibbonFile = fullfile(dirFSsubject, <span class="string">'mri'</span>,<span class="string">'ribbon.mgz'</span>);

<span class="comment">% run freesurfer</span>

eval([<span class="string">'! recon-all -i '</span> pathT1 <span class="string">' -subjid '</span> dirNameFreesurfer <span class="string">' -all'</span>])

<span class="comment">% fs_ribbon2itk(, , [], ) fs_ribbon2itk(inputRibbonFile, outputClassNii, [], pathT1, [])</span>
</pre><pre class="codeoutput">Undefined function or variable 'dirNameFreesurfer'.

Error in s_fsseg2mrVista (line 30)
dirFS = '/biac4/wandell/data/reading_prf/anatomy/'; dirFSsubject = fullfile(dirFS, dirNameFreesurfer);
</pre><p class="footer"><br><a href="http://www.mathworks.com/products/matlab/">Published with MATLAB&reg; R2012b</a><br></p></div><!--
##### SOURCE BEGIN #####
%% script that will call freesurfer command and %% convert the ribbon file into a nifti class file

clear all; close all; clc

%% modify here

% last name of the subject % assumes that is a directory in the shared anatomy directory of this name 
% assumes that we want the freesurfer ouputs to be in a directory of this name 

lastName = 'Maya';

%% define things and run freesurfer % path T1 - make sure acpc'd aligned! 

pathT1 = fullfile('/biac4/wandell/data/anatomy', lastName, 't1.nii.gz');

% directory name for freesurfer outputs % at the moment, not sure if it accepts full path name % TODO: look into this later, and just specify directory name dirNameFreesurfer = lastName;

% recon-all -i -subjid -all % is the folder name

% subject's anatomy directory 

dirAnat = fileparts(pathT1);

% what and where we want the class file to be saved (with extension) 

outputClassNii = fullfile(dirAnat, 't1_class_pretouchup.nii.gz');

% where freesurfer will automatically store segmentations 

dirFS = '/biac4/wandell/data/reading_prf/anatomy/'; dirFSsubject = fullfile(dirFS, dirNameFreesurfer);

% input ribbon file 

inputRibbonFile = fullfile(dirFSsubject, 'mri','ribbon.mgz');

% run freesurfer 

eval(['! recon-all -i ' pathT1 ' -subjid ' dirNameFreesurfer ' -all'])

% fs_ribbon2itk(, , [], ) fs_ribbon2itk(inputRibbonFile, outputClassNii, [], pathT1, [])
##### SOURCE END #####
--></body></html>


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



The autosegmentation is relatively straightforward as all the steps are bundled together in a single function. The only tricky part is making sure the paths are correct.
(1) Check Freesurfer directory

Open a terminal window and check where the freesurfer files will wind up. All the freesurfer files should go to /Volumes/server/Freesurfer_subjects.
mesaverde:~ winawerlab$ echo $SUBJECTS_DIR
/Volumes/server/Freesurfer_subjects
(2) Find T1 raw files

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

