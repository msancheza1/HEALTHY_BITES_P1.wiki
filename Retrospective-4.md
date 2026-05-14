# Sprint Retrospective 4 – Continuous Improvements
**Project:** Healthy Bites

---

## What should we continue to do? (Best Practices)
- Continue improving the user interface, including layout, visual consistency, and responsive behavior across all screens.
- Continue fixing functional issues identified during testing, such as progress tracking and chatbot input handling.
- Continue holding weekly meetings with project management peers to receive feedback.
- Continue integrating new features like the chatbot to enhance user experience.
- Continue using external user testing to identify system improvements.
- Continue documenting project progress through wikis and retrospectives.

Examples from this sprint:
- The **ingredient-based chatbot (FR23)** was fully developed and integrated into the planner app.
- The **Mark as Completed feature (FR20)** was implemented and connected to the USER_RECIPE_PROGRESS model.
- The **progress history charts** were improved with better Chart.js labels, titles, and visual spacing.
- An **external user tested the application** and provided recommendations that were implemented within the sprint.
- The **wiki was updated** with all Sprint 4 requirements, diagrams, and usability observations.

---

## What should we start doing? (Process Improvements)
- Start validating changes with users earlier in the development process, before integration is complete.
- Start testing functionalities continuously on mobile viewports to detect responsive issues earlier.
- Start improving coordination between frontend UI and backend logic, especially for chatbot input parsing.
- Start documenting technical changes at the same time they are implemented, rather than at sprint closure.

Examples from this sprint:
- Feedback from an external user was received after the chatbot and progress features were already integrated, limiting the time available to apply improvements.
- Mobile layout issues on recipe and progress cards were detected late and required last-minute fixes.
- Chart.js configuration complexity was underestimated and could have been planned with a dedicated time estimate from the beginning.

---

## What should we stop doing? (Process Problems & Bottlenecks)
- Stop leaving functionality validation and user testing for the final stages of development.
- Stop underestimating the complexity of third-party library integration (e.g., Chart.js multi-dataset configuration).
- Stop making visual or functional fixes without reviewing the complete user flow on all screen sizes.
- Stop delaying updates to diagrams and documentation when system changes occur during the sprint.

Examples from this sprint:
- The **progress charts** required additional rework after usability testing revealed readability issues that could have been caught earlier.
- The **data model and implementation view diagrams** required updates mid-sprint after the USER_RECIPE_PROGRESS and MEAL_PLAN relationships were finalized.
- Some **chatbot edge cases** (uncommon ingredient combinations) were only discovered during end-to-end testing, requiring late-stage adjustments to the parsing logic.