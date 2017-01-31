# Installing Vistasoft

The Vistasoft git repository has several dependencies which are not part of the repository. The easiest way to install both vistasoft and the dependencies is by using the [ToolboxToolbox](https://github.com/ToolboxHub/ToolboxToolbox). If you do not already have the [ToolboxToolbox](https://github.com/ToolboxHub/ToolboxToolbox), following these instructions:

* [Install the toolbox toolbox](https://github.com/ToolboxHub/ToolboxToolbox#installation)

* Test that the toolbox toolbox is installed properly by following instructions in the [README](https://github.com/ToolboxHub/ToolboxToolbox#installation) (through  `tbUse('sample-repo');`)

* Add vistasoft to your Matlab path with the command `tbUse('vistasoft');`. The first time you call this, it will download vistasoft and other dependent repositories. If it is not the first time you call it, it will check that the toolboxes are up to date, and then add the paths in Matlab.

* Test that vistasoft was installed properly. For example, try a test function such as `test_mrInit();`. If this runs without error, then you will have succeeded. You will also see that a directory called Your/Matlab/home/toolboxes/vistasoft/local/mrBOLD_01 was added by the test function.

* The [[Freesurfer]] dependency is NOT handled by the toolbox toolbox. Freesurfer is a large program, and while free, it requires a license. Several vistasoft functions assume you have freesurfer. We recommend that you install freesurfer, and make sure that the Freesurfer paths are available to Matlab. 

* You can also watch the first and second tutorial found [HERE](http://psych.nyu.edu/winawerlab/Vistasoft%20Code%20Review/index.htm) Note: There is some discrepancy between the instructions above and the video tutorials (e.g. Instead of installing toolbox toolbox, the tutorial shows how to directly install Vistasoft). However, the sequence of steps is very similar and will help you on getting started!
