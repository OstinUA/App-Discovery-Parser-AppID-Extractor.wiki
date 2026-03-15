## General Troubleshooting

### No IDs Found (despite seemingly valid input)

*   **Problem:** The application displays "No IDs found" even after parsing HTML or a URL that you believe contains Google Play or App Store links.
*   **Reasoning:** The `parser_logic.py` module uses specific regular expression patterns (`_GP_PATTERN`, `_AS_PATTERN`) to extract IDs. These patterns look for particular URL structures (e.g., `/store/apps/details?id=...` for Google Play, or `/app/.../id<digits>` / `itunes.apple.com...id<digits>` for App Store). If the HTML content uses a different link format, embeds links in JavaScript, or loads them dynamically after initial page render, the parser might not find them.
*   **Solution:**
    *   **Verify HTML structure:** Manually inspect the raw HTML source you copied (Ctrl+U) to confirm that the app IDs are present within `href` attributes matching the expected patterns.
    *   **Ensure full HTML:** Always scroll to the bottom of the source page before copying its HTML to ensure all lazy-loaded content and dynamic links are present.
    *   **Check for JS-driven content:** If links appear only after user interaction or JavaScript execution, the static HTML (Ctrl+U) might not include them.

### Error Fetching URL (`Error fetching URL`)

*   **Problem:** When using the "URL Link" input mode, the app displays the message "Error fetching URL".
*   **Reasoning:** The `app.py` module uses Python's `requests` library to fetch content from the provided URL. This error typically occurs due to network issues, website restrictions, or timeouts. The app has a default timeout of 10 seconds and uses a generic `User-Agent`.
*   **Solution:**
    *   **Check URL validity:** Ensure the URL is correctly typed and fully accessible in a standard web browser.
    *   **Network connectivity:** Verify your internet connection.
    *   **Website restrictions:** Some websites may block automated requests or require specific headers. While the app sends a `User-Agent`, it might not be enough for all sites. Try accessing the URL directly in your browser to confirm it's not a server-side block.
    *   **Server response time:** If the website is very slow to respond, the 10-second timeout might be exceeded.

### Application Reruns Unexpectedly (UI refreshes)

*   **Problem:** The entire application UI appears to refresh or rerun after certain actions, such as adding or removing a source input block.
*   **Reasoning:** This is normal and expected behavior in Streamlit applications. The `app.py` explicitly calls `st.rerun()` after modifying the `st.session_state.sources` list. This command tells Streamlit to re-execute the script from top to bottom to reflect the changes in the UI structure.
*   **Solution:** This is not an error. Your data and inputs in other fields should be preserved within Streamlit's session state.

### UI Text is Missing or Incorrect Language Displayed

*   **Problem:** Some UI labels, instructions, or button texts appear blank, or the selected language is not fully applied.
*   **Reasoning:** The `translations.py` file contains the `LOCALIZATION` dictionary, which stores all user-facing strings for different languages. If a specific string is missing or incorrect for the selected language, `app.py` might fail to display it or show an incorrect translation.
*   **Solution:**
    *   **Verify language selection:** Ensure you have correctly selected the desired language from the sidebar dropdown.
    *   **Report a bug:** If a particular text element is still missing or incorrectly translated after confirming your language selection, it likely indicates a missing or erroneous entry in the `translations.py` file for that language. Please report this as a bug.