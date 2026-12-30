---
layout: note
permalink: /notes/telescope-on-the-moon/
title: "What would a large telescope on the Moon look like?"
kind: Thought
topic: Optical interferometry
excerpt: "A movable optical array could change its baselines as the target changes. After relocating a telescope, how would the array recover the interference fringes?"
---

A telescope on the Moon would have solid ground for its supports and a line of sight free of terrestrial atmospheric turbulence and absorption. The difficulty is assembling, aligning and maintaining a large optical system far from Earth. How much of that work could be completed before launch?

## Building up the aperture

One approach is an optical counterpart to [ALMA](https://almascience.nrao.edu/about-alma/alma-basics). A first deployment could consist of a few small telescopes, each assembled and tested on Earth. Further missions could add telescopes or extend the array. Movable platforms would allow different configurations for different targets.

A hundred **2 m telescopes** have the same geometric collecting area as a single **20 m telescope**. The comparison ends at collecting area. Each pair of telescopes samples a spatial frequency set by the length and orientation of its projected baseline. Long baselines resolve fine detail. Shorter ones recover structure on larger angular scales. Moving a few telescopes could fill gaps in that sampling without adding mirror area.

## What has to move?

The proposed layout separates the collecting telescopes from the beam combiner, power supply and communications equipment. Solar panels and batteries could stay in place when a telescope moves. A laser link could send the data to a relay satellite in Earth orbit, with a microwave downlink to the ground.

Integrated photonics could reduce the mass of the beam combiner and spectrograph. An arrayed waveguide grating could disperse the combined light into spectral channels. Those channels would also help locate the interference fringes by measuring how the phase changes with wavelength.

## Recovering the fringes

Moving a telescope changes the geometric path difference between its beam and every other beam. The first step is to measure the new baseline and adjust the [optical delay](https://www.eso.org/sci/facilities/paranal/telescopes/vlti/subsystems/delaylines.html) until the wave packets overlap. A fringe tracker must then follow much smaller path changes as the target moves across the sky and the structure heats or cools.

A buoyancy tank on Earth could help rehearse handling and assembly under reduced apparent weight. Optical alignment and thermal stability require separate tests. Dust on the optics, mirror deformation and drift in the beam transport system can all reduce fringe visibility even in vacuum.

A useful first demonstration would be to move one telescope, reacquire fringes on a reference star and measure how long it takes to recover the previous calibration precision. That time sets a practical limit on how often the array could change configuration.

<p class="note-sources">A related lunar interferometer concept is NASA’s <a href="https://hires.gsfc.nasa.gov/aesi/index.html">Artemis-enabled Stellar Imager</a>.</p>
