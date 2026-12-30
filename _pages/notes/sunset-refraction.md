---
layout: note
permalink: /notes/sunset-refraction/
title: "Can the refractive index of air be measured from a sunset?"
kind: Small project
topic: Atmospheric optics
excerpt: "The setting Sun appeared 13.2% shorter than it was wide. Six photographs and a balloon sounding from Nanjing give an estimate of air refractivity and its sensitivity to the solar limb."
thumbnail: /images/notes/meishan/170202.png
thumbnail_alt: "The flattened solar disc at Meishan, shown in false colour from the blue sensor samples."
# Local EXIF times. Angles in degrees, flattening in percent.
frames:
  - {frame: "165955", time: "16:59:57", altitude: "1.00", measured: "10.11", reference: "10.26", fitted: "10.54"}
  - {frame: "170031", time: "17:00:32", altitude: "0.89", measured: "10.16", reference: "10.72", fitted: "11.01"}
  - {frame: "170101", time: "17:01:02", altitude: "0.79", measured: "11.47", reference: "11.13", fitted: "11.43"}
  - {frame: "170133", time: "17:01:34", altitude: "0.69", measured: "12.07", reference: "11.58", fitted: "11.89"}
  - {frame: "170202", time: "17:02:03", altitude: "0.60", measured: "13.22", reference: "12.00", fitted: "12.33"}
  - {frame: "170232", time: "17:02:33", altitude: "0.51", measured: "12.80", reference: "12.46", fitted: "12.79"}
---

At 17:02 on 27 December 2026, the Sun appeared **13.2% shorter than it was wide** from Meishan in Ma’anshan, China. Near the horizon, rays from the lower limb bend more than rays from the upper limb. Both edges appear higher in the sky, but the lower one rises farther. Their difference in displacement compresses the disc vertically.

The flattening is the fractional difference between the horizontal and vertical diameters, measured relative to the horizontal diameter. A change in the overall image scale cancels in this ratio. How much information about the atmosphere survives in that single number?

## Six measurements of the solar disc

The sequence consists of 35 raw photographs taken with a Xiaomi 17T Pro. The steepest drop in log intensity gave a measurable limb in 18 frames. Six frames contained enough detail to fit the full disc. Only those six entered the refractive index estimate.

{% include sunset-frames.html %}

## Working back to the refractive index

A weather balloon launched in Nanjing measured temperature, pressure and humidity as a function of height. These profiles give an estimate of the refractive index *n* at 460 nm. Tracing rays from the upper and lower limbs through this atmosphere predicts how the apparent diameter changes as the Sun sets.

At a geometric altitude of 0.60°, the original profile predicted **12.0%** flattening. A single photograph cannot determine how the refractive index varies at every height. The fit therefore kept the shape of the Nanjing profile fixed and scaled the refractivity, *n* − 1, by the same factor at all heights.

Across the six frames, the best fit gave an effective refractive index of **1.000302** at the observing site. The original profile gave **1.000292**. Expressed as refractivity, the estimates were 301.6 and 292.1 parts per million (ppm).

## Where is the edge of the Sun?

Leaving out each consecutive pair of frames in turn gave a statistical standard error of 9.6 ppm, close to the 9.5 ppm difference between the estimates. Changing the definition of the limb had a larger effect. Using the log-intensity gradient on the same six frames raised the estimate by **15.8 ppm**.

The photographs are consistent with the Nanjing profile at this precision. The balloon was launched 48 km away and more than two hours later. The measurements cannot distinguish a local difference in atmospheric structure from the effect of locating the limb.

[Measurements, fit and uncertainties (one-page PDF)]({{ '/files/notes/meishan-sunset.pdf' | relative_url }})
