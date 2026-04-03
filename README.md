# 🆔 Autonomous KYC

> An AI-powered Know Your Customer (KYC) verification platform combining document analysis, face verification, and intelligent risk scoring.

![JavaScript](https://img.shields.io/badge/JavaScript-72.7%25-yellow)
![Python](https://img.shields.io/badge/Python-23.0%25-blue)
![CSS](https://img.shields.io/badge/CSS-4.0%25-purple)
![License](https://img.shields.io/badge/License-MIT-green)

## 📋 Overview

Autonomous KYC is a comprehensive full-stack identity verification solution that automates the onboarding process through intelligent document analysis, biometric verification, and risk assessment. Perfect for financial institutions, lending platforms, and compliance-focused applications.

### ✨ Key Capabilities

- 📱 **Multi-Document Support**: Aadhaar, PAN, Passport, Driving License
- 📄 **Smart Document Processing**: Image and PDF handling with automatic conversion
- 🤳 **Face Verification**: Selfie-to-document photo comparison with liveness detection
- ⚠️ **Risk Scoring**: Compliance-ready risk assessment with detailed decision reasoning
- 📊 **Real-time Verification**: Guided 4-step onboarding flow with progress tracking
- ✅ **Decision Transparency**: Clear approve/review/reject outcomes with audit trails

## 🛠️ Technology Stack

| Component | Technology |
|-----------|------------|
| **Frontend** | React, Vite, Tailwind CSS |
| **Backend** | Node.js, Express |
| **Vision AI** | Mistral Pixtral |
| **Text Generation** | Mistral Text Model |
| **OCR & Processing** | Ollama llama3.2 (fallback) |
| **Document Conversion** | PDF-Poppler |


## 📁 Project Architecture

```
autonomous-kyc/
├── kyc-backend/                    # Node.js Express API
│   ├── routes/
│   │   └── kyc.js                 # KYC endpoints
│   ├── services/
│   │   ├── mistralVision.js       # Document & face analysis
│   │   ├── mistralText.js         # Compliance explanations
│   │   ├── riskEngine.js          # Risk scoring logic
│   │   ├── pdfConverter.js        # PDF to image conversion
│   │   └── ollama.js              # Fallback OCR service
│   └── server.js                  # Express app setup
│
├── kyc-frontend/                   # React Vite Application
│   ├── src/pages/
│   │   ├── Step1_CustomerInfo.jsx     # User data collection
│   │   ├── Step2_DocumentUpload.jsx   # Document upload
│   │   ├── Step3_FaceVerification.jsx # Face & liveness checks
│   │   └── Step4_Results.jsx          # Risk score & decision
│   ├── src/components/              # Reusable UI components
│   └── vite.config.js
│
└── local/                            # Python local offline pipeline
    ├── services/
    │   ├── document_pipeline.py
    │   ├── face_pipeline.py
    │   ├── liveness_pipeline.py
    │   └── risk_local.py
    └── tests/
```

## 🚀 Features

| Feature | Description |
|---------|------------|
| **Document Uploads** | Single or multi-image uploads with PDF support |
| **Data Extraction** | Automated extraction of name, DOB, ID number, expiry |
| **Face Matching** | AI-powered comparison between selfie and document photo |
| **Liveness Detection** | Passive liveness checks to prevent spoofing |
| **Risk Assessment** | Multi-factor risk scoring (authenticity, face match, expiry, consistency) |
| **Decision Engine** | Compliance-ready outcomes with transparent reasoning |
| **Verification UI** | Animated checklist feedback during processing |
| **Offline Mode** | Local Python pipeline for offline verification |

## 📦 Installation & Setup

### Prerequisites
- Node.js 18+
- npm or yarn
- Python 3.9+ (for local offline mode)
- Mistral API key

### Step 1: Clone the Repository

```bash
git clone https://github.com/kulharshit21/autonomous-kyc.git
cd autonomous-kyc
```

### Step 2: Backend Setup

```bash
cd kyc-backend
npm install
```

### Step 3: Frontend Setup

```bash
cd ../kyc-frontend
npm install
```

### Step 4: Configure Environment

Create `kyc-backend/.env`:

```env
# API Configuration
MISTRAL_API_KEY=your_mistral_api_key_here
MISTRAL_TEXT_MODEL=mistral-small-latest
PORT=3001
NODE_ENV=development

# Ollama Configuration (Optional - for local fallback)
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.2
OLLAMA_VISION_MODEL=llama3.2-vision
```

**⚠️ Security Note**: Never commit `.env` files or credentials to version control.

## 🏃 Running the Application

### Development Mode

**Terminal 1 - Backend:**
```bash
cd kyc-backend
npm run dev
```

**Terminal 2 - Frontend:**
```bash
cd kyc-frontend
npm run dev
```

### Access Points
- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:3001`

### Production Build

**Frontend:**
```bash
cd kyc-frontend
npm run build
```

**Backend:**
```bash
cd kyc-backend
npm start
```

## 🔄 Verification Workflow

The application guides users through 4 sequential steps:

```
Step 1: Customer Information
    ↓
    Enter name, DOB, ID number
    ↓
Step 2: Document Upload
    ↓
    Upload documents (Aadhaar, PAN, Passport, DL)
    Extract data using Mistral Pixtral
    ↓
Step 3: Face Verification
    ↓
    Capture live selfie
    Compare against document photo
    Run liveness detection
    ↓
Step 4: Results & Risk Score
    ↓
    Display decision (Approve/Review/Reject)
    Show risk factors and confidence scores
```

### Risk Scoring Factors
| Factor | Impact |
|--------|--------|
| Document Authenticity | High |
| Face Match Score | High |
| Liveness Detection | High |
| Document Expiry | Medium |
| Data Consistency | Medium |

## ⚠️ Important Considerations

### Document Scoring
- **Document Score** represents confidence in document readability, NOT overall approval probability
- A document may appear genuine while identity details mismatch, triggering manual review

### Browser Compatibility
- **Recommended**: Chrome or Edge for optimal camera reliability
- Desktop or laptop environment for best UX
- Mobile support available but may have camera limitations

### Offline Mode
- Python local pipeline available in `/local` directory for offline verification
- Includes local OCR, face detection, and liveness checks
- See [Local Offline Method.md](Local%20Offline%20Method.md) for detailed setup

## 🔐 Security Best Practices

### Credentials Management
✅ **Do:**
- Store API keys in `.env` files
- Add `.env` to `.gitignore` (already configured)
- Rotate credentials if ever exposed
- Use environment variables in production

❌ **Don't:**
- Commit `.env` files or credentials to Git
- Expose API keys in frontend code
- Share credentials via email or chat
- Use same keys across environments

### Data Privacy
- Implement PII encryption at rest and in transit
- Follow GDPR/compliance regulations for your jurisdiction
- Maintain audit logs for regulatory compliance
- Implement data retention policies

## 🛠️ Troubleshooting

### Common Issues

**Q: Camera not working on localhost**
- Ensure you're using Chrome, Edge, or similar modern browser
- Check browser camera permissions are granted
- Try `http://localhost` instead of `127.0.0.1`

**Q: PDF conversion fails**
- Verify pdf-poppler is installed: `npm list pdf-poppler`
- Check file size (large PDFs may timeout)
- Ensure PDF is not corrupted

**Q: Mistral API errors**
- Verify `MISTRAL_API_KEY` is correct
- Check API rate limits
- Confirm model names match your Mistral plan

**Q: Face matching always fails**
- Ensure lighting is adequate
- Check image quality (min 200x200 pixels)
- Face should be clearly visible in both selfie and document

### Debug Mode

Enable detailed logging:
```bash
# Add to .env
DEBUG=kyc:*

# Run backend
npm run dev
```

## 📚 Additional Documentation

- [Project Explanation](Project%20Explanation.md) - Detailed architecture & design decisions
- [Local Offline Method](Local%20Offline%20Method.md) - Running KYC without API calls
- [Frontend README](kyc-frontend/README.md) - UI/UX component documentation

## 🤝 Contributing

We welcome contributions! To contribute:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Development Guidelines
- Follow existing code style and patterns
- Add tests for new features
- Update documentation as needed
- Ensure all tests pass before submitting PR

## 👥 Collaboration & Attribution

This project is a collaborative effort:
- **Original Author**: [Harshit Kulkarni](https://github.com/kulharshit21)
- **Repository**: [autonomous-kyc](https://github.com/kulharshit21/autonomous-kyc)

## 📋 Future Roadmap

- [ ] Stronger document-type-specific extraction rules
- [ ] Admin review dashboard for compliance teams
- [ ] Audit logs for reviewer actions and decisions
- [ ] Production deployment configuration
- [ ] Webhook and queue-based processing
- [ ] Multi-language support
- [ ] Advanced anomaly detection
- [ ] Mobile app (React Native)
- [ ] Batch processing API
- [ ] Integration with identity verification APIs

## 📄 License

This project is licensed under the MIT License - see LICENSE file for details.

## 💬 Support & Contact

- **Issues**: Report bugs and request features via GitHub Issues
- **Discussions**: Use GitHub Discussions for questions and ideas
- **Documentation**: Check [Project Explanation](Project%20Explanation.md) for technical details

---

<div align="center">

**⭐ If this project was helpful, please consider giving it a star! ⭐**

Built with ❤️ using Mistral AI, React, and Node.js

</div>
