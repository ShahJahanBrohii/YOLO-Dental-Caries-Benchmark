# Dental Cavity Detection Benchmark Dataset (YOLO Format)

[![Paper](https://img.shields.io/badge/Research-iComet--2026-blue)](https://#) 
[![Model](https://img.shields.io/badge/Model-YOLO26-green)](https://github.com/ultralytics/ultralytics)

This repository contains a Kaggle notebook of an audited and optimized dataset for **Dental Cavity Detection**, specifically formatted for YOLO (You Only Look Once) architectures. This dataset was used to benchmark performance between YOLOv8 and the state-of-the-art **YOLO26** for automated dental diagnostics.

## 📊 Dataset Overview
The dataset consists of ~33,800 medical intraoral images, categorized into two classes:
1. **Cavity**: Visible dental caries requiring clinical intervention.
2. **Non_Cavity**: Healthy tooth structures.

## 🛡️ Data Quality & Audit (The Cleaning Pipeline)
In medical AI, data integrity is paramount. This dataset has undergone a rigorous **Deep Audit** to ensure mathematical stability during training:

## The Notebook did

* **Coordinate Clipping:** All bounding boxes have been mathematically constrained to the $[0.0, 1.0]$ normalized range to prevent "Out of Bounds" errors and loss divergence.
 High-resolution images training to capture minute enamel lesions.
