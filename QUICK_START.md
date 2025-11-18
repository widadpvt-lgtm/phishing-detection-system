# 🚀 Quick Start Guide

## AI-Driven Phishing Email Detection System

### For Windows Users

1. **Double-click** `start_server.bat`
2. **Wait** for the server to start
3. **Open browser** and go to: `http://localhost:5000`

### For Linux/Mac Users

1. **Open Terminal** in this folder
2. **Run**: `./start_server.sh`
3. **Open browser** and go to: `http://localhost:5000`

### Manual Start (All Platforms)

```bash
# Install dependencies (first time only)
pip install flask flask-cors scikit-learn pandas numpy

# Start server
python api.py
```

### Access the Application

Open your web browser and navigate to:
```
http://localhost:5000
```

---

## How to Use

1. **Paste** an email into the text area
2. **Click** "Analyze Email" button
3. **View** the results:
   - Classification (Safe/Phishing)
   - Confidence score
   - Detailed explanation

---

## Troubleshooting

**Problem**: Port 5000 already in use  
**Solution**: Change port in `api.py` line 179 to another port (e.g., 8080)

**Problem**: Module not found  
**Solution**: Run `pip install -r requirements.txt`

---

## Features

- ✅ Real-time phishing detection using SVM
- ✅ Confidence scores and detailed explanations
- ✅ Dark mode support
- ✅ Responsive design
- ✅ RESTful API

---

**For detailed documentation, see `SETUP_GUIDE.md` or `README.md`**
