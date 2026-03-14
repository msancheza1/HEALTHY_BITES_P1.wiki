# Deliverable 2

## Solution design + Functionality preview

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

<img width="1600" height="1095" alt="image" src="https://github.com/user-attachments/assets/58f878f5-b5a9-4e10-b8ad-815e2d0f0a40" />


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

<img width="1600" height="673" alt="image" src="https://github.com/user-attachments/assets/83747748-caa8-4e9e-bbf8-ce07611acd18" />



## 1.3. Data Model

Description

The relational data model represents the structure of the database used in the Healthy Bites system.

The users table stores authentication and account information for each user. Each user is associated with a profile, which contains additional health-related data such as weight, height, dietary preferences, and health conditions.

Recipes are stored in the recipes table and are linked to the user who created them. Each recipe is connected to multiple ingredients through the recipe_ingredients relationship, which defines the quantity and unit of each ingredient used.

The ingredients table stores nutritional information such as calories, protein, carbohydrates, and fat.

Users can create meal plans, which associate specific recipes with dates and meal types. The system also supports shopping lists, where users can store ingredients needed for recipes.

This relational structure enables efficient management of users, recipes, nutritional information, and personalized planning features within the platform.

<img width="1132" height="1388" alt="diagram-export-10-3-2026-12_43_14" src="https://github.com/user-attachments/assets/2511d1b2-0281-4529-9b52-288345c9fb37" />

## 1.4.  implementation diagram

Description

The implementation diagram illustrates how the Healthy Bites system components are implemented and integrated at the infrastructure level.

Users interact with the application through web or mobile browsers, which connect to the frontend hosted as a React application. Static assets are delivered through a CDN to improve performance.

Requests are routed through a load balancer that distributes traffic across multiple Django API servers to ensure scalability and reliability.

The backend services interact with the data layer, which includes a PostgreSQL primary database, a replica for redundancy, and a Redis cache for faster data access.

The system also integrates external services such as AI-based recommendation services and nutrition APIs. Additional infrastructure components include storage for images and files, notification services for email and push notifications, and monitoring tools for logs and system metrics.


<img width="1424" height="811" alt="Deployment Diagram" src="https://github.com/user-attachments/assets/9b5c1a81-b9c9-4b59-9ab7-f72c42889b5c" />



---

# 2. Mockups

## FR11 — Physical Status Classification 

Description

This interface allows the system to classify users according to their physical condition and health goals, enabling personalized recommendations.

What

Physical status categories

Health goals selection

Medical condition indicators

Confirmation button

Where

The form is displayed as an onboarding or profile configuration screen where users provide information about their health status.

How

Users select their physical condition and health goals through dropdowns or selection cards. Once submitted, the system uses this information to adapt the recommendations.


<img width="703" height="237" alt="image" src="https://github.com/user-attachments/assets/6379a744-37df-45a8-9686-428a2c2b371c" />


## FR15 — Recipe details 

Description

Displays the complete information of a selected recipe.


What

Recipe title and image

Ingredients list

Nutritional information

Preparation instructions

Cooking time

User ratings


Where

The information is organized in sections within the page, typically with the image and title at the top, followed by ingredients and instructions.


How

Users can review the ingredients, see preparation steps, and navigate to the step-by-step cooking guide.

<img width="764" height="607" alt="image" src="https://github.com/user-attachments/assets/6938a037-270f-4fd9-b006-e3d01e610280" />


## FR16 — Step-by-step recipe view 

Description

Provides a guided cooking experience by showing the preparation steps sequentially.


What

Step number

Step description

Visual reference (image or illustration)

Navigation controls (next/previous step)


Where

Each step is presented on the screen sequentially with navigation buttons for moving between steps.


How

Users follow the instructions step by step while preparing the recipe and move through the process using navigation controls.


<img width="544" height="800" alt="image" src="https://github.com/user-attachments/assets/a2c511e6-e666-4a08-b63c-dedb74b8f169" />

https://www.figma.com/make/Thr6Q3kd0qi1LCsNYt83jU/Design-recipe-step-screen?p=f&t=TjpUUXUKUbdjNcV6-0&fullscreen=1 


## FR17 — Recipe search 

Description

Allows users to search recipes based on ingredients, categories, or health goals.


What

Search bar

Filter options

Suggested results

Recipe list


Where

The search bar appears at the top of the interface, while the results are displayed below in a list or grid format.


How

Users type keywords or select filters, and the system dynamically updates the results according to the query.

<img width="715" height="64" alt="image" src="https://github.com/user-attachments/assets/5b0b244a-533c-422c-ac3c-cf0b31d76b96" />


## FR14 — Recipe Catalog

Description

This is the main screen where users can explore all available recipes.

What

Recipe cards

Categories

Nutritional indicators

Recipe images and titles


Where

Recipes are displayed in a grid layout with categories or filters available at the top or side of the interface.


How

Users can scroll through the catalog and select any recipe card to access the detailed recipe page.


## FR19 — Recipe selection

Description

Allows users to select a specific recipe from the catalog or search results.


What

Recipe card

Quick preview information

Selection button


Where

Recipe cards appear in the catalog or search results interface.


How

Users click on a recipe card to open the recipe detail view.


<img width="705" height="623" alt="image" src="https://github.com/user-attachments/assets/9050381f-9dee-4690-b3e7-d0f0a22598e9" />


## FR21 — Favorite recipes

Description

Allows users to save and manage their favorite recipes.


What

Favorite recipes list

Recipe preview cards

Remove from favorites option


Where

This screen is accessible from the user profile or navigation menu.


How

Users can add recipes to favorites from the recipe detail page and access them later from the favorites section.


<img width="1412" height="736" alt="image" src="https://github.com/user-attachments/assets/26ac4486-a067-47c2-9bfb-4e5485863cbf" />



https://www.figma.com/make/Thr6Q3kd0qi1LCsNYt83jU/Design-recipe-step-screen?t=iEYFPu6bqueW2kfs-20&fullscreen=1




## FR13 — Preference-aware recommendations

Description

The system suggests recipes based on user preferences and health goals.


What

Recommended recipe cards

Personalized suggestions

Health-based filtering


Where

Recommendations appear on the home screen or in a dedicated recommendations section.


How

The system analyzes user preferences, physical status, and past interactions to generate personalized suggestions.


<img width="246" height="335" alt="image" src="https://github.com/user-attachments/assets/3f72c9d2-0e60-46b4-9054-b1ca86cf3ff4" />



## FR25 - PLATFORM LOGO 

Description

Represents the visual identity of the Healthy Bites platform.


What

Platform logo

Brand colors and typography


Where

The logo appears in the main navigation bar, landing page, and application header.

How
The logo visually communicates the platform’s focus on healthy cooking, freshness, and accessibility.


<img width="650" height="463" alt="image" src="https://github.com/user-attachments/assets/4a9a619b-d5d5-4a47-95f7-467f95ebf50e" />


---


# Link video

[Deliverable 2 Video](https://www.canva.com/design/DAHD4cP6cEc/lxCdiPdUEZotb3q-FTUy6A/watch?utm_content=DAHD4cP6cEc&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h4447b211d3)

---