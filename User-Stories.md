# Non-Functional Requirements

### 1. Hardware and External Software Requirements
* **Hardware:** The application is a lightweight client-side web interface. It does not require dedicated graphics or high CPU performance. Any standard consumer laptop, desktop, or tablet manufactured within the last 8 years is sufficient.
* **Software:** A modern web browser with ES6 JavaScript support is required (Google Chrome, Mozilla Firefox, Microsoft Edge, or Apple Safari). 
* **Network:** An active internet connection is required to fetch metadata from external databases (e.g., OMDb API).

### 2. Security
* **Data Privacy:** The application does not require user accounts, passwords, or cloud storage, meaning no Personally Identifiable Information (PII) is collected or at risk of breach. Watchlist data is maintained locally.
* **API Key Protection:** To prevent unauthorized consumption of API quotas, the external API key is not hardcoded into the source code. Users must securely inject their own key at runtime via a masked password input field.
* **Vulnerabilities:** Since the application accepts manual text input for show titles and genres, input fields must be sanitized to prevent Cross-Site Scripting (XSS) attacks before rendering to the DOM.

### 3. Performance
* **API Latency:** External database queries must utilize asynchronous fetching. Search results should populate the DOM in under 1.0 second under normal network conditions.
* **UI Responsiveness:** Local DOM manipulations (adding to the watchlist, updating statuses, removing items) must execute in under 100 milliseconds, ensuring zero perceived lag for the end user.
* **Computation:** The Habit Metrics algorithm (calculating total watch time) must execute in O(n) time complexity to ensure performance does not degrade as the user's watchlist grows.

### 4. Usability
* **Visual Hierarchy:** The interface must use a high-contrast "Dark Mode" aesthetic (light text on dark backgrounds) to reduce eye strain, mapping to the typical viewing environment of our End User Profile (binge-watchers).
* **Frictionless Entry:** The core loop (Search -> Add -> Track) must require no more than two clicks. 
* **Error Handling:** If a user searches for an invalid show or the external API drops, the UI must immediately display a clear, red error message and offer the "Manual Entry" form as a fallback, preventing user frustration.

### 5. Reliability
* **Graceful Degradation:** If the external API service experiences an outage, the application must not crash. It must gracefully degrade by allowing users to continue managing their existing watchlist and adding new shows via the Manual Entry fallback.
* **State Persistence (Future Sprint):** The application must eventually support local storage serialization so that if a user accidentally refreshes or closes the browser tab, their tracker data is reliably preserved.

---

## Detailed Elaboration & Acceptance Tests

### 1.0: Simple Search
* **Elaboration:** Users need a way to find shows. To keep it simple, we will use a basic search that returns Title, Genre, and Total Episodes from a simple API (like TMDB).
* **Acceptance Test:** Type "One Piece" into the search bar. Results should display the show title and a "Add to List" button.

### 4.0: Habit Metrics (The Metric Tracker)
* **Elaboration:** This is the core "Habit Analysis" feature. The app will look at all "Completed" shows, multiply the number of episodes by an average duration (e.g., 24 mins for anime), and show a breakdown of genres.
* **Acceptance Test:** If a user logs 10 episodes of an "Action" show, the Statistics page should show "240 Minutes Watched" and "100% Action Genre."

### 6.0: Export History
* **Elaboration:** To avoid complex cloud database hosting, this allows users to save their data locally as a CSV or Text file.
* **Acceptance Test:** Click the "Export" button. A file named `my_shows.csv` should download containing the names and ratings of all tracked shows.



UPDATE: Added missing Elaborations and Acceptance Tests for stories 2.0, 3.0, and 5.0 to meet grading requirements. Refined all story details to accurately reflect our new Sprint 2 web UI and OMDb API architecture instead of the original Java console scope.