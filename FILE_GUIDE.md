# 🗂️ Directory Structure & File Guide

## Root Directory (`/`)

### 📄 Documentation Files (Read These First!)
- **INDEX.md** - Navigation guide (START HERE) ⭐
- **QUICK_REFERENCE.md** - 1-page quick start
- **README.md** - Original overview
- **README_FULL.md** - Complete documentation
- **GETTING_STARTED.md** - Step-by-step setup guide
- **DEVELOPMENT.md** - Developer guide
- **REQUIREMENTS.md** - Technical specifications
- **PROJECT_SUMMARY.md** - Inventory of what was built

### 🔧 Configuration & Setup
- **requirements.txt** - Python dependencies (31 packages)
- **.env.example** - Environment variables template
- **.gitignore** - Git ignore rules
- **Dockerfile** - Docker container setup

---

## `app/` Directory - Main Application

### **app/main.py** (FastAPI Setup)
```python
# What it does:
- Creates FastAPI application
- Configures CORS middleware
- Registers all API routes
- Serves static files
- Provides health check endpoint

# How to use:
- Modify to add/remove routes
- Adjust CORS settings if needed
- Configure middleware here
```

**Key Components:**
- FastAPI app initialization
- Route registration
- Error handling
- Health check

### **app/__init__.py**
- Package initialization file
- Version definition

### **app/utils.py** (Utility Functions)
```python
# Utility functions:
- Email validation
- Input sanitization
- ID generation
- Blood pressure parsing
- Health vitals summarization

# How to use:
from app.utils import generate_id, parse_blood_pressure
```

---

## `app/models/` Directory - Data Validation

### **app/models/schemas.py** (7 Pydantic Models)

#### 1. PatientCreate
```python
# Fields:
- name: str
- email: EmailStr
- age: int
- gender: str
- medical_history: Optional[str]
- allergies: Optional[List[str]]
```

#### 2. PatientResponse
Extends PatientCreate with:
- patient_id: str
- created_at: datetime
- updated_at: datetime

#### 3. HealthRecord
```python
# Vital measurements:
- blood_pressure: "120/80" format
- heart_rate: bpm
- temperature: °C
- blood_sugar: mg/dL
- weight: kg
- oxygen_saturation: %
```

#### 4. ConsultationRequest
```python
# Fields:
- patient_id: str
- symptoms: str
- duration: Optional[str]
- severity: "mild|moderate|severe"
- health_vitals: Optional[HealthRecord]
- previous_diagnoses: Optional[List[str]]
```

#### 5. Diagnosis
```python
# Fields:
- condition: str
- confidence: float (0-1)
- icd_code: Optional[str]
```

#### 6. AIResponse
```python
# Fields:
- consultation_id: str
- analysis: str
- possible_diagnoses: List[Diagnosis]
- recommendations: List[str]
- urgency_level: "low|medium|high|critical"
- follow_up_required: bool
- disclaimer: str
```

#### 7. MessageRequest & MessageResponse
Chat-related models for conversation

---

## `app/routes/` Directory - API Endpoints

### **app/routes/ai_routes.py** (AI & Chat Endpoints)
```
Endpoints:
POST   /api/ai/consult                  - Create consultation
GET    /api/consultations/{patient_id} - Get patient's consultations
POST   /api/ai/chat                     - Chat with AI

Key Functions:
- create_consultation()    - Process symptoms and return diagnosis
- get_patient_consultations() - Retrieve consultation history
- chat_message()          - Handle chat messages
```

### **app/routes/patient_routes.py** (Patient Management)
```
Endpoints:
POST   /api/patients/register           - Register new patient
GET    /api/patients/patients/{id}     - Get patient details
GET    /api/patients/patients          - List all patients
PUT    /api/patients/patients/{id}     - Update patient

Key Functions:
- register_patient()      - Create new patient
- get_patient()          - Retrieve patient info
- list_patients()        - Get all patients
- update_patient()       - Update patient record
```

### **app/routes/health_routes.py** (Health Monitoring)
```
Endpoints:
POST   /api/health/record/{patient_id} - Record vital signs
GET    /api/health/vitals/{patient_id} - Get vitals history

Key Functions:
- record_vitals()        - Store health measurements
- get_patient_vitals()   - Retrieve vital history
- _assess_vitals()       - Evaluate vital measurements

Assessment Levels:
- normal:  "✓ Normal"
- caution: "⚠ Monitor"
- warning: "✗ Seek advice"
```

### **app/routes/consultation_routes.py** (Consultation History)
```
Endpoints:
GET    /api/consultations/{id}              - Get consultation details
GET    /api/consultations/patient/{id}     - Get patient's consultations
DELETE /api/consultations/{id}             - Delete consultation

Note: Currently placeholder endpoints
(Integration with database would enable full functionality)
```

### **app/routes/__init__.py**
- Exports all route modules

---

## `app/services/` Directory - Business Logic

### **app/services/ai_assistant.py** (AI Engine)

#### Class: AIAssistant

**SYMPTOM_MAPPING** (Dictionary)
```python
# Maps symptoms to conditions
{
    "headache": ["Migraine", "Tension Headache", "Viral Infection"],
    "fever": ["Influenza", "Common Cold", "Bacterial Infection"],
    "cough": ["Common Cold", "Influenza", "Bronchitis"],
    # ... more conditions
}
```

**Key Methods:**

1. **analyze_symptoms(symptoms, severity)**
   - Returns: (List[Diagnosis], analysis_text)
   - Matches symptoms to conditions
   - Calculates confidence scores

2. **get_recommendations(diagnoses)**
   - Returns: List[str] of recommendations
   - Tailored to identified conditions

3. **assess_urgency(symptoms, severity, vitals)**
   - Returns: "low|medium|high|critical"
   - Evaluates emergency need

4. **process_consultation(request)**
   - Async method
   - Orchestrates complete diagnosis
   - Returns: AIResponse

5. **_get_icd_code(condition)**
   - Maps condition to ICD-10 code
   - Supports 14+ conditions

#### Class: ConversationManager
```python
# Methods:
- create_conversation(patient_id) → conversation_id
- add_message(conversation_id, role, content)
- get_conversation(conversation_id) → List[Dict]

# Global instance:
conversation_manager = ConversationManager()
```

### **app/services/patient_service.py** (Patient Management)

#### Class: PatientService

```python
# Methods:
- create_patient(...) → patient_id
- get_patient(patient_id) → Dict
- update_patient(patient_id, **kwargs) → bool
- get_all_patients() → List[Dict]
- add_consultation(patient_id, consultation_id)

# Storage:
- In-memory dictionary (replace with DB in production)
- patients: Dict[str, Dict]

# Global instance:
patient_service = PatientService()
```

### **app/services/__init__.py**
- Exports all services and global instances

---

## `config/` Directory - Configuration

### **config/settings.py** (Application Settings)

```python
class Settings(BaseSettings):
    # App Configuration
    APP_NAME: str = "Telemedicine AI Assistant"
    DEBUG: bool = True
    
    # Server
    HOST: str = "0.0.0.0"
    PORT: int = 8000
    
    # Database
    DATABASE_URL: str = "sqlite:///telemedicine.db"
    
    # OpenAI (optional)
    OPENAI_API_KEY: str = ""
    OPENAI_MODEL: str = "gpt-3.5-turbo"
    
    # Security
    SECRET_KEY: str = "change-in-production"
    ALGORITHM: str = "HS256"
    
    # Logging
    LOG_LEVEL: str = "INFO"
```

**How to Use:**
```python
from config.settings import get_settings
settings = get_settings()
print(settings.PORT)  # 8000
```

### **config/__init__.py**
- Exports Settings and get_settings()

---

## `frontend/` Directory - Web UI

### **frontend/index.html** (1000+ Lines)

#### Sections:
1. **Header**
   - App title and description
   - Gradient background

2. **Patient Registration Form**
   - Name, email, age, gender
   - Medical history, allergies
   - JavaScript handling

3. **Health Vitals Form**
   - Blood pressure, heart rate
   - Temperature, O2 saturation
   - Real-time assessment

4. **Medical Consultation Form**
   - Symptom description
   - Severity selector
   - AI diagnosis display
   - Recommendations list

5. **AI Chat Interface**
   - Chat box with message history
   - Message input
   - Real-time responses

#### Features:
- Responsive design (mobile-friendly)
- Form validation
- API integration (fetch)
- Real-time updates
- Error/success messaging
- Beautiful UI with gradients

#### Key Functions:
```javascript
// Form handlers
document.getElementById('registerForm').addEventListener('submit', ...)
document.getElementById('consultationForm').addEventListener('submit', ...)
document.getElementById('vitalsForm').addEventListener('submit', ...)
document.getElementById('chatForm').addEventListener('submit', ...)

// Helper functions
displayResults()
escapeHtml()
```

---

## `tests/` Directory - Test Suite

### **tests/conftest.py** (Test Configuration)

```python
# Fixtures:
- client: TestClient
- sample_patient_data: dict
- sample_consultation_data: dict

# Usage:
def test_something(client, sample_patient_data):
    response = client.post("/api/patients/register", json=sample_patient_data)
```

### **tests/test_ai_assistant.py** (AI Service Tests)

```python
TestAIAssistant class:
- test_analyze_symptoms_headache()
- test_analyze_symptoms_fever()
- test_get_recommendations()
- test_assess_urgency_critical()
- test_assess_urgency_mild()
- test_process_consultation()
```

**Run:** `pytest tests/test_ai_assistant.py -v`

### **tests/test_routes.py** (API Tests)

```python
TestPatientRoutes:
- test_register_patient()
- test_get_patient()

TestConsultationRoutes:
- test_create_consultation()

TestHealthRoutes:
- test_record_vitals()

TestHealthCheckEndpoint:
- test_health_check()
```

**Run:** `pytest tests/test_routes.py -v`

### **tests/__init__.py**
- Test package initialization

---

## File Relationships Map

```
app/main.py
├── imports from app/routes/*
├── imports from config/settings.py
└── serves frontend/index.html

app/routes/*_routes.py
├── use app/models/schemas.py (validation)
└── use app/services/*_service.py (logic)

app/services/ai_assistant.py
├── uses app/models/schemas.py (Diagnosis, AIResponse)
└── contains SYMPTOM_MAPPING, RECOMMENDATIONS

app/services/patient_service.py
├── uses app/models/schemas.py
└── manages in-memory patient storage

frontend/index.html
└── makes API calls to app/routes/*_routes.py

config/settings.py
└── loaded by app/main.py and tests

tests/*.py
├── use app.main:app
├── use fixtures from conftest.py
└── test all routes and services
```

---

## Quick Navigation Table

| I Want To... | Look At File/Folder | Specific File |
|---|---|---|
| Understand the app | app/ | main.py |
| Add new endpoint | app/routes/ | *_routes.py |
| Change AI logic | app/services/ | ai_assistant.py |
| Modify data models | app/models/ | schemas.py |
| Update UI | frontend/ | index.html |
| Configure app | config/ | settings.py |
| Write tests | tests/ | test_*.py |
| Setup environment | / | .env.example |
| Deploy to Docker | / | Dockerfile |

---

## File Usage Pattern

```
User Request
    ↓
frontend/index.html (JavaScript)
    ↓
POST to app/routes/*_routes.py
    ↓
Uses app/models/schemas.py (validation)
    ↓
Calls app/services/*_service.py (business logic)
    ↓
Returns data to frontend
    ↓
Display results in HTML
```

---

## How Files Work Together

### Example: Patient Registration
```
1. User fills form in frontend/index.html
2. JavaScript sends POST to /api/patients/register
3. Handled by patient_routes.py
4. Validates with PatientCreate schema
5. Calls patient_service.create_patient()
6. Returns PatientResponse
7. Frontend displays patient ID
```

### Example: AI Consultation
```
1. User enters symptoms in frontend/index.html
2. JavaScript sends POST to /api/ai/consult
3. Handled by ai_routes.py
4. Validates with ConsultationRequest schema
5. Calls AIAssistant.process_consultation()
6. Returns AIResponse with diagnosis
7. Frontend displays results
```

---

**Last Updated**: January 19, 2024  
**Version**: 1.0.0
