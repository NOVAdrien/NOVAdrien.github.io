---
layout: entry
title: "METEORIX: onboard meteor detection"
description: Benchmarking real-time object detectors for a nanosatellite.
importance: 1
category: research
img: assets/img/projects/meteorix.svg
caption: "Illustration: a detector frames a meteor seen from orbit."
stack: [YOLO, DETR, Edge AI]
facts:
  - [When, "October 2025 to present"]
  - [Where, "Polytech Sorbonne / LIP6, Paris"]
  - [Role, "Research project, co-author of the paper"]
  - [Status, "In progress"]
---

**Problem.** A nanosatellite can't send every image it takes back to Earth, so it has to decide on board which ones contain a meteor. That means running a detector with very little compute and bandwidth.

**What I did**

- Built benchmarking pipelines that measure latency, throughput and accuracy of real-time detectors.
- Compared YOLO26n, DETR-ResNet-50 and RF-DETR Small.
- Automated the evaluation on 1,382 validation images, with confidence and IoU threshold sweeps and an analysis of errors on out-of-distribution images.

**Next.** Running on an embedded device is a mid- to long-term goal.

**Paper in preparation (co-author).** _Onboard Meteor Detection Using Embedded Vision and Deep Learning: A Comparative Study of YOLO26, DETR-ResNet-50, and RF-DETR._
