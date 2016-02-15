# Remote data

Both tutorials and unit testing require access to specific data sets.  Often the size of the data make it inappropriate for storing in git.  Hence, we are using the cloud to store the data and we are using the [Remote Data Toolbox](https://github.com/isetbio/RemoteDataToolbox) for accessing the data.

The MR data for testing and tutorials are stored on an open server - no permission is required to read the data or download it.  

The server is an Amazon machine running an Archiva server.  You can [browse the vistasoft data](http://52.32.77.154/#browse~vistasoft/validate.fmri).  We are migrating the data to the Archiva server using the rdtPublish<>.m scripts in the rdt sub-directory. You must have permission to upload new data to the server.  Contact Brian if you feel you need permission.

# Using the RDT

Scripts showing how to use the Remote Data Toolbox (RDT) are in the vistasoft/rdt directory. 

The basic principle of the RDT is this.  You create a remote data client object. This object includes a set of methods that let you interact with the remote data from the Matlab command line.   This section of the wiki provides an overview of the object and how to use it to download data files.

## Initializing the RDT object

You create an rd object for the vistasoft section of the repository with the command

`rd = RdtClient('vistasoft')`

Creating the object this way populates the fields of the rd object with the appropriate values.

## Organization of the remote data

### Folders

Archiva uses folders to organize the data.  For example, the files used for vistasoft validation are stored in the repository inside the folder 'validate'.  Files for different types of validation are contained in sub-folders, such as 'validate/fmri'.  

### Artifacts

The data are called 'artifacts'. Often an artifact will consist of a single file.  For example, there is an artifact inside of 'validate/fmri' called 'epi01.nii'.  You can see the directory containing this artifact at this [link.](http://52.32.77.154/repository/vistasoft/validate/fmri/epi01.nii/1/).  When you open the link you will see that in addition to the principal file, the Archiva creates a collection of database files that it uses for validating and searching through the database.  

### Multiple files in an artifact
The RDT typically stores all files with a common base name (but different extensions) together as a single artifact.  Thus, if you have a tif-file and a mat-file with the same name, they will be stored in the same artifact but they will be of two different 'types'.  In this case 'type' of 'tif' and 'mat'.

## Listing the remote data

`artifacts = rd.listArtifacts`

## Data types

### Downloading mat-files

### Downloading other files (e.g., nii.gz)

### Downloading image files

### Downloading json files

