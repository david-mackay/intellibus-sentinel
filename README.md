# Sentinel — Real-Time Gun Detection Surveillance System

A decoupled, scale-ready surveillance MVP that processes camera streams through YOLOv8, routes detection alerts through Redpanda (Kafka-compatible), and displays them on a React command center dashboard in real time.

## Architecture

```
┌──────────────┐     ┌─────────────────┐     ┌──────────────────┐     ┌──────────────┐
│  RTSP Cameras │────▶│   Ingestor      │────▶│   Redpanda       │────▶│  Detection   │
│  (or synthetic)│    │   (2 FPS/cam)   │     │   (Kafka API)    │     │  Workers     │
└──────────────┘     └─────────────────┘     │                  │     │  (YOLOv8)    │
                                              │  camera_frames   │     └──────┬───────┘
                                              │  detection_alerts│◀───────────┘
                                              └────────┬─────────┘
                                                       │
                                              ┌────────▼─────────┐     ┌──────────────┐
                                              │  FastAPI Gateway  │────▶│  React       │
                                              │  (WS + REST)     │     │  Dashboard   │
                                              └──────────────────┘     └──────────────┘
```

### Data Flow

1. **Ingestor** reads RTSP streams (or generates synthetic frames) at 2 FPS and publishes base64 JPEG frames to the `camera_frames` Kafka topic.
2. **Detection Workers** consume frames, run YOLOv8 inference, and publish gun-detection alerts to `detection_alerts` with per-camera cooldown logic.
3. **FastAPI Gateway** consumes alerts and broadcasts them via WebSocket (`/ws/alerts`). It also serves MJPEG streams and REST endpoints.
4. **React Dashboard** connects over WebSocket for live alerts and renders camera feeds via MJPEG.

## Directory Structure

```
sentinel/
├── docker-compose.yml          # Redpanda + Console + topic init
├── config.py                   # Centralized configuration
├── requirements.txt            # Python dependencies
├── ingestor/
│   └── ingestor.py             # Camera frame ingestor service
├── worker/
│   └── worker.py               # YOLOv8 detection worker
├── api/
│   └── server.py               # FastAPI gateway (WebSocket + REST + MJPEG)
├── training/
│   ├── train.py                # Model training script
│   └── train.sh                # One-command training wrapper
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── index.html
│   └── src/
│       ├── App.jsx             # Main application shell
│       └── components/
│           ├── AlertBanner.jsx # Full-width threat notification
│           ├── CameraCard.jsx  # Individual camera tile
│           ├── CameraGrid.jsx  # Grid layout of all cameras
│           ├── Sidebar.jsx     # Real-time alert log
│           └── StageView.jsx   # Full-screen single camera view
└── README.md
```

## Prerequisites

- **Docker** and **Docker Compose** (for Redpanda)
- **Python 3.10+**
- **Node.js 18+** and **npm**
- **NVIDIA GPU + CUDA** (recommended for inference, not required)

## Quick Start

### 1. Start Redpanda (Message Broker)

```bash
docker compose up -d
```

This starts Redpanda, the management console (http://localhost:8080), and auto-creates the `camera_frames` and `detection_alerts` topics.

### 2. Install Python Dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Start the Services

Open three terminal windows from the project root:

**Terminal 1 — Ingestor** (generates synthetic camera frames):
```bash
source .venv/bin/activate
python -m ingestor.ingestor
```

**Terminal 2 — Detection Worker** (runs YOLOv8 inference):
```bash
source .venv/bin/activate
python -m worker.worker
```

> Note: On first run, the stock `yolov8n.pt` model will be downloaded automatically. This model detects COCO classes — to detect guns specifically, train a custom model (see below).

**Terminal 3 — API Gateway**:
```bash
source .venv/bin/activate
python -m api.server
```

### 4. Start the Frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:3000 to view the Command Center.

## Training a Custom Gun Detection Model

Based on the [BecayeSoft/Guns-Detection-YOLOv8](https://github.com/BecayeSoft/Guns-Detection-YOLOv8) approach.

### Option A: One-Command Training

```bash
# With Roboflow dataset (recommended)
ROBOFLOW_API_KEY=your_key_here ./training/train.sh

# With a local dataset
./training/train.sh --data /path/to/guns-dataset/data.yaml --epochs 100 --imgsz 1280
```

### Option B: Manual Training

```bash
pip install ultralytics roboflow

python training/train.py \
  --model yolov8n.pt \
  --data /path/to/data.yaml \
  --epochs 80 \
  --imgsz 640 \
  --batch 16 \
  --device 0
```

### Using the Trained Model

```bash
export YOLO_MODEL_PATH=runs/train/sentinel-gun-detector/weights/best.pt
python -m worker.worker
```

## Configuration

All settings are centralized in `config.py` and can be overridden via environment variables:

| Variable | Default | Description |
|---|---|---|
| `KAFKA_BOOTSTRAP_SERVERS` | `localhost:19092` | Redpanda/Kafka broker address |
| `INGESTOR_FPS` | `2` | Frames per second per camera |
| `YOLO_MODEL_PATH` | `yolov8n.pt` | Path to YOLO weights |
| `YOLO_CONFIDENCE_THRESHOLD` | `0.45` | Minimum detection confidence |
| `ALERT_COOLDOWN_SECONDS` | `10.0` | Suppress duplicate alerts within this window |
| `API_PORT` | `8000` | FastAPI server port |

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/cameras` | List all cameras with metadata |
| `GET` | `/api/cameras/{id}` | Single camera details |
| `GET` | `/api/cameras/{id}/stream` | MJPEG stream for a camera |
| `GET` | `/api/alerts?limit=50` | Recent alert history |
| `WS` | `/ws/alerts` | Real-time alert WebSocket |

## Scaling Notes

- **Horizontal Worker Scaling**: Run multiple `worker.py` instances — they share the `detection-workers` consumer group and Kafka partitions auto-balance.
- **Camera Partitioning**: `camera_frames` has 6 partitions, keyed by `camera_id`, ensuring all frames for a camera go to the same worker.
- **Ingestor Scaling**: Each ingestor can handle dozens of cameras. For thousands, deploy multiple ingestor instances with camera subsets.
- **API Gateway**: Stateless — deploy behind a load balancer. WebSocket clients reconnect automatically.

## Tech Stack

| Component | Technology |
|---|---|
| Message Broker | Redpanda (Kafka API compatible) |
| Detection | YOLOv8 (Ultralytics) |
| Frame Ingestion | OpenCV + Pillow |
| API Server | FastAPI + Uvicorn |
| Frontend | React 18 + Tailwind CSS + Lucide |
| Build Tool | Vite |
# intellibus-sentinel
