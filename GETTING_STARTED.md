# Getting Started with FastAPI ML Complete Course

Welcome! This guide will help you get up and running with the FastAPI ML Complete Course in just a few minutes.

## Prerequisites

- **Python 3.9+** installed on your system
- **pip** (Python package manager)
- **Git** (for cloning the repository)
- **GitHub CLI** (optional, for managing repositories)

## Step 1: Clone the Repository

```bash
git clone https://github.com/mokshagnachintha/fastapi-ml-complete-course.git
cd fastapi-ml-complete-course
```

## Step 2: Create a Virtual Environment

It's best practice to use a virtual environment to isolate project dependencies.

**On Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**On macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

## Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

## Step 4: Explore the Course Structure

The course is organized into 9 modules:

```
1. Introduction to APIs/
   └─ Basics of REST APIs and HTTP

2. Introduction to FastAPI/
   └─ FastAPI fundamentals and setup

3. Building APIs/
   └─ Creating routes, models, and validations

4. Database Integration/
   └─ SQLAlchemy, ORM, CRUD operations

5. Machine Learning Integration/
   └─ Loading and serving ML models

6. Advanced FastAPI Concepts/
   └─ JWT auth, middleware, dependency injection

7. Testing & Debugging/
   └─ Unit tests, integration tests, pytest

8. Performance Optimization and Monitoring/
   └─ Redis caching, Prometheus, Grafana

9. Capstone Project/
   └─ Complete production-ready application
```

## Step 5: Run Your First API

Start with the basics in Module 2:

```bash
cd "2. Introduction to FastAPI"
uvicorn main:app --reload
```

Then visit: **http://localhost:8000/docs** to see the interactive Swagger documentation.

## Step 6: Run Examples

Each module contains working examples. Navigate to a module and run:

```bash
# Example: Run the basic API
cd "3. Building APIs"
uvicorn basic-app:app --reload

# Or run an async demo
python async-demo.py
```

## Step 7: Database Setup (Optional)

For database examples, the course uses SQLite which requires no setup:

```bash
cd "4. Database Integration/crud-app"
uvicorn main:app --reload
```

## Step 8: Machine Learning Models

The course includes pre-trained ML models:

```bash
cd "5. Machine Learning Integration/ml-model"
uvicorn main:app --reload

# Test predictions
curl -X POST "http://localhost:8000/prediction" \
  -H "Content-Type: application/json" \
  -d '{"feature1": 100, "feature2": 50}'
```

## Step 9: Run Tests

Execute the comprehensive test suite:

```bash
# Unit tests
pytest "7. Testing & Debugging/unit-testing/tests/" -v

# Integration tests
pytest "7. Testing & Debugging/integration-testing/tests/" -v

# E2E tests
pytest "7. Testing & Debugging/e2e-testing/tests/" -v
```

## Step 10: Capstone Project

The capstone demonstrates a production-ready API with all best practices:

```bash
cd "9. Capstone Project"
# Follow module-specific instructions
```

## Key Commands

| Task | Command |
|------|---------|
| Run an API | `uvicorn module_name:app --reload` |
| Run tests | `pytest . -v` |
| Check coverage | `pytest . --cov=app` |
| Profile code | `python -m cProfile -s cumtime script.py` |
| Lint code | `pylint --disable=all --enable=E .` |

## Common Issues

### Issue: Module not found
**Solution:** Ensure you're in the correct directory and your virtual environment is activated.

### Issue: Port 8000 already in use
**Solution:** Use a different port:
```bash
uvicorn main:app --reload --port 8001
```

### Issue: Database connection errors
**Solution:** Ensure SQLite is available and database migrations have run.

## Next Steps

1. **Explore the modules** in order from 1 to 9
2. **Read the comments** in each Python file for detailed explanations
3. **Modify examples** and experiment with the code
4. **Check the main README.md** for module-specific details
5. **Review the tests** to understand best practices
6. **Work on the Capstone** as your final project

## Learning Resources

- **FastAPI Documentation**: https://fastapi.tiangolo.com/
- **Pydantic Documentation**: https://docs.pydantic.dev/
- **SQLAlchemy Documentation**: https://docs.sqlalchemy.org/
- **pytest Documentation**: https://docs.pytest.org/

## Need Help?

- Check the README.md for module descriptions
- Review examples in each module
- Check test files for usage patterns
- Read docstrings in Python modules

## Quick API Test

Once you have an API running, test it with:

```bash
# Health check
curl http://localhost:8000/

# View API documentation
# Open browser to: http://localhost:8000/docs

# View ReDoc documentation
# Open browser to: http://localhost:8000/redoc
```

Happy learning! 🚀
