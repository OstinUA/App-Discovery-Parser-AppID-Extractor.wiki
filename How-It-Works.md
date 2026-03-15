## Runtime Flow

### 1. User Interaction and Input
The Streamlit application (`app.py`) loads, displaying a user interface localized via `translations.py` (based on sidebar language selection). Users interact by adding "source blocks" via the "Add Source" button. Each block offers two input modes:
- **HTML Paste:** Users directly paste raw HTML content into a `st.text_area`.
- **URL Link:** Users input a URL into a `st.text_input` field.
Source block titles dynamically update. For "URL Link" mode, the URL itself is shown. For "HTML Paste" mode, `parser_logic.get_page_title()` extracts and displays the HTML `<title>` tag content for better context.

### 2. Data Acquisition
When the "Parse All Data" button is clicked:
- For sources in **URL Link mode**, `app.py` utilizes a `ThreadPoolExecutor` to concurrently send HTTP GET requests using Python's `requests` library. This fetches the HTML content from each URL. Request errors (e.g., network issues, timeouts) are caught and displayed.
- For sources in **HTML Paste mode**, the directly provided HTML content is used without network calls.
All successfully acquired HTML content is normalized into a text payload for subsequent processing.

### 3. ID Extraction and Deduplication
The normalized HTML content from each source is passed to `parser_logic.extract_all_ids()`.
- `parser_logic.py` employs pre-compiled regular expressions (`_GP_PATTERN` and `_AS_PATTERN`) for efficient scanning:
    - `_GP_PATTERN` extracts Google Play bundle IDs (e.g., `com.example.app`) from patterns like `/store/apps/details?id=`.
    - `_AS_PATTERN` extracts numeric App Store IDs (e.g., `id123456789`) from `apps.apple.com`, `itunes.apple.com`, or `/app/[^"]*/id` links.
- Each extractor returns a list of unique IDs found within its respective content, preserving the order of discovery.

### 4. Output Generation
`app.py` collects all Google Play and App Store IDs across all processed sources. A final, global deduplication is performed on these aggregated lists. The UI then renders two distinct expandable sections:
- **Google Play Bundle IDs:** Displays all unique Android package names found, along with their count.
- **App Store App IDs:** Displays all unique Apple App Store numeric IDs found, along with their count.
Finally, "Download .txt" buttons are provided, allowing users to export the full lists of Google Play IDs (to `gp.txt`) and App Store IDs (to `as.txt`) as plain text files.