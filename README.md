# VoiceShield AI — Real-Time Voice Cloning Impersonation Detection & Prevention

**SIH Problem Statement**: SIH26104 — AI-Powered Real-Time Detection and Prevention of Voice Cloning Impersonation Attacks  
**Project Name**: VoiceShield AI  
**Target Environment**: Banking Core Systems, Call Centers, VoIP Infrastructure, Telecom Networks, Enterprise Security Operations Centers (SOC)

---

## 1. Overview & Core Features

**VoiceShield AI** is an enterprise-grade cybersecurity platform that monitors incoming live call streams and audio recordings in real time to detect synthetic voice generation, zero-shot neural voice cloning, and audio manipulation.

- **Real-Time Voice Stream Analysis**: Calculates dynamic **Voice Integrity Score**, **Impersonation Risk Score**, and **Threat Level**.
- **Interactive Live Call Monitor**: Live waveform canvas spectrum visualization, feature extraction (MFCCs, spectral centroid, pitch micro-variance, phase consistency), and interactive risk escalation sequence.
- **Security Action Mitigations**: Executable response buttons (Block Transaction, Trigger MFA, Escalate to Security Team, Request Callback, Mark False Positive).
- **Deep Voice Analysis Workspace**: Upload `.wav`/`.mp3` files, record live microphone samples, or run forensic analysis against pre-loaded audio files.
- **Threat Alert Queue & Forensic Incident Drawer**: Detailed timeline, spectral evidence, and incident management.
- **Speaker Biometric Verification**: Executive voice embedding registration and identity matching engine.
- **REST API & Integrations**: API key management, cURL/Python code generators, endpoints for SIP gateways.
- **Privacy & Compliance**: Zero-retention architecture, AES-256 encryption, feature-only vector logging, 7-day retention controls.

---

## 2. Tech Stack

- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, Lucide React Icons, Recharts.
- **Client Audio Engine**: Web Audio API (real-time FFT, spectrum analyzer, audio buffer decoding).
- **Backend Architecture**: Python 3.10+ with FastAPI, Uvicorn, Pydantic.
- **Audio Processing / ML Service**: `voice_analysis_service.py` (Librosa / NumPy / SciPy structure ready for PyTorch deepfake classifier weights).

---

## 3. Quickstart & Installation Guide

### Prerequisites
- Node.js (v18+) and `npm`
- Python 3.10+ (Optional for running the backend FastAPI server)

---

### Step A: Launch the Web Frontend Application

1. Navigate to the project root directory:
   ```bash
   cd c:\Users\Kamalerajathi\OneDrive\Desktop\SIH
   ```

2. Install dependencies (if not already installed):
   ```bash
   npm install
   ```

3. Start the Vite development server:
   ```bash
   npm run dev
   ```

4. Open your web browser at: `http://localhost:3000`

---

### Step B: Launch the Python FastAPI Backend (Optional)

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install backend dependencies:
   ```bash
   pip install fastapi uvicorn pydantic numpy scipy librosa
   ```

3. Run the FastAPI server:
   ```bash
   python main.py
   ```
   Or:
   ```bash
   uvicorn main:app --reload --port 8000
   ```

4. Open API Documentation (Swagger UI): `http://localhost:8000/docs`

---

## 4. SIH Presentation & Demo Workflow

For national-level SIH evaluations, follow this standard demonstration sequence:

1. **Dashboard**: View overall security status, call stream metrics, real-time threat volume chart, and recent security events.
2. **Demo Mode Trigger**: Click the top-right **"Demo Mode"** button and select **"2. AI Voice Clone Attack (CFO Wire Request)"**.
3. **Live Call Monitor**:
   - Observe CFO Arun Kumar requesting ₹18,50,000 vendor payment approval.
   - Click **"Restart Simulation"**.
   - Watch the live canvas audio waveform animate while metrics update.
   - Observe the risk score progress from **Safe (18)** → **Monitoring (37)** → **Suspicious (68)** → **Critical Risk (94/100)**.
4. **Security Action Panel**: Click **"Block Transaction"** and **"Trigger MFA"**. Verify the interactive toast notifications.
5. **Voice Analysis Workspace**: Upload a `.wav` file or record a live microphone sample to execute spectral feature breakdown.
6. **Threat Alerts Drawer**: Click an alert ID (e.g. `VS-1042`) to review incident forensics, detection timeline, and spectral evidence.

---

## 5. Integrating a Real PyTorch / TensorFlow ML Model

The architecture is explicitly designed to decouple the frontend/API contract from the machine learning inference engine.

To plug in a trained deepfake detection model (e.g., AASIST, RawNet2, ECAPA-TDNN):

1. Open `backend/services/voice_analysis_service.py`.
2. Load your model weights inside `voice_analysis_service.py`:
   ```python
   import torch
   # model = torch.load("models/aasist_voice_clone_detector.pth")
   # model.eval()
   ```
3. Update `calculate_synthetic_probability()` to feed extracted Mel-spectrogram tensors into `model.forward()`.
4. Return the computed probability tensor in `analyze_audio()`.
