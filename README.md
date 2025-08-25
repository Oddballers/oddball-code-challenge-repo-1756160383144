# oddball-code-challenge-repo-1756160383144

# Coding Challenge

## Problem Description
Welcome to the coding challenge for the DevOps Engineer position at Oddball, [Your Name]! This challenge will test your skills in creating and maintaining CI/CD pipelines, using infrastructure as code (IaC) tools like Terraform, and writing automation scripts. Your task is to identify and fix issues in the provided starter code files and enhance the CI/CD process for a simple application.

## Requirements
1. Analyze and debug the provided starter code files.
2. Implement a CI/CD pipeline using GitHub Actions that will:
   - Build a Docker image.
   - Deploy the application to an AWS ECS service.
   - Run tests in a staging environment before promoting to production.
3. Create a Terraform script to provision the necessary AWS resources (ECS, RDS, etc.) for the application.
4. Document your changes and the CI/CD process in a `README.md` file.

## Technical Specifications
- **Starter Code Files**: You will find three starter files in a folder named `starter-code/`:
  - `Dockerfile`
  - `app.py`
  - `github-actions.yml`

- **Technologies**:
  - GitHub Actions for CI/CD
  - Docker for containerization
  - Terraform for infrastructure provisioning
  - Python for the application code

- **Environment**: You should use AWS for deploying the application. Ensure that you have the necessary credentials and permissions to create resources.

## Evaluation Criteria
- **Code Quality**: Cleanliness, readability, and structure of the code.
- **Functionality**: The CI/CD pipeline must work as intended without errors.
- **Documentation**: Clarity and completeness of the README file detailing the CI/CD process and how to run the application.
- **Debugging Skills**: Ability to find and fix bugs in the starter code files.

## Submission Instructions
1. Fork the repository containing the starter code.
2. Make your changes and ensure everything works as expected.
3. Push your changes to your forked repository.
4. Submit a pull request to the original repository with a description of your changes, including any challenges you faced and how you overcame them.

---

### Starter Code Files

**1. `Dockerfile`**
```dockerfile
FROM python:3.8-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

**2. `app.py`**
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello, World!'

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=5000)
```

**3. `github-actions.yml`**
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1

    - name: Build Docker image
      run: docker build -t myapp .

    - name: Run Tests
      run: |
        docker run myapp pytest tests/
```

---
Good luck, [Your Name]! We look forward to seeing your approach to this challenge.