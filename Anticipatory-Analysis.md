# Anticipatory Analysis

This page summarises *anticipation latency*: how early the system commits to the human’s intended target relative to object contact.

## Key results

**N (test events):** 357

| Metric | Value (s) |
|---|---:|
| Median | 0.328 |
| Mean | 0.360 |
| SD | 0.136 |
| MAD | 0.086 |
| 25% | 0.284 |
| 75% | 0.409 |
| Min | 0.063 |
| Max | 0.966 |
| Skewness | 1.63 |
| Kurtosis | 3.65 |

**Main takeaway:** the system typically anticipates **~0.33 s** before contact, with most detections concentrated in a tight window (**0.28–0.41 s**).

---

## Interpretation

### Anticipation window
A median latency of ~0.33 s means the robot usually predicts the human’s target about one third of a second before contact. This sits in a practical range for real-time collaboration (early enough to avoid conflicts, not so early that it becomes unstable).

### Distribution shape
The latency distribution is **right-skewed** (skewness 1.63), meaning:
- most predictions cluster around **0.3–0.4 s**
- a smaller set of trials occurs later, likely when motion cues are less clear

Kurtosis is slightly heavy-tailed (3.65), indicating a small number of longer-latency cases. The **MAD (0.086 s)** is much smaller than SD, showing the bulk of detections is stable, and outliers are not dominating.

### Consistency across objects
Latency is similar across object targets, suggesting the model does not depend strongly on any single object configuration.

## Plots

### 1) Histogram (overall distribution)

<img alt="latency_histogram" src="https://github.com/user-attachments/assets/7634f450-3419-4e8b-b196-fbcdf38b9867" />

### 2) ECDF (reliability over latency)
Most detections occur before ~0.4 s.

<img alt="latency_ecdf" src="https://github.com/user-attachments/assets/aeb02b2a-1811-4782-abcd-0ae2b6474a23" />

### 3) Boxplot by object (consistency across targets)
Prediction timing is similar for each object.

<img alt="latency_boxplot_by_object" src="https://github.com/user-attachments/assets/6fcee1ee-e77b-4d25-ba51-a8bd3f9dbc70" />

### 4) Density plot (shape + tail)

<img alt="latency_density" src="https://github.com/user-attachments/assets/7fce5668-1d3e-4938-905a-f48059003422" />

### 5) Latency over time (drift / stability)

<img alt="latency_over_time" src="https://github.com/user-attachments/assets/f352293d-59d6-4ce2-8e14-015fb89c0f16" />

### 6) Outlier diagnostics

<img alt="latency_outliers" src="https://github.com/user-attachments/assets/50413317-12b5-41cc-9072-279fcfee199f" />

