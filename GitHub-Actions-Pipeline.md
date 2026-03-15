## GitHub Actions Pipeline Overview

The CI/CD pipeline for the App Discovery Parser automates critical development workflows, ensuring code quality and streamlined deployment. It focuses on validating Python code and dependencies, then conditionally deploying the Streamlit application.

### Triggers

The pipeline initiates automatically under two main conditions:
*   **`push` events to the `main` branch**: This triggers a full build, test, and deployment sequence.
*   **`pull_request` events targeting the `main` branch**: This initiates a build and test job to validate proposed changes before merging.

### Jobs and Steps

#### `ci` Job (Continuous Integration)

This job runs on all triggers and focuses on code quality and correctness.
*   **`checkout`**: Fetches the repository content.
*   **`setup-python`**: Configures a Python 3.9+ environment, consistent with `README.md` requirements.
*   **`install-dependencies`**: Installs all packages listed in `requirements.txt` to ensure a consistent environment.
*   **`lint-python`**: Executes static analysis tools like `ruff` or `flake8` (as suggested in `CONTRIBUTING.md`) across `app.py`, `parser_logic.py`, and `translations.py` to enforce coding standards.
*   **`run-tests`**: Although test coverage is currently "not configured" per `README.md`, this step is reserved to execute `pytest` (or similar) against any future unit or integration tests, validating the parser logic.

#### `deploy` Job (Continuous Deployment)

This job runs only upon successful completion of the `ci` job on `push` events to the `main` branch.
*   **`checkout`**: Fetches the code base again.
*   **`setup-python`**: Sets up the Python environment.
*   **`install-dependencies`**: Installs required packages.
*   **`deploy-to-streamlit`**: Utilizes the Streamlit Community Cloud GitHub Action or direct `streamlit deploy` commands. This step pushes the `app.py` application to the hosted Streamlit service, making the latest changes live.

### Secrets Management

Sensitive credentials required for deployment, such as a `STREAMLIT_CLOUD_TOKEN`, are stored securely as GitHub Actions secrets within this repository. These secrets are injected into the `deploy` job environment variables at runtime, ensuring they are never hardcoded in the workflow files or exposed in logs.

### Permissions

The workflow operates with minimal necessary permissions:
*   **`contents: read`**: Required for checking out the repository code in both `ci` and `deploy` jobs.
*   **`id-token: write`**: May be utilized by the `deploy` job if OpenID Connect (OIDC) is configured for passwordless authentication with the Streamlit Cloud deployment target.