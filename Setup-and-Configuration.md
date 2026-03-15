## Prerequisites

### Essential
To run this application, ensure you have the following installed:

*   **Python**: Version 3.9 or newer.
*   **pip**: Python's package installer, typically included with Python installations.
*   **git**: For cloning the repository.

### Optional (for Local Development)
For local development, testing, and code quality checks, consider installing:

*   `pytest`
*   `black`
*   `flake8`
*   `ruff`

## Installation

### 1. Clone the Repository
First, clone the project from its GitHub repository:

```bash
git clone https://github.com/<your-user>/app-discovery-parser-appid-extractor.git
cd app-discovery-parser-appid-extractor
```

### 2. Set Up Virtual Environment
Create and activate a Python virtual environment to manage dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
# On Windows PowerShell:
# .venv\Scripts\Activate.ps1
```

### 3. Install Dependencies
Install all required Python packages from `requirements.txt`:

```bash
pip install -r requirements.txt
```

### 4. Run the Application
Start the Streamlit application:

```bash
streamlit run app.py
```
This will open the application in your default web browser.

## Configuration

### Environment Variables
The current version of this application **does not utilize any environment variables or external secrets** for its core operation. All configuration, including localization data (from `translations.py`), is handled directly within the codebase.

### Secrets
No external secrets (e.g., API keys, database credentials) are required or used by the application. The HTTP requests made for URL parsing in `app.py` use a hardcoded `User-Agent` string (`"Mozilla/5.0"`) and a fixed `timeout` of 10 seconds. These values are currently embedded in the `app.py` file and are not configurable via external means.