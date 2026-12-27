---
layout: page
title: "METEORIX: onboard meteor detection"
description: Benchmarking real-time object detectors for a nanosatellite.
importance: 1
category: research
stack: [YOLO, DETR, Edge AI]
---

_Polytech Sorbonne / LIP6, October 2025 to present_

**Problem.** A nanosatellite can't send every image it takes back to Earth, so it has to decide on board which ones contain a meteor. That means running a detector with very little compute and bandwidth.

**What I did**

- Built benchmarking pipelines that measure latency, throughput and accuracy of real-time detectors.
- Compared YOLO26n, DETR-ResNet-50 and RF-DETR Small.
- Automated the evaluation on 1,382 validation images, with confidence and IoU threshold sweeps and an analysis of errors on out-of-distribution images.

**Status.** In progress. Running on an embedded device is a mid- to long-term goal.

**Paper in preparation (co-author).** _Onboard Meteor Detection Using Embedded Vision and Deep Learning: A Comparative Study of YOLO26, DETR-ResNet-50, and RF-DETR._
