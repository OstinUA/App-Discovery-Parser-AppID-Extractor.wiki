## Release History

### v1.1.0 - 2023-10-27 (Performance & UX Enhancements)

This release significantly improves parsing efficiency, enhances user experience, and expands internationalization capabilities.

#### Parser Engine
*   **Performance Optimization:** All regex patterns are now pre-compiled on module load, eliminating per-call compilation overhead for Google Play and App Store ID extraction (`parser_logic.py`).
*   **Consolidated App Store Pattern:** Replaced multiple App Store ID regex patterns with a single, combined pattern to halve HTML scan passes and improve efficiency (`parser_logic.py`).
*   **Unified ID Extraction:** The `extract_all_ids` function now returns both Google Play and App Store IDs in a single call, reducing redundant string processing (`parser_logic.py`).

#### User Interface (UI) & Experience (UX)
*   **Concurrent URL Fetching:** Implemented `ThreadPoolExecutor` for parallel fetching of multiple URLs, drastically speeding up processing for multi-source inputs (`app.py`).
*   **Dynamic Source Card Headers:** Source input expanders now display extracted page titles or full URLs for better context and navigation (`app.py`).
*   **Localization Expansion:** Added comprehensive UI translations for French, German, Italian, Japanese, Polish, Portuguese, Czech, and Turkish, alongside existing languages (`translations.py`, `locales/`).
*   **CSS Caching:** Utilized `st.cache_data` for CSS loading, optimizing initial page render performance (`app.py`).

#### Developer Experience
*   **Contribution Guide:** Introduced a detailed `CONTRIBUTING.md` document outlining guidelines for bug reports, feature suggestions, and local development setup.
*   **System Architecture:** Added `Mermaid.md` with a comprehensive system architecture diagram for improved project understanding.

### v1.0.0 - 2023-09-15 (Initial Public Release)

First stable release of the App Discovery Parser.

#### Core Functionality
*   **Dual Ecosystem Parsing:** Extracts Android package names from Google Play links and numeric App Store IDs from Apple/iTunes URLs.
*   **Multi-Source Input:** Supports adding multiple input blocks for raw HTML content or direct URL fetching.
*   **Deterministic Deduplication:** Automatically removes duplicate IDs while preserving their first-seen order.
*   **Export Capabilities:** One-click download of extracted Google Play and App Store IDs into separate `.txt` files.
*   **Basic Localization:** Initial internationalization support with English, Ukrainian, Russian, and Spanish translations (`translations.py`).
*   **Streamlit UI:** Interactive user interface built with Streamlit for ease of use.