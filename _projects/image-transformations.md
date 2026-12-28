---
layout: entry
title: "Image transformations in RISC-V assembly"
description: Rotating, translating and scaling images in C and assembly.
importance: 11
category: other
img: assets/img/projects/image-transformations.png
caption: "The sample image of the project, with its 90° and 180° rotations."
stack: [C, RISC-V assembly]
facts:
  - [When, "April to May 2025"]
  - [Where, "Polytech Sorbonne"]
  - [Course, "Computer architecture"]
  - [Team, "Kareem Abi Kaedbey and me"]
links:
  - ["Code on GitHub", https://github.com/NOVAdrien/Transformations-d-images-en-assembleur]
---

**Goal.** Rotate, translate and scale XPM images, first in C and then in RISC-V assembly.

**What we did**

- Used inverse pixel mapping: for each pixel of the output, the program computes where it comes from, so nothing outside the image is processed.
- Managed the image buffers and the registers by hand, and wrote the integer-to-text conversion needed to save the result.
- Debugged the assembly code by tracing its execution in RARS.
