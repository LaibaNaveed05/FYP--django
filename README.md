# FYP--django
# TeleRehab AI — Django Backend

Final Year Project (FYP) web application built with Django to manage appointments and support real-time physical therapy tracking workflows.

## Key Features
- Appointment and user management workflows
- Views and models for clinical or patient tracking
- Modular Django app structure

## Tech Stack
- **Backend:** Python, Django
- **Computer Vision:** OpenCV, MediaPipe
- **Database:** SQLite (dev) / PostgreSQL (production)

## Local Setup
```bash
git clone [https://github.com/LaibaNaveed05/FYP--django.git](https://github.com/LaibaNaveed05/FYP--django.git)
cd FYP--django
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
