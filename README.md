# Virus-Scan-ML

Virus-Scan-ML is a cybersecurity project that combines machine learning malware detection, archive scanning, and URL phishing analysis in a single stack. The repository includes trained models, a FastAPI backend, a React frontend, and a Windows launcher for starting the app locally.

## Highlights

- Multi-model malware scoring with XGBoost, LightGBM, and Random Forest
- FastAPI backend with endpoints for health checks, model info, PE file scanning, archive scanning, and URL phishing detection
- React frontend for interactive scanning workflows
- Training scripts for EMBER-style features with optional BODMAS and EMBER2024 support
- Windows launcher scripts and packaged executable for quick local startup

## Project Layout

- `m-virus/` - backend API, ML models, training scripts, documentation, and Docker files
- `m-virus-ui/` - React user interface
- `start_mvirus_fullstack.py` - local launcher that starts backend and frontend
- `Start_MVirus_App.exe` - packaged Windows launcher

## Quick Start

### 1. Start the backend

```powershell
cd m-virus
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
cd ..\m-virus-ui
npm install
$env:REACT_APP_API_URL="http://localhost:8000"
npm start
```

### 3. Optional features

Install optional backend dependencies if you want PE extraction or extended archive support:

```powershell
cd ..\m-virus
.\.venv\Scripts\pip.exe install -r config/requirements-optional.txt
```

## Included Capabilities

- Predict malware from EMBER-style feature vectors
- Upload local PE files to the API for scoring
- Scan `.zip`, `.tar`, `.rar`, and `.7z` archives for PE payloads
- Detect phishing URLs with a dedicated URL classification model
- Retrain XGBoost, LightGBM, and Random Forest models from supported datasets

## Documentation

- [Quick start](m-virus/docs/QUICK_START.md)
- [Model report](m-virus/docs/MODEL_REPORT.md)
- [Integration guide](m-virus/docs/INTEGRATION_GUIDE.md)
- [Deployment guide](m-virus/docs/DEPLOYMENT_GUIDE.md)

## Tech Stack

- Python
- FastAPI
- React
- XGBoost
- LightGBM
- scikit-learn
- Docker
