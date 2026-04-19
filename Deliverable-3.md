# Deliverable 3

## MVP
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

# 1. Architecture & Data

The Healthy Bites platform follows a layered architecture that separates the system into presentation, application, and data layers. This design improves modularity, scalability, and maintainability of the system.


## 1.1. Deployment Diagram


Description

The deployment diagram illustrates the physical distribution of the Healthy Bites system across different infrastructure nodes and how these nodes communicate with each other.

Users access the platform through web or mobile browsers using HTTPS connections. These requests are routed through a Content Delivery Network (CDN), which improves performance by delivering static assets efficiently.

Traffic is then directed to a load balancer that distributes incoming requests across multiple backend application servers. These servers run the Django backend, which processes application logic such as user authentication, recipe management, and personalized recommendations.

The backend servers communicate with the data layer, where a PostgreSQL database stores all system data, including users, recipes, ingredients, and meal plans. A replica database is used to improve availability and scalability.

Additional infrastructure components support the system, including Redis for caching frequently accessed data, cloud storage for images and files, and monitoring services that track system performance and logs.

This deployment architecture ensures scalability, reliability, and efficient performance for the Healthy Bites platform.

<img width="1600" height="800" alt="image" src="https://github.com/user-attachments/assets/58f878f5-b5a9-4e10-b8ad-815e2d0f0a40" />


## 1.2. Component Diagram

Description

The component diagram shows the main software modules that compose the Healthy Bites system and the relationships between them.

The system is divided into three main components:

Accounts Component

Responsible for user management, including user registration, authentication, profile management, and BMI calculation.

Recipe Component

Handles all recipe-related functionality such as displaying recipes, searching recipes, viewing step-by-step instructions, and managing favorite recipes.

Planner Component

Manages personalized features including recipe recommendations, meal planning, and tracking user progress related to health and nutrition goals.

These components interact with each other to provide a complete user experience. For example, the recommendation and planning functionalities rely on user profile data and available recipes stored in the system.

<img width="1901" height="800" alt="Componentes Healthy bites (1)" src="https://github.com/user-attachments/assets/b918b558-825e-410f-b4d8-285b7d31f752" />



## 1.3. Data Model

Description

The relational data model represents the structure of the database used in the Healthy Bites system.

The users table stores authentication and account information for each user. Each user is associated with a profile, which contains additional health-related data such as weight, height, dietary preferences, and health conditions.

Recipes are stored in the recipes table and are linked to the user who created them. Each recipe is connected to multiple ingredients through the recipe_ingredients relationship, which defines the quantity and unit of each ingredient used.

The ingredients table stores nutritional information such as calories, protein, carbohydrates, and fat.

Users can create meal plans, which associate specific recipes with dates and meal types. The system also supports shopping lists, where users can store ingredients needed for recipes.

This relational structure enables efficient management of users, recipes, nutritional information, and personalized planning features within the platform.

<img width="1132" height="800" alt="diagram-export-10-3-2026-12_43_14" src="https://github.com/user-attachments/assets/2511d1b2-0281-4529-9b52-288345c9fb37" />


---
# 2. Corporate Image 

## Logo 

<img width="650" height="463" alt="image" src="https://github.com/user-attachments/assets/fe3f52be-73a9-4e04-93a7-df8329a02b04" />

<img width="706" height="804" alt="image" src="https://github.com/user-attachments/assets/2544e657-c951-4c10-8820-1c963223f3cb" />


## Slogan 

"Health in every recipe, balance in every dish"


## Color Palette

Our color palette reflects freshness, balance, and vitality—core values of the Healthy Bites brand. The combination of greens, neutrals, and accent colors creates a clean and inviting visual identity.


🌿 Primary Colors


Primary Green #2E7D5B

Used for main branding elements, buttons, and key highlights. Represents freshness, health, and trust.

Light Green #6FCF97

Supports the primary green in gradients, backgrounds, and secondary elements. Adds a fresh and vibrant touch.

Soft Green #E8F5E9

Ideal for subtle backgrounds and sections. Provides a calm and natural feel.


⚪ Neutral Colors


White Background #FFFFFF

Main background color to ensure clarity and readability.

Card Background #F4FBF7

Used for cards, containers, and sections to create soft contrast without losing the clean aesthetic.


🌟 Accent Colors


Favorite Yellow #F2C94C

Used for highlights, calls-to-action, and important elements. Adds warmth and draws attention.

Error / Danger Red #EB5757

Used for alerts, errors, or warnings. Ensures clear communication of critical information.


🔤 Text Color


Dark Text #1F2933

Primary text color for readability and contrast against light backgrounds.


<img width="917" height="287" alt="image" src="https://github.com/user-attachments/assets/f09d2043-d7f9-4ba0-8f36-bd404c772253" />


✨ Usage Guidelines


Prioritize green tones to maintain a healthy and natural brand identity.

Use yellow sparingly to highlight important actions or information.

Keep backgrounds light and clean to enhance readability.

Ensure sufficient contrast between text and background for accessibility.





---


# 3. Link Video
[Deliverable 3 Video](https://youtu.be/gK0CIF2CUug)
---



