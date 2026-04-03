# 🎨 Autonomous KYC - Frontend

React + Vite-based user interface for the KYC verification platform.

## 📋 Overview

This is the frontend application for the Autonomous KYC system. It provides a guided 4-step onboarding flow for users to:
1. Enter personal information
2. Upload identity documents
3. Perform face verification and liveness checks
4. View verification results and risk assessment

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **React 18+** | UI component framework |
| **Vite** | Fast build tool and dev server (HMR) |
| **Tailwind CSS** | Utility-first CSS styling |
| **React Router** | Client-side routing |
| **Axios** | HTTP client for API calls |
| **ESLint** | Code quality and formatting |

## 📦 Project Structure

```
kyc-frontend/
├── src/
│   ├── pages/
│   │   ├── Step1_CustomerInfo.jsx      # User info collection
│   │   ├── Step2_DocumentUpload.jsx    # Document upload & extraction
│   │   ├── Step3_FaceVerification.jsx  # Face & liveness verification
│   │   └── Step4_Results.jsx           # Results & decision display
│   │
│   ├── components/
│   │   ├── DecisionBadge.jsx           # Decision display component
│   │   ├── DocumentPreview.jsx         # Document image preview
│   │   ├── FaceCompare.jsx             # Face comparison view
│   │   ├── FaceVerificationChecklistLoader.jsx
│   │   ├── LivenessCheck.jsx           # Liveness detection UI
│   │   ├── LoadingSpinner.jsx          # Loading indicator
│   │   ├── ProgressBar.jsx             # Multi-step progress bar
│   │   ├── RiskMeter.jsx               # Risk score visualization
│   │   ├── ScannerLightbox.jsx         # Camera capture modal
│   │   ├── StepCanvas.jsx              # Canvas utilities
│   │   ├── VerificationChecklistLoader.jsx
│   │
│   ├── utils/
│   │   ├── apiClient.js                # Axios instance & API calls
│   │   ├── imageUtils.js               # Image processing utilities
│   │
│   ├── assets/                         # Static assets
│   ├── App.jsx                         # Main app component
│   ├── App.css                         # Global styles
│   ├── main.jsx                        # Entry point
│   ├── index.css                       # Base CSS
│   │
│   └── index.html                      # HTML template
│
├── public/                             # Public static files
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
└── eslint.config.js
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Lint code
npm run lint
```

## 🔄 Component Hierarchy

```
App.jsx (Main Router)
├── Step1_CustomerInfo
│   └── Form inputs for name, DOB, ID number
├── Step2_DocumentUpload
│   ├── DocumentPreview
│   ├── VerificationChecklistLoader
│   └── API call to backend OCR
├── Step3_FaceVerification
│   ├── ScannerLightbox (Camera)
│   ├── FaceCompare
│   ├── LivenessCheck
│   ├── FaceVerificationChecklistLoader
│   └── API calls for face matching
└── Step4_Results
    ├── DecisionBadge (Approve/Review/Reject)
    ├── RiskMeter
    └── Details & reasons
```

## 🎯 Key Features

### 1. Multi-Step Form Flow
- **Progress Tracking**: Visual progress bar showing current step
- **Data Persistence**: Form data maintained across steps
- **Navigation**: Next/Back buttons with validation

### 2. Document Upload
- **Multi-format Support**: JPG, PNG, PDF files
- **Preview**: Image preview before submission
- **Loading States**: Animated checklist during processing
- **Error Handling**: User-friendly error messages

### 3. Face Verification
- **Camera Capture**: Live camera feed with canvas overlay
- **Image Quality**: Automatic face detection and feedback
- **Liveness Check**: Motion-based and passive liveness detection
- **Comparison View**: Side-by-side selfie and document photo

### 4. Results Display
- **Decision Badge**: Clear Approve/Review/Reject status
- **Risk Meter**: Visual representation of risk score
- **Detailed Reasons**: Explanation of factors affecting decision
- **Audit Trail**: Summary of verification steps completed

## 🎨 Styling with Tailwind CSS

All components use Tailwind CSS utility classes for responsive, modern styling:
- Mobile-first responsive design
- Dark mode support
- Custom theme via tailwind.config.js
-  Consistent spacing and typography

### Custom Configuration

Edit `tailwind.config.js` to customize:
- Colors and theme
- Breakpoints for responsive design
- Font families
- Custom utilities

## 🔌 API Integration

The frontend communicates with the backend via `utils/apiClient.js`:

### Endpoints Used

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/kyc/verify-document` | Upload & analyze documents |
| POST | `/api/kyc/verify-face` | Face matching & liveness |
| POST | `/api/kyc/submit-kyc` | Final KYC submission |
| GET | `/api/kyc/status/:id` | Check verification status |

See main README for detailed API documentation.

## 🖼️ Component Examples

### Loading Document
```jsx
<VerificationChecklistLoader isLoading={true} />
```

### Risk Display
```jsx
<RiskMeter score={75} riskLevel="medium" />
```

### Decision Badge
```jsx
<DecisionBadge decision="approved" reasons={["Face match: 98%"]} />
```

## 🛠️ Development Tips

### Hot Module Replacement (HMR)
- Changes to components automatically reload in browser
- State preserved during HMR when possible

### Debugging
- Use browser DevTools React/Redux plugins
- Check network tab for API calls
- Console for component state

### Performance
- Lazy load heavy components
- Optimize image sizes before upload
- Use production build for final testing

## 📱 Browser Support

- **Chrome 90+** (Recommended)
- **Edge 90+**
- **Firefox 88+**
- **Safari 14+**

### Known Limitations
- Camera access requires HTTPS or localhost
- Some mobile browsers have camera restrictions
- File upload may need mobile optimization

## 🆘 Troubleshooting

### Camera Not Working
```bash
# Ensure you're on localhost or HTTPS
# Check browser permissions
# Try a different browser (Chrome/Edge recommended)
```

### Build Errors
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
npm run build
```

### Vite Dev Server Issues
```bash
# Clear Vite cache
rm -rf .vite
npm run dev -- --force
```

## 📚 Environment Variables

Create `.env.local` for frontend-specific variables:

```env
VITE_API_URL=http://localhost:3001
VITE_API_TIMEOUT=30000
```

Note: Use `VITE_` prefix for frontend environment variables (Vite requirement).

## 🔐 Security Notes

- API calls use environment-based URLs
- No sensitive data stored in localStorage
- CORS configured on backend
- Camera access requires user permission

## 💡 Contributing

When adding new features:
1. Create reusable components in `components/`
2. Keep pages focused on flow logic
3. Use utility functions in `utils/`  
4. Follow existing code style
5. Test across browsers

## 📄 License

Part of the Autonomous KYC project - MIT License

---

See [main README](../README.md) for full project documentation.
