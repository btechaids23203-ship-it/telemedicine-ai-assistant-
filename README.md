# Telemedicine AI Assistance — Project Scaffold

Minimal scaffold for a Telemedicine AI Assistance app.

Quick start

1. Create a virtual environment and install dependencies:

```bash
python -m venv .venv
.venv\Scripts\activate   # Windows
pip install -r requirements.txt
```

2. Run the app:

```bash
uvicorn app.main:app --reload --port 8000
```

3. Open the UI at http://localhost:8000

Files
- `app/` — FastAPI backend and static frontend
- `requirements.txt` — Python dependencies
- `Dockerfile` — optional container
- `.env.example` — example env vars

Next steps
- Integrate a real AI provider (OpenAI/other) in `app/main.py`.
- Add authentication, logging, and production settings.
