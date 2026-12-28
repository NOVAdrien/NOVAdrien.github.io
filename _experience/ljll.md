---
layout: entry
title: "Research intern, numerical modelling"
description: Modelling the beating of a bronchial cilium at the Laboratoire Jacques-Louis Lions.
img: assets/img/experience/ljll.png
caption: "From our report: largest angle reached by the first rod, for each frequency (horizontal) and strength (vertical) of the activation. The bright area is a resonance."
stack: [Python, Lagrangian mechanics, Fourier analysis]
facts:
  - [When, "May to June 2025"]
  - [Where, "LJLL, Sorbonne Université, Paris"]
  - [Type, "Research internship"]
  - [Supervisor, "Fabien Vergnet"]
  - [Team, "Kareem Abi Kaedbey, Alain Mouawad and me"]
---

**Problem.** Cilia are tiny hairs that beat to clear our airways. One hypothesis, the "geometrical clutch", says that their own bending switches their motors on and off. We tested it on a mechanical model.

**What we did**

- Modelled a cilium as a chain of rigid rods joined by springs, and derived its equations of motion with Lagrangian mechanics.
- Added viscous friction, a periodic activation, and an inhibition that depends on the angle between the rods.
- Simulated the chain in Python, and checked the oscillations and the conservation of energy.
- Swept the frequency and strength of the activation to find how the chain responds.

**Result.** With two rods, Fourier analysis shows two natural frequencies, at about 0.3 Hz and 1.7 Hz.
