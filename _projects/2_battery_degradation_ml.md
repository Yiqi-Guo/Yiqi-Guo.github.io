---
layout: page
title: Battery Data Analytics & Anomaly Detection
description: Python pipelines and anomaly detection on NASA lithium-ion battery data.
importance: 2
category: research
# img: assets/img/projects/battery-cover.jpg # card thumbnail; a results plot works well
---

**Research Assistant** · Wilson College of Textiles, NC State University · Feb. 2026 – present

## Overview

Lithium-ion batteries degrade over many charge and discharge cycles, and unusual behavior can signal a fault. This project detects anomalies in multi-cycle battery data by combining machine learning with domain features from battery degradation and impedance.

## What I built

- **Independently** built Python data-processing pipelines to clean and align multi-cycle **NASA lithium-ion battery data** across charge, discharge, and impedance records.
- Applied battery degradation and impedance concepts to **engineer features**, and implemented **Local Outlier Factor**, **Isolation Forest**, and **time-series methods** for anomaly detection.
- Investigated **false positives and missed anomalies** by comparing model outputs with degradation features and impedance measurements across multiple battery cells.

## Tech stack

Python · Pandas · NumPy · scikit-learn · time-series analysis

{% comment %}
TODO: a plot of detected anomalies over battery cycles is a great image for this page.
Put it in assets/img/projects/, then delete this comment line and the matching endcomment line.

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/battery-anomalies.png" title="Detected anomalies across cycles" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
{% endcomment %}
