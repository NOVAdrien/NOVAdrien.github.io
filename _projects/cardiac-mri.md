---
layout: entry
title: "Cardiac MRI segmentation"
description: Segmenting the heart and classifying diseases with few labelled images.
importance: 3
category: research
img: assets/img/projects/cardiac-mri.jpg
card_img: assets/img/projects/cardiac-mri-card.jpg
caption: "Example from our report: post-processing removes an area that the network took for the right ventricle. Images from the ACDC dataset (Bernard et al., IEEE Transactions on Medical Imaging, 2018)."
stack: [PyTorch, U-Net, Semi-supervised learning]
facts:
  - [When, "October to December 2026"]
  - [Where, "ÉTS Montréal"]
  - [Course, "Deep Learning for Computer Vision, Prof. José Dolz"]
  - [Team, "Henri Bost, Dylan Sanson and me"]
links:
  - ["Code on GitHub", https://github.com/Henri-04/cardiac-mri-segmentation-diagnosis]
---

**Problem.** Outline the two ventricles and the heart muscle on MRI scans, then use these outlines to suggest a diagnosis, when only 12 patients out of 66 are labelled.

**What we did**

- Trained a U-Net on 204 labelled and 1,004 unlabelled slices. The network first learns to fill in hidden parts of images, then trains with a Mean Teacher.
- Cleaned the predictions with test-time augmentation, a denoising autoencoder, and a filter that keeps the largest region of each structure.
- Classified patients into five diagnostic groups from nine clinical measures taken on the segmentations.
- Ran the training on the Fir cluster of the Digital Research Alliance of Canada.

**Result.** On the validation images, the segmentation reaches a Dice score of **0.907**, and post-processing cuts the Hausdorff distance by 31%, from 6.91 to 4.79 pixels. The diagnosis reaches **87.9% accuracy** in cross-validation.

**Limits.** These figures come from small samples: 4 patients for the segmentation and 66 for the diagnosis.
