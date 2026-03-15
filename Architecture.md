## Architecture

### Overview
This project employs a Streamlit-based web interface (`app.py`) to facilitate the extraction of Google Play Bundle IDs and App Store App IDs from either user-provided raw HTML content or dynamically fetched URLs. The core parsing functions, encapsulated in `parser_logic.py`, leverage highly optimized regular expressions for efficient identification and extraction of identifiers.

### Key Components and Data Flow

1.  **Streamlit UI (`app.py`):**
    *   Serves as the application's entry point and interactive user interface, built with `Streamlit`.
    *   Manages dynamic "Source Blocks" using `st.session_state`, allowing users to add, remove, and configure multiple input sources.
    *   Handles application localization by dynamically loading UI strings from `translations.py` based on user selection.
    *   Applies custom visual styling defined in `assets/style.css`.
    *   **Data Flow:** Collects user input (HTML or URL), orchestrates asynchronous URL fetching, calls the parser, and renders aggregated results and export options.

2.  **Input Handling:**
    *   **HTML Paste Mode:** Users directly input HTML content into a `st.text_area` widget.
    *   **URL Link Mode:** `app.py` utilizes the `requests` library within a `ThreadPoolExecutor` to concurrently fetch HTML content from multiple provided URLs, improving performance.
    *   **Data Flow:** All input types are normalized into raw HTML strings, which serve as the unified payload for the parser.

3.  **Parser Engine (`parser_logic.py`):**
    *   A utility module containing pre-compiled regular expressions (`re.compile`) for speed and efficiency.
    *   Extracts Google Play package names (e.g., `com.example.app`), App Store numeric IDs (e.g., `id123456789`), and HTML page titles.
    *   Incorporates built-in, order-preserving deduplication for all extracted IDs using `dict.fromkeys`.
    *   **Data Flow:** Accepts raw HTML content and returns distinct lists of Google Play and App Store IDs, along with the detected page title.

4.  **Localization (`translations.py`):**
    *   `translations.py` provides a Python dictionary (`LOCALIZATION`) containing all static UI text translated into multiple languages. This allows `app.py` to render the interface in the user's chosen language.

### Design Decisions

*   **Efficiency:** Pre-compiling regex patterns in `parser_logic.py` significantly reduces parsing overhead.
*   **User-Centric Design:** Streamlit enables a rapid, interactive UI development cycle with features like multi-source input, dynamic content, and one-click `.txt` exports.
*   **Clear Separation of Concerns:** UI logic (`app.py`) is distinct from core extraction logic (`parser_logic.py`), promoting modularity and maintainability.
*   **Scalable Input Processing:** Concurrent URL fetching via `ThreadPoolExecutor` ensures responsive handling of multiple external data sources.