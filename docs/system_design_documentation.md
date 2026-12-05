# Personal Diet Journal
# System Design Documentation - Week 1

**Course:** System Analysis & Design  
**Project Name:** Personal Diet Journal  
**Academic Year:** 2026

---

## 1. System Overview

Personal Diet Journal is a Flutter-based mobile application designed to help users record and review daily diet and lifestyle activities. The planned system combines meal and nutrition tracking with water, mood, energy, sleep, weight, exercise, reports, and smart insight features.

The current workspace contains a Flutter interface with in-memory mock data and a repository implementation for meal operations. Meal and food classes exist, and the dashboard is populated from mock dashboard data. A Supabase dependency or initialized Supabase connection is not confirmed in the existing code.

The README describes Supabase and PostgreSQL as the planned backend and database. Supabase Authentication and Row Level Security are also planned requirements and should not be presented as implemented until the relevant code and configuration exist.

## 2. System Architecture

![System Architecture](system_architecture.png)

The target architecture is:

```text
User -> Flutter Mobile App -> Supabase Backend -> PostgreSQL Database
```

### Confirmed Components

- Flutter and Dart mobile application.
- Dashboard, meal, navigation, and supporting UI models.
- `MockMealRepository` for in-memory meal add, update, delete, and search operations.
- Mock dashboard and food datasets.

### Planned Components

- Supabase Client integration in the Flutter application.
- Supabase Authentication for register and login.
- Supabase API/database access.
- PostgreSQL tables for the documented entities.
- Row Level Security policies to restrict records to the owning user.
- Chart and insight processing based on stored records.

The architecture diagram clearly separates confirmed and planned components. The arrow between Flutter and Supabase is therefore shown as a planned connection, not as an existing implementation.

## 3. Use Case Description

![Use Case Diagram](use_case_diagram.png)

| Use Case | Description |
|---|---|
| Register | The user creates an account; authentication integration is planned. |
| Login | The user authenticates to access personal records; authentication integration is planned. |
| View Dashboard | The user views daily summary metrics, meal summaries, and progress indicators. |
| Manage Meals | The user adds, views, updates, and deletes meals and their food items. |
| Track Calories | The user records or views calorie and nutrition intake. |
| Track Water Intake | The user records water consumption and compares it with a daily goal. |
| Track Mood | The user records and views daily mood information. |
| Track Energy | The user records and views daily energy levels or trends. |
| Track Sleep | The user records sleep duration and reviews sleep patterns. |
| Track Weight | The user records weight and views weight history. |
| Track Exercise | The user records physical activity duration and progress. |
| View Reports | The user views calorie, water, sleep, weight, mood, and other report trends. |
| View Smart Insights | The system presents insights derived from historical records. |
| Manage Profile | The user views or updates personal profile information and preferences. |

The use case model is the functional view of the proposed application. Some use cases correspond to mock UI views in the current project, while authentication and database-backed tracking remain planned unless the code confirms otherwise.

## 4. Database Entities

The README identifies six main database tables. The following descriptions distinguish existing Dart models from proposed PostgreSQL design:

### 4.1 `users`

Stores the profile and account identity of an application user.

- `id` is the proposed primary key and may correspond to a Supabase Auth identifier.
- `name`, `email`, and `created_at` are proposed fields because the README does not provide a complete schema.
- The actual implementation of a `users` table is not confirmed.

### 4.2 `food`

Stores food and nutritional reference data.

- The existing `FoodItem` Dart model confirms fields such as `id`, `name`, `category`, `servingSize`, `calories`, `protein`, `carbohydrates`, `fat`, `fiber`, and `image`.
- A PostgreSQL `food` table using these fields is a proposed design until database code or migrations confirm it.

### 4.3 `meals`

Stores one user's meal record for a particular date.

- The existing `Meal` Dart model confirms `id`, `type`, `date`, and a list of associated foods.
- `user_id` is proposed to associate meals with the owning user.
- `meal_type` and `meal_date` are proposed relational mappings of the existing `type` and `date` fields.

### 4.4 `meal_items`

Acts as a junction entity because a meal can contain many foods and a food can appear in many meals.

- `meal_id` is a proposed foreign key referencing `meals`.
- `food_id` is a proposed foreign key referencing `food`.
- `quantity` is supported by the existing `MealFood` model.
- `id` is proposed as a stable primary key for the junction record.

### 4.5 `daily_health`

Stores the user's daily water, mood, energy, sleep, exercise, calorie, and health-score records.

- This table is described as a README database entity, but no exact attributes or schema are specified.
- All displayed fields are proposed design assumptions.

### 4.6 `weight_history`

Stores weight measurements over time.

- `id`, `user_id`, `weight`, and `recorded_at` are proposed fields.
- The README confirms the purpose of weight history but does not specify a schema.

## 5. Entity Relationships

![Entity Relationship Diagram](er_diagram.png)

### One-to-Many Relationships

1. **USERS to MEALS**
   - One user can own zero or many meals.
   - Each meal belongs to exactly one proposed user.
   - `MEALS.user_id` is the proposed foreign key.

2. **USERS to DAILY_HEALTH**
   - One user can have zero or many daily health records.
   - One record belongs to exactly one user.
   - `DAILY_HEALTH.user_id` is the proposed foreign key.

3. **USERS to WEIGHT_HISTORY**
   - One user can have zero or many weight measurements.
   - One measurement belongs to exactly one user.
   - `WEIGHT_HISTORY.user_id` is the proposed foreign key.

4. **MEALS to MEAL_ITEMS**
   - One meal can contain one or many meal-item records.
   - Each meal-item record belongs to exactly one meal.
   - `MEAL_ITEMS.meal_id` is the proposed foreign key.

### Many-to-Many Relationship

**MEALS and FOOD** have a many-to-many relationship:

- A meal can contain multiple food records.
- A food record can appear in multiple meals.
- `meal_items` is the proposed junction table.
- `MEAL_ITEMS.meal_id` and `MEAL_ITEMS.food_id` are proposed foreign keys.
- `quantity` records how much of a food item is included in a meal.

## 6. Primary Keys and Foreign Keys

| Entity | Primary Key | Foreign Key(s) | Status |
|---|---|---|---|
| `users` | `id` | None | Proposed unless Supabase Auth profile table is confirmed |
| `food` | `id` | None | Existing in Dart model; relational table proposed |
| `meals` | `id` | `user_id -> users(id)` | Proposed `user_id`; existing model fields confirmed |
| `meal_items` | `id` | `meal_id -> meals(id)`, `food_id -> food(id)` | Proposed database junction design |
| `daily_health` | `id` | `user_id -> users(id)` | Proposed |
| `weight_history` | `id` | `user_id -> users(id)` | Proposed |

## 7. Design Assumptions

1. The README's Supabase/PostgreSQL architecture is a planned architecture, not proof of a live backend connection.
2. The existing Flutter project uses mock dashboard data and `MockMealRepository`; it does not confirm authentication or persistent database storage.
3. The `users.id` value should, if Supabase Auth is implemented, be consistent with the authenticated account identifier.
4. `daily_health.record_date` and `weight_history.recorded_at` should support one or more records for each user on or across dates.
5. Daily health fields for water, mood, energy, sleep, exercise, calories, and health score are proposed because the README names the entity but does not specify its schema.
6. Supabase Row Level Security should restrict each user's meals and health records to that authenticated user.
7. Meal calculations such as calories, protein, carbohydrates, fat, and fiber should be derived from the meal's food items and quantities rather than stored as duplicate values in `meal_items`.
8. Smart insights and reports are conceptual outputs derived from historical meal and health data. Their final algorithms and database views are not specified in the README or confirmed in the code.

## 8. Implementation Status Summary

| Area | Confirmed | Planned |
|---|---|---|
| Flutter UI | Dashboard and meal-related screens exist | Remaining modules described in README |
| Meal data | Dart meal and food models; in-memory mock repository | PostgreSQL meal and meal-items tables |
| Dashboard data | Mock dashboard dataset | Database-backed aggregation |
| Authentication | Not confirmed | Supabase Auth |
| Database | Not confirmed in code | Supabase PostgreSQL |
| Security | Not confirmed | Supabase Row Level Security |
| Reports and insights | Static mock UI/data in places | Database queries and calculated insights |
