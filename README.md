# anomaly-detection
obust Detection of Anomalies in Periodically Structured Data Using Adaptive Algorithms
📄 Overview

This repository contains the official implementation of the research paper:

“Robust Detection of Anomalies in Periodically Structured Data Using Adaptive Algorithms”

The paper proposes a real-time anomaly detection framework that integrates:

Additive Holt–Winters (HW)

Taylor’s Double Holt–Winters (TDHW)

Genetic Algorithm (GA) optimization

Adaptive positive-feedback learning mechanism

Modified MASE-based anomaly scoring

The method is designed for large-scale streaming data with seasonal patterns and achieves statistically significant improvements in detection accuracy.

🎯 Research Objective

The goal of this work is to improve anomaly detection in periodic time-series streams by:

Automatically optimizing smoothing parameters (α, β, γ, ω)

Dynamically optimizing threshold parameter (δ)

Introducing sliding-window parameters (k, n)

Modifying Hyndman’s MASE metric

Enabling positive-feedback adaptive learning

🧠 Proposed Method

The framework consists of four main stages:

Anomaly Annotation

GA-Based Parameter Optimization

Real-Time Detection Engine

Human Validation & Positive Feedback

Optimization is performed using real-valued Genetic Algorithms with a custom evaluation function prioritizing:

Maximum True Positives (TP)

Minimum False Positives (FP)

Minimum False Negatives (FN)

📊 Datasets Used

The proposed method is evaluated on:

Yahoo S5 Anomaly Detection Dataset

Numenta NAB Benchmark

NEIS (National Education Information System, North Macedonia)

SMU (Student Management System, Kosovo)

These datasets include synthetic, benchmark, and real-world streaming log data with daily and weekly seasonality.

📈 Performance Summary

The GA-enhanced TDHW model achieved:

Precision: 0.96

Recall: 0.91

F1-Score: 0.93

False Alarm Rate: 0.03

Statistical testing (paired t-test) confirmed improvements are significant at the 99% confidence level (p < 0.01).

Detection latency remains under 1 ms, suitable for real-time applications.

📂 Repository Structure
