# GitHub Actions CI Demo

## Project Overview
This project demonstrates how to implement Continuous Integration (CI) using GitHub Actions and Python.

## Workflows and Tasks

### Task 1 – Python Application
Created a simple Python application with an `add()` function that receives two numbers and returns their sum.

### Task 2 – Automated Testing
Configured GitHub Actions to automatically execute Python tests whenever code is pushed to the repository or a pull request is created.

### Task 3 – CI Workflow
Created a YAML workflow file under `.github/workflows/` to automate the CI process.

### Task 4 – Matrix Builds
Updated the GitHub Actions workflow to test the application using multiple Python versions:

- Python 3.7
- Python 3.8
- Python 3.9
- Python 3.10

The matrix strategy allows all Python versions to be tested automatically.

## Repository Structure

```text
ci-github-actions-demo/
│
├── .github/
│   └── workflows/
│       └── python-app.yml
│
├── app.py
├── test_app.py
└── README.md
```

## How to Run Locally

1. Clone the repository.
2. Install Python.
3. Run the application:

```bash
python3 app.py
```

4. Run the tests:

```bash
python3 -m unittest
```

## Expected Result

GitHub Actions automatically runs the tests for each configured Python version and displays the execution results in the Actions tab.

## Technologies Used

- Python
- Git and GitHub
- GitHub Actions
- YAML
- Continuous Integration (CI)
