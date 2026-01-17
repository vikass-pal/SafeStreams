
A **production-ready, real-time privacy filter** for Tiktok livestreams and across other platforms. PrivaStream detects and blurs personally identifiable information (PII) across **video** (faces, license plates, text) and **audio** (spoken PII), with temporal stabilization and scalable architecture.

## ✨ Key Features

- 🎥 **Real-time Video PII Blur**

  - **Face detection** with whitelist support
  - **License plate detection** (97.62% mAP50)
  - **Text PII blur** (OCR + ML classification)

- 🎵 **Audio PII Detection**
  - **Faster Whisper** speech-to-text processing
  - **Silero VAD** to filter silence
  - **Fine-tuned DeBERTa** (96.99% accuracy - SOTA)
  - **Real-time mouth blur** sync with audio



## 🚀 Quick Start

### Installation

**Option 1: CLI Installation** (Recommended)

```bash
# Clone repository
git clone https://github.com/Saximn/privastream.git
cd privastream

# Install package
pip install -e .

# Install with GPU support
pip install -e .[gpu]

# Install with all features
pip install -e .[gpu,audio,dev]
```

**Option 2: Docker Deployment**

```bash
# Quick start with Docker Compose
docker-compose up -d

# Access web interface at http://localhost:3000
```

### CLI Usage

**Start Web Server:**

```bash
# Development server
privastream web --host 0.0.0.0 --port 5000 --debug

# Production server
privastream web --config production
```

**Process Video Files:**

```bash
# Basic video processing
privastream video input.mp4 output.mp4

# Live webcam processing
privastream video 0 rtmp://your-server/live/stream
```

**Process Audio Files:**

```bash
# Audio PII detection and redaction
privastream audio input.wav output.wav
```

### Web Platform

1. **Start Services:**

   ```bash
   # Using Docker (recommended)
   docker-compose up -d

   # Manual setup
   privastream web  # Backend on :5000
   # Frontend and Mediasoup auto-start
   ```

2. **Access Interface:**
   - **Frontend**: http://localhost:3000
   - **Backend API**: http://localhost:5000
   - **Mediasoup SFU**: http://localhost:3001


## 🏗️ System Requirements

### **Minimum Requirements**

- **Python**: 3.8+ (3.10+ recommended)
- **RAM**: 16GB (32GB for audio processing)
- **Storage**: 10GB+ free space
- **GPU**: NVIDIA GPU with CUDA 12.1+ (optional but recommended)

### **Production Requirements**

- **GPU**: NVIDIA A100/V100 or RTX 3090/4090
- **RAM**: 32GB+
- **CPU**: Multi-core (Intel i9/AMD Ryzen 7+)
- **Network**: 200Mbps+ for streaming

## 🏁 Development Setup

### **Python Environment**


### **Model Setup**

```bas

# Required models:
# - face_best.pt (~50MB)
# - plate_best.pt (~15MB)
# - pii_clf.joblib (~5MB)
```

### **Docker Development**

```bash
# Build development containers
docker-compose -f docker-compose.dev.yml up -d

# Run tests in container
docker-compose exec privastream-backend pytest
```

## 🧪 Testing & Quality

```bash
# Run test suite

```

## 📚 API Documentation

### **REST API Endpoints**

```
GET  /health              # Health check
POST /api/v1/process      # Process video/audio
GET  /api/v1/models       # Model information
```

### **WebSocket Events**

```javascript
// Client events
socket.emit("create_room");
socket.emit("join_room", { roomId });
socket.emit("sfu_streaming_started", { roomId });

// Server events
socket.on("room_created", { roomId, mediasoupUrl });
socket.on("streaming_started", { roomId });
```

## 🐛 Troubleshooting

### **Common Issues**

| **Issue**         | **Solution**                            |
| ----------------- | --------------------------------------- |
| CUDA OOM          | Reduce batch size: `--batch-size 1`     |
| Audio sync issues | Adjust `chunk_seconds` in config        |
| Low FPS           | Use GPU acceleration, reduce resolution |
| Import errors     | Run `pip install -e .` in project root  |

### **Debug Mode**

```bash
# Enable verbose logging
privastream video input.mp4 output.mp4 --debug --log-level DEBUG

# Save debug frames
privastream video input.mp4 output.mp4 --save-debug-frames
```

### **Performance Monitoring**

```bash
# System benchmark
python -m privastream.tools.benchmark --duration 60

# Model performance tests
python -m privastream.tests.test_models
```

_Protecting Privacy in Real Time, One Frame at a Time_

**🔗 [View our submission on Devpost](https://devpost.com/software/live-privacy-shield)**
