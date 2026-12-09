---
layout: project
title: Truss Bridge Design 
permalink: /projects/statics/
description: Design and evaluation for pedestrian bridge with specified requirements.
technologies:
  - December 2026
featured: true   # change to true to always show this project on your home page
image: /assets/images/park.jpeg
imagealt: Howe bridge design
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

Grade 250 structural steel was selected as the bridge material because of its high strength, stiffness, durability, and suitability for structural applications. Steel can withstand significant tensile and compressive forces while maintaining relatively small deformations. Its availability and ease of fabrication also make it a practical choice for the bridge design. A 50 × 50 × 3 mm square hollow structural section was selected for all truss members. Using the same cross-section throughout the structure simplifies fabrication and assembly. The hollow shape provides structural strength while reducing material usage compared with a solid square section. Its symmetrical geometry also provides equal resistance to bending about both principal axes. The section has elastic modulus of 200 GPa, yield strength of 250 MPa, and density of 7850 kg/m².
  


**Analysis**

![Material]({{ '/material.png' | relative_url }})
![Rxns]({{ '/rxns.png' | relative_url }})
![Internal]({{ '/internal.png' | relative_url }})
![Fos]({{ '/fos.png' | relative_url }})

**Conclusion**

The proposed Howe truss bridge provides a strong and lightweight design that meets the project requirements. Before construction, corrosion protection should be applied to improve the bridge's durability, and the design should be further verified to ensure that deflection remains within the allowable limit, all connections are adequately designed, and lateral bracing is included for stability. 
