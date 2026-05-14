# Weekly Meeting 13
## Topic
**Chatbot Development & Progress Tracking**
## Summary
The team made progress on the chatbot feature and user progress tracking. Integration with the planner app was ongoing, and the team reviewed initial results of the Mark as Completed flow.
 
---
## Team Progress
### Jose Luis Restrepo
| Section | Description |
|---|---|
| **Last week** | Began development of the ingredient-based chatbot (FR23). |
| **This week** | Implemented the chatbot logic for parsing user-provided ingredients and returning recipe suggestions. |
| **Obstacles** | Handling varied ingredient input formats required additional parsing logic. |
 
---
### Yilmar Murillo
| Section | Description |
|---|---|
| **Last week** | Started the "Mark as Completed" feature (FR20). |
| **This week** | Completed the backend logic for marking recipes as completed and connected it to the USER_RECIPE_PROGRESS model. |
| **Obstacles** | None significant. |
 
---
### Mariana Sanchez
| Section | Description |
|---|---|
| **Last week** | Updated the wiki with Sprint 4 scope. |
| **This week** | Documented FR20 and DR04 in the requirements table and updated usability observations. |
| **Obstacles** | None significant. |
 
---
### Jeronimo Rodriguez
| Section | Description |
|---|---|
| **Last week** | Worked on architecture diagram updates. |
| **This week** | Updated the implementation view to reflect the new planner app responsibilities for FR20 and DR04. |
| **Obstacles** | None significant. |
 
---
### Fabiola Valencia
| Section | Description |
|---|---|
| **Last week** | Worked on USER_RECIPE_PROGRESS model and database migrations. |
| **This week** | Finalized migrations and began integrating progress records with BMI_RECORD for the progress history view. |
| **Obstacles** | Foreign key relationships between USER, RECIPE, and progress tables required careful migration ordering. |
 
---
## Additional Notes
- The chatbot UI was drafted and will be connected to the backend in the next iteration.
- Progress history charts are being integrated using Chart.js in the planner app.
