---
layout: entry
title: "METEORIX: onboard meteor detection"
description: Benchmarking real-time object detectors for a nanosatellite.
importance: 1
category: research
img: assets/img/projects/meteorix.jpg
caption: "The steps of the project, from the dataset to the comparison of the detectors."
stack: [YOLO, DETR, Edge AI]
facts:
  - [When, "October 2025 to present"]
  - [Where, "Polytech Sorbonne / LIP6, Paris"]
  - [Origin, "Fourth-year industrial project at Polytech Sorbonne"]
  - [Role, "Benchmarking, co-author of the paper"]
  - [Status, "In progress"]
---

**Problem.** A nanosatellite can't send every image it takes back to Earth, so it has to decide on board which ones contain a meteor. That means running a detector with very little compute and bandwidth.

It began as my fourth-year industrial project at Polytech Sorbonne, and I have continued it since.

**What the project covers**

- Selecting, cleaning and annotating a dataset of meteor images.
- Fine-tuning three detectors: YOLO26n, DETR-ResNet-50 and RF-DETR Small.
- Benchmarking pipelines that measure latency, throughput and accuracy.
- An automated evaluation on 1,382 validation images, with confidence and IoU threshold sweeps and an analysis of errors on out-of-distribution images.
- Tests on annotated video sequences.

**Next.** Running on an embedded device is a mid- to long-term goal.

**Paper in preparation (co-author).** _Onboard Meteor Detection Using Embedded Vision and Deep Learning: A Comparative Study of YOLO26, DETR-ResNet-50, and RF-DETR._
