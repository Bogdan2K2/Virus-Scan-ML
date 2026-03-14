# Virus Scanner

Virus Scanner is a cybersecurity project that combines machine learning malware detection, archive scanning, and URL phishing analysis in a single stack. The repository includes trained models, a FastAPI backend, a React frontend, and a Windows launcher for starting the app locally.

## Highlights

- Multi-model malware scoring with XGBoost, LightGBM, and Random Forest
- FastAPI backend with endpoints for health checks, model info, PE file scanning, archive scanning, and URL phishing detection
- React frontend for interactive scanning workflows
- Training scripts for EMBER-style features with optional BODMAS and EMBER2024 support
- Windows launcher scripts and packaged executable for quick local startup

## Project Layout

- `virus-scanner/` - backend API, ML models, training scripts, documentation, and Docker files
- `virus-scanner-ui/` - React user interface
- `start_virus_scanner_fullstack.py` - local launcher that starts backend and frontend
- `Start_Virus_Scanner_App.exe` - packaged Windows launcher

## Quick Start

### 1. Start the backend

```powershell
cd virus-scanner
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r config/requirements-api.txt
python -m backend.api_backend
```

The API will be available at:

- `http://localhost:8000/health`
- `http://localhost:8000/docs`

### 2. Start the frontend

```powershell
cd ..\virus-scanner-ui
npm install
$env:REACT_APP_API_URL="http://localhost:8000"
npm start
```

### 3. Optional features

Install optional backend dependencies if you want PE extraction or extended archive support:

```powershell
cd ..\virus-scanner
.\.venv\Scripts\pip.exe install -r config/requirements-optional.txt
```

## Included Capabilities

- Predict malware from EMBER-style feature vectors
- Upload local PE files to the API for scoring
- Scan `.zip`, `.tar`, `.rar`, and `.7z` archives for PE payloads
- Detect phishing URLs with a dedicated URL classification model
- Retrain XGBoost, LightGBM, and Random Forest models from supported datasets

## Documentation

- [Quick start](virus-scanner/docs/QUICK_START.md)
- [Model report](virus-scanner/docs/MODEL_REPORT.md)
- [Integration guide](virus-scanner/docs/INTEGRATION_GUIDE.md)
- [Deployment guide](virus-scanner/docs/DEPLOYMENT_GUIDE.md)

## Tech Stack

- Python
- FastAPI
- React
- XGBoost
- LightGBM
- scikit-learn
- Docker
