
## Dependencies

Running the pRF stimulation methods requires [vistasoft](https://github.com/vistalab/vistasoft), [vistadisp](https://github.com/vistalab/vistadisp), and [Psychtoolbox](http://psychtoolbox.org/)

## Standard retinotopy with checkerboards

Code for displaying the retinotopy stimuli (and setting the parameters) with moving bars and checkerboards is in the [vistadisp repository](https://github.com/vistalab/vistadisp).  The main function is

    ret 

which is stored in Applications2/Retinotopy/standard.

## Retinotopy with different stimuli behind the bars

There is an object_retinotopy directory in vistadisp.  It was written some time ago by RAS, and we aren't sure about its current status.

Rosemary used the code from Kendrick Kay, which can be downloaded from [this site](http://kendrickkay.net/analyzePRF/)