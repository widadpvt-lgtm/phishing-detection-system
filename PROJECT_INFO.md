# AI-Driven Awareness Program for Phishing Email Detection

## Project Information

**Project Title**: AI-Driven Awareness Program for Phishing Email Detection  
**Institution**: University of Technology and Applied Sciences - Sur Campus  
**Department**: Information Technology  
**Course**: ITGP4101 - Spring 2025  
**Submission Date**: Spring 2025

## Team Members

| Name | Student ID |
|------|-----------|
| Maiya Rashid Salim Al touqi | 2020493099 |
| Maather Moosa Mohammed Al Almaskari | 2020493126 |
| Bashair Said Saleh Al gilani | 2020493112 |
| Widad Khalid Khalfan Al Alawiya | 2020493047 |
| Manar Ali Rashid Alalawi | 2019493034 |

## Supervision

**Supervisor**: Dr. Raya Al-Hajri (Lecturer, Department of IT)  
**Coordinator**: Mr. Shameer Mohammed (Lecturer, Department of IT)

## Project Overview

This project addresses the growing threat of phishing attacks by combining **AI-based detection** with **user awareness training**. The system uses **Support Vector Machine (SVM)** machine learning to analyze email content and identify phishing attempts in real-time.

### Key Objectives

1. Develop an AI-based model capable of detecting phishing emails
2. Design a user-friendly awareness platform for education
3. Evaluate the performance of the AI model using real-world datasets
4. Promote cybersecurity awareness through technical detection and behavioral training

### Problem Statement

Phishing remains the most common vector for data breaches, exploiting both human and technical vulnerabilities. According to research, 64% of businesses reported facing BEC attacks in 2024, with an average financial loss of $150,000 per incident. This project aims to bridge the gap between AI-based detection and user awareness training, creating a more comprehensive cybersecurity approach.

## Technical Specifications

### Machine Learning

- **Algorithm**: Support Vector Machine (SVM) with Linear kernel
- **Feature Extraction**: TF-IDF (Term Frequency-Inverse Document Frequency) Vectorization
- **Text Processing**: Custom preprocessing pipeline
- **Training Data**: Curated dataset of phishing and legitimate emails
- **Performance**: High accuracy with < 100ms inference time

### Backend

- **Framework**: Flask (Python 3.8+)
- **API**: RESTful endpoints with JSON responses
- **Model Persistence**: Serialized SVM model with pickle
- **Cross-Origin Support**: CORS enabled for web interface

### Frontend

- **Technologies**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Custom CSS with CSS Variables for theming
- **Icons**: Font Awesome 6.0
- **Design**: Responsive, mobile-first approach
- **Features**: Dark mode, smooth animations, loading states

## System Features

### 1. AI-Powered Detection
- Real-time email analysis
- Confidence scoring
- Binary classification (Safe/Phishing)

### 2. Detailed Explanations
- Pattern matching for phishing indicators
- Content analysis for suspicious elements
- Language pattern recognition
- Educational reasoning for each classification

### 3. User Interface
- Clean, modern design
- Dark/Light mode toggle
- Responsive layout for all devices
- Intuitive user experience

### 4. RESTful API
- `/api/health` - Health check endpoint
- `/api/model-info` - Model information
- `/api/predict` - Email classification
- `/api/explain` - Detailed explanation

## Phishing Detection Methodology

### Text Preprocessing
1. Lowercase conversion
2. Special character handling
3. URL and email address normalization
4. Whitespace cleanup

### Feature Extraction
1. TF-IDF vectorization
2. N-gram analysis (1-2 grams)
3. Stop word removal
4. Maximum 300 features

### Classification
1. Support Vector Machine with linear kernel
2. Probability estimation for confidence scoring
3. Binary classification (Safe/Phishing)

### Explanation Generation
1. Pattern matching for phishing indicators
2. Content analysis for suspicious elements
3. Language pattern recognition

## Phishing Indicators Detected

### Phishing Indicators
- Urgency language ("urgent", "immediately", "now")
- Financial incentives ("free", "win", "prize", "money")
- Account-related threats ("suspended", "verify", "compromised")
- Call-to-action phrases ("click", "visit", "link")
- Unrealistic offers ("congratulations", "winner")

### Safe Indicators
- Business communication patterns
- Professional language ("thank", "please", "appreciate")
- Document references ("attached", "report", "feedback")
- Formal structure and proper formatting

## Educational Purpose

This system serves multiple educational purposes:

1. **Cybersecurity Awareness**: Teaching users to recognize phishing attempts
2. **Email Safety**: Helping identify suspicious emails before taking action
3. **Machine Learning Education**: Demonstrating practical SVM applications
4. **Research**: Studying phishing detection techniques and effectiveness

## Project Significance

### Addressing Human Vulnerabilities

As cybersecurity expert Bruce Schneier stated:
> "Amateurs hack systems, professionals hack people."

This project recognizes that technology alone cannot solve security problems. By combining AI detection with user education, we create a comprehensive defense against phishing attacks.

### Statistics and Impact

- **90%+** of data breaches involve phishing
- **49%** increase in AI-generated phishing emails (2024)
- **$150,000** average financial loss per phishing incident
- **4%** of people click on phishing links

## Future Enhancements

1. **Multi-language Support**: Extend detection to other languages
2. **Advanced Features**: URL analysis, attachment scanning
3. **Real-time Integration**: Email client plugins
4. **Enhanced ML**: Deep learning models for better accuracy
5. **Dashboard**: Analytics and reporting features
6. **Training Modules**: Interactive phishing awareness training

## Security and Privacy

- **No Data Storage**: Emails are processed in-memory only
- **Input Validation**: Comprehensive email content validation
- **Error Handling**: Graceful error responses
- **CORS Configuration**: Secure cross-origin requests

## Deployment Options

1. **Local Deployment**: Run on localhost for personal use
2. **Network Deployment**: Deploy on local network for organization use
3. **Cloud Deployment**: Deploy to cloud platforms (instructions in DEPLOYMENT_GUIDE.md)

## System Requirements

- **Python**: 3.8 or higher
- **RAM**: Minimum 2GB
- **Storage**: 100MB free space
- **Browser**: Modern web browser (Chrome, Firefox, Safari, Edge)
- **Operating System**: Windows, macOS, or Linux

## License and Usage

This project is developed for educational and demonstration purposes as part of the graduation project requirements for ITGP4101 course at the University of Technology and Applied Sciences - Sur Campus.

## Acknowledgments

We express our sincere gratitude to:
- **Dr. Raya Al-Hajri** for supervision and guidance
- **Mr. Shameer Mohammed** for coordination and support
- **University of Technology and Applied Sciences - Sur Campus** for providing the opportunity
- **Department of Information Technology** for resources and support

---

**For technical documentation, see README.md**  
**For setup instructions, see SETUP_GUIDE.md**  
**For quick start, see QUICK_START.md**
