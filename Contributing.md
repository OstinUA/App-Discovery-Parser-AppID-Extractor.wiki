## Getting Started Locally

### Prerequisites
Ensure you have Python 3.9 or higher installed.

### Installation
1.  **Fork and clone** this repository:
    ```bash
    git clone https://github.com/<your-user>/app-discovery-parser-appid-extractor.git
    cd app-discovery-parser-appid-extractor
    ```
2.  **Create a virtual environment**:
    ```bash
    python -m venv .venv
    source .venv/bin/activate
    # For Windows PowerShell: .venv\Scripts\Activate.ps1
    ```
3.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
4.  **Run the application**:
    ```bash
    streamlit run app.py
    ```
    Your default browser will open to the local Streamlit application.

## Code Style

This project prioritizes clean, readable, and maintainable Python code.
Use the following tools for consistent formatting and linting:
*   **Black**: For automatic code formatting. Run `black .` from the project root.
*   **Ruff**: For fast linting. Run `ruff check .` to identify style issues.

Ensure your contributions adhere to these style guidelines before opening a pull request.

## Pull Request Process

1.  **Branch**: Create a new branch for your changes (e.g., `feature/add-turkish-locale` or `fix/url-fetching-issue`).
2.  **Commit**: Make focused commits with clear, descriptive messages.
3.  **Test**: (Refer to the Testing section below). Ensure your changes are tested, especially for parser logic.
4.  **Open PR**: Submit your pull request against the `main` branch.
    *   Reference any related issues (e.g., `Fixes #123`, `Closes #456`).
    *   Provide a clear description of the changes, their purpose, and any impact.
    *   Keep PRs scoped to one logical change set when possible.

## Testing

While comprehensive test coverage is still being established, contributions should strive to improve it.
*   For new features or modifications in `parser_logic.py`, please include corresponding unit tests using `pytest`.
*   When fixing a bug, add a regression test that fails before your fix and passes afterward.
*   To run tests locally, install `pytest` (`pip install pytest`) and execute `pytest` in the project root directory.