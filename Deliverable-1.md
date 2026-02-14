# Deliverable 1  
## Project Definition and Software Requirements Specification  

# 🥗 HEALTHY BITES  

---

## Prepared by

- Jeronimo Rodriguez  
- Jose Luis Restrepo  
- Mariana Sanchez  
- Fabiola Valencia  
- Yilmar Murillo  

## Instructor  
**Mario Jaramillo Vargas**

## Institution  
**EAFIT University**  
**2026-1**

---

# 1. Introduction

In this report, we present the **Project Definition and Software Requirements Specification (SRS)** for the *Healthy Bites* system. This document describes the purpose, scope, and structure of the proposed solution, based on the product vision and stakeholder needs identified during the initial analysis phase.

Section 1 defines the overall perspective of the product, including its main functions, user characteristics, and system limitations.  

Section 2 details the specific requirements of the system, including functional, usability, logical database, and constraint requirements, following the **ISO/IEC/IEEE 29148:2011** standard.  

Finally, Sections 3 and 4 present the project video and the project management activities carried out through GitHub.

---

# 1. Overall Description

## 1.1 Product Perspective

The proposed system is a **web-based nutrition and recipe recommendation platform** designed to support users in managing their dietary habits according to their physical condition, health restrictions, and personal preferences.

The product operates as an independent system, accessible through a web browser, and may later be integrated with external services such as food databases or third-party authentication providers. The system does not depend on any existing legacy system.

### Interfaces and Constraints

**System interfaces:** Backend services for user management, recipes, and recommendations.  

**User interfaces:** GUI accessible from desktop and mobile browsers.  

**Hardware interfaces:** No specific hardware required.  

**Software interfaces:** Optional integration with external nutrition APIs.  

**Communication interfaces:** Secure communication using HTTPS.  

**Memory:** Persistent storage for user data and recipes.  

**Operations:** Continuous operation with on-demand access.  

**Site adaptation:** No site-specific configuration required.

---

## 1.2 Product Functions

The Healthy Bites system provides:

- User account management (registration, login, logout, recovery)
- Personalized nutrition profile management
- Automatic physical status calculation and classification
- Nutrition recommendations based on profile
- Recipe catalog access
- Search and filtering by keywords and restrictions
- Recipe selection and progress tracking
- Automatic shopping list generation
- Optional chatbot for ingredient-based recommendations and substitutions

---

## 1.3 User Characteristics

### General User Profile

- **Age:** 16–60 years old  
- **Education:** Secondary or higher  
- **Technical skills:** Basic to intermediate  
- **Nutritional knowledge:** Minimal to moderate  

### Special Considerations

- Users may have diabetes, hypertension, allergies, etc.
- Users may follow vegetarian, vegan, gluten-free, or lactose-free diets.
- Must support desktop and mobile access.
- Must provide readable text and responsive design.

The system minimizes cognitive load through clear navigation and structured flows.

---

## 1.4 Limitations

### Regulatory
Must comply with data protection and privacy laws.

### Hardware
Limited to standard consumer devices.

### External Interfaces
Optional APIs may impose availability or format restrictions.

### Performance
Supports concurrent users; performance depends on hosting.

### Security
HTTPS and authentication required.

### Criticality
Not a medical system. Does not replace professional advice.

---

# 2. Specific Requirements

---

# 2.1 Functional Requirements

> Each requirement includes: Priority (MoSCoW), Acceptance Criteria, Verification, Dependencies.

---

### FR01 — User Registration (MUST)
The system shall allow a user to register using credentials.

**Acceptance Criteria**
- Account is created and stored.
- User can log in afterward.

**Verification:** Functional test  
**Dependencies:** None  

---

### FR02 — Login (MUST)
The system shall allow a registered user to log in.

**Acceptance Criteria**
- Valid credentials grant access.
- Invalid credentials deny access.

**Verification:** Functional test  
**Dependencies:** FR01  

---

### FR03 — Logout (MUST)
The system shall allow a user to log out.

**Acceptance Criteria**
- Session invalidated.
- Protected pages require new login.

**Verification:** Functional test  
**Dependencies:** FR02  

---

### FR04 — Account recovery (SHOULD) 
The system shall allow account access recovery if the user cannot remember credentials. 

**Acceptance criteria:**
-The user completes a recovery flow. 
-The user can authenticate successfully afterwards. 

**Verification:** Functional test. 
**Dependencies:** FR01

---


---

### FR05 — View Profile (MUST)

The system shall allow the user to view the nutrition profile.

**Acceptance Criteria**
- Weight, height, health conditions, and dietary preferences are displayed.
- Displayed data matches stored data.

**Verification:** Functional test  
**Dependencies:** FR02  

---

### FR06 — Record Weight (MUST)

The system shall allow the user to record weight.

**Acceptance Criteria**
- Weight is saved (persisted).
- After reload, weight remains visible in the profile.

**Verification:** Functional test  
**Dependencies:** FR02  

---

### FR07 — Record Height (MUST)

The system shall allow the user to record height.

**Acceptance Criteria**
- Height is saved (persisted).
- After reload, height remains visible in the profile.

**Verification:** Functional test  
**Dependencies:** FR02  

---

### FR08 — Health Conditions (MUST)

The system shall allow recording health conditions (e.g., diabetes, cholesterol).

**Acceptance Criteria**
- The user can record one or more conditions.
- Conditions are linked to the profile and displayed when viewing it.

**Verification:** Functional test  
**Dependencies:** FR02  

---

### FR09 — Dietary Preferences (MUST)

The system shall allow recording dietary preferences/restrictions (vegetarian, gluten-free, lactose-free, allergies, etc.).

**Acceptance Criteria**
- The user selects or enters restrictions.
- Restrictions are persisted and visible in the profile.

**Verification:** Functional test  
**Dependencies:** FR02  

---

### FR10 — Physical Status Calculation (MUST)

The system shall calculate the user’s physical status based on profile data.

**Acceptance Criteria**
- With weight and height, the system outputs a computed result.
- Using the same inputs produces the same result (consistent behavior).

**Verification:** Functional test  
**Dependencies:** FR06, FR07  

---

### FR11 — Physical Status Classification (MUST)

The system shall classify the user into one category (underweight, ideal, or overweight).

**Acceptance Criteria**
- Exactly one category is assigned.
- The category follows defined rules aligned with the calculation.

**Verification:** Functional test  
**Dependencies:** FR10  

---

### FR12 — Basic Nutrition Recommendation (MUST)

The system shall generate basic nutrition recommendations based on the user’s category.

**Acceptance Criteria**
- Each category has at least one recommendation displayed.
- Recommendations match goals: gain, lose, or maintain weight.

**Verification:** Functional test  
**Dependencies:** FR11  

---

### FR13 — Preference-Aware Recommendations (MUST)

The system shall adapt recommendations according to recorded restrictions.

**Acceptance Criteria**
- If a restriction exists, incompatible suggestions are avoided.
- The user sees recommendations consistent with restrictions.

**Verification:** Functional test  
**Dependencies:** FR09, FR12  

---

### FR14 — Recipe Catalog (MUST)

The system shall display an available recipe catalog.

**Acceptance Criteria**
- A list of recipes is shown with name and short description.
- The catalog is accessible for authenticated users.

**Verification:** Functional test  
**Dependencies:** FR02  

---

### FR15 — Recipe Details (MUST)

The system shall display full details of a selected recipe.

**Acceptance Criteria**
- Ingredients and preparation steps are shown.
- Content matches the selected recipe.

**Verification:** Functional test  
**Dependencies:** FR14  

---

### FR16 — Step-by-Step Recipe View (MUST)

The system shall present recipe instructions as sequential steps.

**Acceptance Criteria**
- Steps are displayed in the correct order.
- Each step is readable and easy to follow.

**Verification:** Functional test  
**Dependencies:** FR15  

---

### FR17 — Recipe Search (SHOULD)

The system shall allow recipe search by text.

**Acceptance Criteria**
- The user enters a keyword.
- The system returns related recipes.

**Verification:** Functional test  
**Dependencies:** FR14  

---

### FR18 — Restriction-Based Filtering (SHOULD)

The system shall allow filtering recipes by dietary restrictions.

**Acceptance Criteria**
- Enabling a filter excludes non-compatible recipes.
- The catalog updates immediately after applying the filter.

**Verification:** Functional test  
**Dependencies:** FR14  

---

### FR19 — Recipe Selection (MUST)

The system shall allow the user to select recipes and add them to their plan or progress.

**Acceptance Criteria**
- The user adds a recipe from its detail page.
- The recipe is linked to the user and appears in progress.

**Verification:** Functional test  
**Dependencies:** FR02, FR15  

---

### FR20 — Mark as Completed (SHOULD)

The system shall allow marking a selected recipe as completed.

**Acceptance Criteria**
- A selected recipe can be set to "completed".
- The status is saved and persists after reload.

**Verification:** Functional test  
**Dependencies:** FR19  

---

### FR21 — Progress History (SHOULD)

The system shall display a history of selected and completed recipes.

**Acceptance Criteria**
- The user sees a list of recipes with their statuses.
- The history belongs only to the logged-in user.

**Verification:** Functional test  
**Dependencies:** FR19  

---

### FR22 — Automatic Shopping List (SHOULD)

The system shall generate a shopping list based on selected recipes.

**Acceptance Criteria**
- The list aggregates ingredients from recipes within a defined period (e.g., weekly).
- The user can view the generated list within their account.

**Verification:** Functional test  
**Dependencies:** FR19  

---

### FR23 — Ingredient-Based Chatbot Recommendations (COULD)

The system shall allow a chatbot to recommend recipes based on available ingredients.

**Acceptance Criteria**
- The user inputs ingredients.
- The chatbot returns compatible or similar recipes.

**Verification:** Demonstration  
**Dependencies:** FR14  

---

### FR24 — Ingredient Substitutions (COULD)

The system shall allow the chatbot to suggest substitutions when an ingredient is missing.

**Acceptance Criteria**
- At least one alternative is proposed for a missing ingredient.
- Substitutions remain consistent with user restrictions when applicable.

**Verification:** Demonstration  
**Dependencies:** FR23  

---


# 2.2 Usability Requirements

### UR01 — Efficient Onboarding (MUST)
At least 80% of users complete registration + login in ≤ 3 minutes.  
**Verification:** Usability test  

### UR02 — Fast Recipe Discovery (SHOULD)
80% find a recipe in ≤ 5 clicks.  
**Verification:** Usability test  

### UR03 — Clear Step Flow (MUST)
80% rate clarity ≥ 4/5.  
**Verification:** Survey  

### UR04 — Responsive UI (MUST)
No layout break at 360×800 and 1366×768.  
**Verification:** Inspection  

### UR05 — Basic Accessibility (SHOULD)
Visible labels + keyboard navigation.  
**Verification:** Inspection  

---

# 2.3 Logical Database Requirements

### DR01 — User Persistence (MUST)
Unique user identifier (no duplicates).

### DR02 — Profile Persistence (MUST)
Exactly one profile per user.

### DR03 — Recipes with Ingredients & Steps (MUST)
Complete retrieval without loss.

### DR04 — User Progress (SHOULD)
User–recipe relationship stored.

### DR05 — Referential Integrity (MUST)
No orphan records.

---

# 2.4 Constraints

### CR01 — Web Platform (MUST)
Accessible via modern browser.

### CR02 — Delivery Language (MUST)
Interface in English.

### CR03 — Privacy via Authentication (MUST)
Protected pages require login.

### CR04 — MoSCoW Traceability (MUST)
All requirements include priority labels.

---

# 3. Video

🔗 

---

# 4. Project Management

GitHub Repository:  

👉 https://github.com/msancheza1/HEALTHY_BITES_P1   

Includes:
- Requirement tracking
- Weekly meetings
- Retrospectives
- Version control history

---


# DIAGRAMS 
<img width="1280" height="650" alt="image" src="https://github.com/user-attachments/assets/aba40ae2-9587-4a33-8692-3e09d938cd10" />
<img width="1280" height="650" alt="image" src="https://github.com/user-attachments/assets/aba40ae2-9587-4a33-8692-3e09d938cd10" />

<img width="1280" height="650" alt="image" src="https://github.com/user-attachments/assets/5f736ea3-8a8d-40a7-ac78-f577b782e682" />





---
# 📌 Standard Reference

This document follows the structure recommended by:

**ISO/IEC/IEEE 29148:2011 — Systems and Software Engineering — Life Cycle Processes — Requirements Engineering**
