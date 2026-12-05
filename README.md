
# 🌿 Personal Diet Journal
### Your Daily Food. Your Health. Your Insights.

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-Mobile%20App-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
  <img src="https://img.shields.io/badge/Dart-Programming%20Language-0175C2?style=for-the-badge&logo=dart&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-Backend-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
</p>

<p align="center">
  <b>Track Today. Analyze Tomorrow. Live Better Every Day.</b>
</p>

---

## 📖 About The Project

**Personal Diet Journal** is a Flutter-based mobile application designed to help users manage their daily diet, nutrition, and lifestyle activities in one place.

The application allows users to track their daily meals, calories, water intake, mood, energy, sleep, weight, and physical activities.

It analyzes users' daily records and provides charts, health scores, progress reports, and personalized insights to help them understand their habits and make healthier lifestyle decisions.

Our goal is to make health and diet management easier, smarter, and more organized.

---

## 🎯 Project Objectives

- Help users become more aware of their eating habits.
- Keep diet and lifestyle information in one application.
- Monitor daily calorie and nutritional intake.
- Track water consumption and sleep duration.
- Monitor mood, energy, weight, and exercise activities.
- Visualize health progress through charts and reports.
- Generate health scores based on daily healthy habits.
- Provide personalized insights based on previous records.
- Encourage users to maintain a healthier lifestyle.

---

## ✨ Key Features

### 1. 🍎 Meal Tracking
- Record daily breakfast, lunch, dinner, and snacks.
- Add food items and food portions.
- Maintain daily meal history.
- Organize food records.

### 2. 🥗 Nutrition Summary
- Calculate daily calorie intake.
- Track carbohydrates.
- Monitor protein consumption.
- Monitor fat and fiber intake.
- Display nutritional information.

### 3. 💧 Water Tracker
- Record daily water intake.
- Set daily water goals.
- Monitor water consumption progress.
- View daily water intake history.

### 4. 😊 Mood & Energy Tracker
- Record daily mood.
- Track energy levels.
- Monitor changes in mood and energy.
- Understand lifestyle patterns.

### 5. 🌙 Sleep Tracker
- Record daily sleep duration.
- Monitor sleep patterns.
- Analyze sleep history.
- Understand the relationship between sleep and energy.

### 6. ⚖️ Weight Journal
- Record body weight.
- Maintain weight history.
- Monitor weight changes.
- View weight progress through charts.

### 7. 🏃 Exercise Tracking
- Record daily physical activities.
- Track exercise duration.
- Monitor daily activity progress.
- Maintain exercise records.

### 8. ❤️ Health / Habit Score
- Generate a daily health and habit score.
- Monitor healthy lifestyle habits.
- Visualize daily progress.
- Encourage consistency.

### 9. 📊 Dashboard & Reports
- Display daily activity summaries.
- Show calorie intake charts.
- Display water intake reports.
- Visualize sleep patterns.
- Show weight progress charts.
- Display energy and mood trends.

### 10. 💡 Smart Insights
The system analyzes historical user data and provides simple personalized insights.

**Example:**
- Your energy score is higher on days with 7+ hours of sleep.
- Your water intake was below your goal on 4 days this week.
- You logged breakfast on 6 of the last 7 days.
- You tend to consume more calories on weekends.

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | Flutter |
| Programming Language | Dart |
| Backend | Supabase |
| Database | PostgreSQL (Supabase) |
| Authentication | Supabase Auth |
| API Integration | Supabase Client |
| Charts & Reports | Flutter Chart Library |
| IDE | Android Studio / VS Code |
| Platform | Android Mobile |

---

## 🗄️ Database Design

The application uses **Supabase PostgreSQL** as its database to store and manage user information, food records, meals, and health-related data.

### Main Database Tables

| Table Name | Description |
|---|---|
| `users` | Stores user profile information |
| `food` | Stores food and nutritional information |
| `meals` | Stores daily meal records |
| `meal_items` | Stores individual food items within meals |
| `daily_health` | Stores daily health and lifestyle records |
| `weight_history` | Stores users' weight records over time |

### Database Relationship Overview

- A user can have multiple meal records.
- A meal can contain multiple food items.
- Food records provide nutritional information.
- Daily health records maintain lifestyle information.
- Weight history maintains previous weight records.

---

## 🔐 Backend & Authentication

The application uses Supabase for backend services.

**Supabase provides:**

- User authentication.
- PostgreSQL database management.
- Data storage and retrieval.
- API-based database communication.
- Secure access through Row Level Security (RLS).

Each user's private records should be protected using appropriate database access policies.

---

## 📱 Application Modules

| Module | Functionality |
|---|---|
| Authentication | User registration and login |
| Dashboard | Daily health overview |
| Meal Management | Add and manage meals |
| Food Database | Food and nutrition records |
| Nutrition | Calorie and nutrient calculation |
| Water | Daily water tracking |
| Mood & Energy | Daily mood and energy records |
| Sleep | Sleep duration tracking |
| Weight | Weight history |
| Exercise | Physical activity tracking |
| Reports | Charts and progress reports |
| Smart Insights | Personalized habit analysis |
| Profile | Personal user information |

---

## 📂 Project Structure

```text
personal_diet_journal/
│
├── android/
├── ios/
├── assets/
│   ├── images/
│   ├── icons/
│   └── fonts/
│
├── lib/
│   ├── main.dart
│   │
│   ├── core/
│   │   ├── constants/
│   │   ├── theme/
│   │   └── utils/
│   │
│   ├── models/
│   │   ├── user_model.dart
│   │   ├── food_model.dart
│   │   ├── meal_model.dart
│   │   └── health_model.dart
│   │
│   ├── services/
│   │   ├── supabase_service.dart
│   │   ├── auth_service.dart
│   │   └── database_service.dart
│   │
│   ├── screens/
│   │   ├── splash/
│   │   ├── authentication/
│   │   ├── dashboard/
│   │   ├── meals/
│   │   ├── nutrition/
│   │   ├── water/
│   │   ├── mood_energy/
│   │   ├── sleep/
│   │   ├── weight/
│   │   ├── exercise/
│   │   ├── reports/
│   │   └── profile/
│   │
│   ├── widgets/
│   └── routes/
│
├── test/
├── pubspec.yaml
└── README.md
```

*Note: This is a suggested folder structure. Adjust it according to your actual implementation.*

---

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- Flutter SDK
- Dart SDK
- Android Studio or VS Code
- Git
- A Supabase account

### Step 1: Clone Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open Project

```bash
cd personal_diet_journal
```

### Step 3: Install Dependencies

```bash
flutter pub get
```

### Step 4: Configure Supabase

1. Create a project in Supabase.
2. Copy your Supabase Project URL.
3. Copy your Supabase publishable key (or legacy anon key).
4. Configure the credentials in your Flutter application.

Example initialization:

```dart
await Supabase.initialize(
  url: 'YOUR_SUPABASE_URL',
  anonKey: 'YOUR_SUPABASE_PUBLISHABLE_KEY',
);
```

Import the package:

```dart
import 'package:supabase_flutter/supabase_flutter.dart';
```

Initialize Supabase before running the application.

**Security Note:** Never place your Supabase service role key inside a Flutter application or commit private credentials to GitHub. Use Row Level Security (RLS) to protect user data.

### Step 5: Run Application

```bash
flutter run
```

---

## 📊 Reports & Visualization

The application aims to provide visual reports for:

- Daily and weekly calorie intake.
- Water consumption progress.
- Sleep duration trends.
- Weight progress.
- Energy and mood trends.
- Nutrition summaries.
- Daily health scores.

These reports help users understand their lifestyle patterns and track improvements over time.

---

## 🔮 Future Scope

The project can be expanded with the following features:

1. **Meal Planning** – Personalized daily meal plans.
2. **Automatic Grocery List** – Generate grocery lists based on meal plans.
3. **Reminder Notifications** – Reminders for meals, water, and sleep.
4. **PDF Report Generation** – Export health and nutrition reports.
5. **Achievement Badges** – Reward users for maintaining healthy habits.
6. **Cloud Synchronization** – Synchronize user data across devices.
7. **Advanced Recommendation System** – Provide more personalized food and lifestyle recommendations.

---

## 🌟 Expected Benefits

- Better awareness of daily eating habits.
- Improved nutrition management.
- Organized lifestyle monitoring.
- Better progress tracking.
- Increased motivation for healthy habits.
- Personalized insights into daily activities.
- Better understanding of health-related patterns.

---

## 👩‍💻 Development Team

This project is developed as an academic project for the **System Analysis & Design** course.

| Name | Student ID | Contribution |
|---|---|---|
| Atifa Akter Juthy | 223071080 | 40% |
| Tanvir Apple Pramanik | 241071022 | 30% |
| Sazzad Hossain | 231071005 | 30% |

### Project Supervisor

**Easrat Jahan**  
Lecturer  
Department of Computer Science & Engineering  
Shanto-Mariam University of Creative Technology (SMUCT)

---

## 🎓 Academic Information

- **Project Name:** Personal Diet Journal
- **Course:** System Analysis & Design
- **Department:** Computer Science & Engineering
- **University:** Shanto-Mariam University of Creative Technology
- **Project Type:** Flutter Mobile Application
- **Academic Year:** 2026

---

## ❤️ Our Vision

Personal Diet Journal is more than a simple food-tracking application.

It combines diet, water, sleep, mood, energy, exercise, and weight tracking into one platform.

By analyzing daily information, the system aims to help users understand their habits and make better lifestyle decisions.

<p align="center">
  <b>🌿 Track Today. Analyze Tomorrow. Live Better Every Day. 🌿</b>
</p>

<p align="center">
  Made with ❤️ by the Personal Diet Journal Team
</p>

