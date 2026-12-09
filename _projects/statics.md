---
layout: project
title: statics 
description: Truss Design
technologies:
  - n/a
featured: true   # change to true to always show this project on your home page
image: /assets/images/radio-machine-cad.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

**Executive Summary**

The objective of this project is to design a lightweight pedestrian bridge capable of spanning a 12 m gorge while safely supporting a total vertical pedestrian load of 30 kN. 
The proposed solution is a symmetrical steel Howe truss bridge.
This design was developed by establishing the truss geometry, calculating the forces in each member, and selecting appropriate cross sectional dimensions, and the structure was evaluated for yielding, buckling, vertical deflection, and total structural mass. Three design iterations were compared to reduce material usage while maintaining the required structural performance.

**Design Requirements** 

![Table]({{ '/table.png' | relative_url }})

**Initial Design Thoughts**

Before selecting a final design, two possible configurations were considered.

Warren truss: Uses fewer members and has a relatively simple design. However, its diagonal members alternate between tension and compression, which can make member sizing and buckling considerations more complicated.

![Warren]({{ '/warren.png' | relative_url }})

Howe truss: Unlike a basic Warren truss that relies only on angled diagonals, a Howe truss includes vertical tension posts at every panel point, providing direct attachment points to support the bridge deck and reducing local bending in the chords without needing extra framing. Additionally, while diagonal members in a Warren truss alternate between tension and compression as heavy traffic moves across the span, a Howe truss keeps its diagonals consistently in compression and its verticals in tension under gravity loads, which simplifies joint detailing, reduces fatigue concerns from reversing stresses.

![Howe]({{ '/howe.png' | relative_url }})

**Proposed Howe Design**

![Proposed]({{ '/proposed.png' | relative_url }})

This satisfies the bridge span, truss height, and bridge width requirements in the design specifications.

**Analysis**

![Material]({{ '/material.png' | relative_url }})
![Rxns]({{ '/rxns.png' | relative_url }})
<iframe src="{{ '/material.pdf' | relative_url }}" 
        width="100%" 
        height="600px">
</iframe>

