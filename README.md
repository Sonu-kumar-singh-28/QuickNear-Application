<div align="center">

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-MVVM-orange?style=for-the-badge)

</div>
📍 QuickNear – Hyperlocal Nearby Discovery Android App

🚀 GitHub Repository:
https://github.com/Sonu-kumar-singh-28/QuickNear-Application

---

## 🚀 Overview

**QuickNear** is a modern hyperlocal Android application that helps users instantly discover nearby stores, services, and essential categories using real-time GPS location.

Built using **MVVM architecture** and **Jetpack Compose**, the app is designed to be **scalable, maintainable, and production-ready**.

🎯 **Vision:**
> "Find anything near you — faster, smarter, and more efficiently."

---

## ✨ Key Features

### 📍 Location Intelligence
- Real-time GPS-based location detection
- Nearby stores and services discovery
- Distance-based sorting system

### 🔍 Smart Search System
- Category-based filtering
- Intelligent search suggestions
- Trending and popular results

### 🏪 Store & Category System
- Dynamic and scalable categories
- Detailed store listings
- Banner-based promotions system

### 🗺️ Map Integration
- Google Maps SDK integration
- Pin-based location visualization
- Navigation support to stores

### ⚡ Modern UI Performance
- Built entirely with Jetpack Compose
- Lazy-loading optimized lists
- Reusable composable components
- Smooth and responsive UI experience

---

## 🛠️ Tech Stack

### 📱 Android Development
- Kotlin (100%)
- Jetpack Compose
- Material 3 Design System

### 🧠 Architecture
- MVVM (Model–View–ViewModel)
- Repository Pattern
- Clean Architecture principles

### 🌐 Data Layer
- Retrofit (API integration)
- Repository-based data flow
- Scalable data handling approach

### 📍 Location & Maps
- Google Maps SDK
- Fused Location Provider API

---

## 📂 Project Architecture

```
com.grocery.delivered.nearbyapp
│
├── domain/
│   ├── model/
│   │   ├── BannerModel
│   │   ├── CategoryModel
│   │   └── StoreModel
│
├── repository/
│   ├── DashboardRepository
│   └── ResultRepository
│
├── screens/
│   ├── dashboard/
│   │   ├── DashboardScreen
│   │   ├── TopBar
│   │   ├── BottomBar
│   │   ├── CategorySection
│   │   └── BannerSection
│   │
│   ├── map/
│   │   └── MapScreen
│   │
│   └── results/
│       ├── ResultList
│       ├── NearestList
│       ├── PopularList
│       └── SearchScreen
│
├── viewmodel/
├── ui.theme/
└── MainActivity.kt
```

## 🧠 Architecture Flow

```
UI (Jetpack Compose Screens)
        ↓
ViewModel
        ↓
Repository Layer
        ↓
Remote / Local Data Source
        ↓
UI State Updates
```

## 🎯 Core Modules

### 🏠 Dashboard Module
- Category browsing system
- Promotional banners
- Quick navigation shortcuts

### 🔎 Search & Results Module
- Smart search engine
- Nearest and popular listings
- Sub-category filtering

### 🗺️ Map Module
- Live location tracking
- Nearby store pins visualization
- Route navigation support

---

## ⚙️ Setup Instructions

### 1. Clone the Repository
```
git clone https://github.com/Sonu-kumar-singh-28/QuickNear-Application.git
```

### 2. Open in Android Studio
- Open project folder
- Wait for Gradle sync

### 3. Add Required API Key
Create `local.properties` file:
```
GOOGLE_MAPS_API_KEY=YOUR_API_KEY
```

---

## 📈 Future Enhancements
- 🤖 AI-powered recommendation system
- 💬 Real-time chat between users and service providers
- 🧭 Advanced navigation with live routing
- 📶 Offline caching for nearby data
- ⭐ Ratings and reviews system
- 🔔 Push notifications for deals and offers

---

## 🏆 Project Highlights
- ✔ Production-level MVVM architecture
- ✔ Fully Jetpack Compose-based UI
- ✔ Scalable and modular codebase
- ✔ Real-time location intelligence
- ✔ Clean and maintainable structure

---

## Contributors

This project is developed collaboratively by Android developers.

## 👨‍💻 Developer

**Sonu Kumar Singh**
Android Developer | Kotlin | Jetpack Compose Enthusiast

---

## 📌 License

This project is for educational and portfolio purposes only.

---

## 🚀 Final Note

QuickNear is a startup-ready hyperlocal platform concept designed to evolve into a full-scale real-world product with AI, real-time services, and location-based intelligence.
