# Open-Loop CNN–LSTM Reactor Temperature Forecasting (MIT Project)

## Overview
This project presents an **open-loop CNN–LSTM deep learning framework** for forecasting reactor temperature in an industrial batch reactor.  
The model is designed for **predictive monitoring, anomaly detection, and industrial AI applications**, achieving **high accuracy with low inference latency**.

This work was carried out during a **research internship at the Machine Learning for Advanced Process Control (MLAPC) Lab, MIT**.

---

## Problem Statement
Accurate temperature prediction in batch reactors is critical for:
- Process safety
- Product quality
- Energy efficiency

Traditional control methods (PID, first-principle models) struggle with **nonlinear dynamics and time delays**.  
This project addresses the challenge using **data-driven deep learning models** capable of learning complex temporal patterns directly from sensor data.

---

## Key Features
- Open-loop temperature trajectory forecasting  
- Hybrid **CNN–LSTM architecture** for spatio-temporal learning  
- Residual CNN blocks for stable feature extraction  
- Sliding window sequence modeling  
- Real-time inference suitable for industrial deployment  
- Baseline comparison with Random Forest model  

---

## Model Architecture
- **CNN layers** for local temporal feature extraction  
- **Residual connections** for stable deep learning  
- **LSTM layer** for long-term dependency modeling  
- Dense regression head for temperature prediction  

---

## Results
The proposed CNN–LSTM model demonstrated strong predictive performance on pilot-scale reactor data.

**Performance Metrics:**
- **R² Score:** 0.96+  
- **RMSE:** ~1.8 °C  
- **Low inference latency**, suitable for real-time monitoring  

Prediction plots and error distributions are available in the `results/` directory.

---

## Repository Structure
