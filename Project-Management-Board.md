# Show Tracker - Project Management Board

## Current Phase: Sprint 5 (Final Sprint - Polish & Analytics)
**Timeline:** 4/22/2026 - Final Demo

### 🛑 To Do (Sprint 5 Backlog)
* **[Issue #12] Implement Advanced Analytics Engine:** Query SQLite for aggregated user data (total hours, favorite genres) and render on the frontend dashboard. (Assignee: Scottie)
* **[Issue #13] Simkl API In-Memory Caching:** Build a caching mechanism in Java to store recent Simkl API search results to reduce external network calls and latency. (Assignee: Josue)
* **[Issue #14] Advanced Search Query Logic:** Expand search capabilities to allow multi-parameter filtering (e.g., Year + Genre) on the frontend. (Assignee: Josue)
* **[Issue #15] UI/UX Error Handling Polish:** Implement loading skeleton screens during `fetch()` calls and handle HTTP 400/500 errors gracefully with UI toast notifications. (Assignee: Scottie)
* **[Issue #16] Final Codebase Cleanup:** Remove all deprecated `.json` mock files, format code, and finalize README deployment instructions. (Assignee: Matt)

### 🏃 In Progress
* *Sprint 5 task assignments pending kickoff.*

### ✅ Done (Sprint 4 Deliverables)
* **[Issue #8] Implement Java REST Controller:** Created `ApiController.java` to act as an HTTP listener on port 8080, handling CORS preflight operations. (Completed: Matt)
* **[Issue #9] SQLite Database Integration:** Implemented JDBC driver, replacing mock data arrays with persistent `.db` storage for `users` and `shows` tables. (Completed: Matt)
* **[Issue #10] SPA Network & Auth Refactor:** Replaced dummy API calls in `app.js` with authenticated `fetch()` requests using simulated JWT token storage in `localStorage`. (Completed: Scottie)
* **[Issue #11] FullCalendar UI Integration:** Mapped Java JSON payload arrays to the FullCalendar library for retroactive date logging and visual tracking. (Completed: Scottie)
* **[Issue #12] Demo Environment Configuration:** Configured Ngrok tunneling to securely route external network traffic to the local Java backend for live testing. (Completed: Josue)