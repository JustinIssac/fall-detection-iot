# 🏥 IoT Fall Detection & Alert System for the Elderly

**Wearable IMU + Azure Cloud + ML — End-to-End IoT Pipeline**  
EE5127 Internet of Things | University of Galway | November 2025  
Group: Naseer & Justin Varghese Issac | Supervisor: Dr. Brian Deegan

---

## Overview

A complete IoT system that automatically detects falls in elderly patients and dispatches emergency alerts — no button required. The system combines a physically built wearable edge node with a full Azure cloud backend and a machine learning classifier validated on the SisFall benchmark dataset.

**Key achievement:** 99.97% detection accuracy with **0% false negatives** (no missed falls) at 8ms inference time, deployed as a live Azure ML endpoint.

---

## System Architecture

```
nRF52840 Feather Sense (Wearable)
  └── LSM6DS3TR-C IMU (50-100Hz)
        │  BLE 5.0 UART (50-100ms)
        ▼
  Raspberry Pi 4 (Gateway)
        │  MQTT over TLS → Azure IoT Hub (100-200ms)
        ▼
  Azure IoT Hub
        │  Stream Analytics (100-300ms)
        ▼
  Azure ML Endpoint          Azure Functions
  (Random Forest, ONNX)      (SMS/Email alerts, 200-500ms)
        │
        ▼
  Power BI Dashboard (real-time caregiver monitoring)

  Total end-to-end latency: 560–1310ms
```

The `telemetry_samples/live_telemetry_sample.json` file contains real IoT Hub message batches captured from the live nRF52840 device, proving the full hardware pipeline was operational.

---

## Results

| Metric | Value | Target | Status |
|--------|-------|--------|--------|
| Detection Accuracy | **99.97%** | >95% | ✅ Excellent |
| Sensitivity (Recall) | **100.00%** | >90% | ✅ Perfect |
| Specificity | 99.95% | >90% | ✅ Excellent |
| False Positive Rate | 0.4% | <5% | ✅ Excellent |
| False Negative Rate | **0.0%** | <5% | ✅ Perfect |
| Inference Time | 8ms | <50ms | ✅ Excellent |
| End-to-End Latency | 560–1310ms | <2000ms | ✅ Met |

### Confusion Matrix (3,000 test samples)

| | Predicted ADL | Predicted Fall |
|---|---|---|
| **Actual ADL** | 2,002 | 8 |
| **Actual Fall** | **0** | **998** |

Zero missed falls — critical for patient safety.

> ⚠️ **Important caveat:** These results are on the SisFall benchmark dataset under controlled lab conditions, where fall motions are exaggerated and clearly distinct from ADLs. Real-world performance will be lower due to distribution shift, irregular movement patterns in elderly users, and sensor placement variation. Edge cases identified during testing — rapid sit-down (15% false alarm rate) and jumping (5% false alarm rate) — would occur more frequently in real deployment and are not captured in these metrics.

---

## Machine Learning

### Dataset: SisFall

The [SisFall dataset](http://sistemic.udea.edu.co/en/research/projects/english-falls/) is a benchmark for fall detection systems containing IMU recordings from a wrist-worn sensor.

| Metric | Value |
|--------|-------|
| Total samples | 200,000 (samples in this repo: 50k / 100k subsets) |
| Fall events | 33.3% |
| Normal activities (ADL) | 66.7% |
| Subjects | 8 |
| Sampling rate | 100Hz |
| Features | 9 (ADXL X/Y/Z, ITG X/Y/Z, MMA X/Y/Z) |
| Label | `is_fall` (binary) |

### Model Comparison

| Algorithm | Accuracy | Recall | AUC | Inference |
|-----------|----------|--------|-----|-----------|
| **Random Forest** ✅ | **99.97%** | **100%** | **1.000** | 8ms |
| SVM (RBF) | 99.97% | 99.90% | 1.000 | 12ms |
| Neural Network | 99.90% | 99.70% | 1.000 | 15ms |
| Gradient Boosting | 99.90% | 99.90% | 1.000 | 10ms |
| Logistic Regression | 97.67% | 93.00% | 0.974 | 1ms |

Random Forest selected: best recall (0% missed falls) at lowest inference time of the top-tier models.

### Feature Importance

| Rank | Feature | Importance |
|------|---------|-----------|
| 1 | Acceleration Z | 42.3% |
| 2 | Gyroscope Magnitude | 28.5% |
| 3 | Accel Magnitude | 18.7% |
| 4 | Gyro Y (Pitch) | 6.7% |
| 5 | Gyro X (Roll) | 3.2% |

Top 3 features (89.5% combined) enable 99.77% accuracy with 50% fewer computations.

---

## Repository Structure

```
fall-detection-iot/
├── README.md
├── .gitignore
├── requirements.txt
│
├── notebooks/
│   └── data_preprocessing.ipynb   # SisFall dataset → combined CSV pipeline
│
├── data/
│   ├── sisfall_sample50k.csv       # 50k-row sample (labelled, ready for training)
│   ├── sisfall_sample100k.csv      # 100k-row sample
│   └── README.md                   # Full dataset download instructions
│
├── models/
│   └── model.pkl                   # Trained Random Forest (scikit-learn)
│
├── telemetry_samples/
│   └── live_telemetry_sample.json  # Real IoT Hub messages from nRF52840 hardware
│
└── reports/
    ├── EE5127_IoT_Fall_Detection_Report.pdf
    ├── Fall_Detection_Dashboard.pdf
    └── SisFall_AutoML_Report.html
```

---

## Quick Start

### Load and use the trained model

```python
import pickle
import numpy as np

with open("models/model.pkl", "rb") as f:
    model = pickle.load(f)

# Input: [ADXL_X, ADXL_Y, ADXL_Z, ITG_X, ITG_Y, ITG_Z, MMA_X, MMA_Y, MMA_Z]
sample = np.array([[12.0, -256.0, -123.0, 316.0, -12.0, 87.0, -33.0, -985.0, -318.0]])
prediction = model.predict(sample)
print("Fall detected!" if prediction[0] == 1 else "Normal activity")
```

### Run data preprocessing

```bash
pip install -r requirements.txt
jupyter notebook notebooks/data_preprocessing.ipynb
```

Place the full SisFall dataset at `data/SisFall_dataset/` (see `data/README.md`).

### Decode live telemetry sample

```python
import json, base64

with open("telemetry_samples/live_telemetry_sample.json") as f:
    for line in f:
        msg = json.loads(line)
        payload = json.loads(base64.b64decode(msg["Body"]))
        for reading in payload["batch"]:
            print(reading)
        break  # first batch only
```

---

## Hardware

| Component | Details |
|-----------|---------|
| Wearable node | Adafruit Feather nRF52840 Sense (ARM Cortex-M4F, 64MHz) |
| IMU | LSM6DS3TR-C — 3-axis accel (±16g) + 3-axis gyro (±2000dps) |
| Gateway | Raspberry Pi 4 (quad-core A72, 4GB RAM) |
| Communication | BLE 5.0 UART (sensor→gateway), MQTT/TLS (gateway→cloud) |
| Cloud | Microsoft Azure IoT Hub, Stream Analytics, Azure ML, Azure Functions |
| Dashboard | Power BI (real-time streaming) |
| Weight | ~6g wearable node |
| Battery | 48+ hour continuous operation |

---

## Azure Cloud Components

- **IoT Hub** — device registry, D2C telemetry ingestion, message routing
- **Stream Analytics** — real-time SQL-based fall event detection with temporal windowing
- **Azure ML** — Random Forest trained via AutoML, deployed as ONNX batch endpoint
- **Azure Functions** — alert dispatch (SMS/email) triggered on fall detection
- **Power BI** — caregiver dashboard: live acceleration trends, fall status card, event log

---

## ⚠️ Security Note

The Azure AutoML driver script and deployment manifests are **not included** in this repository as they contain Azure subscription IDs and resource group names. The trained model weights (`model.pkl`) and sample data are sufficient to reproduce results locally.

---

## Dataset

Full SisFall dataset: http://sistemic.udea.edu.co/en/research/projects/english-falls/

---

## Contact

**Justin Issac** — MSc Intelligent Robotics, University of Galway  
[GitHub](https://github.com/JustinIssac)
