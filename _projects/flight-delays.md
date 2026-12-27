---
layout: entry
title: "Flight delay prediction at scale"
description: Leakage-aware Spark pipeline on US flight and weather data.
importance: 6
category: engineering
img: assets/img/projects/flight-delays.svg
caption: "Illustration: a flight network with two delayed routes."
stack: [PySpark, HDFS, MLlib]
facts:
  - [When, "October 2026 to present"]
  - [Where, "ÉTS Montréal"]
  - [Course, "Big Data Analytics"]
  - [Status, "In progress"]
---

**Problem.** Predict a flight's delay before departure, using only information that is available at that moment.

**What I did**

- Engineered a distributed pipeline with PySpark, HDFS and Spark SQL over multi-gigabyte US flight records (BTS) and weather data (NOAA), designed to avoid data leakage.
- Built temporal features and time-window aggregations for delay regression and classification.
- Used Spark Structured Streaming and MLlib to simulate incoming flights and evaluate risk scoring in real time.
