# Getting Started:

## 1. Installing Python:
Ensure that you have Python 3.12 installed on your system by running the following command:
```bash
python3 --version
```
If Python is not installed, or you need a different version, follow the installation instructions for
your operating system from the official Python documentation: https://www.python.org/downloads/.

## 2. Project Setup:
You'll need to clone the repository containing the project. Open your terminal and execute the following command:
```bash 
git clone https://github.com/CApy-RPI/mvp
``` 
## 3. Managing Dependencies

### 3.1 Dependency Management

- Use a virtual environment to manage dependencies:

```bash
python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```

### 3.2 Installing Requirements

- Use `requirements.txt` for production dependencies and `requirements_dev.txt` for development dependencies:

```bash
# Install production dependencies
pip install -r requirements.txt

# Install development dependencies
pip install -r requirements_dev.txt
```

### 3.3 requirements.txt vs requirements_dev.txt

- `requirements.txt`: Contains the dependencies required for the application to run in production.
- `requirements_dev.txt`: Contains additional dependencies required for development, such as testing and linting tools.

Example `requirements.txt`:

```plaintext
discord.py
pymongo
```

Example `requirements_dev.txt`:

```plaintext
pytest
flake8
black
mypy
```