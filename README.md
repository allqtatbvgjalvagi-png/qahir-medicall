# QAHER — Python Edition

Python-first backend and admin foundation for the QAHER global cancer-care platform.

## Stack
- Python 3.11+
- FastAPI + Pydantic
- SQLAlchemy 2 + PostgreSQL
- Alembic-ready database layer
- Streamlit admin prototype
- Web/mobile clients connect through the API

## Safety
This is a development starter, not a clinically validated or production-ready medical system. Never enter real patient data until security, privacy, clinical, legal, and operational reviews are complete. The AI assistant must not diagnose, prescribe, stage cancer, or replace oncology professionals.

## Run locally
1. Create and activate a virtual environment.
2. Install dependencies:
   `pip install -r requirements.txt`
3. Copy `.env.example` to `.env` and configure `DATABASE_URL`.
4. Start PostgreSQL using Docker:
   `docker compose -f infra/docker-compose.yml up -d`
5. Start API:
   `uvicorn qaher.main:app --reload`
6. API docs: `http://127.0.0.1:8000/docs`
7. Admin prototype:
   `streamlit run admin/dashboard.py`

## Mobile and web
The Python API is the shared backend. A browser frontend and Android/iOS client can be built in React/Next.js and React Native/Expo, or with a Python-based UI framework for a limited prototype. Native mobile distribution still requires platform-specific packaging and testing.
