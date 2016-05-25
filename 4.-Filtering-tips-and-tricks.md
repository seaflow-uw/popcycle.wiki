# **Terminology**
**OPP**: optimally positioned particles; these are particles with fsc_small values greater than zero and small D1/D2 values, which indicates that the laser hit the particle near the center (mostly aligned).

**fsc_small**: forward scatter small. This value should be greater than zero if a particle is an OPP because the forward scatter is an indicator that the laser redirected light forwards. This means the particle may be aligned correctly.

**D1 & D2**: These values represent the particle's light side scatter. If a particle has large D1 and/or D2 values, this is an indicator that the particle is not correctly aligned, because much of the light is scattering to the right and left instead of almost exclusively forward. OPP should have relatively small D1 and D2 values. 

**pe**: This value indicates the amount of orange light scattered. Beads have large pe values, whereas photosynthetic particles like prochlorococcus have small values. This can be used to align the particles so that the beads are clustered with large pe values; if this is a trend in the graphs, the data may be well aligned/filtered.

**chl_small**: This value indicates the chlorophyll content of the particle, the amount of green light scattered. A chl_small value not equal to zero indicate the organism is likely photosynthetic (prochlorococcus) or a bead.


# **Variables**
**origin**: This will determine the value of D2-D1 where the width lines will originate from. Under ideal conditions, D2-D1 would be 0, indicating an equally aligned particles (equal light scatter on each side). This number

**width**: This represents the space between the red lines pictured below, which determines the size of the data set that will be manipulated in the following calculations. For SeaFlow filtering, a width of 0.2 is a generally good number for encompassing data.

**notch1**: This number represents the slope of the line in the graph below. A slope of 1 cuts diagonally from corner to corner, larger values are more horizontal, and smaller values are more vertical. The first notch value should encompass the OPP below the slope line, which tends to be the area with the most particles displaying some forward scatter (greater than zero) and smaller D1 values, meaning the particles are likely to be aligned. 

**notch2**: This number also represents the slope of the line in the next graph. The data at this point has already been filtered based on D1 values, so this graph filters based on D2 values. The process follows the same logic as mentioned above, just based on light scatter in the opposite direction (both are indicators of misalignment).

**offset**: This value determines the y-intercept of the notch slope lines in the past two graphs. This can be used to accurately gate the OPP. Negative values will gate excluding very small forward scatter values, whereas positive values will gate including larger D1/D2 values.


# **Diagnosing Filtering Errors**

## Width
As mentioned before, width will normally be around 0.2, which is a good default value for including about the right amount of particles. Width will need to be readjusted if you notice that the lines gating the particles are cutting through a large group of potentially crucial particles, and the two lines can't just be shifted to encompass the density of the particles. In this case, the lines need to be widened. Here is an example of that case. 

In this picture, you can see that the bottom line encompasses the majority of the particle density, but the top line cuts through this same mass of particles. From here, you should first shift the two lines up in order to center the particle density between the two lines (see the origin section for details). After shifting, the entire particle density is most likely still not included in this width; this is when you would widen the width. Start with larger increments of about .5, and increment or decrement by 0.25, 0.1, 0.05 until you see fit. 

Oppositely, if the width encompassed the main density of the particles and then some, it is a good idea to narrow the width by similar increments above in order to encompass all of the densest spot, and not include particles that stray very far from that.

## Origin 

The automatic settings for width will calculate the mean D1-D2 value based on the evt data, which is in most cases the best way to filter data. However, origin can be altered to ensure that the majority of the particle density is gated in the width. For example:

In this first graph, I manually set the origin value to 0. This leaves most of the particle density with low D1/D2 values excluded from the following analysis; these data points are likely to be the important Prochlorococcus data, so it is important to adjust the origin value in this case.


After allowing the automatic mean to be calculated, the majority of this data is captured in the width. You may notice that the larger cluster with bigger D1/D2 values does not seem to be centered; this is okay, because the D1/D2 values are so large that the particles are going to be filtered out in the following steps using notch & offset.


## Notch 1 / Notch 2

Notch 1 & Notch 2 should be adjusted so that the slope line in the two Focus graphs encompasses the relevant particle density without including inaccurately aligned particles. The numerical adjustments are detailed above.

The slope should be made **larger**(less steep, more horizontal) if the density is clustered further **right** from the origin.
The slope should be made **smaller**(more steep, more vertical) if the density is clustered **close** to the origin. 

It is important to focus on the cluster of particles with small D1/D2 values and relatively small fsc_small values in this step and to make sure the slope does not cut off any of their distribution. An fsc_small value of 0 implies the particle is negligible, but it is difficult to filter these out without cutting into the important particles.

## Offset

The offset is the y-intercept of the Notch slope in the Notch 1/ Notch 2 graphs. 

If the cluster of particle density is very close to the origin, increase the offset value to include the entire cluster.

Vice versa, if the cluster of particle density is situated at a larger fsc_small value, the offset can be made slightly negative to filter out the particles with fsc_small values of 0.

The offset value is one that affects both notch graphs; in most cases, it can be kept reasonably close to 0. Unless the cluster is drastically far from the origin, avoid decreasing the offset to avoid filtering out good data.