---
layout: page
title: Multi-Class Sentiment Analysis & Clustering
description: BERT sentiment classification plus clustering of 50,000 YouTube comments. BERT reached 88.7% accuracy vs. 83% for SVM.
importance: 3
category: projects
---

**Team project · Feb. – Apr. 2025**

[Source on GitHub](https://github.com/Yiqi-Guo/Multi-Class-Sentiment-Analysis-and-Clustering)

## Overview

A hybrid, two-stage NLP pipeline that combines **BERT-based three-class sentiment classification** with **clustering** of social media text, using Twitter data and **50,000 YouTube comments from 500 videos**.

## My part

- Developed the **clustering component** using **K-means++**, with **hierarchical clustering for outliers**, integrating video metadata.
- Defined the **dataset foundation**: identified features and the three-class sentiment target, and profiled class distributions and bias.
- Designed **preprocessing**: tokenization, stopword removal, language filtering, and deduplication.
- Documented dataset sources, characteristics, and **ethical-bias considerations**.

## Results

- The team's fine-tuned **BERT** classifier reached **88.7% accuracy**, outperforming an **SVM baseline (83%)**.
- Clustering surfaced content-specific patterns: **music-dominated clusters skewed positive (64%)**, while **news and politics skewed negative (45%)**.

## Tech stack

Python · BERT · scikit-learn · K-means++ · hierarchical clustering · Pandas
