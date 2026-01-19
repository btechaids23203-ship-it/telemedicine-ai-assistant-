# 🏥 Telemedicine AI Assistant

A modern, AI-powered telemedicine platform that provides intelligent health consultation, symptom analysis, and 24/7 patient support.

## ✨ Features

- **🤖 AI-Powered Diagnosis**: Analyzes symptoms and suggests possible conditions with confidence scores
- **👤 Patient Management**: Register and manage patient profiles with medical history
- **🩺 Health Monitoring**: Track vital signs including blood pressure, heart rate, temperature, and oxygen saturation
- **💬 Chat Interface**: Multi-turn conversation with AI health assistant
- **📊 Consultation History**: Complete record of all consultations and diagnoses
- **⚠️ Urgency Assessment**: Intelligent triage system categorizes health issues by urgency level
- **📱 Responsive UI**: Beautiful, intuitive web interface for desktop and mobile
- **🔒 Secure**: Built with privacy-first architecture considerations

## 🚀 Quick Start

### Prerequisites
- Python 3.11+
- pip or conda
- Git (optional)

### Installation

1. **Navigate to the project**
```bash
cd "telimedicine ai assistance"
```

2. **Create a virtual environment**
```bash
# On Windows
python -m venv .venv
.venv\Scripts\activate

# On macOS/Linux
python -m venv .venv
source .venv/bin/activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Set up environment variables**
```bash
cp .env.example .env
# Edit .env with your configuration if needed
```

5. **Run the application**
```bash
uvicorn app.main:app --reload --port 8000
```

6. **Access the UI**
Open your browser and navigate to:
```
http://localhost:8000
```

## 📁 Project Structure

```
telemedicine-ai-assistance/
├── app/                          # Main application
│   ├── __init__.py
│   ├── main.py                   # FastAPI application entry point
│   ├── models/
│   │   ├── __init__.py
│   │   └── schemas.py            # Pydantic models for validation
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── ai_routes.py          # AI consultation endpoints
│   │   ├── patient_routes.py     # Patient management endpoints
│   │   ├── consultation_routes.py # Consultation history endpoints
│   │   └── health_routes.py      # Health monitoring endpoints
│   └── services/
│       ├── __init__.py
│       ├── ai_assistant.py       # AI/NLP logic for diagnosis
│       └── patient_service.py    # Patient data management
├── frontend/
│   └── index.html                # Interactive web interface
├── config/
│   ├── __init__.py
│   └── settings.py               # Application configuration
├── tests/                        # Unit and integration tests
├── Dockerfile                    # Docker containerization
├── requirements.txt              # Python dependencies
├── .env.example                  # Environment variables template
└── README.md                     # This file
```

## 📚 API Documentation

### Patient Management

#### Register a Patient
```bash
POST /api/patients/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "age": 35,
  "gender": "Male",
  "medical_history": "Hypertension, Diabetes Type 2",
  "allergies": ["Penicillin", "Shellfish"]
}
```

#### Get Patient Details
```bash
GET /api/patients/patients/{patient_id}
```

### Health Consultation

#### Create Consultation & Get AI Diagnosis
```bash
POST /api/ai/consult
Content-Type: application/json

{
  "patient_id": "PAT_a1b2c3d4",
  "symptoms": "Persistent headache with nausea and fever for 3 days",
  "severity": "moderate",
  "duration": "3 days",
  "health_vitals": {
    "blood_pressure": "120/80",
    "heart_rate": 85,
    "temperature": 38.5,
    "oxygen_saturation": 98
  }
}
```

### Health Monitoring

#### Record Vital Signs
```bash
POST /api/health/record/{patient_id}
Content-Type: application/json

{
  "blood_pressure": "120/80",
  "heart_rate": 85,
  "temperature": 37.2,
  "oxygen_saturation": 98
}
```

### AI Chat

#### Send Message to AI Assistant
```bash
POST /api/ai/chat?patient_id={patient_id}&message={message}
```

## 🔧 Configuration

Edit `.env` to customize:

```env
# App Configuration
DEBUG=True
APP_NAME="Telemedicine AI Assistant"
PORT=8000

# Optional: OpenAI Integration
OPENAI_API_KEY="your-key-here"
OPENAI_MODEL="gpt-3.5-turbo"
```

## 🐳 Docker Deployment

### Build Docker Image
```bash
docker build -t telemedicine-ai:latest .
```

### Run Docker Container
```bash
docker run -p 8000:8000 telemedicine-ai:latest
```

## 🚦 Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=app tests/

# Run specific test file
pytest tests/test_ai_assistant.py -v
```

## 📊 Diagnosis System

The AI assistant evaluates symptoms using:
- **Symptom-to-condition mapping** - Matches user symptoms to medical conditions
- **Confidence scoring** - Provides confidence percentages for diagnoses
- **ICD-10 classification** - Includes standard medical coding
- **Urgency triage** - Categorizes cases as low, medium, high, or critical
- **Personalized recommendations** - Tailors advice based on diagnoses

## ⚠️ Disclaimer

**This application is for informational and educational purposes only.** It is NOT a substitute for professional medical advice. Always consult with qualified healthcare professionals for:
- Diagnosis of medical conditions
- Treatment planning
- Emergency situations

## 🛡️ Security & Privacy

- No patient data is stored on external servers (by default)
- Suitable for compliance with HIPAA and GDPR with proper database setup
- Input validation on all API endpoints
- CORS protection enabled

## 🚀 Future Enhancements

- [ ] Integration with real medical databases
- [ ] Multi-language support
- [ ] Video consultation capabilities
- [ ] Prescription management
- [ ] Machine learning model training
- [ ] Mobile app (iOS/Android)
- [ ] Email/SMS notifications
- [ ] Payment processing

## 🤝 Contributing

Contributions are welcome! Please fork the repository and submit pull requests.

## 📝 License

This project is licensed under the MIT License.

## 📞 Support

For issues, questions, or suggestions, please open an issue on GitHub.

---

**Version:** 1.0.0  
**Last Updated:** January 19, 2024  
**Status:** Active Development ✅
