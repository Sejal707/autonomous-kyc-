# 🖥️ Local Offline KYC Pipeline

A **parallel** Python-based offline KYC verification system that runs independently of the cloud API backend. This module enables local processing of documents, face verification, liveness detection, and risk scoring without external API calls.

## 📋 Overview

This local pipeline implements the complete KYC workflow offline using:
- **EasyOCR** for document text extraction
- **Face recognition** for identity verification
- **Local liveness** detection from capture sequences
- **Offline risk** scoring engine

**Note**: This runs **in parallel** with the API-based backend, not as a replacement. Use either one depending on your requirements.

## 🛠️ Technology Stack

| Component | Technology |
|-----------|------------|
| **Framework** | FastAPI (Python 3.9+) |
| **Vision** | PyTorch, Torchvision, OpenCV |
| **OCR** | EasyOCR |
| **Face Recognition** | face_recognition library |
| **HTTP Server** | Uvicorn |
| **Testing** | Python unittest |

## 📁 Project Structure

```
local/
├── app.py                              # FastAPI application entry point
├── __init__.py
│
├── services/
│   ├── __init__.py
│   ├── document_pipeline.py            # Document analysis & OCR
│   ├── face_pipeline.py                # Face recognition & matching
│   ├── liveness_pipeline.py            # Liveness detection from frames
│   ├── ocr_adapter.py                  # OCR abstraction layer
│   └── risk_local.py                   # Offline risk scoring
│
├── utils/
│   ├── __init__.py
│   ├── image_ops.py                    # Image processing utilities
│   ├── pdf_ops.py                      # PDF handling
│   └── text_parsers.py                 # Document field parsing
│
├── tests/
│   └── smoke_test.py                   # Basic functionality tests
│
└── README.md                           # This file
```

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.9+
pip (Python package manager)
```

### Pre-installed Dependencies

The following packages are expected to be already installed on your system:
- `torch`
- `torchvision`
- `opencv-python` (cv2)
- `fastapi`
- `easyocr`

### Installation

```bash
# Navigate to project root
cd autonomous-kyc

# Install additional dependencies for local pipeline
pip install face-recognition uvicorn python-multipart Pillow

# Verify installation
python -c "import easyocr; import torch; print('Dependencies OK')"
```

### Download OCR Models

EasyOCR requires pre-trained weights for offline operation:

```bash
# Download models (first run takes time)
python -c "import easyocr; easyocr.Reader(['en'])"
```

Models are cached in `~/.EasyOCR/`.

## 🏃 Running the Server

### Start the Local Server

```bash
# Navigate to project root
cd autonomous-kyc

# Start FastAPI server on localhost:8010
python -m uvicorn local.app:app --host 127.0.0.1 --port 8010 --reload
```

### Health Check

```bash
# PowerShell
Invoke-RestMethod http://127.0.0.1:8010/api/health

# Bash
curl http://127.0.0.1:8010/api/health
```

Expected response:
```json
{
  "status": "healthy",
  "version": "1.0.0"
}
```

### Available Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/health` | Health check |
| POST | `/api/ocr/extract` | Extract text from document |
| POST | `/api/face/extract` | Extract face from image |
| POST | `/api/face/match` | Compare two faces |
| POST | `/api/liveness/check` | Check liveness from frames |
| POST | `/api/risk/score` | Calculate offline risk |
| POST | `/api/kyc/verify` | Full KYC verification flow |

## 📚 Service Documentation

### 1. Document Pipeline (`services/document_pipeline.py`)

Processes identity documents:

```python
from local.services.document_pipeline import DocumentPipeline

pipeline = DocumentPipeline()
result = pipeline.process_document(image_path, doc_type='aadhaar')

# Returns:
# {
#   "document_type": "aadhaar",
#   "extracted_fields": {"name": "...", "dob": "..."},
#   "confidence": 0.95,
#   "face_image": numpy_array
# }
```

**Supported Document Types**: aadhaar, pan, passport, driving_license

### 2. Face Pipeline (`services/face_pipeline.py`)

Face recognition and matching:

```python
from local.services.face_pipeline import FacePipeline

pipeline = FacePipeline()

# Extract face encoding
face_encoding = pipeline.extract_face(image_path)

# Compare faces (returns similarity score 0-1)
similarity = pipeline.match_faces(face1_path, face2_path)
```

### 3. Liveness Pipeline (`services/liveness_pipeline.py`)

Passive liveness detection from multiple frames:

```python
from local.services.liveness_pipeline import LivenessPipeline

pipeline = LivenessPipeline()

# Pass list of frame paths from capture sequence
is_live = pipeline.check_liveness(frame_paths)

# Returns:
# {
#   "is_alive": True/False,
#   "confidence": 0.89,
#   "reasons": ["Motion detected", "Face present"]
# }
```

### 4. Risk Engine (`services/risk_local.py`)

Offline risk scoring:

```python
from local.services.risk_local import RiskLocal

risk_engine = RiskLocal()

result = risk_engine.calculate_risk(
    document_confidence=0.95,
    face_match_score=0.92,
    liveness_score=0.88,
    document_expiry_days=180
)

# Returns:
# {
#   "risk_score": 15,  # 0-100
#   "risk_level": "low",  # low/medium/high
#   "decision": "approve",
#   "factors": [...]
# }
```

## 📝 Example Usage

### Full KYC Verification Flow

```python
import requests
import json

# Prepare files
with open('id_photo.jpg', 'rb') as f:
    id_img = f
with open('selfie.jpg', 'rb') as f:
    selfie_img = f

files = {
    'document': id_img,
    'selfie': selfie_img,
}

data = {
    'name': 'John Doe',
    'dob': '1990-01-15',
    'document_type': 'passport'
}

# Call local endpoint
response = requests.post(
    'http://127.0.0.1:8010/api/kyc/verify',
    files=files,
    data=data
)

print(json.dumps(response.json(), indent=2))
# Output:
# {
#   "decision": "approve",
#   "risk_score": 12,
#   "risk_level": "low",
#   "details": {...}
# }
```

## 🧪 Testing

### Run Smoke Tests

```bash
# Navigate to project root
cd autonomous-kyc

# Run basic tests
python -m pytest local/tests/smoke_test.py -v

# Or with unittest
python -m unittest local.tests.smoke_test
```

### Test Coverage Areas
- ✅ OCR extraction accuracy
- ✅ Face detection and encoding
- ✅ Face matching logic
- ✅ Liveness detection
- ✅ Risk scoring calculations

## ⚙️ Configuration

### Performance Tuning

Edit `local/app.py` to adjust:

```python
# Maximum file upload size
MAX_FILE_SIZE = 10 * 1024 * 1024  # 10MB

# OCR model parameters
OCR_LANGUAGES = ['en']
OCR_TIMEOUT = 30

# Face matching threshold
FACE_MATCH_THRESHOLD = 0.6

# Liveness sensitivity
LIVENESS_THRESHOLD = 0.7
```

### GPU Acceleration

If CUDA is available, PyTorch automatically uses GPU:

```bash
# Verify GPU availability
python -c "import torch; print(torch.cuda.is_available())"
```

## 🔐 Security Notes

- Local processing **never** sends data to external servers
- All model weights require download first time only
- Frames discarded after processing
- No persistent storage of sensitive data
- Suitable for offline/air-gapped environments

## 📊 Performance Characteristics

| Operation | Time | Notes |
|-----------|------|-------|
| OCR extraction | 2-5s | First run slower (model load) |
| Face extraction | 0.5-1s | Per image |
| Face matching | 0.2-0.3s | Per comparison |
| Liveness check | 1-2s | Multiple frames |
| Full KYC | 5-10s | End-to-end |

*Timings on GPU are faster; CPU times shown*

## 🆘 Troubleshooting

### EasyOCR Models Not Found
```bash
# Download models in advance
python -c "import easyocr; easyocr.Reader(['en'])"

# Check location
ls ~/.EasyOCR/

# For offline storage, copy ~/.EasyOCR to deployment location
```

### CUDA/GPU Issues
```bash
# Fallback to CPU (automatically handled)
# Set environment variable to force CPU
$env:CUDA_VISIBLE_DEVICES = "-1"
python -m uvicorn local.app:app --host 127.0.0.1 --port 8010
```

### Face Recognition Accuracy
- Ensure faces are clearly visible (>100x100 pixels)
- Good lighting conditions required
- Multiple angles improve confidence

### Memory Usage
- First model load is memory intensive
- Subsequent calls use cached models
- Typical memory: 2-4GB with GPU

## 📚 Common Workflows

### Deployment on Server
```bash
# Install with gunicorn for production
pip install gunicorn

# Run with gunicorn
gunicorn -w 4 -b 0.0.0.0:8010 local.app:app
```

### Integration with Main App
The local pipeline can run alongside the Express backend:
- Main app on port 3001
- Local service on port 8010
- Frontend can call either based on requirements

### Offline Mode
```javascript
// Frontend can detect and switch to local service
const API_URL = offlineMode 
  ? 'http://localhost:8010'
  : 'http://localhost:3001';
```

## 🔄 Comparison: API vs Local

| Feature | API Backend | Local Pipeline |
|---------|------------|---|
| Internet Required | ✅ Yes | ❌ No |
| Setup Required | ⚠️ Minimal | ⚠️ Model download |
| Speed | Slower (network) | Faster (local) |
| Cost | API usage fees | Free (compute) |
| Accuracy | Latest models | Static models |
| Privacy | External servers | Local only |
| Scalability | Unlimited | Hardware limited |

## 📄 License

Part of the Autonomous KYC project - MIT License

## 📖 Learn More

- See [main README](../README.md) for full project documentation
- Check [Local Offline Method](../Local%20Offline%20Method.md) for implementation details
- Review `services/` directly for code examples

---

**Status**: Parallel offline implementation currently in development  
**Maintenance**: Community-maintained  
**Last Updated**: 2025
