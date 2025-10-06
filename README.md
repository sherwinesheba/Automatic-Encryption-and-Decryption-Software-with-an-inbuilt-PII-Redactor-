# Automatic-Encryption-and-Decryption-Software-with-an-inbuilt-PII-Redactor-

DataCrypt:  Automatic Encryption and Decryption Software with an inbuilt PII Redactor

Private Repository (Source Code): https://github.com/sherwinesheba/DataCrypt-Automatic-Encryption-and-Decryption-Software-with-an-inbuilt-PII-Redactor

Project Overview
DataCrypt integrates encryption (manual/automatic modes) with AI-powered PII masking to secure sensitive documents. Users upload files via an interactive UI, process them securely, and download redacted/encrypted outputs. Key metrics from testing: 91-96% PII detection accuracy and <1s processing for small files.

This project demonstrates skills in backend development, security, NLP, and file processing. For in-depth analysis, see the project report.

Features
- Encryption/Decryption:
  - Manual: User-selected algorithms (AES-256, Base64, Caesar, ROT, Vigenère, XOR, Substitution, RSA, Triple DES).
  - Automatic: Random algorithm selection based on file extension for unpredictability.
- PII Masking (Tiered Levels 1-4):
  - Detects entities (names, emails, phones, SSNs, dates) using hybrid regex + spaCy NER.
  - Redacts with blackouts, blurring, or synthetic data (via Faker).
  - Supports images (OCR + OpenCV), PDFs (PyMuPDF), DOCX/TXT (LibreOffice conversion).
- User-Friendly UI: Templates with dynamic forms for encryption choices and PII levels.
- Modular Architecture: Multi-port Flask apps routed via a central dispatcher; easy to scale.
- Local Multi-App Launcher: Windows batch script for one-click setup.

Tech Stack
- Backend: Python 3.8+, Flask (routing, APIs).
- Security: cryptography (Fernet/AES, RSA, Triple DES).
- NLP/OCR: spaCy (NER), pytesseract (OCR), re (regex patterns).
- File Handling: PyMuPDF (PDFs), OpenCV (images), python-docx (Word), Faker (synthetics), LibreOffice (conversions).
- Frontend: HTML/CSS/JS (Jinja2 templates, canvas animations).
- Utils: os, logging, subprocess, random.
- Deployment: winscript.bat (Windows multi-app launcher); Docker-ready.

Flask is chosen for lightweight modularity; spaCy for production-grade NLP (85-95% NER accuracy); cryptography for secure, FIPS-compliant encryption.

Installation & Setup
1. Clone the Repo:
  
   git clone https://github.com/sherwinesheba/DataCrypt-Automatic-Encryption-and-Decryption-Software-with-an-inbuilt-PII-Redactor.git
   cd DataCrypt-Automatic-Encryption-and-Decryption-Software-with-an-inbuilt-PII-Redactor
   
2. Install Dependencies:
   
   pip install -r requirements.txt
   
   (Includes Flask, cryptography, spacy, pytesseract, opencv-python, PyMuPDF, python-docx, faker. Run python -m spacy download en_core_web_sm for NER model.)
3. Install External Tools:
   - Tesseract OCR: Download from [GitHub](https://github.com/UB-Mannheim/tesseract/wiki).
   - LibreOffice: For DOCX-to-PDF conversion.
4. Run the Apps (Windows):
   - Double-click winscript.bat to launch all services (ports 5000-5003).
   - Or manually: python app_main.py (port 5002 for main UI).
5. Access the App:
   - Open http://localhost:5002.
   - Choose encryption or PII paths; upload files and process.

requirements.txt (sample):

Flask==2.3.3
cryptography==41.0.7
spacy==3.7.2
pytesseract==0.3.10
opencv-python==4.8.1.78
PyMuPDF==1.23.8
python-docx==0.8.11
faker==20.1.0


Usage
1. Main Dashboard (main.html): Select "Encryption/Decryption" or "PII Detection/Redaction".
2. Encryption Flow:
   - Choose manual/automatic (choose_enc_dec.html).
   - Upload file → Select algorithm (manual) or auto-process → Download encrypted file.
3. PII Flow (app2.py):
   - Upload image/PDF/DOCX.
   - Choose redaction level (1-4) → System detects/redacts PII → Download output.
4. Example: Upload a resume PDF → Level 3 redaction blacks out names/emails/dates while preserving layout.

For API endpoints: Check routes in app1.py, app2.py etc.


Testing & Results
- Accuracy: 91-96% PII F1-score (spaCy + regex hybrid).[10]
- Performance: Processes <1MB files in under 1s; chunked encryption for large files.
- Tested Formats: TXT, DOCX, PDF, JPG/PNG.
- Run unit tests: python -m pytest (add pytest to requirements).

License
This project is No licensed.

Acknowledgments
- Inspired by data privacy challenges in cybersecurity.
- Thanks to spaCy, Flask, and cryptography teams for robust tools.
- Built during a personal learning sprint on NLP and secure web apps.

Last Updated: October 2025
