# Hi, I'm Krisham Rai

**MSc Advanced Cybersecurity student at Cardiff Metropolitan University** with a Bachelor's in Computer Engineering (2025).
I build secure web applications and like using machine learning on real problems. I'm looking for **cybersecurity and software internships and graduate roles** in the UK.

📍 Cardiff, UK &nbsp;·&nbsp; 📫 [raikrisham@gmail.com](mailto:raikrisham@gmail.com) &nbsp;·&nbsp; 🌐 [Portfolio](https://github.com/KrishamA1/portfolio)

---

### What I work on

- **Threat detection (blue team):** SIEM detection engineering, finding attacks in login logs, triaging phishing emails, file integrity monitoring, MITRE ATT&CK mapping
- **ML for security:** phishing URL classification, spotting data leakage and shortcut learning, explainable models
- **Application security:** authentication, multi-factor login (TOTP), password hashing (Argon2id), secure session handling
- **Security testing:** writing attack scripts and automated tests that show a weakness and then show the fix
- **Machine learning:** CNN image classification with TensorFlow/Keras and OpenCV
- **Automation:** Python web scraping and browser automation (Requests, BeautifulSoup, Selenium)

### Cybersecurity projects

| Project | What it does | Tech |
|---|---|---|
| ⭐ [**Mini-SIEM**](https://github.com/KrishamA1/mini-siem) | A small SIEM that ingests Linux, Windows, web-server, file-integrity and app logs. It runs 15 Sigma-style YAML detection rules (including multi-step sequences) mapped to MITRE ATT&CK, and has a Flask dashboard for alert triage. It traces one attack across every system. | Python, Flask, SQLite, YAML, MITRE ATT&CK |
| ⭐ [**Phishing URL Classifier**](https://github.com/KrishamA1/phishing-url-classifier) | Explainable ML model trained on 235k URLs. It shows why a 99.7%-accurate model was learning a dataset shortcut, and builds an honest domain-level model instead (AUC 0.905 on unseen domains). Exported as JSON, not pickle. | Python, scikit-learn, NLP n-grams |
| [**Log Attack Detector**](https://github.com/KrishamA1/log-attack-detector) | Finds brute force, password spraying, botnet attacks and account takeovers in Linux, Windows and web-app login logs. Each finding is mapped to MITRE ATT&CK, with HTML reports. | Python, MITRE ATT&CK |
| [**Phishing Email Analyser**](https://github.com/KrishamA1/phishing-email-analyser) | Explains why an email is phishing: SPF/DKIM/DMARC results, look-alike domains, hidden links and risky attachments. Exports defanged IOCs. | Python, email security |
| [**File Integrity Monitor**](https://github.com/KrishamA1/file-integrity-monitor) | Detects added, changed and deleted files with SHA-256. The baseline is HMAC-signed, so attackers can't cover their tracks. | Python, SHA-256, HMAC |
| [**Password Breach Checker**](https://github.com/KrishamA1/password-breach-checker) | Scores password strength and checks billions of breached passwords privately, using k-anonymity (only 5 characters of a hash leave the computer). | Python, Flask, HIBP API |
| [**Port Scanner**](https://github.com/KrishamA1/port-scanner) | Fast asyncio TCP scanner with service detection and a built-in authorisation guard (it refuses public targets without permission). | Python, asyncio |
| **MFA Payroll Portal** *(coming soon)* | Payroll portal with password and authenticator-app login, step-up verification for bank changes, lockout, backup codes and an audit log. Includes 23 security tests and before/after attack demos. | Python, Flask, Argon2id, TOTP, SQLite, pytest |

All projects have automated tests running on GitHub Actions and READMEs written for non-specialists.

### Other projects

| Project | What it does | Tech |
|---|---|---|
| [**Fruit Spoilage Detection**](https://github.com/KrishamA1/Fruit-Spoilage-Detection-System) | CNN that classifies apples, bananas, oranges and grapes as fresh or rotten (98% accuracy on a 900-image test set), with a Tkinter desktop app using a webcam. Team project. | TensorFlow/Keras, OpenCV, Tkinter |
| [**Async News Scraper**](https://github.com/KrishamA1/async-news-scraper) | Concurrent scraper with a concurrency cap, rate limiting, robots.txt checks and retries. About 4× faster than the synchronous version. | asyncio, aiohttp, pytest |
| [**Web Scraping**](https://github.com/KrishamA1/Web-Scraping) | Polite news scraper that respects robots.txt, collects article metadata (title, author, date, category) and exports it to CSV. Unit-tested. | Requests, BeautifulSoup, pandas |
| [**Automated PDF Downloader**](https://github.com/KrishamA1/Automated-PDF-Downloader) | Headless Selenium tool that downloads every PDF linked from a page, checks each file really is a PDF, and skips files it already has. | Selenium, Python |

### Tools and technologies

**Languages:** ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black) ![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?logo=mysql&logoColor=white) ![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white)

**Security and web:** ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white) ![Selenium](https://img.shields.io/badge/Selenium-43B02A?logo=selenium&logoColor=white)

**ML and data:** ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

**Tools:** ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white) ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?logo=visualstudiocode&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

### Education

- **MSc Advanced Cybersecurity**, Cardiff Metropolitan University *(in progress)*
- **Bachelor in Computer Engineering**, National College of Engineering, Nepal *(2025)*

### Research

- Co-presented a paper at **ICSET-2024** (NCIT, Nepal)
- Presented research at **ICT-CEEL 2023** (Khwopa College of Engineering, Nepal)

### Languages

English · Nepali · Hindi
