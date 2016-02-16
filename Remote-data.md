For several reasons, including tutorials and unit testing, it is useful to have access to specific data. The size of the MRI data needed for these purposes can be large, making it inappropriate to store them in the git repository.  To address this problem, we use cloud storage.  We retrieve and store the data using a set of Matlab tools in the [Remote Data Toolbox](https://github.com/isetbio/RemoteDataToolbox) for accessing the data.

At the moment, we are using an Amazon machine running an Archiva server to serve the data.  You can [browse the vistasoft data](http://52.32.77.154/#browse~vistasoft/validate.fmri).  Scripts illustrating how to use the Remote Data Toolbox (RDT) are in the [vistasoft/rdt directory](https://github.com/vistalab/vistasoft/tree/master/rdt). We are migrating vistasoft related data to the server using scripts in that directory. 

Data used by Vistasoft and related programs (e.g., AFQ) can be downloaded from the server freely, no permission is required.  You must have permission to upload new data to the server.  Contact Brian if you feel you need permission.

### Initializing the RDT object

To use RDT, create a remote data client object. 

`rd = RdtClient('vistasoft')`

The rd object has a set of methods that interact with the remote data from the Matlab command line.   This section of the wiki provides an overview of the object and how to use it to download data files.

Creating the object with the 'vistasoft' argument populates the fields of the rd object with the appropriate values.  The values are specified in json files stored in the vistasoft/rdt directory.

### Organization of the remote data

### Folders

Archiva uses folders to organize the data.  For example, the files used for vistasoft validation are stored in the repository inside the folder 'validate'.  Files for different types of validation are contained in sub-folders, such as 'validate/fmri'.  

### Artifacts

The data are called 'artifacts'. Often an artifact will consist of a single file.  For example, there is an artifact inside of 'validate/fmri' called 'epi01.nii'.  You can see the directory containing this artifact at this [link.](http://52.32.77.154/repository/vistasoft/validate/fmri/epi01.nii/1/).  When you open the link you will see that in addition to the principal file, the Archiva creates a collection of database files that it uses for validating and searching through the database.  

### Multiple files in an artifact
The RDT typically stores all files with a common base name (but different extensions) together as a single artifact.  Thus, if you have a tif-file and a mat-file with the same name, they will be stored in the same artifact but they will be of two different 'types'.  In this case 'type' of 'tif' and 'mat'.

### Listing the remote data

`artifacts = rd.listArtifacts`

### Data types

### Downloading mat-files

### Downloading other files (e.g., nii.gz)

### Downloading image files

### Downloading json files
