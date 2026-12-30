---
layout: note
permalink: /notes/visible-ao/
title: "Could an electro-optic coronagraph also correct the wavefront?"
kind: Thought
topic: "Adaptive optics · Coronagraphy"
excerpt: "A metasurface could shape the stellar halo while a voltage-controlled index gradient corrects the wavefront. Can an achromatic design keep both functions working across the same band?"
---

A deformable mirror changes the optical path across a telescope pupil. A [coronagraphic phase plate](https://arxiv.org/abs/1807.11242) also changes the phase across the pupil, in this case to redistribute starlight away from a region of the image where a planet might be visible. Could a single element apply both phase patterns and update one of them as the wavefront changes?

## Where the photonic lantern fits

The original question concerned the stellar halo left after adaptive optics correction at visible wavelengths. Some of this light couples poorly into a single-mode fibre. A photonic lantern can accept several modes and distribute the light among single-mode outputs. Changes in the relative intensities can reveal [residual wavefront aberrations](https://arxiv.org/abs/2208.10563). Each extra output also adds detector noise. The useful number of ports depends on which aberrations their signals can distinguish.

A pyramid wavefront sensor and deformable mirror would provide the initial correction. The lantern would measure the residuals and guide an electro-optic coronagraph in the second stage. A separate fibre nuller downstream could further suppress stellar leakage.

## From a focal-plane mask to an active pupil

A focal-plane mask must resolve structure on the scale of the stellar diffraction pattern. A relay could magnify that pattern to accommodate a coarser electrode pitch. The alternative explored here is to place the device in a reimaged pupil and design its phase pattern for that plane.

A **metasurface** could supply the fixed phase profile that creates a dark region in the image. An array of electrodes would use the **Pockels effect** to vary the local refractive index. The resulting gradient-index (GRIN) profile would adjust the optical path across the pupil. In this design, GRIN describes the spatial pattern written by the electrodes. The pattern changes with the residual wavefront.

## Can one plate serve two spectral requirements?

A fixed optical path error produces a phase error proportional to 1/λ. Ideally, the coronagraphic phase pattern would remain nearly constant across the observing band. A voltage map that satisfies both requirements at one wavelength may leave substantial stellar leakage at another.

The analogy with an **achromatic doublet** suggests combining two independently driven materials with different electro-optic dispersion. If their responses differ sufficiently, two voltages per location could match both the required phase and its wavelength derivative at the centre of the band.

A third layer could help control the curvature of that response with wavelength. [Cascaded metasurfaces](https://www.nature.com/articles/s41377-020-0335-7) offer another way to shape the dispersion. The useful number of layers depends on how much the extra control reduces stellar leakage once transmission losses and stray light are included.

## What would limit the correction?

At a given index change, a thicker crystal gives a larger optical path change. Yet the fine structure of the electrode field decays with depth, and neighbouring electrodes can influence the same region. Increasing the thickness may therefore improve the phase range for broad patterns while doing little for fine ones.

A first test would measure the phase response to each electrode at several wavelengths and both polarisations. Those measurements would show which spatial patterns the plate can reproduce. The optical comparison would then use the same input aberrations for the integrated plate and a separate corrector and coronagraph, measuring both stellar leakage and planet throughput.
