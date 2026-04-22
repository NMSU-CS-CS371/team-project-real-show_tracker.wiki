# Sprints
## Sprint 1 (2/4/2026):  <br>
### Sprint Goals:
1. By the end of the first sprint, we aim to have a working add and remove feature for our lists. This involves creating a CSV based on object characteristics, which consist of Show or Movie objects that were created using user input.
2. We also aim to begin working on the automatic object-making feature, which will pull the instance's information from a public database using SIMKL or TMDB API.
3. Lastly, we aim to have a drafted layout for our UI so that we can start planning function implementation instead of relying solely on terminal input.

### Sprint Scrum Master:
Josue is taking the role of Scrum Master for this sprint, has helped outline task designation for the sprint, and will be ensuring rubric adherence.

### Sprint Technical Lead:
Matt is taking the role of Technical Lead for this sprint, has provided tasks for the task pool, and will be ensuring merge correctness.

### Sprint Velocity:
2 Issues were completed, point calculation TBA

### Team Performance:
Josue recorded all of the tasks that needed to be produced for this and created the list-making class. Matt created the API pull functions and the sprint page. Scottie created a UI demo.
> * Josue: 40%
> * Matt: 30%
> * Scottie: 30%

### Sprint Reflection:

### It took a while for progress to start being made because the first several minutes were spent brainstorming and getting all members on the same page. We will come to the next sprint prepared with a task-pool and task designation

_________________________________________________________________________________________________________________________________________________________



### Sprint 2 (3/26/2026):

### **Sprint Goals:**

By the end of the second sprint, we aim to transition away from terminal-based Java console inputs and local file writing. The primary goal is to integrate our separate, moving parts into a unified, lightweight web dashboard mockup (HTML/CSS/JS). This slice will demonstrate real-time data fetching from an external API (OMDb) and render it visually alongside a mutable watchlist state, paving the way for a fully cohesive architecture in Sprint 3.

### **Sprint Scrum Master:**

Matt is taking the role of Scrum Master for this sprint. He has helped define the scope of the web dashboard transition, managed the task delegation across the three technical domains (UI, State, API), and ensured the team is meeting the core functionality required for the demo.

### **Sprint Technical Lead:**

Scottie is taking the role of Technical Lead for this sprint. He led the shift toward the unified web architecture, handled the OMDb API integration and data parsing logic, and is ensuring that the separate frontend components will merge correctly into the monolithic demo file.

### **Sprint Velocity:**

*Points calculation TBA*

### **Team Performance:**

Matt focused on the HTML structure and CSS styling for the new web dashboard, establishing the visual layout. Josue managed the client-side state logic, ensuring that DOM manipulation and watchlist tracking functioned correctly. Scottie handled the data architecture, migrating the project from local .json/SQL writing to live API fetching and manual entry fallback logic.

* **Matt:** 40%
* **Scottie:** 30%
* **Josue:** 30%

### **Sprint Reflection:**

This sprint was a major pivoting point. A significant challenge was realizing our initial backend/console approach was becoming too disjointed, with team members working on different data formats (Java/SQL vs. .json). Shifting to a single, unified web mockup allowed us to quickly see our code working together visually going forward. For Sprint 3, our main focus will be breaking our files down into proper modular components (separate HTML, CSS, and JS) and solidifying the persistent data storage now that the frontend is more cohesive for the end user experience.
______________________________________________________________________________________________________________


### Sprint 3 (4/9/2026):

### **Sprint Goals:**

By the end of the third sprint, we aim to completely decouple our frontend and backend architectures. The goal is to build out a static native JavaScript Single Page Application (SPA) for the UI that can operate independently of the backend logic. Concurrently, we aim to lay the foundation for permanent data persistence by building core Java class models and mapping out our SQLite database schemas to replace the temporary local/JSON storage from previous iterations.

### **Sprint Scrum Master:**

Scottie is taking the role of Scrum Master for this sprint. He has helped define the SPA architecture boundaries, managed the decoupling tasks, and ensured UI component development stayed on track while the backend schemas were being drafted.

### **Sprint Technical Lead:**

Josue is taking the role of Technical Lead for this sprint. He oversaw the integration logic for external services, spearheaded the `autoShow.java` development, and explored the Simkl API for more robust external data querying.

### **Sprint Velocity:**

3 Issues were completed, point calculation TBA

### **Team Performance:**

Scottie focused on the frontend, building the static SPA UI components using native JavaScript and setting up dummy API endpoints to ensure the UI could render state independently. Matt focused on the backend, writing the core Java classes (`Movie`, `Show`) and designing the basic SQLite database schema and CRUD operations (`shows.sql`). Josue handled auxiliary features, specifically working on `autoShow.java` and routing external Simkl API requests.
* Scottie: 40%
* Matt: 30%
* Josue: 30%

### **Sprint Reflection:**

Decoupling the application allowed us to work much faster in our respective domains without blocking each other. However, relying on dummy data for the SPA UI highlighted the immediate need for a robust network bridge. Our primary focus for Sprint 4 must be writing a REST controller in Java so the SPA can finally communicate with the SQLite database via HTTP requests.

---

### Sprint 4 (4/22/2026):

### **Sprint Goals:**

By the end of the fourth sprint, we aim to complete the network integration phase. The primary objective is to connect the isolated JavaScript SPA to the Java backend via a custom REST API. We will implement FullCalendar for visual watch logging, establish true SQLite database persistence for user data, and implement JWT-based authentication to maintain user state across sessions. 

### **Sprint Scrum Master:**

Matt is taking the role of Scrum Master for this sprint. He managed the transition of standalone Java files into an active HTTP server, organized the database integration sequence, and ensured the backend could properly handle CORS requests from the frontend.

### **Sprint Technical Lead:**

Josue is taking the role of Technical Lead for this sprint. He directed the frontend integration, writing the asynchronous fetch wrappers for JWT auth, mapping the incoming JSON payloads to the DOM, and implementing the FullCalendar library.

### **Sprint Velocity:**

4 Issues were completed, point calculation TBA

### **Team Performance:**

Matt built the `ApiController.java` backend, implementing native Java HTTP server endpoints, configuring CORS headers, and wiring the SQLite JDBC driver to execute real SQL queries. Scottie refactored the SPA to use live `fetch()` calls, built the JWT authorization loop, and integrated FullCalendar for retroactive watch logging and basic client-side analytics. Josue managed the live demo environment using Ngrok tunneling, tested the network bridge, and assisted in optimizing the client-side analytics logic to render total watch hours dynamically.
* Matt: 40%
* Scottie: 30%
* Josue: 30%

### **Sprint Reflection:**

This sprint successfully transformed the project from a localized mockup into a distributed web application. Bridging the gap using CORS and native Java HTTP handlers was technically demanding, but simulating JWT authentication allowed us to achieve state persistence without the massive overhead of enterprise security libraries. The next and final sprint will focus on advanced features like in-memory caching and recommendation algorithms using the integrated data flow.
