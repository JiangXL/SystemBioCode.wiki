# Project2_3: Requirement
Image processing and tracking of all the cells in the given *E.coli* movie (1.6GB video files) using u-track 2.0; and perform data analysis. For the video: 1 pixel=0.65 $ \mu m$, 1 frame=0.1 second.
# Analysis & Procedure
First, The video is divided to 999 frame tiff files using [ImageJ 1.51j8](http://imagej.nih.gov/ij) (N0.456 frame is broken in origin video). We use the [u-track2.2.1](http://www.utsouthwestern.edu/labs/danuser/software/) to track the cell by method of Single-Particles and Gaussian Mixture-model Fitting .We can found that some break exist in a complete trajectory in all 3183 tracks.

![Single_E.Coli](https://github.com/JiangXL/SystemBioCode/raw/master/Projecting/Single_E.Coli_Track.png)  
![GapLengthHistogram](https://github.com/JiangXL/SystemBioCode/raw/master/Projecting/GapLengthHistogram.png)

For a sigle bacteria, we should get the following result.But we find that here are some much noise in our data. Anyway, result suggested that higher speed in the end which is more smooth.(Code: [Prj2_3.m](https://github.com/JiangXL/SystemBioCode/blob/master/Projecting/Prj2_3.m))
![Speedchange_ref](https://github.com/JiangXL/SystemBioCode/raw/master/Projecting/speedref.png)
![SingleSpeed](https://github.com/JiangXL/SystemBioCode/raw/master/Projecting/SingleSpeed.png)

We find the beautiful animation represent 3D motion of different kind of bacteria from rowland lab in harvard univeristy.
![Dozens of bacteria can be tracked simultaneously across a field of view spanning hundreds of micrometers in all 3 dimensions.](http://www.tautelab.org/uploads/7/7/9/2/77928090/aw405-mc-0606-trackvideo-first20s-smaller-cropped_orig.gif)

# Conlusion
General, we should get the following result, but we dont't success to calculate and get a wrong result. Because the number of _E.Coli_ is not constant at differet moment, the big problem is how to deal with the merge track and caluculate the mean of distance during difference time. ( [Code:Prj2_3_2](https://github.com/JiangXL/SystemBioCode/blob/master/Projecting/Prj2_3_2.m) )

In y-axis:
$$ \frac{d\overline{Y(t)}^2}{2dt}=D $$
$$ \overline{Y(t)} \approx 0 $$
In x-axis:
$$ \frac{d\overline{(Y(t)}1 ^2 }{2dt}=\frac{d{\overline{Y(t)}}^2}{2dt}+D>D  $$
$$ \overline{Y(t)} > 0 $$
$$ \frac{d\overline{Y(t)}}{dt}>0 $$
![BacteriaMove](https://github.com/JiangXL/SystemBioCode/raw/master/Projecting/BacteriaMove.png)

# Reference & Reading List
1.  <http://www.ruanyifeng.com/blog/2012/11/gaussian_blur.html>
2.  <http://www.rowland.harvard.edu/labs/bacteria/index.php>
3.  <http://www.tautelab.org/research.html>
4.  _E.Coli_ in Motion, p35, Howar C.Berg(2003).
