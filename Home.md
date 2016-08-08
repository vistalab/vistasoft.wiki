# Vistasoft
Vistasoft is open-source Magnetic Resonance Imaging (MRI) software written in Matlab. The package was written by a group of scientists who are now at various research facilities around the world. A history with Stanford (Wandell lab) is a common thread linking many of the people who contribute to this repository. 

The tools here also integrate with work from other open-source projects, including SPM, FSL, FreeSurfer, and mrTrix.

We are developing methods to enable people without Matlab licenses to use the algorithms (using modern containers such as docker).  

# Status
Most vistasoft information is presently available at the [Vistalab wiki site](http://vistalab.stanford.edu/wiki). Our intention is to port the information here. Additional - and often more up-to-date information - can be found at other sites. We plan to integrate the information from these various sites into this wiki site over the next few months.

* [Winawer Lab](https://wikis.nyu.edu/pages/viewpage.action?pageId=53865692)
* [Mezer lab](http://elsc.huji.ac.il/mezer/pages/resources)
* [Yeatman lab](http://depts.washington.edu/bdelab/software/)
* [Dumoulin lab](http://www.fss.uu.nl/psn/web/people/personal/dumoulin/Software.html)

# Tools

There are a number of different tools within vistasoft.  These span analyses of anatomical, functional, and diffusion data. Here is a top-level summary of the tools

* [Software overview](https://github.com/vistalab/vistasoft/wiki/Software-overview) - General guidelines and information   
       [Formerly](http://web.stanford.edu/group/vista/cgi-bin/wiki/index.php/Software)
  + [Git methods](Git methods)  - Tips for using GIT
  + Unit testing - Vistasoft unit testing (mrvTest)
  + [Database access via SDM](https://flywheel.io) - Our plans for integration with general databases
  + [Remote Data](Remote data) - Using remote (static) data for unit testing and tutorials
* [Tutorials](tutorials) - Tutorials for tools that are most widely used
* [Anatomy](http://web.stanford.edu/group/vista/cgi-bin/wiki/index.php/Anatomical_Methods)
  + [Segmentation](http://web.stanford.edu/group/vista/cgi-bin/wiki/index.php/ItkGray) - Gray/white segmentation
  + [Alignment](mrAlign) - Aligning various modalities to T1-anatomical
* [Functional MRI](http://web.stanford.edu/group/vista/cgi-bin/wiki/index.php/MrVista)
  + [Visual field maps](http://web.stanford.edu/group/vista/cgi-bin/wiki/index.php/Retinotopy_Tutorial) - Traveling wave
  + [Population receptive fields](pRF methods)
* [Diffusion weighted MRI](http://web.stanford.edu/group/vista/cgi-bin/wiki/index.php/MrDiffusion)
  + [Initialization](https://github.com/vistalab/vistasoft/wiki/DWI-Initialization) - dtiInit, dtiInitParams, ...
  + [Automated Fiber Quantification](https://github.com/yeatmanlab/AFQ/wiki)
  + [Tensor Statistics] (http://web.stanford.edu/group/vista/cgi-bin/wiki/index.php/Tensor_Statistics)
  + [LiFE](LiFE)
  + [Contrack](http://web.stanford.edu/group/vista/cgi-bin/wiki/index.php/ConTrack)
  + [Other Diffusion MRI utilities] (Other Diffusion MRI utilities)
* [Quantitative MR](mrQuant)
  + [mrQ](https://github.com/mezera/mrQ) - Quantitative T1 and PD mapping
* [Visualization](http://web.stanford.edu/group/vista/cgi-bin/wiki/index.php/Visualization)
  + [Mesh](http://web.stanford.edu/group/vista/cgi-bin/wiki/index.php/Software#mrMesh) - interactive cortical surface and overlay visualization
  + [Quench](http://web.stanford.edu/group/vista/cgi-bin/wiki/index.php/QUENCH) - interactive fascicle visualization
  + [DTIQuery](http://web.stanford.edu/group/vista/cgi-bin/wiki/index.php/DTIQUERY) - interactive visualization
  + [Flattening](http://web.stanford.edu/group/vista/cgi-bin/wiki/index.php/Visualization#Creating_a_Flat_view_from_a_mesh) Cortical flattening
* Reproducible research and data management
  + [Project on scientific transparency] (http://post.stanford.edu)
  + [A commercial venture to support reproducible research] (https://flywheel.io/)