# 🚀 Getting Started Guide

## Installation Steps

### Step 1: Environment Setup
```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS/Linux
python -m venv .venv
source .venv/bin/activate
```

### Step 2: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 3: Run the Application
```bash
uvicorn app.main:app --reload --port 8000
```

### Step 4: Access the Application
Open your browser and go to: **http://localhost:8000**

---

## Usage Guide

### 1. Register a Patient
1. Fill in the "Patient Registration" form with:
   - Full Name
   - Email Address
   - Age
   - Gender
   - Medical History (optional)
   - Allergies (optional)
2. Click "Register Patient"
3. Copy the generated Patient ID (e.g., `PAT_a1b2c3d4`)

### 2. Record Health Vitals
1. Paste your Patient ID in the "Health Vitals" section
2. Enter vital measurements:
   - Blood Pressure (format: 120/80)
   - Heart Rate (bpm)
   - Temperature (°C)
   - Oxygen Saturation (%)
3. Click "Record Vitals"
4. Review the assessment

### 3. Get Medical Consultation
1. Paste your Patient ID in the "Medical Consultation" section
2. Describe your symptoms in detail (e.g., "Headache with fever for 3 days")
3. Select severity level (mild, moderate, severe)
4. Add duration if applicable
5. Click "Get AI Diagnosis"
6. Review the AI analysis, possible diagnoses, and recommendations

### 4. Chat with AI Assistant
1. Paste your Patient ID in the "AI Chat" section
2. Ask health-related questions
3. Get instant responses from the AI assistant

---

## Key Features Explained

### AI Diagnosis System
The system analyzes symptoms and provides:
- **Possible Diagnoses** with confidence percentages
- **Medical Recommendations** specific to identified conditions
- **Urgency Level** assessment (low, medium, high, critical)
- **ICD-10 Codes** for medical coding compatibility

### Health Vitals Assessment
Your recorded vitals are automatically assessed as:
- ✅ **Normal** - Within healthy range
- ⚠️ **Caution** - Slightly abnormal, monitor
- ❌ **Warning** - Significant deviation, seek advice

### Urgency Triage
The system categorizes consultation urgency:
- **Low**: Minor symptoms, self-care sufficient
- **Medium**: Moderate symptoms, professional consultation recommended
- **High**: Significant symptoms, urgent care needed
- **Critical**: Severe symptoms, emergency care needed

---

## API Endpoints Quick Reference

### Patients
```
POST   /api/patients/register          - Register new patient
GET    /api/patients/patients/{id}    - Get patient details
GET    /api/patients/patients         - List all patients
```

### Consultations
```
POST   /api/ai/consult                - Create consultation
GET    /api/consultations/{id}        - Get consultation details
GET    /api/consultations/patient/{id} - Get patient's consultations
```

### Health
```
POST   /api/health/record/{id}        - Record vital signs
GET    /api/health/vitals/{id}        - Get patient vitals
```

### Chat
```
POST   /api/ai/chat                   - Send message to AI
```

---

## Troubleshooting

### Issue: Port 8000 already in use
**Solution:** Use a different port
```bash
uvicorn app.main:app --reload --port 8080
```

### Issue: Module not found errors
**Solution:** Ensure virtual environment is activated and dependencies are installed
```bash
pip install -r requirements.txt
```

### Issue: Email validation error
**Solution:** Ensure you enter a valid email format (user@domain.com)

### Issue: Patient ID not found
**Solution:** Make sure you copy the full Patient ID from registration (PAT_xxxxxxxx)

---

## Advanced Configuration

### Enable Debug Mode
Edit `.env` file:
```env
DEBUG=True
LOG_LEVEL=DEBUG
```

### Change API Port
```env
PORT=9000
```

### Add OpenAI Integration (Optional)
1. Get API key from https://openai.com
2. Set in `.env`:
```env
OPENAI_API_KEY=your-key-here
OPENAI_MODEL=gpt-3.5-turbo
```

---

## Testing

Run tests with pytest:
```bash
# All tests
pytest

# Specific test file
pytest tests/test_ai_assistant.py -v

# With coverage
pytest --cov=app
```

---

## Performance Tips

1. **Use appropriate severity levels** to help AI triage correctly
2. **Provide detailed symptom descriptions** for better diagnosis
3. **Update vitals regularly** for better health monitoring
4. **Keep conversation focused** for better chat responses

---

## Support

For issues or questions:
1. Check the troubleshooting section above
2. Review API documentation in README_FULL.md
3. Check application logs for error messages
4. Ensure all dependencies are properly installed

---

**Happy telemedicine consulting!** 🏥
