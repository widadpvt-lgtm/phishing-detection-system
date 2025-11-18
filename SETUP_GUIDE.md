# AI-Driven Phishing Email Detection System - Setup Guide

## Overview

This is a complete phishing email detection system using **Support Vector Machine (SVM)** machine learning. The system analyzes email content in real-time and provides detailed explanations about potential phishing threats.

## Project Information

**Project Title**: AI-Driven Awareness Program for Phishing Email Detection  
**Institution**: University of Technology and Applied Sciences - Sur Campus  
**Department**: Information Technology  
**Technology**: SVM (Support Vector Machine) with TF-IDF Vectorization

## System Requirements

- **Python**: 3.8 or higher
- **Operating System**: Windows, macOS, or Linux
- **RAM**: Minimum 2GB
- **Storage**: 100MB free space
- **Browser**: Modern web browser (Chrome, Firefox, Safari, Edge)

## Quick Start Guide

### Option 1: Automatic Setup (Recommended)

1. **Open Terminal/Command Prompt** and navigate to this folder:
   ```bash
   cd path/to/phishing-detection-website
   ```

2. **Run the startup script**:
   
   **On Linux/Mac**:
   ```bash
   ./start_server.sh
   ```
   
   **On Windows**:
   ```bash
   python api.py
   ```

3. **Open your browser** and go to:
   ```
   http://localhost:5000
   ```

### Option 2: Manual Setup

1. **Install Python dependencies**:
   ```bash
   pip install flask flask-cors scikit-learn pandas numpy
   ```

2. **Start the Flask server**:
   ```bash
   python api.py
   ```

3. **Access the application**:
   - Open browser: http://localhost:5000

## File Structure

```
phishing-detection-website/
├── api.py                          # Flask backend API
├── working_phishing_detector.py    # SVM model implementation
├── svm_phishing_model.pkl          # Pre-trained ML model
├── index.html                      # Main web interface
├── styles.css                      # Styling with dark mode
├── script.js                       # Frontend JavaScript
├── requirements.txt                # Python dependencies
├── start_server.sh                 # Startup script (Linux/Mac)
├── README.md                       # Project documentation
├── DEPLOYMENT_GUIDE.md             # Deployment instructions
└── SETUP_GUIDE.md                  # This file
```

## How to Use

### 1. Analyze an Email

1. Paste the email content into the text area
2. Click "Analyze Email" button
3. View the results:
   - **Classification**: Safe or Phishing
   - **Confidence Score**: Percentage confidence
   - **Detailed Explanation**: Why the email was classified

### 2. Understanding Results

**Safe Email Indicators**:
- Professional language and structure
- Business communication patterns
- Proper formatting
- No urgency or threats

**Phishing Email Indicators**:
- Urgency language ("act now", "immediately")
- Financial incentives ("free money", "prize")
- Account threats ("suspended", "verify")
- Suspicious links or requests
- Poor grammar or spelling

### 3. Features

- **Real-time Analysis**: Instant email classification
- **Confidence Scores**: See how confident the AI is
- **Detailed Explanations**: Learn why emails are flagged
- **Dark Mode**: Toggle between light and dark themes
- **Copy Results**: Copy analysis results to clipboard

## API Endpoints

The system provides a RESTful API for integration:

### Health Check
```http
GET http://localhost:5000/api/health
```

### Analyze Email
```http
POST http://localhost:5000/api/predict
Content-Type: application/json

{
  "email_text": "Your email content here..."
}
```

### Get Explanation
```http
POST http://localhost:5000/api/explain
Content-Type: application/json

{
  "email_text": "Your email content here..."
}
```

### Model Information
```http
GET http://localhost:5000/api/model-info
```

## Troubleshooting

### Issue: Port 5000 already in use

**Solution**:
```bash
# Find process using port 5000
lsof -ti:5000 | xargs kill -9

# Or change port in api.py (line 179):
app.run(debug=False, host='0.0.0.0', port=8080)
```

### Issue: Module not found errors

**Solution**:
```bash
# Reinstall dependencies
pip install -r requirements.txt
```

### Issue: Model file not found

**Solution**:
```bash
# Retrain the model
python working_phishing_detector.py
```

### Issue: Cannot connect to API

**Solution**:
- Ensure Flask server is running
- Check firewall settings
- Verify you're accessing http://localhost:5000

## Technical Details

### Machine Learning Pipeline

1. **Text Preprocessing**:
   - Lowercase conversion
   - Special character handling
   - URL normalization
   - Whitespace cleanup

2. **Feature Extraction**:
   - TF-IDF (Term Frequency-Inverse Document Frequency)
   - N-gram analysis (1-2 grams)
   - Maximum 300 features

3. **Classification**:
   - Support Vector Machine (Linear kernel)
   - Probability estimation for confidence
   - Binary classification (Safe/Phishing)

4. **Explanation Generation**:
   - Pattern matching for indicators
   - Content analysis
   - Language pattern recognition

### Performance Metrics

- **Inference Time**: < 100ms per email
- **Memory Usage**: < 100MB
- **Accuracy**: High accuracy on trained data
- **Model Size**: ~20KB

## Security Features

- **No Data Storage**: Emails processed in-memory only
- **Input Validation**: Comprehensive validation
- **CORS Enabled**: Secure cross-origin requests
- **Error Handling**: Graceful error responses

## Educational Purpose

This system is designed for:
- **Cybersecurity Awareness**: Teaching users about phishing
- **Email Safety**: Helping identify suspicious emails
- **Machine Learning Education**: Demonstrating SVM applications
- **Research**: Studying phishing detection techniques

## Support and Documentation

- **README.md**: Comprehensive project documentation
- **DEPLOYMENT_GUIDE.md**: Deployment instructions
- **Code Comments**: Detailed inline documentation

## Credits

**Developed by**:
- Maiya Rashid Salim Al touqi (2020493099)
- Maather Moosa Mohammed Al Almaskari (2020493126)
- Bashair Said Saleh Al gilani (2020493112)
- Widad Khalid Khalfan Al Alawiya (2020493047)
- Manar Ali Rashid Alalawi (2019493034)

**Supervisor**: Dr. Raya Al-Hajri  
**Coordinator**: Mr. Shameer Mohammed  
**Course**: ITGP4101 - Spring 2025

---

**For technical support or questions, refer to the README.md file or review the source code comments.**
