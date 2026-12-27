---
layout: page
title: "Flight delay prediction at scale"
description: Leakage-aware Spark pipeline on US flight and weather data.
importance: 2
category: engineering
stack: [PySpark, HDFS, MLlib]
---

_Big Data Analytics, ÉTS Montréal, October 2026 to present_

**Problem.** Predict a flight's delay before departure, using only information that is available at that moment.

**What I did**

- Engineered a distributed pipeline with PySpark, HDFS and Spark SQL over multi-gigabyte US flight records (BTS) and weather data (NOAA), designed to avoid data leakage.
- Built temporal features and time-window aggregations for delay regression and classification.
- Used Spark Structured Streaming and MLlib to simulate incoming flights and evaluate risk scoring in real time.

**Status.** In progress.
