## System Overview

This application extracts Google Play package names and App Store numeric IDs from multiple HTML content inputs or fetched URLs. It provides a user-friendly interface, deduplicates results, and offers export functionality.

## Core Components

### `app.py` (Streamlit UI & Orchestration)
The Streamlit entry point, `app.py`, manages the UI, `st.session_state`, and workflow. It renders dynamic input source blocks (HTML paste or URL fetch), handles language selection using `translations.py`, and displays parsed results. For URL inputs, `requests` fetches content, potentially with `concurrent.futures`. `app.py` aggregates and presents IDs from `parser_logic.py`, enabling `.txt` export. UI styling comes from `assets/style.css`.

### `parser_logic.py` (Parsing Engine)
This module contains the core, regex-based ID extraction logic. Pre-compiled patterns (`_GP_PATTERN`, `_AS_PATTERN`) efficiently scan HTML for Google Play bundle IDs and App Store numeric IDs. The `extract_all_ids` function returns both sets in one call, while `get_page_title` extracts HTML titles. A key design is using `dict.fromkeys` for order-preserving deduplication within extraction functions.

### `translations.py` (Localization)
`translations.py` is a Python dictionary holding all localized UI strings. `app.py` dynamically loads these translations based on user language selection, ensuring a multilingual experience. While `locales/*.js` files exist, the Python Streamlit application primarily uses `translations.py`.

## Data Flow

1.  **Input & Retrieval:** User provides HTML or URLs in `app.py`'s source blocks. URLs are fetched via `requests.get`.
2.  **Parsing:** Raw HTML content (pasted or fetched) is sent to `parser_logic.py` for Google Play and App Store ID extraction using optimized regex. Page titles are also extracted.
3.  **Output & Export:** `app.py` aggregates, displays, and provides download options for the deduplicated Google Play (`gp.txt`) and App Store (`as.txt`) IDs.