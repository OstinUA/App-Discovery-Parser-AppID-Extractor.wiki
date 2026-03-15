## How the App Works

### User Interaction & Input

The system begins with user interaction via the Streamlit UI (`app.py`). Users first select a display language from `translations.py`. They then add "source blocks," each configurable for:
1.  **HTML Paste Mode**: The user pastes raw HTML content directly into a `st.text_area`.
2.  **URL Link Mode**: The user provides a URL into a `st.text_input`.

When the "Parse All Data" button is clicked, `app.py` initiates the core processing flow, iterating through all active source blocks managed by `st.session_state`.

### Data Fetching & Normalization

For each source block:
*   If in **URL Link Mode**, the `_fetch_url` function within `app.py` utilizes the `requests` library to asynchronously fetch content from the specified URL. This process leverages Python's `ThreadPoolExecutor` for concurrent fetching, improving efficiency when multiple URLs are provided. Basic error handling captures `RequestException` for failed fetches.
*   If in **HTML Paste Mode**, the content is taken directly from the text area.
*   Regardless of origin, the retrieved or pasted content becomes a "Normalized Text Payload," ready for parsing.

### ID Extraction & Deduplication

The normalized content from each source is passed to the `parser_logic.py` module.
*   The `extract_all_ids` function is invoked, which calls `extract_google_play_ids` and `extract_app_store_ids`.
*   These functions employ pre-compiled regular expressions (`_GP_PATTERN` for Google Play package names and `_AS_PATTERN` for App Store numeric IDs) to efficiently scan the HTML content.
*   `dict.fromkeys` is used immediately after regex matching to perform order-preserving deduplication of IDs *per source*.
*   Separately, `get_page_title` in `parser_logic.py` uses `_TITLE_PATTERN` to extract the HTML `<title>` for display as a source block's name.
*   After processing all sources, `app.py` aggregates all collected IDs and performs a final, global, order-preserving deduplication across the entire dataset.

### Output

The extracted and globally deduplicated Google Play and App Store IDs are displayed in separate panels within the `app.py` UI, along with their respective total counts. Users can then download these unique lists as plain text files (`gp.txt` for Google Play and `as.txt` for App Store) via dedicated `st.download_button` components for external use.