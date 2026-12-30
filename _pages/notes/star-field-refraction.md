---
layout: note
permalink: /notes/star-field-refraction/
title: "Can a star field reveal atmospheric refraction?"
kind: Small project
topic: Astrometry
excerpt: "The same stars were photographed at nearly the same altitude six days apart. The direction of the zenith rotated by 81.6° on the detector. Did the distortion rotate with it?"
thumbnail: /images/notes/cecilia/wasp-36.png
thumbnail_alt: "The WASP-36 field on 17 December. Circles mark the 21 stars matched in both exposures."
---

Atmospheric refraction changes the apparent shape of the [setting Sun]({{ '/notes/sunset-refraction/' | relative_url }}). In a star field, the same effect should reduce the separation of two stars along the direction of the zenith. A camera can also distort their separation. How can the two effects be distinguished?

## A change in direction at nearly constant altitude

A distortion fixed to the detector stays in the same detector coordinates. The direction of atmospheric compression follows the zenith. Observations of the same field on opposite sides of its passage across the sky can therefore provide quite different tests of the two effects.

[Two exposures of WASP-36]({{ '/images/notes/cecilia/wasp-36-pair.png' | relative_url }}) on 17 and 23 December 2026 shared 21 reference stars. The field was at altitudes of 25.48° and 25.75°, yet the zenith direction rotated by **81.6°** on the detector.

A rotation of the compression axis by nearly a right angle should reverse the sign of the measured shear. After correcting for fixed distortion and colour-dependent refraction, the cross component of the shear changed from +918 to −1,303 parts per million. The fit allowed the shear direction to vary freely.

## Testing the prediction in other fields

The full sample covered 101 exposures from MicroObservatory’s Cecilia telescope over 14 nights. Gaia DR3 provided the reference positions. Each test excluded one entire field and its observing dates from calibration. Within each image, one set of stars determined the position, rotation and scale of the field. A separate set of 357 stars across the seven fields supplied 3,111 test positions.

<figure class="note-plot">
  <img src="{{ '/images/notes/cecilia/seven-fields.svg' | relative_url }}" width="510" height="333" alt="Adding geometric refraction reduced the median position error in all seven fields. TrES-5 showed the largest decrease, from 408 to 313 milliarcseconds.">
  <figcaption>Each row shows the field excluded from calibration. Both models include a fixed detector distortion and a colour term.</figcaption>
</figure>

Adding geometric refraction along the zenith direction improved the prediction in all seven fields. The median position error fell from **309.9 to 266.6 milliarcseconds**. Rotating the correction by 45° and repeating the fit gave 310.9 milliarcseconds, almost exactly the starting value.

## How well does the camera calibration transfer?

A second comparison kept both atmospheric terms and removed the fixed detector map. The median error was then 263.1 milliarcseconds. Adding the map improved the median in only three fields and raised the overall median slightly to 266.6 milliarcseconds.

The zenith direction was a useful predictor across fields. The fixed map was less consistent. Telescope flexure can also vary with pointing, and the same stars fell on different parts of the detector in the two WASP-36 exposures. Separating those effects requires more than a single pair of images.

<p class="note-sources">Data from <a href="https://waps.cfa.harvard.edu/microobservatory/MOImageDirectory/ImageDirectory.php">MicroObservatory</a> (CfA) and <a href="https://doi.org/10.26093/cds/vizier.1355">Gaia DR3</a> (ESA/DPAC, via VizieR).</p>
