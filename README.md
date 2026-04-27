# AI-Phishing-Investigation-System
AI-powered phishing detection and investigation platform built with Python and Flask for real-time URL analysis, threat intelligence correlation, domain intelligence, brand impersonation detection, homograph attack detection, screenshot capture, and automated phishing investigation reporting.


---

## Overview

The AI Phishing Detection & Investigation Platform is a Python-based cybersecurity solution designed to automate phishing URL analysis by combining heuristic detection, threat intelligence, domain intelligence, and visual investigation techniques.

This platform assists SOC analysts, security researchers, and incident responders in rapidly identifying phishing websites and generating investigation-ready reports.

---

## Key Capabilities

### URL Security Analysis
- URL Structure & Entropy Analysis
- Long / Obfuscated URL Detection
- Numeric Character Detection
- Suspicious Character / Hyphen Analysis

### Domain Intelligence
- WHOIS Domain Age Verification
- Domain IP Resolution
- Hosting Country Intelligence
- Newly Registered Domain Detection

### Web Security Validation
- SSL/TLS Certificate Verification
- HTTPS Availability Check

### Content & Page Analysis
- Login Form Detection
- Credential Harvesting Indicator Analysis
- Suspicious Keyword Detection

### Advanced Phishing Detection
- Homograph / Unicode Domain Detection
- Brand Impersonation Detection
- Fuzzy Domain Similarity Matching

### Threat Intelligence Integration
- VirusTotal Reputation Lookup
- Multi-Engine Malicious Detection Check

### Investigation Features
- Automated Website Screenshot Capture
- HTML Investigation Report Generation
- Real-Time REST API Support

---

## Detection Workflow

```text
User URL Input
      │
      ▼
Feature Extraction Engine
      │
      ├── URL Heuristics
      ├── Domain Age Check
      ├── SSL Validation
      ├── Keyword Detection
      ├── Login Form Detection
      │
      ▼
Threat Intelligence Enrichment
      │
      ├── VirusTotal Lookup
      ├── Domain Intelligence
      ├── Brand Similarity Check
      ├── Homograph Detection
      │
      ▼
Risk Scoring Engine
      │
      ▼
Automated Investigation Report
```

---

## Tech Stack

| Category | Technologies |
|---------|-------------|
| Backend | Python, Flask |
| Parsing | BeautifulSoup4 |
| Networking | Requests, Socket, SSL |
| Threat Intel | VirusTotal API |
| Domain Intel | Python-WHOIS, IPWhois |
| Browser Automation | Selenium |
| Fuzzy Matching | Levenshtein |
| Image Analysis | OpenCV, scikit-image |

---

## Project Structure

```bash
AI-Phishing-Detector/
│
├── app.py                     # Flask Web Application
├── analyzer.py                # Main Analysis Pipeline
│
├── url_features.py            # URL Heuristic Analysis
├── domain_checker.py          # WHOIS Domain Age Analysis
├── ssl_checker.py             # SSL/TLS Verification
├── keyword_checker.py         # Suspicious Keyword Detection
├── page_analyzer.py           # Login Page Detection
├── risk_engine.py             # Risk Scoring Engine
│
├── virustotal_checker.py      # Threat Intel Integration
├── domain_intelligence.py     # IP / Country Resolution
├── homograph_detector.py      # Unicode Domain Detection
├── brand_impersonation.py     # Brand Similarity Detection
│
├── screenshot_capture.py      # Webpage Screenshot Utility
├── visual_similarity.py       # Image Similarity Analysis
│
├── report_generator.py        # HTML Report Builder
│
├── templates/
│   └── index.html
│
├── reports/
├── screenshots/
│
└── requirements.txt
```

---

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/AI-Phishing-Detector.git
cd AI-Phishing-Detector
pip install -r requirements.txt
```

---

## Configuration

Add your VirusTotal API key inside:

```python
virustotal_checker.py
```

```python
API_KEY = "YOUR_API_KEY"
```

---

## Run Application

```bash
python app.py
```

Access Web UI:

```bash
http://127.0.0.1:5000
```

---

## REST API Example

### Request

```http
POST /api/scan
```

```json
{
  "url": "https://suspicious-example.com"
}
```

---

## Sample Output

```json
{
  "url": "https://suspicious-example.com",
  "score": 9,
  "message": "Likely Phishing Website",
  "virustotal": "Malicious engines: 6",
  "ip": "192.168.1.1",
  "country": "US"
}
```

---

## Real-World Security Use Cases

- SOC Alert Triage
- Phishing Investigation Automation
- Blue Team Threat Hunting
- Security Awareness Demonstrations
- Incident Response Enrichment
- Academic Security Research

---

## Planned Enhancements

- Machine Learning URL Classification Model
- Email Header Phishing Analysis
- Browser Extension Deployment
- SIEM Integration (Splunk / Wazuh)
- PDF / JSON Export Support
- Sandbox URL Detonation Engine

---

## License

MIT License © 2026 Poojan Patel

---

## Author

**Poojan Patel**  
Cybersecurity Enthusiast | Security Automation Developer | SOC Analyst Aspirant

---

## Disclaimer

This project is intended strictly for educational, research, and authorized defensive security purposes.

Unauthorized usage against systems you do not own or have permission to test is prohibited.
