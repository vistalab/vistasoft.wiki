# An end-to-end sequence of tutorials on an example data set
These tutorials download (a) a freesurfer directory, and (b) a sample data set. The freesurfer directory will be copied to your local freesurfer subjects directory. The sample data set will be placed in your vistasoft/local directory. The sameple data set contains a fully processed mrVista session, including the mrSESSION file, pre-processed data, meshes and class files, pRF model solutions, and so on. The tutorials below show, step-by-step, how this fully processed session is created. 

### Volume anatomy, classification file, and meshes
These tutorials require that you have freesurfer paths available in Matlab. They generate the volume anatomy, class file, meshes, and ROIs, starting from a sample freesurfer directory, which is downloaded in the first tutorial. To run one of the tutorials just type the name at the Matlab command prompt.  This assumes you have vistasoft on your path.

* [t_initAnatomyFromFreesurfer](https://github.com/vistalab/vistasoft/blob/master/tutorials/anatomy/anatomy/t_initAnatomyFromFreesurfer.m)
* [t_meshFromFreesurfer](https://github.com/vistalab/vistasoft/blob/master/tutorials/mesh/t_meshFromFreesurfer.m)

### MRVISTA Initialization and preprocessing
These tutorials initialize a vistasession from raw MRI files, and then preprocess the data.
* [t_initVistaSession](https://github.com/vistalab/vistasoft/blob/master/tutorials/bold/session/t_initVistaSession.m)
* [t_alignInplaneToVolume](https://github.com/vistalab/vistasoft/blob/master/tutorials/bold/session/t_alignInplaneToVolume.m)
* [t_installSegmentation](https://github.com/vistalab/vistasoft/blob/master/tutorials/bold/session/t_installSegmentation.m)
* [t_sliceTiming](https://github.com/vistalab/vistasoft/blob/master/tutorials/bold/timeseries/t_sliceTiming.m)
* [t_motionCorrection](https://github.com/vistalab/vistasoft/blob/master/tutorials/bold/timeseries/t_motionCorrection.m)
* [t_averageTSeries](https://github.com/vistalab/vistasoft/blob/master/tutorials/bold/timeseries/t_averageTSeries.m)

### Atlases, ROIs, and Population Receptive field modeling
These tutorials set up and solve pRF models.
* [t_atlasAndTemplates](https://github.com/vistalab/vistasoft/blob/master/tutorials/anatomy/anatomy/t_atlasAndTemplates.m)
* [t_pRF](https://github.com/vistalab/vistasoft/blob/master/tutorials/bold/statistical/t_pRF.m)
* [t_pRFInplane](https://github.com/vistalab/vistasoft/blob/master/tutorials/bold/statistical/t_pRFInplane.m) (In development; Currently produces an error)
* [t_ROIAnalysis](https://github.com/vistalab/vistasoft/blob/master/tutorials/bold/statistical/t_ROIAnalysis.m)
### TODOs
* Tutorial to predict responses from pRF model for a different stimulus
* Publish tutorials by code
* Error in t_pRFInplane
* Visualization tutorials based on results of pRF models