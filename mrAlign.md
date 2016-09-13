</p><p><strong class="selflink">rxAlign</strong> is a script that calls the <a href="/group/vista/cgi-bin/wiki/index.php/MrRx" title="MrRx">mrRx</a> tool to align inplane anatomicals to a volume. Before doing this it is always worth verifying that your inplanes and your functional images have the same prescription.     This can be done by looking at the mean maps for each run on the inplanes in mrVista.  
</p>
<table id="toc" class="toc"><tr><td><div id="toctitle"><h2>Contents</h2></div>
<ul>
<li class="toclevel-1 tocsection-1"><a href="#Getting_started"><span class="tocnumber">1</span> <span class="toctext">Getting started</span></a></li>
<li class="toclevel-1 tocsection-2"><a href="#Background_about_mrRx"><span class="tocnumber">2</span> <span class="toctext">Background about mrRx</span></a>
<ul>
<li class="toclevel-2 tocsection-3"><a href="#The_math_part"><span class="tocnumber">2.1</span> <span class="toctext">The math part</span></a></li>
</ul>
</li>
<li class="toclevel-1 tocsection-4"><a href="#Calling_mrAlignMI_alignment_from_mrRx"><span class="tocnumber">3</span> <span class="toctext">Calling mrAlignMI alignment from mrRx</span></a></li>
<li class="toclevel-1 tocsection-5"><a href="#rxAlign_Walkthrough"><span class="tocnumber">4</span> <span class="toctext">rxAlign Walkthrough</span></a></li>
<li class="toclevel-1 tocsection-6"><a href="#User_tips_on_achieving_a_good_Inplane-.3EVolume_alignment"><span class="tocnumber">5</span> <span class="toctext">User tips on achieving a good Inplane-&gt;Volume alignment</span></a>
<ul>
<li class="toclevel-2 tocsection-7"><a href="#Before_you_start_your_own_alignments"><span class="tocnumber">5.1</span> <span class="toctext">Before you start your own alignments</span></a>
<ul>
<li class="toclevel-3 tocsection-8"><a href="#mrRx_sliders"><span class="tocnumber">5.1.1</span> <span class="toctext">mrRx sliders</span></a></li>
<li class="toclevel-3 tocsection-9"><a href="#Training_your_eye_to_.22see.22_a_good_alignment"><span class="tocnumber">5.1.2</span> <span class="toctext">Training your eye to "see" a good alignment</span></a></li>
<li class="toclevel-3 tocsection-10"><a href="#Alignment_Settings"><span class="tocnumber">5.1.3</span> <span class="toctext">Alignment Settings</span></a></li>
</ul>
</li>
<li class="toclevel-2 tocsection-11"><a href="#Initial_coarse_alignment"><span class="tocnumber">5.2</span> <span class="toctext">Initial coarse alignment</span></a></li>
<li class="toclevel-2 tocsection-12"><a href="#Automatic_Alignment"><span class="tocnumber">5.3</span> <span class="toctext">Automatic Alignment</span></a></li>
<li class="toclevel-2 tocsection-13"><a href="#Fine_manual_alignment"><span class="tocnumber">5.4</span> <span class="toctext">Fine manual alignment</span></a></li>
<li class="toclevel-2 tocsection-14"><a href="#Caveat_emptor_.2F_Pay_it_forward"><span class="tocnumber">5.5</span> <span class="toctext">Caveat emptor / Pay it forward</span></a></li>
<li class="toclevel-2 tocsection-15"><a href="#Alignment_rumors_and_lore"><span class="tocnumber">5.6</span> <span class="toctext">Alignment rumors and lore</span></a></li>
<li class="toclevel-2 tocsection-16"><a href="#Assessing_motion_correction_alignment_quality"><span class="tocnumber">5.7</span> <span class="toctext">Assessing motion correction alignment quality</span></a></li>
<li class="toclevel-2 tocsection-17"><a href="#Functional-.3EInplane_alignment"><span class="tocnumber">5.8</span> <span class="toctext">Functional-&gt;Inplane alignment</span></a></li>
<li class="toclevel-2 tocsection-18"><a href="#Reinstalling_Alignment"><span class="tocnumber">5.9</span> <span class="toctext">Reinstalling Alignment</span></a></li>
</ul>
</li>
</ul>
</td></tr></table><script>if (window.showTocToggle) { var tocShowText = "show"; var tocHideText = "hide"; showTocToggle(); } </script>
<h3><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=1" title="Edit section: Getting started">edit</a>]</span> <span class="mw-headline" id="Getting_started"> Getting started </span></h3>
<p> This pag
<p>To start rxAlign, type
</p>
<pre>rxAlign
</pre>
<p>at the matlab prompt, or select <b>Edit</b> | <b>Edit/View Alignment</b> from a mrVista window.
</p>
<h3><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=2" title="Edit section: Background about mrRx">edit</a>]</span> <span class="mw-headline" id="Background_about_mrRx"> Background about mrRx </span></h3>
<p><a href="/group/vista/cgi-bin/wiki/index.php/MrRx" title="MrRx">mrRx</a> (for “mister prescribe”) is a Matlab tool for applying a slice prescription onto an anatomical volume. This slice prescription can be described mathematically as a <a href="http://en.wikipedia.org/wiki/Affine_transformation" class="external text" rel="nofollow">4x4 affine transformation matrix</a>. This matrix maps between coordinates in the original volume matrix, and a new coordinate space, which we call the "prescription".
</p><p>In general, this tool doesn't require a second volume to make a prescription: you could test a prescription before going to the scanner, for instance (details for things like this are on the main <a href="/group/vista/cgi-bin/wiki/index.php/MrRx" title="MrRx">mrRx</a> page). However, when you call <b>rxAlign</b>, you are specifically trying to make a prescription that matches the <a href="/group/vista/cgi-bin/wiki/index.php/Inplane" title="Inplane">Inplane</a> anatomies for your <a href="/group/vista/cgi-bin/wiki/index.php/MrVista" title="MrVista">mrVista</a> session.
</p><p>rxAlign allows you to perform both automatic and manual alignment steps. You can save this 4x4 matrix in a number of formats, including the one used in the mrSESSION.alignment field. It allows you to alter translation and rotation settings (and, when necessary, flipping the volume along one axis or another); shows the ‘interpolated’ inplane slices that result for these settings; and lets you compare those images to a reference image. In this case, the reference images are the inplane images collected during the scanning session. The goal is to make the interpolated inplanes as much like the collected inplanes as possible.
</p>
<h4><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=3" title="Edit section: The math part">edit</a>]</span> <span class="mw-headline" id="The_math_part"> The math part </span></h4>
<p>Here's a rough guide to how the mapping works: suppose you have a set of coordinates in your inplane anatomy, which you keep in a matrix you call <b>InplaneCoords</b>. <b>InplaneCoords</b> is a matrix with 3 rows and several (<i>N</i>) columns: each column is the (row, column, slice) position of a voxel, respectively, in the inplane anatomy data matrix. What you want to know is, what is the set of coordinates in my reference volume anatomy which match these inplane coordinates? We can name this desired matrix <b>VolumeCoords</b>. The mapping we want would be:
</p>
<pre><b>VolumeCoords</b> = <b>Xform</b> * [<b>InplaneCoords</b>; <b>ones vector</b>]
</pre>
<p>In this case, <b>Xform</b> is the 4x4 affine matrix that you edit in mrRx, and the <b>ones vector</b> is just a vector of ones, one for each column in <b>VolumeCoords</b>. (We need this vector, to allow <b>Xform</b> to contain a set of translation terms, which don't depend on the particular coordinates in <b>VolumeCoords</b>.) <b>InplaneCoords</b> will be a 4 x <i>N</i> matrix, with each row representing the inplane coordinates for the cooresponding column in <b>VolumeCoords</b>.
</p><p>(One note about this: The mrSESSION.alignment matrix applies transformations in which the rotations are relative to the point (1,1,1), which is the upper left-hand corner of the first inplane slice. mrRx always rotates about the center of a volume; but again, this is accounted for when the alignment is saved.)
</p>
<h2><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=4" title="Edit section: Calling mrAlignMI alignment from mrRx">edit</a>]</span> <span class="mw-headline" id="Calling_mrAlignMI_alignment_from_mrRx"> Calling mrAlignMI alignment from mrRx </span></h2>
<p>You can run the same alignment steps as in mrAlignMI, by first starting <strong class="selflink">rxAlign</strong> (step 1 below) and selecting
the menu:
</p>
<pre>Alignment &gt;&gt; Coarse &gt;&gt; Mutual Information (mrAlignMI)
</pre>
<p>The code that performs this is <b>rxFineMutualInf</b>.  This alignment tool gets an initial coarse alignment
from the anatomy headers (if available; they're traditionally in Raw/Anatomy/Inplane), and optimizes using the
spm mutual information code. If you want to use this code, but start from your current settings in mrRx rather
than from the header information, select:
</p>
<pre> Alignment &gt;&gt; Fine &gt;&gt; Mutual Information (mrAlignMI)
</pre>
<p>These steps seem to produce high-quality alignments for many prescriptions. The one exception seems to be high-resolution sessions in which the prescription covers a very small part of the whole brain (e.g., part of one hemisphere). The code seems to do well for more common prescriptions using a surface coil, which only cover the posterior part of the brain (but a large amount of this cortex). Also note that by default, the code compensates for intensity gradients. This and other parameters can be adjusted by invoking the command (<b>rxFineMutualInf</b>) from the command line.
</p>
<h2><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=5" title="Edit section: rxAlign Walkthrough">edit</a>]</span> <span class="mw-headline" id="rxAlign_Walkthrough"> rxAlign Walkthrough </span></h2>
<p>To start rxAlign:
</p><p>1)      Type <strong class="selflink">rxAlign</strong> at the matlab prompt, or select <b>Edit</b> | <b>Edit/View Alignment</b> from a mrVista window.
</p><p>2)      Four figures will open on screen: a CONTROL figure at top, a PRESCRIPTION (Rx) figure to the middle-left of the screen, a PRESCRIBED SLICE figure in the center, and a REFERENCE SLICE figure to the middle-right.
</p>
![](https://github.com/vistalab/vistasoft/wiki/images/350px-RxAlign_Full_Screen.png)

<div class="thumb tright"><div class="thumbinner" style="width:352px;"><a href="/group/vista/cgi-bin/wiki/index.php/File:RxAlign_Full_Screen.png" class="image"><img alt="" src="/group/vista/wikiupload/thumb/6/68/RxAlign_Full_Screen.png/350px-RxAlign_Full_Screen.png" width="350" height="280" class="thumbimage" /></a>  <div class="thumbcaption"><div class="magnify"><a href="/group/vista/cgi-bin/wiki/index.php/File:RxAlign_Full_Screen.png" class="internal" title="Enlarge"><img src="https://www.stanford.edu/dept/its/includes/mediawiki-1.16.5/skins/common/images/magnify-clip.png" width="15" height="11" alt="" /></a></div>Sample rxAlign Session</div></div></div>
<p><br />
The Control figure contains controls for setting a <a href="http://en.wikipedia.org/wiki/Affine_transform" class="external text" rel="nofollow">4x4 affine transformation</a> which can be applied to the volume anatomy (vAnatomy) to produce the inplane prescription. The Rx figure shows where on the vAnatomy the prescription lies. The Prescribed Slice figure shows an an interpolated slice from the vAnatomy, after the transformation has been applied. The Reference Slice figure shows the equivalent slice from the inplane anatomies.
</p><p>The goal of the alignment is to make the interpolated slice as much like the reference slice as possible.
</p><p>In addition, if a screen save image is available for the session, a fifth figure opens with the screen save image:
</p>
 <div class="thumb tright"><div class="thumbinner" style="width:352px;"><a href="/group/vista/cgi-bin/wiki/index.php/File:RxAlign_Screen_Save.png" class="image"><img alt="" src="/group/vista/wikiupload/thumb/6/61/RxAlign_Screen_Save.png/350px-RxAlign_Screen_Save.png" width="350" height="280" class="thumbimage" /></a>  <div class="thumbcaption"><div class="magnify"><a href="/group/vista/cgi-bin/wiki/index.php/File:RxAlign_Screen_Save.png" class="internal" title="Enlarge"><img src="https://www.stanford.edu/dept/its/includes/mediawiki-1.16.5/skins/common/images/magnify-clip.png" width="15" height="11" alt="" /></a></div>Rx Figure and Screen Save Figure</div></div></div>
<p><br />
3)      If you don’t have a screen save available, go ahead to step 4. Otherwise, use the screen save as a guide for an initial alignment:
</p><p>a)      Use the orientation radio buttons in the Rx figure to match the orientation shown on the screen save.
</p><p>b)      Use the slice slider in the Rx figure to page to a slice in the Rx figure that matches that shown in the screen save.
</p><p>c)      Use the Translation sliders, to the right of the mrRx control figure, to adjust the up/down, anterior/posterior, and left/right locations of the prescription to match the center shown on the screen save. You can also recenter the Rx by clicking directly on the axes in the Rx window – the new center of the Rx will be where you clicked.
</p><p>d)      Use the Rotation sliders, in the center of the mrRx control figure, to approximate the angle shown on the screen save.
</p><p>e)      When you’re satisfied with the coarse alignment, press the ‘Store’ button, to the lower left-hand side of the control figure, to remember these settings. You may also want to select the menu option ‘File’ | ‘Save…’ | ‘mrRx settings’ to save out these settings to file.
</p><p>f)       Close the Screen Save and Rx figures.
</p><p>4)      Open the Prescribed and Reference Slice figures. Use the translation and rotation sliders to get a coarse alignment, such that the same features (sulci, cerebellum, skull) are visible in the same interpolated and reference slices. You can use the Rx Slice slider, to the left of the control figure, to select the slices to compare. The Slider Step slider controls the size which the rotation and translation sliders change when you click on each slider (you can manually enter amounts for arbitrary precision).
</p><p>a)      You can use the Rx Slice slider, to the left of the control figure, to select the slices to compare. The Slider Step slider controls the size which the rotation and translation sliders change when you click on each slider (you can manually enter amounts for arbitrary precision). The ‘Nudge In’  and ‘Nudge Out’ buttons apply a slight translation along the axis connecting the center of the first and last slices of the prescription. The size of the nudge is also determined by the Slider Step slider.
</p><p>b)      If you find that the prescription goes in the opposite order of the reference slices—e.g., the first prescribed slice is the most medial,but the first reference slice is the most lateral—you can select ‘Edit’ | ‘Flip Slice Order’ to set a rough flip in the order. You may need to translate the prescription back, though.
</p><p>5)      When the same features are visible in each slice, select the menu option ‘Window’ | ‘Open Rx/Ref Comparison Window’. A new figure will open up to the lower left:
</p><p>This figure allows you to overlay the reference and prescribed slices. Three  visualizations are possible: showing the prescibed slice in red and the reference slice in blue-green, such that high overlap appears gray; showing a color-coded image of the prescribed minus the reference slice; and showing a checkerboard of alternating tiles of prescribed and reference images. These can be selected with the popup at the bottom of the figure. In addition a correlation measure, and root-mean-squared error, are shown between to the two slices. Making the slices similar entails finding a local maximum for the correlation, and a local minimum for the error.
</p>
 <div class="thumb tright"><div class="thumbinner" style="width:352px;"><a href="/group/vista/cgi-bin/wiki/index.php/File:RxAlign_Comparison_Figure.png" class="image"><img alt="" src="/group/vista/wikiupload/thumb/b/bd/RxAlign_Comparison_Figure.png/350px-RxAlign_Comparison_Figure.png" width="350" height="280" class="thumbimage" /></a>  <div class="thumbcaption"><div class="magnify"><a href="/group/vista/cgi-bin/wiki/index.php/File:RxAlign_Comparison_Figure.png" class="internal" title="Enlarge"><img src="https://www.stanford.edu/dept/its/includes/mediawiki-1.16.5/skins/common/images/magnify-clip.png" width="15" height="11" alt="" /></a></div>Opening the Comparison Figure</div></div></div>
<p>You can toggle between two images with the toggle button at the lower right-hand corner of the comparison figure. In addition, there is a menu option on the Comparison Figure: <b>Comparison Prefs</b> | <b>Compare all slices (separate GUI)</b>. A new window will open with the two volumes superimposed. You can set both volumes to a grayscale colormap using Ctrl-5; and toggle between the two quickly using Ctrl-T.
</p><p>6)      To get a fine manual alignment, you can select corresponding points on the reference and prescribed slices:
</p><p>a)      Select <b>Edit</b> | <b>Points</b> | <b>Add Points</b>&lt;Ctrl-P&gt;
</p><p>b)      The Reference figure will turn yellow. Select a point on the reference slice for which you can find the corresponding point in the prescribed slice.
</p>
<div class="thumb tleft"><div class="thumbinner" style="width:352px;"><a href="/group/vista/cgi-bin/wiki/index.php/File:RxAlign_Select_Point.png" class="image"><img alt="" src="/group/vista/wikiupload/thumb/3/3c/RxAlign_Select_Point.png/350px-RxAlign_Select_Point.png" width="350" height="407" class="thumbimage" /></a>  <div class="thumbcaption"><div class="magnify"><a href="/group/vista/cgi-bin/wiki/index.php/File:RxAlign_Select_Point.png" class="internal" title="Enlarge"><img src="https://www.stanford.edu/dept/its/includes/mediawiki-1.16.5/skins/common/images/magnify-clip.png" width="15" height="11" alt="" /></a></div>Selecting a Point on the Reference Slice</div></div></div>
<p>c)      Select the corresponding point on the prescribed slice.
</p><p>d)      Repeat the process for as many points as you want to add. Press the right mouse button to stop adding points.
</p><p>e)      Switch to another slice, and add more corresponding points (you can do a series of even slices followed by a series of odd slices). It’s a good idea to select points in early, middle, and late slices in the inplanes, to avoid have the alignment be close for one area, but get progressively worse away from that region.
</p><p>f)       Store the prescription settings, using the ‘Store’ button, before computing the from-points alignment.
</p><p>g)      Select <b>Alignment</b> | <b>Fine</b> | <b>From Selected Points</b>. A new alignment will be created, and stored under the name <b>Point Alignment.</b> Feedback will be provided on the amount of error between each point and the computed ideal point. If one point has a much higher error than the other points, it was likely poorly chosen (the points on the reference and prescribed slices don’t really correspond). You can delete the points using ‘Edit’ | ‘Points’ | ‘Delete Points’ &lt;Ctrl-D&gt;. A good alignment has an error of less than 1 for all points.
</p><p>7)      Other, more automated alignments are available: the Nestares code refers to the alignment method developed by Oscar Nestares and David Heeger, described in this paper:
</p><p><a href="http://www.ncbi.nlm.nih.gov/entrez/query.fcgi?cmd=Retrieve&amp;db=pubmed&amp;dopt=Abstract&amp;list_uids=10800036&amp;query_hl=1" class="external text" rel="nofollow">Nestares O, Heeger DJ, 2000 Robust multiresolution alignment of MRI brain volumes. Magn Reson Med. 43(5):705-15.</a>.
</p><p>The Mutual-Information alignment refers to a mutual-information based metric which uses the SPM co-registration tools (see
the <b>spm_coreg</b> function in SPM2, which cites the following papers: <a href="/group/vista/cgi-bin/wiki/index.php?title=Template:Ref&amp;action=edit&amp;redlink=1" class="new" title="Template:Ref (page does not exist)">Template:Ref</a> <a href="/group/vista/cgi-bin/wiki/index.php?title=Template:Ref&amp;action=edit&amp;redlink=1" class="new" title="Template:Ref (page does not exist)">Template:Ref</a> <a href="/group/vista/cgi-bin/wiki/index.php?title=Template:Ref&amp;action=edit&amp;redlink=1" class="new" title="Template:Ref (page does not exist)">Template:Ref</a>
<a href="/group/vista/cgi-bin/wiki/index.php?title=Template:Ref&amp;action=edit&amp;redlink=1" class="new" title="Template:Ref (page does not exist)">Template:Ref</a> <a href="/group/vista/cgi-bin/wiki/index.php?title=Template:Ref&amp;action=edit&amp;redlink=1" class="new" title="Template:Ref (page does not exist)">Template:Ref</a>.
</p><p>8)      To save the alignment, select
</p>
<pre>File &gt;&gt; Save… &gt;&gt; mrVista alignment
</pre>
<p>If you are saving over a previous alignment, you will want to re-install the segmentation using the menu
</p>
<pre>Gray &gt;&gt; Gray/White Segmentation &gt;&gt; Install or Reinstall Segmentation
</pre>
<p>in the mrVista view.
If you just want to save the alignment settings without saving it as the main alignment, select
</p>
<pre>File &gt;&gt; Save... &gt;&gt; mrRx Settings
</pre>
<p>This will create a file <b>mrRxSettings.mat</b> in the current directory, containing a list of all alignment settings.
</p><p><br />
</p>
<h2><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=6" title="Edit section: User tips on achieving a good Inplane-&amp;gt;Volume alignment">edit</a>]</span> <span class="mw-headline" id="User_tips_on_achieving_a_good_Inplane-.3EVolume_alignment"> User tips on achieving a good Inplane-&gt;Volume alignment </span></h2>
<p>These are suggestions that somewhat duplicate, but reorganize the information written above. The hope is that by making our practices and heuristics explicit, we can more easily make improvements and share them across labs without relying on the somewhat unreliable oral tradition method. So expect these to change (and please suggest changes!) as we share our "best practices" with each other. In other words,  <a href="http://en.wikipedia.org/wiki/Caveat_emptor" class="external text" rel="nofollow">caveat emptor</a>.
</p>
<h3><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=7" title="Edit section: Before you start your own alignments">edit</a>]</span> <span class="mw-headline" id="Before_you_start_your_own_alignments"> Before you start your own alignments </span></h3>
<p>One of the first things you should do before you begin is take a look at some well aligned brains in order to <b>get a sense of what a good alignment is</b>. You can find examples of alignments that we think are especially good <a href="http://vpnl/internal/wiki/index.php/User:Alina#Alignment" class="external text" rel="nofollow">here</a>.
</p>
<h4><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=8" title="Edit section: mrRx sliders">edit</a>]</span> <span class="mw-headline" id="mrRx_sliders">mrRx sliders</span></h4>
<p>Many of the sliders are fairly straightforward to understand, and their <b>units (mm/deg)</b> are clearly marked. You can <b>adjust the step size</b> for the various sliders, which is helpful as you move from farther (larger steps) to closer (smaller steps) to a good alignment. Try to play around with all of them until you understand how each one works, and you feel like looking at a particular mismatch between inplane and volume, you would know which sliders to manipulate to get the alignment closer to ideal.
</p><p>Easy options to miss are the three <b>flip check boxes</b> on the right-hand edge of the mrRx window.
</p><p>The more confusing sliders include the three <b>rotation sliders</b> in the central panel. Some of their effects are fairly counterintuitive if you are just adjusting rotation slider values and looking at the Reference slice and Prescribed slice images alone. We recommend that you also see how changes in the rotation slider values affect the <b>mrRx Prescription on Volume</b> image (the one with the slice prescription depicted as colored lines).
</p>
<ul><li> <b>Rotate Axials</b> and the <b>Sag</b> view on the mrRx Prescription on Volume image
</li><li> <b>Rotate Coronals</b> and the <b>Axi</b> view on the mrRx Prescription on Volume image
</li><li> <b>Rotate Sagittals</b> and the <b>Cor</b> view on the mrRx Prescription on Volume image
</li></ul>
<h4><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=9" title="Edit section: Training your eye to &quot;see&quot; a good alignment">edit</a>]</span> <span class="mw-headline" id="Training_your_eye_to_.22see.22_a_good_alignment">Training your eye to "see" a good alignment</span></h4>
<p>These are just tips to start with, it's likely they won't work for everyone and that there will be many better methods out there. Basically, the goal is be able to "see" how good the alignment is by viewing the <b>Rx/Ref Comparison Window</b> and seeing how much the brain appears to "move" when you <b>toggle</b> between the Rx and Reference slices for various slices throughout the brain. Make sure to <b>check many different slices</b> along the brain, as the alignment may not be of the same quality throughout all slices. Try also to learn what a "bad" alignment looks like by creating a misalignment and seeing what the consequences are.
</p><p><b>Toggling</b>: Toggling in the Rx/Ref Comparison Window is useful. The ideal would be to hit toggle, and not be able to distinguish when the toggling switches between the Rx image and the Ref image. In reality, this will never actually happen. But you can get close. For novice togglers, it might be helpful to change the number of times (line 16, <b>nToggles</b>), or the speed at which the toggling occurs (line 37, <b>pause(0.15)</b>) by editing <b>rxToggle.m</b>
</p><p><b>Zooming</b>: When you are toggling or viewing overlays, it's easy for things that are not the brain (e.g., skull, ears) to distract you. So, we recommend that toggles and overlays are conducted on images zoomed in at least enough so that distracting non-brain elements are cropped out and don't influence your judgement.
</p>
<ul><li> In the <b>mrRx</b> slider window, choose from the menu: <b>View -&gt; Figure menus</b>. This will add a bunch more menu options to the window.
</li><li> <b>Tools -&gt; Zoom in</b>: Now, when you float your mouse over the <b>Rx/Ref Comparison Window</b>, it should take on the zoom icon (magnifying glass with a plus sign). Click and drag to define a box in which zooming will occur. Right-click to get a zoom context menu (e.g,. Reset to original view; Zoom out).
</li></ul>
<p><b>Comparison methods (mrRx Compare Interp/Ref window)</b>: edit <b>rxCompare</b>
</p>
<ul><li> <b>Overlay (red/blue)</b>: Here it is helpful to adjust the amount of red and blue contributed from each image by adjusting the <b>Rx alpha</b> and <b>Ref alpha</b> sliders until you can make out the outlines of both brains.
</li><li> <b>Thresholded Overlay </b>: This is one of my favorites as the different images seem easier to see than in the default method of red/blue overlay. I adjust the <b>Ref alpha</b> downwards (so that the red heat map starts to reveal more and more brain underneath. I dial the alpha down until I just start to see outlines of sulci and ventricles, and then all I have to do is try to match up the outlines.
</li><li> <b>Checkerboard</b>: The usefulness of this method relies you your finding a slice where the checkerboards split some kind of outline (e.g., a long sulcus), such that you can try to match up the trajectory of the line across the different images. You can also make the checkerboard checks larger by editing <b>rxCompare case 3</b>: <b>compareImg = regMosaic(A, B, 10)</b> (change the third number to a smaller number like 5.
</li><li> <b>Subtract</b>: Before interpreting this map, make sure you have chosen in, in the mrRx Compare Interp/Ref window, <b>Comparison Prefs-&gt; Use mrAlign Intensity Correction</b>, otherwise you will mostly be seeing intensity inhomogeneity regions, not regions of misalignment.
</li><li> <b>Correlation [R] values</b>: If you have trained your eye well to know what a good alignment looks like (e.g., by trying many yourself and looking at many examples), you can safely ignore this number. There does not seem to be a value at which you can rest assured you have a good alignment, correlations vary from alignment to alignment, and the number may actually go down if you have a good brain alignment (e.g., if the skull misalignment then becomes large). <i>Trust your eye, not this number</i>.
</li></ul>
<h4><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=10" title="Edit section: Alignment Settings">edit</a>]</span> <span class="mw-headline" id="Alignment_Settings">Alignment Settings</span></h4>
<p>After you open RxAlign, you will have a list of different settings in the top left corner (add examples here).
</p>
<ul><li> Saving issues: xform settings (will just save to mrRx GUI list of alignments), mrVista alignment, dangers of forgetting / being confused between multiple alignments. When you are trying to save a finished alignment, you should always choose to save it as a mrVista alignment. If you want to finish an alignment at a later date and save your settings, you should choose to save your rxAlign settings?? [<b>Alina</b>]
</li><li><b>Retrieve</b>: Make sure you highlight the setting you would like to use and then select retrieve.  
</li><li><b>Store</b>: Once you have completed your alignment to your satisfaction, you should select store and a new alignment will be added as a setting. [Alina]
</li><li><b>Delete</b>: In addition to storing alignments, anytime you use any fine or coarse alignments like Point Alignment or Mutual Information, this alignment will be stored in the settings. Make sure to erase any unnecessary settings by highlighting and deleting.
</li></ul>
<h3><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=11" title="Edit section: Initial coarse alignment">edit</a>]</span> <span class="mw-headline" id="Initial_coarse_alignment">Initial coarse alignment</span></h3>
<p>This is likely the first thing you will do in adjusting your alignment. Open a saved screen shot of your prescription (if it exists). From the mrRx window, go to <b>Window -&gt; Open Screen Save Window</b>
</p>
<ul><li> Try to match up your '<b>mrRx Prescription on Volume Window'</b> to your screen shot.
</li><li> HOWEVER, if you do not have a SS, try to do a coarse alignment by hand and check to make sure:
<ul><li> The hemispheres match up (i.e., the inplanes and volume anatomy are not incorrectly right/left flipped relative to eachother)
</li><li> Slices are close in the anterior/posterior position, up/down position, and close in terms of the slice angle.
</li><li> This step is usually not necessary if the initial default alignment is close enough. &lt;picture of initial close coarse alignment&gt;
</li></ul>
</li></ul>
<h3><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=12" title="Edit section: Automatic Alignment">edit</a>]</span> <span class="mw-headline" id="Automatic_Alignment">Automatic Alignment</span></h3>
<p>You should make sure you have a decent initial coarse alignment before running automatic alignment because we suspect that it will make your alignment even worse otherwise (automatic alignments seem to be somewhat sensitive to starting states).
</p>
<ul><li> <b>Mutual information</b> (<a href="http://white/newlm/index.php/Alignment#Mutual_Information_Alignment" class="external text" rel="nofollow">References</a>):
<ul><li> If you were able to use the SS for alignment or you were successful in coarse aligning the inplane and volume by hand, use <b>Alignment -&gt; Fine -&gt; Using Mutual Information.</b>
<ul><li> Whenever you are using <b>Alignment -&gt; Fine</b>, you are starting from the current mrRx settings instead of the initial default settings.
</li></ul>
</li><li> If the initial default alignment was acceptable and you didn't do any coarse hand alignment, use <b>Alignment -&gt;Coarse -&gt; mrAlignMI</b>
</li></ul>
</li><li> <b>Nestares</b>:
<ul><li> This is another algorithmic option, but in our limited experience, MI seems better.
</li><li> <a href="http://white/newlm/index.php/RxAlign#rxAlign_Walkthrough" class="external text" rel="nofollow">More info and a reference are listed as step 7 in the walk-through</a>
</li></ul>
</li></ul>
<h3><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=13" title="Edit section: Fine manual alignment">edit</a>]</span> <span class="mw-headline" id="Fine_manual_alignment">Fine manual alignment</span></h3>
<div class="thumb tright"><div class="thumbinner" style="width:402px;"><a href="/group/vista/cgi-bin/wiki/index.php/File:NesatresAlignmentNoROI.jpg" class="image"><img alt="" src="/group/vista/wikiupload/thumb/e/e1/NesatresAlignmentNoROI.jpg/400px-NesatresAlignmentNoROI.jpg" width="400" height="179" class="thumbimage" /></a>  <div class="thumbcaption"><div class="magnify"><a href="/group/vista/cgi-bin/wiki/index.php/File:NesatresAlignmentNoROI.jpg" class="internal" title="Enlarge"><img src="https://www.stanford.edu/dept/its/includes/mediawiki-1.16.5/skins/common/images/magnify-clip.png" width="15" height="11" alt="" /></a></div>Result of automatic alignment. These images are misaligned but it is hard to tell</div></div></div>
<div class="thumb tright"><div class="thumbinner" style="width:402px;"><a href="/group/vista/cgi-bin/wiki/index.php/File:NesatresAlignmentWithROI.jpg" class="image"><img alt="" src="/group/vista/wikiupload/thumb/9/9f/NesatresAlignmentWithROI.jpg/400px-NesatresAlignmentWithROI.jpg" width="400" height="174" class="thumbimage" /></a>  <div class="thumbcaption"><div class="magnify"><a href="/group/vista/cgi-bin/wiki/index.php/File:NesatresAlignmentWithROI.jpg" class="internal" title="Enlarge"><img src="https://www.stanford.edu/dept/its/includes/mediawiki-1.16.5/skins/common/images/magnify-clip.png" width="15" height="11" alt="" /></a></div>The ROI here is the union of all visual field maps defined in this subject. Loading the ROI makes it obvious that the automatic alignment did not do a good job</div></div></div>
<div class="thumb tright"><div class="thumbinner" style="width:402px;"><a href="/group/vista/cgi-bin/wiki/index.php/File:Hand_adjusted.jpg" class="image"><img alt="" src="/group/vista/wikiupload/thumb/2/2a/Hand_adjusted.jpg/400px-Hand_adjusted.jpg" width="400" height="177" class="thumbimage" /></a>  <div class="thumbcaption"><div class="magnify"><a href="/group/vista/cgi-bin/wiki/index.php/File:Hand_adjusted.jpg" class="internal" title="Enlarge"><img src="https://www.stanford.edu/dept/its/includes/mediawiki-1.16.5/skins/common/images/magnify-clip.png" width="15" height="11" alt="" /></a></div>After fine manual correction, the alignment is much better. You should check other slices to make sure that the alignment is good everywhere, and not just this slice.</div></div></div>
<p>This is by far the trickiest and most subjective step. Some people don't appear to  do this step at all, as they can live with the alignment quality that results from automatic alignment. However, other research questions require the better alignment than typically results from automatic alignment alone. In my experience, good manual alignment can buy you an improvement in alignment of anywhere from 1-5mm over an automatic alignment alone, although the price is the time you put into trying to develop an "eye" for alignments, and the uncertainty of knowing that you are relying on a manual, subjective component to your alignment process. --<a href="/group/vista/cgi-bin/wiki/index.php?title=User:Davie&amp;action=edit&amp;redlink=1" class="new" title="User:Davie (page does not exist)">Davie</a> 18:35, 4 February 2009 (PST)
</p>
<ul><li> <a href="/group/vista/cgi-bin/wiki/index.php/RxAlign#rxAlign_Walkthrough" title="RxAlign">Point alignment</a> is an option.<b> Point alignment works best when you are pretty close to a good alignment. It should always be your last step.</b>
<ul><li>It is important to pick clear and reproducible points whenever you are using this feature. <b>T-junctions</b> in the gray matter are usually the most point-like structure in the brain.
</li><li>Choosing points is also easier and more accurate when you <b>zoom in</b> on a brain section.
</li><li>It is also useful to go through and put <b>3-4 points</b> for every few <b>even slices</b> in the brain, making sure to cover lateral, medial, ventral and dorsal parts of the brain evenly. You can then repeat this for the <b>odd slices</b>.  [Also Alina will add extra user-notes on picking good points, and zooming, and point number placement and other choices] [Alina]
</li></ul>
</li><li> You can make manual adjustments to improve alignment in the <b>Rx/Ref comparison window</b>
<ul><li> <a href="http://white/newlm/index.php/RxAlign#Before_you_start_your_own_alignments" class="external text" rel="nofollow">See section above</a> on slider, overlay, toggling, and zooming tips.
</li></ul>
</li><li> Check the alignment in the region or <b>ROI</b> you care most about
</li></ul>
<p>Consider the alignment in the images on the right. The top image is the result of an automatic alignment. It looks OK by eye.
</p><p>When you load an ROI, however, you can see the error. The error is especially clear around the cortex/cerebellum boundary.
After hand-editing, the alignment is much better.
</p><p><br />
</p>
<div class="thumb tright"><div class="thumbinner" style="width:402px;"><a href="/group/vista/cgi-bin/wiki/index.php/File:Possiblesulcalmisalign.png" class="image"><img alt="" src="/group/vista/wikiupload/thumb/c/c5/Possiblesulcalmisalign.png/400px-Possiblesulcalmisalign.png" width="400" height="309" class="thumbimage" /></a>  <div class="thumbcaption"><div class="magnify"><a href="/group/vista/cgi-bin/wiki/index.php/File:Possiblesulcalmisalign.png" class="internal" title="Enlarge"><img src="https://www.stanford.edu/dept/its/includes/mediawiki-1.16.5/skins/common/images/magnify-clip.png" width="15" height="11" alt="" /></a></div>Misalignment could have caused a single blob of activation near the POS to fall on the sulcus and "break up" into three pieces on the mesh</div></div></div>
<ul><li><ul><li> Often the alignment is difficult to get to be equally good throughout all slices. A work-around is to go for the best alignment possible near the region you're interested in, and just keep notes on how bad the rest of the regions are. For example, if your project is interested in the fusiform gyrus, you should focus on aligning the central slices in that region instead of the most anterior or posterior end. <b>However</b>, what we've noticed is that if the alignment is really good, it's good over the entire range of the prescription.
</li><li> In mrRx: <b>File -&gt; Load -&gt; mrVista ROI</b>: Lets you load a mrVista ROI which will be shown in the Rx/Ref comparison window. This should be an ROI of interest where you really need the alignment to be good. You can specifically go for the ROIs that show up as single blobs on the Inplane/Volume view, but that straddle a sulcus and break up into small pieces when shown on the mesh. A misalignment could cause a blob of activation that should be on a gyrus to shift over to a sulcus and artifically "break up" on the inflated cortical surface representation, as may be happening around the parietal-occipital fissure in the example image.
</li><li> In order to see the ROI on the in the Rx/Ref comparison window, even if you toggle (usually they disappear on toggling), add the following code to <b>rxToggle.m</b> (written by JW)
</li></ul>
</li></ul>
<pre>% -------------------------------------------------------
% -- JW ADD to show ROIs
% get ROI info if it exists
rxSlice = get(rx.ui.rxSlice.sliderHandle,'Value');
rxSlice = round(rxSlice);
prefs.method = 1;
prefs.lineWidth = 1;
for R = rx.rois
   prefs.color = R.color;
   roiCoords = vol2rx(rx, R.volCoords, 1);
   inSlice = find(round(roiCoords(3,:))==rxSlice);
end
%  -------------------------------------------------------
</pre>
<h3><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=14" title="Edit section: Caveat emptor / Pay it forward">edit</a>]</span> <span class="mw-headline" id="Caveat_emptor_.2F_Pay_it_forward">Caveat emptor / Pay it forward</span></h3>
<p>Talk to people, think about what you typically do (particularly after you've got several alignments under your belt). What is suggested here and what you'll do in real life might be very different, particularly as different research questions can tolerate different amounts of alignment inaccuracy, and as individual researchers develop their own preferences and potentially write new tools. Finally, pay it forward and <b>update the wiki</b>. If you are reading these directions, you are benefiting from someone else's work -- if you can contribute a clarification (especially references and images!), improvement, or at least a useful alternative or handy tool to know about, you will have repaid your debt in full&nbsp;:)
</p>
<h3><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=15" title="Edit section: Alignment rumors and lore">edit</a>]</span> <span class="mw-headline" id="Alignment_rumors_and_lore">Alignment rumors and lore</span></h3>
<p>Bob has proposed a whole-brain scan that can be taken in the same amount of time as a standard inplane, and that may have a chance of better automatic alignment success to the volume anatomy (since both are images of the whole brain). However, if you are conducting an experiment with a surface coil, the whole-brain alignment scan is going to have some pretty gnarly low-level image value differences from the volume anatomy. In the single attempt I tried to use a whole-brain alignment scan taken during a surface coil fMRI session to align automatically to a volume anatomy scan, but the alignment was very off (way worse than MI for aligning inplane-&gt;volume).
</p><p>Of interest is the current <a href="http://white/newlm/index.php/Whole-brain_Alignment" class="external text" rel="nofollow">wiki section on whole-brain alignment</a>.
</p><p><br />
</p>
<h3><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=16" title="Edit section: Assessing motion correction alignment quality">edit</a>]</span> <span class="mw-headline" id="Assessing_motion_correction_alignment_quality">Assessing motion correction alignment quality</span></h3>
<h3><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=17" title="Edit section: Functional-&amp;gt;Inplane alignment">edit</a>]</span> <span class="mw-headline" id="Functional-.3EInplane_alignment">Functional-&gt;Inplane alignment</span></h3>
<p>its called "coregistration" in spm.  you might find a coreg.m file in SPM2 or SPM5 directory, if not i have a copy of spm2 coreg.m and can send it to you on Mon.
</p>
<h3><span class="editsection">[<a href="/group/vista/cgi-bin/wiki/index.php?title=RxAlign&amp;action=edit&amp;section=18" title="Edit section: Reinstalling Alignment">edit</a>]</span> <span class="mw-headline" id="Reinstalling_Alignment">Reinstalling Alignment</span></h3>
<p>If you have to re-save a new alignment for a subject, there are several steps you need to take:
</p>
<ol>
<li> <b>Save ROIs</b>: If this person has already had ROIs made and they have been saved in the local directory, you need to make sure that you save them to the shared directory because <i><b>everything in the Gray directory will get deleted.</b></i>
<ul><li>You can do this moving the ROIs from the <b>Gray/ROIs</b> folder into the <b>3DAnatomy/ROIs</b> folder.
</li></ul>
<li> <b>Install Alignment</b>: If everything you need in the Gray directory has been backed up, you can save the new alignment.
<li> <b>Reinstall Segmentation</b>: From the Inplane window, Gray -&gt; Gray/White Segmentation -&gt; Install/Reinstall Segmentation
<ul><li> You also have the option of reinstalling the segmentation with <b>all gray nodes</b> (otherwise, it will only create nodes in the areas where your inplane falls).
</li><li><b>Note:</b> Reinstalling the segmentation will also <b>delete everything in the Gray directory</b><i>Italic text</i>.
</li></ul>
<li> <b>Retransform Maps</b>: You will need to retransform all the maps in the dataTYPE from the Inplane to the Volume again since they were a casualty of reinstalling the alignment/segmentation.
<ul><li>From the Volume window and while you are on the GLMs dataTYPE, Xform-&gt; 'Inplane-&gt;Volume'-&gt; All Maps in Data Type-&gt; Trilinear Interpolation</ol>
</li></ul>
