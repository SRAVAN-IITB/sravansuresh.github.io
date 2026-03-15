---
title: "Efficient Compressive Sensing via Convolutional Sparse Support Estimation"
date_range: "Mar 2025 – Apr 2025"
type: "Course Project"
category: technical
advisor: "Prof. Ajit Rajwade"
priority: 5
tags: [Compressive Sensing, CNN, FISTA, Image Processing, COVID-19 Detection]
---

Implemented the **CSEN framework** for sparse support estimation in compressive sensing, achieving state-of-the-art recovery quality with significant speedups.

## Overview

Course project for **CS754: Advanced Image Processing** under Prof. Ajit Rajwade at IIT Bombay.

## Key Contributions

- Implemented the **CSEN** framework using a compact **CNN** to directly map measurements to support, achieving a **0.945 F1-score** on MNIST at a low 0.25 measurement rate
- Developed a **Weighted FISTA** algorithm that enhanced MNIST reconstruction quality by **+9.8 dB SNR** and achieved a **2x speedup** over the traditional baseline
- Adapted the framework for **representation-based classification**, achieving **97.6% accuracy** on COVID-19 detection
- Extended its use as a learned prior to guide weighted **Total Variation** minimization for recovering natural images

## Technologies

`PyTorch` · `CNN` · `FISTA` · `Compressive Sensing` · `Total Variation` · `NumPy`

---

*Detailed write-up coming soon.*
