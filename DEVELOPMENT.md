# 🔧 Development Guide

## Setting Up Development Environment

### Prerequisites
- Python 3.11+
- VS Code or preferred IDE
- Git

### Initial Setup
```bash
# Clone repository (if applicable)
git clone <repo-url>
cd telemedicine-ai-assistance

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies including dev tools
pip install -r requirements.txt

# Setup pre-commit hooks (optional)
pip install pre-commit
pre-commit install
```

---

## Project Architecture

### Directory Structure
```
app/
├── main.py              - FastAPI application initialization
├── models/
│   └── schemas.py      - Pydantic validation models
├── routes/             - API endpoint implementations
├── services/           - Business logic and AI processing
└── utils.py            - Utility functions

config/
└── settings.py         - Configuration management

frontend/
└── index.html          - Web UI

tests/                  - Test suite
```

### Technology Stack
- **Framework**: FastAPI (async web framework)
- **Validation**: Pydantic (data validation)
- **Server**: Uvicorn (ASGI server)
- **Testing**: Pytest (testing framework)
- **Frontend**: Vanilla HTML/CSS/JS (no build required)

---

## Code Style & Standards

### Python Style Guide
- Follow PEP 8 conventions
- Use type hints for functions
- Maximum line length: 100 characters
- Use descriptive variable names

### Formatting
```bash
# Format code with black
black app/ tests/

# Sort imports
isort app/ tests/

# Check linting
flake8 app/ tests/

# Type checking
mypy app/
```

### Example Function
```python
from typing import Optional, List
from datetime import datetime

def analyze_patient_data(
    patient_id: str,
    symptoms: str,
    severity: str = "moderate"
) -> Optional[dict]:
    """
    Analyze patient data and return diagnosis.
    
    Args:
        patient_id: Unique patient identifier
        symptoms: Description of symptoms
        severity: Severity level (mild, moderate, severe)
    
    Returns:
        Dictionary containing analysis results or None if error
    """
    # Implementation
    return {}
```

---

## Adding New Features

### 1. Create New Route

**File**: `app/routes/new_feature_routes.py`
```python
from fastapi import APIRouter
from app.models.schemas import YourSchema

router = APIRouter()

@router.post("/new-endpoint")
async def new_endpoint(data: YourSchema):
    """Handle new endpoint."""
    return {"result": "success"}
```

### 2. Register Route in main.py
```python
from app.routes import new_feature_routes

app.include_router(
    new_feature_routes.router,
    prefix="/api/feature",
    tags=["Feature"]
)
```

### 3. Add Schema Validation

**File**: `app/models/schemas.py`
```python
class YourSchema(BaseModel):
    """Your data model."""
    field1: str = Field(..., min_length=1)
    field2: int = Field(..., ge=0)
    
    class Config:
        schema_extra = {
            "example": {
                "field1": "example",
                "field2": 42
            }
        }
```

### 4. Write Tests

**File**: `tests/test_new_feature.py`
```python
import pytest

class TestNewFeature:
    """Test cases for new feature."""
    
    def test_new_endpoint(self, client):
        """Test new endpoint."""
        response = client.post("/api/feature/new-endpoint", json={
            "field1": "test",
            "field2": 10
        })
        assert response.status_code == 200
```

---

## Database Integration (Future)

### SQLAlchemy Setup Example
```python
# config/database.py
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

DATABASE_URL = "sqlite:///./telemedicine.db"
engine = create_engine(DATABASE_URL)
SessionLocal = sessionmaker(bind=engine)

# Usage in routes
from config.database import SessionLocal

@router.get("/patients/{patient_id}")
def get_patient(patient_id: str, db: Session = Depends(get_db)):
    return db.query(Patient).filter(Patient.id == patient_id).first()
```

---

## AI/ML Integration

### OpenAI Integration Example
```python
import openai

async def get_ai_diagnosis(symptoms: str) -> str:
    """Get diagnosis from OpenAI."""
    openai.api_key = os.getenv("OPENAI_API_KEY")
    
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=[
            {"role": "system", "content": "You are a medical assistant."},
            {"role": "user", "content": f"Analyze these symptoms: {symptoms}"}
        ]
    )
    
    return response.choices[0].message.content
```

---

## Logging & Debugging

### Setup Logging
```python
import logging

logger = logging.getLogger(__name__)
logger.info("Information message")
logger.warning("Warning message")
logger.error("Error message")
logger.debug("Debug message")
```

### Debug Mode
```python
# In .env
DEBUG=True
LOG_LEVEL=DEBUG

# Enable debug in FastAPI
app = FastAPI(debug=True)
```

---

## Common Issues & Solutions

### Issue: Import Errors
```bash
# Add to Python path
export PYTHONPATH="${PYTHONPATH}:$(pwd)"
```

### Issue: Async/Await Confusion
```python
# Wrong - blocking call in async function
async def endpoint():
    result = some_sync_function()  # ❌

# Right - use await for async functions
async def endpoint():
    result = await some_async_function()  # ✅
```

### Issue: CORS Errors
```python
# Already configured in main.py, but can customize:
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## Performance Optimization

### Tips
1. Use async/await for I/O operations
2. Implement database connection pooling
3. Cache frequently accessed data
4. Use pagination for large datasets
5. Monitor and log slow queries

### Example: Caching
```python
from functools import lru_cache

@lru_cache(maxsize=128)
def get_diagnosis_recommendations(condition: str) -> list:
    """Cached recommendations retrieval."""
    # Implementation
    return []
```

---

## Documentation

### Docstring Format
```python
def function_name(param1: str, param2: int) -> str:
    """
    Brief description of function.
    
    Longer description if needed, explaining
    the purpose and behavior.
    
    Args:
        param1: Description of parameter
        param2: Description of parameter
    
    Returns:
        Description of return value
    
    Raises:
        ValueError: When invalid input provided
    """
    pass
```

### API Documentation
- FastAPI auto-generates docs at `/docs` (Swagger UI)
- Also available at `/redoc` (ReDoc)
- Update docstrings to improve documentation

---

## Deployment Checklist

- [ ] All tests passing
- [ ] Code formatted and linted
- [ ] No hardcoded secrets
- [ ] Environment variables documented
- [ ] Logging configured
- [ ] Error handling implemented
- [ ] API documentation complete
- [ ] Database migrations ready
- [ ] Dockerfile tested
- [ ] Performance verified

---

**Happy coding!** 💻
