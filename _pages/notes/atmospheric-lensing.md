---
layout: note
permalink: /notes/atmospheric-lensing/
title: "What can weak lensing teach us about the atmosphere?"
kind: Small project
topic: Weak lensing · Astrometry
excerpt: "Neighbouring stars appear to move together. Can correlations in their positions and brightness reveal where the turbulence lies along the line of sight?"
---

In weak gravitational lensing, correlations between galaxy shapes trace the distribution of matter along the line of sight. The [master’s thesis on cosmic voids]({{ '/projects/#weak-lensing' | relative_url }}) used weak-lensing maps from the Dark Energy Survey. A related question arose while measuring [atmospheric refraction]({{ '/notes/star-field-refraction/' | relative_url }}). Could the apparent motion and brightness fluctuations of stars reveal the distribution of turbulence above a telescope?

There is a useful geometric connection. Two lines of sight separated by a small angle pass through almost the same patch of air close to the telescope. Their separation grows with altitude. Comparing many pairs at different angular separations could therefore help distinguish contributions from different heights.

## Do neighbouring stars move together?

The first test used 73 one-minute exposures of the HAT-P-32 field. For each pair, the dot product of the two position shifts measures how strongly the stars move together. The average was positive below 10′ and slightly negative between 20′ and 40′.

<figure class="note-plot">
  <img src="{{ '/images/notes/cecilia/star-pairs.svg' | relative_url }}" width="510" height="328" alt="The average dot product of stellar shifts is positive at small separations and turns negative in the 20 to 30 arcminute bin.">
  <figcaption>HAT-P-32 field, at least 50 reference stars per exposure. Shifts in the same direction give a positive dot product. Vertical bars show 95% resampling intervals.</figcaption>
</figure>

Comparing the same pairs three minutes apart revealed a large-scale shear pattern. Much of it disappeared when the image alignment allowed each frame to shear freely. That fit can absorb atmospheric shear as well as instrumental drift. A second question was how much motion a one-minute exposure had already averaged away.

## Changing the exposure time

The Dark Energy Camera (DECam) on the Blanco 4 m telescope recorded repeated exposures of the Carina Nebula at 0.1, 1, 8 and 60 s. On 1 April 2019, the first CCD analysed yielded 140 complete sequences. For pairs 10″–60″ apart, the mean dot product was about **48 times as large** at 0.1 s as at 60 s. The trend persisted for stars measurable at all four exposure times.

A separate check used long exposures from other time intervals to estimate a fixed detector distortion. Applying that correction reduced the mean dot product from 136 to 39 mas² at 60 s, while the 0.1 s value changed from 6,571 to 6,449 mas². The ratio between exposure times therefore depends strongly on the detector calibration.

A further comparison grouped pairs by separation and orientation and tracked the signal against two turbulence monitors, DIMM and MASS. Four candidate correlations retained their signs on two other CCDs that night. None met the criteria for replication on 29 March. For example, the correlation with MASS for pairs 10″–24″ apart in 0.1 s exposures was 0.434 in April and nearly zero in March. The April observations used the *r* filter and the March observations used *g*, so changes in the atmosphere and in the passband are difficult to separate.

## Does brightness add independent information?

A model of the observations tested whether adding brightness fluctuations and their correlations with image motion could resolve more of the vertical turbulence profile. Each mode in this calculation represents a combination of heights.

For the third mode on 29 March, adding the photometric measurements raised the predicted signal-to-noise ratio from **0.987 to 1.309**. Setting their response to turbulence to zero while retaining the noise correlations gave **1.313**. The extra measurements could help estimate noise shared with the position measurements even when they carried no turbulence signal of their own.

Estimating the noise covariance on one night and applying it to the other preserved the predicted gain. The scatter in the observations did not decrease. The two nights show a clear dependence of image motion on exposure time, but the joint analysis has yet to resolve an additional altitude mode.

A separate instrument study simulated simultaneous observations through 20 cm, 50 cm, 1 m and 4 m apertures. Increasing the field of view helped most when it also increased the number of usable stars. Combining apertures and exposure times gave more leverage on altitude than shortening every exposure. Testing that prediction would require simultaneous measurements and an independent turbulence profile.

<p class="note-sources">HAT-P-32 from <a href="https://waps.cfa.harvard.edu/microobservatory/MOImageDirectory/ImageDirectory.php">MicroObservatory</a> (CfA). Carina from the <a href="https://astroarchive.noirlab.edu/portal/search/">NOIRLab Astro Data Archive</a> (DECam, 2019A-0101). Reference positions from <a href="https://irsa.ipac.caltech.edu/data/Gaia/dr3/gaia_dr3_source_colDescriptions.html">Gaia DR3</a> (ESA/DPAC, via NASA/IPAC IRSA).</p>
