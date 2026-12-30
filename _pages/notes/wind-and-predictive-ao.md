---
layout: note
permalink: /notes/distributed-predictive-ao/
title: "Can we measure turbulence before it reaches the telescope?"
kind: Small project
topic: Distributed predictive AO
excerpt: "Could auxiliary telescopes on circular tracks follow the wind? Simulations compare rings, upwind sectors and a linear array at different prediction intervals."
thumbnail: /images/notes/upwind-array.svg
thumbnail_alt: "Eight small telescopes arranged in an arc upwind of a 39 m telescope."
---

At a wind speed of 10 m/s, a turbulent layer moves 5 m in half a second. A small telescope looking at the same guide star from an upwind position could sample part of the wavefront before it enters the main aperture. How much does that measurement add to the history already recorded by the main wavefront sensor (WFS)?

## From a ring to movable stations

A uniform ring covers all wind directions, but only part of it lies upwind at any given time. One proposal was to put the auxiliary telescopes on **concentric circular tracks**. Stations on successive tracks could line up along the wind to follow the same disturbance, or be staggered to cover more of the incoming wavefront.

The stations would move between observing sequences, settle and reacquire their guide stars. Different layers can have different wind directions, and a station in the dome wake may see turbulence that never crosses the main beam. The choice of position therefore depends on which layer the array is intended to sample.

## Which positions helped?

The [first experiment](https://github.com/xhvoid/distributed-predictive-ao/blob/main/experiments/fixed_sector_results.json) held each layout fixed during a run. Every auxiliary layout used eight 0.5 m telescopes and the same photon budget. Two linear minimum mean square error predictors used the same main WFS measurements. One also received the auxiliary measurements.

The table gives the **500 ms forecast error** in nm RMS of optical path difference for a single frozen layer, a 39 m pupil and an 8 × 8 main WFS. The last column covers only the area entering the pupil during the forecast interval. Radii are measured from the pupil centre. The two-ring layout split the eight telescopes evenly between two 36° arcs.

| Layout | Full pupil | Incoming |
|:---|---:|---:|
| Main sensor alone | 44.26 | 78.07 |
| 36° sector, 18.5 m | 43.38 | 76.96 |
| Full ring, 20.2 m | 42.82 | 73.75 |
| 36° sector, 20.2 m | 41.45 | 69.85 |
| 110° sector, 20.2 m | 40.89 | 67.73 |
| Two arcs, 20.2 and 23.6 m | 40.93 | 67.55 |
| 36° sector, 23.6 m | 41.16 | 68.24 |
| 36° sector, 20.2 m, rotated 60° | 43.16 | 75.04 |
| Full ring, 65 m | 44.26 | 78.08 |

The 110° sector gave the lowest whole-pupil error. The two arcs gave a slightly lower error in the incoming region. The stations near the pupil edge were virtual positions inside the enclosure footprint. Moving the ring out to 65 m left the error almost unchanged from the main sensor alone.

The 500 ms interval was the longest tested. With or without the narrow upwind sector, the forecast still met the study’s accuracy criterion at that point. A smaller error at 500 ms leaves open how much longer the forecast would remain useful.

## How old is an upwind measurement?

<figure class="note-plot">
  <img src="{{ page.thumbnail | relative_url }}" width="510" height="266" alt="The simulated layout viewed from above. Wind blows from eight upwind apertures towards the 39 m pupil at 10 m/s.">
  <figcaption>The exterior sector in the 39 m simulation. The eight 0.5 m telescopes are 65 m from the centre of the main telescope. Their markers are enlarged.</figcaption>
</figure>

At 65 m radius, the shortest gap between aperture edges is 45.25 m. At 10 m/s the crossing takes about **4.5 seconds**, even when the forecast looks only **3 milliseconds** ahead.

A [second study](https://github.com/xhvoid/distributed-predictive-ao/blob/main/reviews/evidence/decisive-test/README.md) used 48 lenslets across the 39 m pupil. At 500 ms, the exterior sector reduced whole-pupil mean squared error by **29.9%** under frozen flow. With scale-dependent evolution based on Gemini South measurements, the gain fell to **0.041%**. A line of eight telescopes 16 m upwind of an 8 m telescope gave 6.07% at 500 ms under the same decay model.

At 3 and 10 ms, the whole-pupil gain for both exterior layouts stayed below **0.002%** whether the decay rate was constant or varied with spatial scale. Most of the wavefront needed for these short forecasts was already in view. These are offline predictions of optical path difference.

## Which wind should the array follow?

A [ten-layer simulation](https://github.com/xhvoid/distributed-predictive-ao/blob/main/reviews/evidence/coherence-scaling/README.md) tested the 65 m sector with a common guide star. At 500 ms, the error variance in the incoming region fell by 3.61% when all layers moved in the same direction. Rotating the wind direction by 10° between successive layers reduced the gain to 2.62%, even with frozen flow.

The results give little support for moving telescopes around the dome solely to predict the next wavefront. A different use for two tracks would be to measure how quickly the same disturbance changes between stations and use that information to update the wind and decay models.

[Simulation and results on GitHub](https://github.com/xhvoid/distributed-predictive-ao)
