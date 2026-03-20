# Wildfire Risk Assessment Device (WRAD)
### Rutgers Capstone 2025 — Third Place & Best in Impact Award

**Tools:** Python, Scikit-Learn, Google Cloud Storage, Google Colab, 
Raspberry Pi 4, Adafruit SCD-41

## Overview
An end-to-end IoT + machine learning system for real-time wildfire 
risk classification. Environmental sensors (CO₂, temperature, humidity) 
mounted on a solar-powered Raspberry Pi unit stream data to Google Cloud 
Storage every 30 seconds, where machine learning models classify current 
conditions as fire risk or no-fire risk in real time.

Built for New Jersey forests, where over 1,300 wildfires burned 11,000+ 
acres in 2024 alone.

## Key Results
- **98.5% accuracy (F1: 98.4%)** — Random Forest on synthetic wildfire data
- **98% accuracy (F1: 87%)** — SVM on live real-time sensor data
- Engineered 3 domain-specific features: temperature-to-humidity ratio, 
  log-scaled CO₂, and temperature–CO₂ interaction term
- Implemented a "2-of-3" threshold flagging system to handle noisy 
  real-world sensor readings

## Models Compared
| Model | Synthetic Data Accuracy | Live Sensor Accuracy |
|---|---|---|
| Random Forest | 98.5% | 84% |
| SVM | 83.5% | 98% |
| Logistic Regression | 55.5% | 84% |

## Repository Structure
- `notebooks/` — ML pipeline, model training, and live polling system
- `data/` — training datasets (Kaggle IoT + New Brunswick weather)
- `report/` — full capstone final report
