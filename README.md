# GenVeda (AI-Sthetica) — Dermatological Classification Backend

> **Educational & Research Use Disclaimer:** This project is an academic and engineering prototype built for educational purposes only. It is **not** a certified medical device and must **not** be used for clinical diagnosis, medical triage, or patient treatment decisions.

The GenVeda (AI-Sthetica) backend is a **Django REST Framework** API that integrates a **TensorFlow/Keras MobileNetV2** model trained on the **HAM10000** dataset to classify skin lesion images across 7 classes and compute algorithmic risk scores for multi-role workflow prototyping.

---

## System Architecture

```mermaid
flowchart LR
    Client["Frontend Dashboard (fend-genveda)"] -->|JWT Auth + Image Upload| DRF["Django REST Framework (APIs/)"]
    DRF --> Auth["SimpleJWT Role Auth (Nurse / Doctor)"]
    DRF --> ML["MobileNetV2 Inference (ml_models/)"]
    ML --> Risk["7-Class Softmax + Risk Score Calculation"]
    DRF --> DB["Relational DB (SQLite / PostgreSQL via Django ORM)"]
```

---

## Verified Key Features

- **7-Class Skin Lesion Classification:** Evaluates uploaded lesion images using MobileNetV2 across HAM10000 categories (`nv`, `mel`, `bcc`, `bkl`, `akiec`, `vasc`, `df`).
- **Algorithmic Risk Scoring:** Computes a weighted `risk_score` (`0–100%`) and categorical `risk_category` (`LOW`, `MEDIUM`, `HIGH`), storing `all_probs` on `ScanLog` records.
- **Role-Based REST Endpoints (`APIs/urls.py`):**
  - Authentication & Profile: `/register/`, `/verify/`, `/login/`, `/change-password/`, `/token/refresh/`, `/profile/`
  - Clinical Prototyping Resources: `PatientViewSet`, `ScanLogViewSet`, `PatientReportViewSet`, `PatientTriageView`, `AppointmentViewSet`, `DoctorListView`, `PrescriptionViewSet`

---

## Technology Stack

- **Backend:** Python, Django 5.x, Django REST Framework, `djangorestframework-simplejwt`
- **Machine Learning:** TensorFlow, Keras (MobileNetV2), NumPy, Pillow, OpenCV
- **Database:** Django ORM (SQLite for local development)

---

## Setup & Installation

```bash
git clone https://github.com/BhavanaMJ/bend-genveda.git
cd bend-genveda

python3 -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

### Configure Environment Variables
Before running in any shared or non-local environment, configure Django `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, database connection settings, and SMTP credentials via environment variables rather than hardcoded values in `backend/settings.py`.

### Run Migrations & Server
```bash
python manage.py makemigrations APIs
python manage.py migrate
python manage.py runserver
```
The API runs locally at `http://127.0.0.1:8000/`.

---

## Known Limitations & Security Notes

- **Not for Medical Use:** Predictions and risk scores are experimental ML outputs and have not undergone clinical validation.
- **Configuration Hardening Required:** `backend/settings.py` currently contains development defaults and hardcoded configuration values that must be moved to environment variables before any deployment.
- **Testing:** Automated test coverage in `APIs/tests.py` is minimal; root-level `test_auth.py` and `test_recent.py` are ad-hoc verification scripts.

