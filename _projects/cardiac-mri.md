---
layout: entry
title: "Cardiac MRI segmentation"
description: Semi-supervised U-Net for the ACDC dataset.
importance: 3
category: research
img: assets/img/projects/cardiac-mri.svg
caption: "Illustration: the three regions to segment, the right ventricle (blue), the myocardium (green) and the left ventricle (yellow)."
stack: [PyTorch, U-Net]
facts:
  - [When, "October 2026 to present"]
  - [Where, "ÉTS Montréal"]
  - [Course, "Deep Learning for Computer Vision"]
  - [Status, "In progress"]
---

**Problem.** Segment the left and right ventricular cavities and the left ventricular myocardium in cine MRI, at end-diastole and end-systole, when only a small share of the images is labelled.

**What I'm doing**

- Developing a U-Net for the segmentation task.
- Designing a semi-supervised training pipeline that uses 204 labelled and 1,004 unlabelled slices, with data augmentation and regularisation.
- Adapting the segmentation network through transfer learning to classify scans into five diagnostic groups.
