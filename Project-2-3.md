Requirement
===========

Image processing and tracking of all the cells in the given *E.coli* movie (1.6GB video files) using u-track 2.0; and perform data analysis. For the video: 1 pixel=0.65 mu m, 1 frame=0.1 second.

Analysis & Procedure
====================
Detection & Tracking
--------------------------
First, The video is divided to 999 frame tiff files using [ImageJ 1.51j8](http://imagej.nih.gov/ij) (N0.456 frame is broken in origin video). We use the [u-track2.2.1](http://www.utsouthwestern.edu/labs/danuser/software/) to track the cell. Single-Particles and Gaussian Mixture-model Fitting(2pixle) are used. 

Then all the images are been tracked. We can found that some break exist in a complete trajectory.
![Single\_E.Coli](https://github.com/JiangXL/SystemBioCode/raw/master/Projecting/Sample_E.Coli_Track.png)  
![GapLengthHistogram](https://github.com/JiangXL/SystemBioCode/raw/master/Projecting/GapLengthHistogram.png)

Following is a sample from Rowland Lab in Harvard.
![A projection of the track of a wildtype E. coli obtained with a microscope which automatically follows its motion in three dimensions.](http://www.rowland.harvard.edu/labs/bacteria/images/Ecolitrack.jpg)
![Dozens of bacteria can be tracked simultaneously across a field of view spanning hundreds of micrometers in all 3 dimensions.](http://www.tautelab.org/uploads/7/7/9/2/77928090/aw405-mc-0606-trackvideo-first20s-smaller-cropped_orig.gif)

Visualization 
-------------
Every track are moved to origin time and start frame be global start frame.
But here is a problem: Where is end?
I want to prove that:
In y-axis:
$$ \overline{X}^2 \propto t $$
In x-axis:


Reference & Reading List
========================

1.  <http://www.ruanyifeng.com/blog/2012/11/gaussian_blur.html>
2.  <http://www.rowland.harvard.edu/labs/bacteria/index.php>
3.  <http://www.tautelab.org/research.html>
