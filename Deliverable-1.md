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

_(Continue this same structure for FR04 – FR24 exactly as written in your document.)_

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

# 📌 Standard Reference

This document follows the structure recommended by:

**ISO/IEC/IEEE 29148:2011 — Systems and Software Engineering — Life Cycle Processes — Requirements Engineering**
