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

### It took a while for progress to start being made because the first several minutes were spent brainstorming and getting all members on the same page. We will come to the next sprint prepared with a task-pool and task designation

_________________________________________________________________________________________________________________________________________________________
```python?code_reference&code_event_index=1
print("Acknowledged. Formatting Sprint 2 wiki update.")

```
```text?code_stdout&code_event_index=1
Acknowledged. Formatting Sprint 2 wiki update.

```
Here is the formatted text for your Sprint 2 update. You can copy and paste this directly onto your GitHub Wiki page, right below the existing Sprint 1 section.

***

### Sprint 2 (3/26/2026):

**Sprint Goals:**
By the end of the second sprint, we aim to transition away from terminal-based Java console inputs and local file writing. The primary goal is to integrate our separate, moving parts into a unified, lightweight web dashboard mockup (HTML/CSS/JS). This slice will demonstrate real-time data fetching from an external API (OMDb) and render it visually alongside a mutable watchlist state, paving the way for a fully cohesive architecture in Sprint 3.

**Sprint Scrum Master:**
Matt is taking the role of Scrum Master for this sprint. He has helped define the scope of the web dashboard transition, managed the task delegation across the three technical domains (UI, State, API), and ensured the team is meeting the core functionality required for the demo.

**Sprint Technical Lead:**
Scottie is taking the role of Technical Lead for this sprint. He led the shift toward the unified web architecture, handled the OMDb API integration and data parsing logic, and is ensuring that the separate frontend components will merge correctly into the monolithic demo file.

**Sprint Velocity:**
*Points calculation TBA*

**Team Performance:**
Matt focused on the HTML structure and CSS styling for the new web dashboard, establishing the visual layout. Josue managed the client-side state logic, ensuring that DOM manipulation and watchlist tracking functioned correctly. Scottie handled the data architecture, migrating the project from local .json/SQL writing to live API fetching and manual entry fallback logic.
* **Matt:** 40%
* **Scottie:** 30%
* **Josue:** 30%

**Sprint Reflection:**
This sprint was a major pivoting point. A significant challenge was realizing our initial backend/console approach was becoming too disjointed, with team members working in silos on different data formats (Java/SQL vs. .json). Shifting to a single, unified web mockup allowed us to quickly see our code working together visually. For Sprint 3, our main focus will be breaking this monolithic file into proper modular components (separate HTML, CSS, and JS) and solidifying the persistent data storage now that the frontend is cohesive.