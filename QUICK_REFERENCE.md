# 🎯 Quick Reference Guide

## 🚀 Start the Application (3 Commands)

```bash
# 1. Activate virtual environment
.venv\Scripts\activate  # Windows
# or
source .venv/bin/activate  # macOS/Linux

# 2. Install dependencies (first time only)
pip install -r requirements.txt

# 3. Start the application
uvicorn app.main:app --reload --port 8000
```

**Then open**: http://localhost:8000

---

## 📝 Common Tasks

### Register a Patient
**UI**: Fill Patient Registration form → Click "Register Patient"  
**API**: `POST /api/patients/register`
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "age": 35,
  "gender": "Male"
}
```

### Get AI Diagnosis
**UI**: Enter symptoms → Select severity → Click "Get AI Diagnosis"  
**API**: `POST /api/ai/consult`
```json
{
  "patient_id": "PAT_abc123",
  "symptoms": "Headache with fever",
  "severity": "moderate"
}
```

### Record Vitals
**UI**: Health Vitals form → Enter measurements → Click "Record Vitals"  
**API**: `POST /api/health/record/{patient_id}`
```json
{
  "blood_pressure": "120/80",
  "heart_rate": 85,
  "temperature": 37.2
}
```

### Chat with AI
**UI**: AI Chat form → Type message → Click "Send Message"  
**API**: `POST /api/ai/chat?patient_id={id}&message={msg}`

---

## 📚 API Quick Reference

### Base URL
```
http://localhost:8000/api
```

### Patients
```
POST   /patients/register          - Register
GET    /patients/patients          - List all
GET    /patients/patients/{id}    - Get one
PUT    /patients/patients/{id}    - Update
```

### Consultations
```
POST   /ai/consult                - Create consultation
GET    /consultations/{id}        - Get consultation
GET    /consultations/patient/{id} - Get patient's consultations
```

### Health
```
POST   /health/record/{id}        - Record vitals
GET    /health/vitals/{id}        - Get vitals
```

### Chat
```
POST   /ai/chat?patient_id={}&message={}
```

---

## 🧪 Testing

```bash
# Run all tests
pytest

# Run with verbose output
pytest -v

# Run specific test file
pytest tests/test_ai_assistant.py

# Run with coverage report
pytest --cov=app
```

---

## 🐛 Debugging

### Enable Debug Mode
Edit `.env`:
```env
DEBUG=True
LOG_LEVEL=DEBUG
```

### Check Logs
Look at terminal output while running the app

### Common Issues

| Problem | Solution |
|---------|----------|
| Port 8000 in use | Use different port: `--port 8080` |
| Module not found | Run: `pip install -r requirements.txt` |
| Import errors | Activate virtual environment |
| API not responding | Check if server is running on http://localhost:8000 |

---

## 🔧 Configuration

### Change Port
```bash
uvicorn app.main:app --reload --port 9000
```

### Production Mode
```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000  # Remove --reload
```

### Add OpenAI Integration
1. Get API key from https://openai.com
2. Create `.env` file:
```env
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-3.5-turbo
```

---

## 🐳 Docker

```bash
# Build image
docker build -t telemedicine-ai:latest .

# Run container
docker run -p 8000:8000 telemedicine-ai:latest

# Run with environment variables
docker run -p 8000:8000 -e DEBUG=False telemedicine-ai:latest
```

---

## 📂 Important Files

| File | Purpose |
|------|---------|
| `app/main.py` | FastAPI app entry point |
| `app/services/ai_assistant.py` | AI diagnosis logic |
| `app/routes/*.py` | API endpoints |
| `frontend/index.html` | Web UI |
| `requirements.txt` | Dependencies |
| `.env.example` | Config template |
| `README_FULL.md` | Full documentation |

---

## 💡 Example Workflows

### Workflow 1: Complete Consultation
```
1. Register patient → Get Patient ID
2. Enter symptoms → Get diagnosis
3. Record vitals → See assessment
4. Ask questions → Chat with AI
```

### Workflow 2: Health Monitoring
```
1. Register patient
2. Regularly record vitals
3. Track trends
4. Get alerts for abnormalities
```

### Workflow 3: API Integration
```
1. POST /api/patients/register → Get patient_id
2. POST /api/ai/consult → Get diagnosis
3. Store results in your database
4. Build custom UI on top
```

---

## 🎨 UI Tips

### Patient Registration
- **Email**: Must be valid (user@domain.com)
- **Age**: 0-150 years
- **Gender**: Male, Female, or Other
- **Allergies**: Comma-separated list

### Consultation Form
- **Symptoms**: Detailed description helps AI
- **Severity**: Affects urgency assessment
- **Duration**: Optional but helpful

### Health Vitals
- **Blood Pressure**: Format as 120/80
- **Heart Rate**: Normal range: 60-100 bpm
- **Temperature**: Normal: 36.5-37.5°C
- **O2 Saturation**: Normal: >95%

---

## 📊 Understanding Results

### Urgency Levels
- 🟢 **Low**: Mild symptoms, self-care OK
- 🟡 **Medium**: Professional consultation recommended
- 🔴 **High**: Urgent care needed
- 🔴 **Critical**: Emergency care needed

### Confidence Scores
- 0.75-1.0: High confidence
- 0.50-0.75: Moderate confidence
- <0.50: Low confidence (more data needed)

### Vital Assessment
- ✅ **Normal**: Within healthy range
- ⚠️ **Caution**: Slightly abnormal, monitor
- ❌ **Warning**: Significant deviation, seek advice

---

## 🚀 Next Steps

### Immediate (30 minutes)
- [ ] Run the application
- [ ] Register a test patient
- [ ] Try the consultation feature
- [ ] Test the vitals recording

### Short Term (1-2 hours)
- [ ] Review the code in `app/`
- [ ] Run tests: `pytest -v`
- [ ] Explore API at http://localhost:8000/docs
- [ ] Customize UI in `frontend/index.html`

### Medium Term (1-2 days)
- [ ] Set up database (SQLAlchemy + PostgreSQL)
- [ ] Add authentication (JWT)
- [ ] Integrate OpenAI API
- [ ] Deploy using Docker

### Long Term (1+ week)
- [ ] Build mobile app
- [ ] Add video consultation
- [ ] Implement payment processing
- [ ] Deploy to production

---

## 🔗 Useful Links

- **API Docs**: http://localhost:8000/docs (Swagger UI)
- **Alternative Docs**: http://localhost:8000/redoc
- **FastAPI Docs**: https://fastapi.tiangolo.com/
- **Pydantic**: https://docs.pydantic.dev/
- **Python Async**: https://docs.python.org/3/library/asyncio.html

---

## 💬 Getting Help

1. **Check Documentation**:
   - `README_FULL.md` - Full documentation
   - `GETTING_STARTED.md` - Setup & usage guide
   - `DEVELOPMENT.md` - Development guide
   - `REQUIREMENTS.md` - Technical requirements

2. **Debug Issues**:
   - Enable debug mode in `.env`
   - Run tests: `pytest -v`
   - Check terminal logs
   - Review error messages

3. **Modify Code**:
   - AI logic: `app/services/ai_assistant.py`
   - API endpoints: `app/routes/`
   - UI design: `frontend/index.html`
   - Settings: `config/settings.py`

---

## 📋 Checklist for First Run

- [ ] Virtual environment activated
- [ ] Dependencies installed: `pip install -r requirements.txt`
- [ ] Application running: `uvicorn app.main:app --reload --port 8000`
- [ ] Browser open: `http://localhost:8000`
- [ ] Patient registered successfully
- [ ] Consultation working
- [ ] Vitals recorded
- [ ] Chat responding

---

## 🎓 Learning Path

```
Week 1:
├── Day 1: Install & run the app
├── Day 2: Try all features via UI
├── Day 3: Explore API with Swagger
├── Day 4: Read DEVELOPMENT.md
└── Day 5: Review code structure

Week 2:
├── Day 1: Understand AI logic
├── Day 2: Customize diagnoses
├── Day 3: Modify UI
├── Day 4: Write custom tests
└── Day 5: Plan enhancements

Week 3+:
├── Set up database
├── Add authentication
├── Integrate OpenAI
├── Deploy to production
└── Build mobile app
```

---

## 📞 Support Command

Run this to verify installation:
```bash
python -c "import fastapi; import pydantic; print('✓ All dependencies OK')"
```

Run tests to verify setup:
```bash
pytest tests/ -v
```

---

**Version**: 1.0.0  
**Created**: January 19, 2024  
**Last Updated**: January 19, 2024

---

**Happy coding!** 🚀
