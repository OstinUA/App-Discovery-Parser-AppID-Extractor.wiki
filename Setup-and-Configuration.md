## Prerequisites

This project requires:

*   **Python 3.9+**
*   **pip** (Python package installer, usually included with Python)
*   **Git** (for cloning the repository)

## Installation Steps

Follow these steps to get the App Discovery Parser running locally:

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/app-discovery-parser-appid-extractor.git
    cd app-discovery-parser-appid-extractor
    ```
    (Replace `your-username` with the actual repository owner if not forking)

2.  **Create a Virtual Environment:**
    It's recommended to use a virtual environment to manage dependencies.
    ```bash
    python -m venv .venv
    source .venv/bin/activate
    ```
    *On Windows PowerShell:*
    ```powershell
    .venv\Scripts\Activate.ps1
    ```

3.  **Install Dependencies:**
    Install all required Python packages using pip:
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the Application:**
    Start the Streamlit application:
    ```bash
    streamlit run app.py
    ```
    This will open the application in your default web browser.

## Environment Variables and Secrets

This application **does not utilize any environment variables or secrets** for its operation. All configurations, such as localization strings, are handled directly within the `translations.py` file. The `requests` HTTP client uses a hardcoded `User-Agent` and `timeout` which are not externalized.