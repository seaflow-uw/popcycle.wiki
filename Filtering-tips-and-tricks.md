#### Overview

Filtering corrects for misalignment of D1-D2, creating OPP (optimally positioned particle) files. The two parameters that we use for filtering are **notch** and **width**, with width being the least important of the two. A good starting point for width would be to set it to 0.2 (the smaller, the better), but if you are looking at a population that contains larger cells (>8 μm), you may need to set the width to ~0.5. 

The notch looks at the ratio of FSC to D1 and D2. The ```best.filter.notch``` function will give you the lowest notch that you need to see the biggest cells. This “best notch” is sometimes a misnomer, so it is important to look at the cytograms before deciding on the notch parameter. 



#### Using cytograms to determine if your alignment and filtering parameters are “good”

```plot.filter.cytogram``` will show you a series of four plots that can help you choose the correct filtering parameters.



**Alignment:** The most important thing about this plot is looking at the symmetry between D1 and D2. The D1-D2 value listed at the top of the window can help you determine the symmetry- if the value is under 1000, the plot should be symmetrical.

![alt text](https://github.com/uwescience/popcycle/blob/master/wiki/good_align.png) 


![alt text](https://github.com/uwescience/popcycle/blob/master/wiki/bad_align.png)

 It is also important to make sure that D1 and D2 are actually picking up a signal in the small size range, and that the plot doesn’t look like it has been cut off.

![alt text](https://github.com/uwescience/popcycle/blob/master/wiki/D1_cut.png)


**Focus:** This plot can be helpful when deciding which notch to use. The intersection of the two red lines represents the notch setting. 

Here is the same file, but filtered with two different notches-

![alt text](https://github.com/uwescience/popcycle/blob/master/wiki/notch_1.png)

![alt text](https://github.com/uwescience/popcycle/blob/master/wiki/notch_0.8.png)

**OPP plot (left):** The OPP plots in this window should really only be used as a secondary way of checking filtering parameters. The OPP plot on the left side of the window shows PE (phycoerythrin), allowing the beads cluster to potentially be seen. The tighter this potential beads cluster, the “better” your filtering parameters are. 


**OPP plot (right):** This OPP plot can be used to look at the location of your clusters. Hopefully they are in the regions of the cytogram that you would expect for your specific community. 


The OPP/EVT ratio (found at the bottom of the window) should be fairly consistent throughout your files, unless someone changed SeaFlow’s settings. This value should not be higher than 10%.

Before applying your filtering parameters to a set of files- i.e. before ```run.filter.v1``` or ```filter.evt.files.parallel```, be sure that you will be able to see gate-able clusters for beads and your expected populations in the cytograms of at least a few of your files.

#### Troubleshooting

* If your cytogram shows up as being pretty empty, with no discernable clusters, and your cells are on the larger size, consider increasing the width. 

* If there is a lot of noise in your cytogram (it looks messy), the notch may be too high or too low. Look at the focus plot- there could be a large number of particles you are keeping that are not cells. 
 

Good luck!

:dolphin:   :dolphin:   :dolphin: