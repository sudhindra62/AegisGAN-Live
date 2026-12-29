# AegisGAN_live: Real-Time NIDS-SOC Streaming System

A production-style Network Intrusion Detection System (NIDS) that integrates Zeek for real-time network traffic capture, a Generative Adversarial Network (GAN) for synthetic data generation and dataset augmentation, and a CNN-LSTM-based deep learning model for intrusion detection. The system is powered by a FastAPI backend for real-time inference and streaming, and a React-based SOC dashboard that provides live visualization of network activity and security alerts.


# AegisGAN Live

Static ML notebooks trained on clean CSV datasets rarely survive live network traffic. **AegisGAN Live** closes that gap by pairing a **CNN-LSTM** intrusion detector with **live Zeek packet capture**, streaming alerts over WebSockets straight to a **React SOC dashboard**.

It also tackles one of the hardest problems in intrusion detection — rare attack classes — using **GAN-based synthetic traffic generation** during training on the **UNSW-NB15** benchmark.

## Why It's Built This Way
- **Class imbalance hurts real detectors:** Standard classifiers miss low-frequency attack patterns because benign traffic dominates. Generating synthetic attack samples with a GAN gives the sequence model better coverage during training.
- **Spatial + temporal signal:** The CNN layer captures per-flow feature patterns while the LSTM tracks sequential behavior across flows.
- **Built for live viewing, not just offline CSVs:** Zeek streams live network logs into a FastAPI inference service, which pushes classified alerts to the frontend in real time via WebSockets.


## Architecture

Zeek Live Capture ──► Feature Extraction ──► FastAPI Inference (CNN-LSTM)
                                                    │
                                              WebSocket Stream
                                                    ▼
                                          React Alert Dashboard


## Tech Stack
- **Model & Augmentation:** Python, CNN-LSTM, GAN, UNSW-NB15 dataset
- **Capture & Backend:** Zeek, FastAPI, WebSockets
- **Frontend:** React

## Running Locally
1. Clone the repository and install Python dependencies from `requirements.txt`.
2. Start the FastAPI inference backend using the app entrypoint in this repo.
3. Install frontend packages inside the React directory and start the dev server.
4. Connect Zeek live capture logs (or replay a sample flow file) to stream alerts into the dashboard.

## What's Next / Known Limitations
- Evaluating detection latency and false-positive drift on non-UNSW traffic profiles.
- Packaging the Zeek + FastAPI + React services into a single Docker Compose setup for one-command testing.


## Setup Instructions

### 1. Backend Setup (Windows)
```bash
# Install dependencies
pip install -r requirements.txt

# Start the Backend
python backend/main.py
```

### 2. Frontend Setup (Windows)
```bash
cd frontend
npm install
npm run dev
```

### 3. Zeek Bridge Setup (WSL)
```bash
# 1. Install Zeek in WSL (if not installed)
# 2. Run Zeek capture
wsl
cd /mnt/e/AegisGAN_live/zeek_ws
chmod +x zeek_ws/run_zeek.sh
./zeek_ws/run_zeek.sh eth0

# 3. Start Streaming Bridge (in another terminal)
python bridge/socket_sender.py --path zeek_ws/logs/conn.log --host 127.0.0.1 --port 9000
```

## Features
- **Real-time Streaming**: No batch processing, flows are analyzed as they arrive.
- **CNN-LSTM Model**: High-accuracy intrusion detection trained on UNSW-NB15.
- **Stateful tracking**: Maintains `ct_srv_src` and `ct_dst_ltm` logs for last 100 connections.
- **Live SOC Dashboard**: Vibrant dark-mode UI with real-time alert broadcasting.

## ML Pipeline
- **Window Size (T)**: 30 flows
- **Features**: 15 (strict parity with training)
- **Model**: `final_model96.keras`.


.\start_all.bat
