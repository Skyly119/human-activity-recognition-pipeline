# Human Activity Recognition Pipeline

**Course:** CMU 14-757: Introduction to Machine Learning with Adversaries in Mind  
**Assignment:** Homework 5  
**Topic:** Time-Series Classification, Vector Quantization, IoT Data Engineering

---

## Overview

This project implements an end-to-end pipeline to classify human activities (e.g., walking, brushing teeth) using raw **3D accelerometer data** from wrist-worn devices. It focuses on the **Data Engineering** challenges of processing raw sensor signals: ingesting unstructured files, handling variable-length time series, and engineering features via Vector Quantization.

## The Dataset

- **Input:** Thousands of `.txt` files containing 3-axis (x, y, z) accelerometer signals of arbitrary duration.
- **Classes:** 14 distinct activities (e.g., `Brush_teeth`, `Climb_stairs`, `Walk`).
- **Structure:** Hierarchical directory structure simulating a raw data lake.

## Pipeline Architecture

### 1. Data Ingestion (ETL)
Built a file crawler to traverse the directory structure, ingesting raw text files and extracting labels automatically.

### 2. Signal Segmentation
Sliced continuous, variable-length signals into fixed-length time windows with overlap to standardize input and capture local temporal patterns.

### 3. Vector Quantization (Feature Engineering)
Implemented a **Bag-of-Features** approach adapted for time-series data:
- **Clustering:** Used **K-Means** on segments to learn a dictionary of primitive motion patterns.
- **Histogram Generation:** Mapped segments to cluster centers.
- **Feature Construction:** Converted variable-length traces into fixed-length histograms of motion primitives.

### 4. Classification
Trained supervised models (Random Forest/SVM) on the engineered histograms and evaluated performance using Accuracy metrics and Confusion Matrices.

## Key Highlights

*   **Real-World Data Engineering**: Handles raw, unstructured files rather than pre-cleaned CSVs.
*   **IoT Context**: Simulates the backend logic of fitness trackers and smartwatches.
*   **Advanced Feature Engineering**: Transforms raw signals into semantic features using Vector Quantization.

## Tech Stack

*   **Python**: Core logic.
*   **NumPy & Pandas**: Data manipulation.
*   **Scikit-Learn**: Clustering and classification.
*   **Matplotlib/Seaborn**: Visualization.
