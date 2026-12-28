---
layout: entry
title: "Flight delay prediction at scale"
description: Spark pipeline on a year of US flights and weather, without data leakage.
importance: 6
category: engineering
img: assets/img/projects/flight-delays.png
card_img: assets/img/projects/flight-delays-card.jpg
caption: "From our report: share of flights delayed by 15 minutes or more, by day and hour of departure. Delays build up through the day."
stack: [PySpark, HDFS, MLlib]
facts:
  - [When, "October to December 2026"]
  - [Where, "ÉTS Montréal"]
  - [Course, "Big Data Analytics"]
  - [Team, "Henri Bost, Nadir Haloui and me"]
---

**Problem.** Predict before departure whether a flight will leave at least 15 minutes late, using only information that is available at that moment.

**What we did**

- Processed 7 million US flights from 2024 (BTS) and hourly weather reports (NOAA) for the 40 busiest airports, with PySpark and HDFS.
- Matched each of the 5 million flights we kept with the last weather report known before its departure, to avoid data leakage.
- Trained logistic regression, random forest and gradient-boosted trees on January to September, and tested them on October to December.
- Replayed a day of flights with Spark Structured Streaming to score the risk as they come in.

**Result.** The best model, gradient-boosted trees, reaches a ROC AUC of **0.653** on 1.29 million unseen flights. In the 10% of flights it ranks as most at risk, 32% were late, against 6% in the lowest 10%. Weather adds little overall, and more on bad-weather days.

**Limits.** The model doesn't know whether the incoming aircraft is already late, which is the main cause of delays.
