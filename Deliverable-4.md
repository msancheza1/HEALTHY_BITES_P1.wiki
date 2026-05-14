# Deliverable 4 — MVP + Documentation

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

# 1. Project Requirements

The following table consolidates the project requirements considered during the development of **Healthy Bites**, a Django web application focused on healthy recipes, user profiles, BMI tracking, personalized recommendations, favorite recipes, shopping lists, and progress history.

The table includes the functional requirements defined for the project, the requirements implemented during the sprints, and the additional requirement related to user progress persistence.

| Requirement identifier | Requirement description | Priority | Developed | Sprint |
|---|---|---|---|---|
| FR01 | **User Registration.** The system shall allow a user to register using credentials. | MUST | Yes | Sprint 1 |
| FR02 | **Login.** The system shall allow a registered user to log in. | MUST | Yes | Sprint 1 |
| FR03 | **Logout.** The system shall allow a user to log out. | MUST | Yes | Sprint 1 |
| FR05 | **View Profile.** The system shall allow the user to view their nutrition profile, including health information such as weight, height, allergies, and dietary restrictions. | MUST | Yes | Sprint 1 |
| FR06 | **Record Weight.** The system shall allow the user to record their weight. | MUST | Yes | Sprint 1 |
| FR07 | **Record Height.** The system shall allow the user to record their height. | MUST | Yes | Sprint 1 |
| FR08 | **Health Conditions.** The system shall allow recording health conditions such as diabetes, cholesterol, allergies, or other relevant health information. | MUST | Yes | Sprint 1 |
| FR09 | **Dietary Preferences.** The system shall allow recording dietary preferences or restrictions such as vegetarian, gluten-free, lactose-free, diabetic-friendly options, or allergies. | MUST | Yes | Sprint 1 |
| FR10 | **Physical Status Calculation.** The system shall calculate the user's physical status based on profile data such as weight and height. | MUST | Yes | Sprint 1 |
| FR11 | **Physical Status Classification.** The system shall classify users according to their physical condition and health goals, enabling personalized recommendations. | MUST | Yes | Sprint 2 |
| FR12 | **Basic Nutrition Recommendation.** The system shall generate basic nutrition recommendations based on the user's physical status category. | MUST | Yes | Sprint 2 |
| FR13 | **Preference-Aware Recommendations.** The system shall suggest recipes based on user preferences, physical status, dietary restrictions, and health goals. | MUST | Yes | Sprint 2 |
| FR14 | **Recipe Catalog.** The system shall display the available recipe catalog using recipe cards, categories, nutritional indicators, recipe images, and recipe titles. | MUST | Yes | Sprint 2 |
| FR15 | **Recipe Details.** The system shall display complete information for a selected recipe, including image, ingredients, nutritional information, preparation instructions, cooking time, and ratings. | MUST | Yes | Sprint 2 |
| FR16 | **Step-by-Step Recipe View.** The system shall present recipe instructions as sequential cooking steps, including step number, description, visual reference, and navigation controls. | MUST | Yes | Sprint 2 and Sprint 3 |
| FR17 | **Recipe Search.** The system shall allow users to search recipes by text, ingredients, categories, or health goals. | SHOULD | Yes | Sprint 2 |
| FR18 | **Restriction-Based Filtering.** The system shall allow filtering recipes based on dietary restrictions and health-related attributes. | SHOULD | Yes | Sprint 3 |
| FR19 | **Recipe Selection.** The system shall allow users to select a specific recipe from the catalog or search results and access its detail view. | MUST | Yes | Sprint 2 |
| FR20 | **Mark as Completed.** The system shall allow users to mark a selected recipe as completed. | SHOULD | Yes | Sprint 4 |
| FR21 | **Favorite Recipes.** The system shall allow users to save, view, manage, and remove favorite recipes. | SHOULD | Yes | Sprint 2 and Sprint 3 |
| FR22 | **Automatic Shopping List.** The system shall generate a shopping list based on selected recipes or planned meals. | SHOULD | Yes | Sprint 3 |
| FR23 | **Ingredient-Based Chatbot Recommendations.** The system shall allow a chatbot to recommend recipes based on available ingredients. | COULD | Yes | sprint 4 |
| FR24 | **Ingredient Substitutions.** The system shall allow the chatbot to suggest substitutions when an ingredient is missing. | COULD | No | N/A |
| FR25 | **Platform Logo.** The system shall display the platform logo consistently across the main user interface. | SHOULD | Yes | Sprint 3 |
| DR04 | **User Progress.** The system shall store the relationship between users and recipes to support selected recipes, completed recipes, BMI records, and progress tracking. | SHOULD | Yes | Sprint 4 |

---

# 2. System Design

## 2.1. Deployment View

Healthy Bites is deployed as a web application built with Django. The user accesses the system through a modern web browser. The application uses Django views, templates, forms, models, static files, media files, and a relational database.

For development, the project uses SQLite as the database. The application also includes Bootstrap for the responsive frontend and Chart.js for BMI and progress visualization.

```mermaid
flowchart LR
    User[End User<br/>Web Browser] -->|HTTP / HTTPS| Django[Django Web Application<br/>Django 5.2]

    Django --> Templates[HTML Templates<br/>Django Templates]
    Django --> Static[Static Files<br/>CSS, JS, Images]
    Django --> Media[Media Files<br/>Recipe Images / Uploads]
    Django --> DB[(SQLite Database<br/>Development Database)]

    Django --> Accounts[accounts App<br/>Authentication and Profiles]
    Django --> Recipes[recipes App<br/>Recipe Management]
    Django --> Planner[planner App<br/>Meal Planning and Progress]

    Templates --> Bootstrap[Bootstrap 5.3<br/>Responsive UI]
    Templates --> Charts[Chart.js<br/>BMI and Progress Charts]
```

### Deployment elements

| Element | Description |
|---|---|
| End User | Person who interacts with Healthy Bites through a web browser. |
| Web Browser | Access point for the application. It displays the responsive interface. |
| Django Web Application | Main backend and frontend rendering layer of the project. |
| accounts App | Handles registration, login, logout, user profiles, BMI information, health information, and dietary preferences. |
| recipes App | Handles recipe catalog, recipe details, search, filtering, favorites, and step-by-step instructions. |
| planner App | Handles personalized recommendations, meal planning, BMI progress, and progress history. |
| SQLite Database | Development database used to persist users, profiles, recipes, favorites, BMI records, and progress information. |
| Static Files | CSS, JavaScript, images, and frontend assets. |
| Media Files | Stores uploaded or recipe-related images. |
| Bootstrap 5.3 | Frontend framework used for responsive design. |
| Chart.js | Library used to display BMI and progress charts. |

---

## 2.2. Implementation View

The system follows the MVC/MVT structure used by Django. The project is organized into Django apps that separate responsibilities: user accounts, recipes, and planning/progress.

```mermaid
flowchart TD
    UI[User Interface<br/>Django Templates + Bootstrap]

    UI --> AccountsViews[accounts Views]
    UI --> RecipesViews[recipes Views]
    UI --> PlannerViews[planner Views]

    AccountsViews --> AccountsForms[accounts Forms]
    AccountsViews --> AccountsModels[accounts Models]

    RecipesViews --> RecipesModels[recipes Models]
    RecipesViews --> RecipeTemplates[Recipe Templates]

    PlannerViews --> PlannerModels[planner Models]
    PlannerViews --> PlannerTemplates[Planner Templates]

    AccountsModels --> UserProfile[UserProfile]
    AccountsModels --> BMIRecord[BMIRecord]

    RecipesModels --> Recipe[Recipe]
    RecipesModels --> RecipeStep[RecipeStep]
    RecipesModels --> Favorite[Favorite]

    PlannerModels --> Progress[Progress / History Records]
    PlannerModels --> MealPlanning[Meal Planning Data]

    UserProfile --> Database[(Database)]
    BMIRecord --> Database
    Recipe --> Database
    RecipeStep --> Database
    Favorite --> Database
    Progress --> Database
    MealPlanning --> Database

    UI --> StaticFiles[Static Files<br/>CSS, JS, Images]
    UI --> MediaFiles[Media Files<br/>Recipe Images]
```

### Component description

| Component | Responsibility | Related requirements |
|---|---|---|
| User Interface | Displays the main screens using Django templates and Bootstrap. | FR14, FR15, FR16, FR17, FR19, FR21, FR25 |
| accounts App | Manages user registration, authentication, user profile, health data, dietary restrictions, and BMI information. | FR01, FR02, FR03, FR05, FR06, FR07, FR08, FR09, FR10, FR11 |
| recipes App | Manages recipe catalog, recipe details, recipe search, filtering, favorites, and step-by-step recipe instructions. | FR14, FR15, FR16, FR17, FR18, FR19, FR21 |
| planner App | Manages personalized recommendations, meal planning, progress history, BMI charts, and user progress. | FR12, FR13, FR20, FR22, DR04 |
| Static Files | Stores frontend resources such as CSS, JavaScript, images, and the platform logo. | FR25 |
| Media Files | Stores recipe images or uploaded files. | FR14, FR15, FR16 |
| Database | Persists users, profiles, BMI records, recipes, favorites, progress, and planning data. | DR04 and all persistence-related requirements |

### Developed requirements represented in the implementation view

| Requirement | Main implementation area |
|---|---|
| FR01 — User Registration | accounts app |
| FR02 — Login | accounts app |
| FR03 — Logout | accounts app |
| FR05 — View Profile | accounts app |
| FR06 — Record Weight | accounts app |
| FR07 — Record Height | accounts app |
| FR08 — Health Conditions | accounts app |
| FR09 — Dietary Preferences | accounts app |
| FR10 — Physical Status Calculation | accounts app |
| FR11 — Physical Status Classification | accounts app |
| FR12 — Basic Nutrition Recommendation | planner app |
| FR13 — Preference-Aware Recommendations | planner app |
| FR14 — Recipe Catalog | recipes app |
| FR15 — Recipe Details | recipes app |
| FR16 — Step-by-Step Recipe View | recipes app |
| FR17 — Recipe Search | recipes app |
| FR18 — Restriction-Based Filtering | recipes app |
| FR19 — Recipe Selection | recipes app |
| FR20 — Mark as Completed | planner app |
| FR21 — Favorite Recipes | recipes app |
| FR22 — Automatic Shopping List | planner app |
| FR25 — Platform Logo | static files and base template |
| DR04 — User Progress | planner app and database |

---

## 2.3. Data Model

The following data model represents the main persistent information required by Healthy Bites. It is based on the repository structure and the project features: user authentication, user profiles, BMI records, recipes, recipe steps, favorites, progress history, and meal planning.

```mermaid
erDiagram
    USER ||--o| USER_PROFILE : has
    USER ||--o{ BMI_RECORD : records
    USER ||--o{ FAVORITE : saves
    USER ||--o{ USER_RECIPE_PROGRESS : tracks
    USER ||--o{ MEAL_PLAN : creates

    RECIPE ||--o{ RECIPE_STEP : contains
    RECIPE ||--o{ FAVORITE : appears_in
    RECIPE ||--o{ USER_RECIPE_PROGRESS : appears_in
    RECIPE ||--o{ MEAL_PLAN_ITEM : planned_in

    MEAL_PLAN ||--o{ MEAL_PLAN_ITEM : includes
    MEAL_PLAN ||--o{ SHOPPING_LIST_ITEM : generates

    USER {
        int id PK
        string username
        string email
        string password
        datetime date_joined
        boolean is_active
    }

    USER_PROFILE {
        int id PK
        int user_id FK
        decimal weight
        decimal height
        decimal bmi
        string physical_status
        string health_goal
        text allergies
        text dietary_restrictions
        text health_conditions
        datetime created_at
        datetime updated_at
    }

    BMI_RECORD {
        int id PK
        int user_id FK
        decimal weight
        decimal height
        decimal bmi
        datetime recorded_at
    }

    RECIPE {
        int id PK
        string title
        text description
        string image
        int cooking_time
        string category
        boolean is_vegetarian
        boolean is_diabetic_friendly
        boolean is_lactose_free
        boolean is_gluten_free
        datetime created_at
        datetime updated_at
    }

    RECIPE_STEP {
        int id PK
        int recipe_id FK
        int step_number
        text instruction
        string image
    }

    FAVORITE {
        int id PK
        int user_id FK
        int recipe_id FK
        datetime created_at
    }

    USER_RECIPE_PROGRESS {
        int id PK
        int user_id FK
        int recipe_id FK
        string status
        datetime selected_at
        datetime completed_at
    }

    MEAL_PLAN {
        int id PK
        int user_id FK
        string name
        date start_date
        date end_date
        datetime created_at
    }

    MEAL_PLAN_ITEM {
        int id PK
        int meal_plan_id FK
        int recipe_id FK
        date planned_date
        string meal_type
    }

    SHOPPING_LIST_ITEM {
        int id PK
        int meal_plan_id FK
        string ingredient_name
        decimal quantity
        string unit
    }
```

### Data model explanation

| Entity | Purpose |
|---|---|
| USER | Represents the authenticated user managed by Django authentication. |
| USER_PROFILE | Stores the user's health information, including weight, height, BMI, physical status, goals, allergies, dietary restrictions, and health conditions. |
| BMI_RECORD | Stores historical BMI and weight records to support progress charts and progress history. |
| RECIPE | Stores the main recipe information, including title, description, image, category, cooking time, and dietary attributes. |
| RECIPE_STEP | Stores the ordered preparation steps for each recipe. |
| FAVORITE | Stores the relationship between users and their favorite recipes. |
| USER_RECIPE_PROGRESS | Stores user progress related to selected or completed recipes. |
| MEAL_PLAN | Represents a user's meal plan for a specific period. |
| MEAL_PLAN_ITEM | Connects recipes to a meal plan and organizes them by date or meal type. |
| SHOPPING_LIST_ITEM | Stores the ingredients generated from selected recipes or planned meals. |

### Persistence requirements covered by the data model

| Requirement | How the data model supports it |
|---|---|
| DR01 — User Persistence | The USER entity provides a unique identifier for each user. |
| DR02 — Profile Persistence | USER_PROFILE is linked to one user and stores the user's health data. |
| DR03 — Recipes with Ingredients & Steps | RECIPE and RECIPE_STEP allow complete retrieval of recipe information and instructions. |
| DR04 — User Progress | USER_RECIPE_PROGRESS, BMI_RECORD, FAVORITE, and MEAL_PLAN store the relationship between users, recipes, and progress history. |
| DR05 — Referential Integrity | Foreign keys connect users, profiles, recipes, favorites, steps, progress records, and meal plans. |

---

# 3. Usability Analysis

A usability analysis was conducted with three potential users interacting with the main features of the Healthy Bites MVP. The evaluated flows included registration, login, profile management, recipe catalog, recipe search, recipe details, step-by-step instructions, favorites, recommendations, shopping list, and progress history.

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
|---|---|---|
| User 1 was able to register and log in, but expected a clearer transition from registration to profile completion. | Add a message or redirect after registration guiding the user to complete their nutrition profile. | Yes |
| User 1 understood the profile screen, but suggested that BMI and physical status should be visually highlighted. | Display BMI and physical status using cards, labels, or visual indicators. | Yes |
| User 1 found the recipe catalog easy to access, but wanted clearer categories or filters at the top of the page. | Improve the catalog layout by placing search and filtering options in a visible section. | Yes |
| User 2 used the recipe search successfully, but expected the results to consider dietary restrictions such as vegetarian, gluten-free, lactose-free, or diabetic-friendly recipes. | Connect the search and filtering logic with the dietary attributes stored in the recipe model and user profile. | Yes |
| User 2 liked the recipe detail page, but suggested that ingredients, preparation time, and nutrition-related information should be easier to identify. | Reorganize the recipe detail page into clear sections: image, title, cooking time, ingredients, nutrition, and steps. | Yes |
| User 2 completed the step-by-step recipe flow, but the navigation buttons needed to be more visible. | Increase the size, position, and contrast of the next and previous buttons in the step-by-step view. | Yes |
| User 3 saved recipes as favorites without difficulty, but requested a clear option to remove recipes from the favorites page. | Add a visible remove-from-favorites button in the favorites list. | Yes |
| User 3 found the BMI progress history useful, but suggested that charts should be easier to interpret. | Improve chart labels, titles, and visual spacing in the progress history page. | Yes |
| User 3 considered the shopping list useful, but repeated ingredients should be grouped instead of appearing multiple times. | Consolidate repeated ingredients and sum their quantities in the generated shopping list. | Yes |
| On mobile screen sizes, some recipe cards and buttons occupied too much space. | Improve responsive design using Bootstrap utilities and more compact card spacing. | Yes |

---

## Usability analysis conclusion

The usability analysis showed that Healthy Bites is understandable for new users and supports the main MVP flows: authentication, profile management, BMI tracking, recipe exploration, recipe details, step-by-step cooking instructions, favorites, recommendations, shopping list, and progress history.

The main improvements focused on:

- Clearer onboarding after registration.
- Better visual presentation of BMI and physical status.
- More visible recipe search and filtering options.
- Clearer recipe detail organization.
- Improved step-by-step navigation.
- Easier management of favorite recipes.
- Better progress chart readability.
- Ingredient grouping in shopping lists.
- Better responsive behavior for mobile screens.

These improvements strengthen the usability of the developed requirements and directly support the main goal of the application: helping users plan healthier meals according to their physical condition, preferences, and dietary restrictions.