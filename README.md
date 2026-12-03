# 🏠 WG Manager — Smart Shared Living

> **Course:** App Development with Android — HWR Berlin, Winter 2025/26  
> **Author:** Jean Yves Nkwane · **Supervisor:** Prof. Holger Zimmermann  

[![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4?logo=jetpack-compose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Firebase](https://img.shields.io/badge/Firebase-Realtime_DB-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Android](https://img.shields.io/badge/Android-8.0%2B_(API_26)-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Java 17](https://img.shields.io/badge/Java-17_LTS-ED8B00?logo=openjdk&logoColor=white)](https://adoptium.net/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Download APK](https://img.shields.io/badge/Download_APK-v1.0_Release-3DDC84?style=for-the-badge&logo=android&logoColor=white)](release/app-debug.apk)

---

## 📥 Direct APK Download

Ready to test on your Android device?

👉 **[Download Latest APK (v1.0)](release/app-debug.apk)** *(~23.2 MB)*

> **Installation Quick Guide:**
> 1. Download `app-debug.apk` directly on your Android phone or transfer via USB.
> 2. Open the file and tap **Install** *(allow "Install unknown apps" if prompted)*.
> 3. Launch the app and log in using any of the [Demo Credentials](#-demo-credentials) below!

---

## 📱 About

**WG Manager** is a comprehensive Android app for managing shared apartments (*Wohngemeinschaft*).  
It digitizes every aspect of co-living — from shopping lists and cleaning schedules to finance tracking, a shared vault, and even smart home scene control.

Built with **Kotlin**, **Jetpack Compose (Material 3)**, and **Firebase**, the app features **20 screens**, **16 data models**, and a **role-based access system** (User / Admin / Super Admin).

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🔐 Authentication
- Demo-ready credentials per role
- Login / Register / Password Reset / 2FA UI

### 📊 Dashboard
- Roommate status overview
- Quick actions & next event

### 🛒 Shopping Management
- Shared shopping list with prices
- Fair cost splitting & debt settlement

### 🧹 Cleaning Schedule
- Task rotation between roommates
- Streak system & XP points

### 📅 Calendar
- Shared WG calendar
- Event types: Party, Quiet Time, Visitors

### 🍽️ Meal Planner
- Weekly plan with recipes
- Auto-generated ingredient list for shopping

</td>
<td width="50%">

### 🏪 Pantry
- Inventory tracking (Full / Low / Empty)

### 💰 Recurring Costs
- Monthly costs with automatic per-person split

### 🔒 Vault
- Shared sensitive data (WiFi, IBAN, door code)

### 🏆 Wall of Fame
- Leaderboard with Kudos/Shame system & badges

### 🎁 Rewards Shop
- Redeem points for WG perks

### 📋 Blackboard
- Complaints, praise & polls with voting

### 🏠 Smart Home
- Scene control (Movie Night, Party Mode, Study Time)

### 👤 And More...
- Guest passes, WG Finder, Onboarding, Analytics, Super Admin Panel

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Language** | Kotlin 2.2.10 |
| **UI Framework** | Jetpack Compose (Material 3) |
| **JDK Version** | Java 17 LTS (Eclipse Temurin) |
| **Architecture** | Single-Activity, state-based navigation |
| **Cloud Database** | Firebase Realtime Database |
| **Authentication** | Demo accounts (Firebase Auth partially integrated) |
| **Min. Android** | API 26 (Android 8.0) |
| **Target SDK** | API 35 (Android 15) |
| **Build System** | Gradle 9.1 (Kotlin DSL), AGP 9.0 |

### Data Flow

```mermaid
graph LR
    A[App Start] --> B{Firebase Available?}
    B -->|Yes| C[Load from Firebase]
    B -->|No| D[Load Mock Data]
    C --> E[App State Ready]
    D --> E
    E --> F[20 Screens via Compose Navigation]
```

---

## 📂 Project Structure

```
app/src/main/java/com/example/wgmanager/
├── MainActivity.kt                    # Entry point, navigation, theme
├── data/
│   ├── DataStore.kt                   # Central data store (16 data classes, 10 enums)
│   ├── FirebaseSync.kt                # Firebase Realtime DB operations
│   ├── FirebaseAuthManager.kt         # Firebase Authentication wrapper
│   ├── LocalDatabase.kt               # SQLite cache (prepared, not active)
│   ├── Localization.kt                # DE/EN translations
│   └── PdfExporter.kt                 # PDF export for shopping lists
├── ui/
│   ├── navigation/AppScreen.kt        # Enum of all 20 screens
│   ├── components/CommonComponents.kt # Reusable UI building blocks
│   ├── theme/                         # Material 3 theme, colors, typography
│   └── screens/                       # 20 screens (one file each)
│       ├── LoginScreen.kt             # Auth flow
│       ├── DashboardScreen.kt         # Main screen after login
│       ├── ShoppingScreen.kt          # Shopping + finances + pantry
│       ├── CleaningScreen.kt          # Cleaning schedule with rotation
│       ├── CalendarScreen.kt          # Shared WG calendar
│       ├── MealPlannerScreen.kt       # Meal plan + recipes
│       ├── VaultScreen.kt             # Shared passwords/IBAN
│       ├── RewardsScreen.kt           # Rewards shop
│       ├── WallOfFameScreen.kt        # Leaderboard
│       ├── BlackboardScreen.kt        # Complaints & polls
│       ├── CrewScreen.kt              # Member management
│       ├── RecurringCostsScreen.kt    # Fixed monthly costs
│       ├── GuestPassScreen.kt         # Guest access passes
│       ├── SmartHomeScreen.kt         # Smart home scenes
│       ├── AnalyticsScreen.kt         # Statistics
│       ├── ProfileScreen.kt           # Profile & settings
│       ├── WGFinderScreen.kt          # Find & join a WG
│       ├── OnboardingScreen.kt        # New roommate onboarding
│       ├── SystemPanelScreen.kt       # Super Admin panel
│       └── SplashScreen.kt            # Loading screen
```

---

## 📊 Data Models

<details>
<summary><strong>16 Data Classes</strong> (click to expand)</summary>

| Class | Description |
|-------|-------------|
| `User` | User with role, points, status, theme |
| `WG` | Shared apartment with rules & budget |
| `ShoppingItem` | Shopping article with price & buyer |
| `Task` | Cleaning task with assignment & streak |
| `Ticket` | Complaint, praise, or poll |
| `CalendarEvent` | Calendar event with type & emoji |
| `Recipe` | Recipe with ingredients & difficulty |
| `MealPlanDay` | One day in the meal plan |
| `VaultItem` | Stored secret (WiFi, IBAN, etc.) |
| `RewardItem` | Reward in the points shop |
| `JoinRequest` | Request to join a WG |
| `RecurringCost` | Monthly fixed cost |
| `GuestPass` | Guest access code |
| `SmartScene` | Smart home scene |
| `OnboardingItem` | Onboarding step |
| `PantryItem` | Pantry inventory item |

</details>

---

## 🚀 Getting Started

### Prerequisites

- [Java Development Kit (JDK 17)](https://adoptium.net/)
- [Android Studio](https://developer.android.com/studio) (Ladybug or newer)
- Android SDK 26+ (Target SDK 35)
- A Firebase project (optional — app includes pre-configured mock data)

### Build & Run via Terminal

```bash
# Clone the repository
git clone https://github.com/Nejy190501/wg-manager-android-compose.git
cd wg-manager-android-compose

# Build the debug APK
./gradlew assembleDebug

# Output location:
# app/build/outputs/apk/debug/app-debug.apk
```

Or open directly in Android Studio: `File → Open...` and select the project directory.

### 🔑 Demo Credentials

> Password for all demo accounts: `1234`

| Role | Email | Access |
|------|-------|--------|
| 👤 User | `max@wg.com` | Standard roommate with WG |
| 🛡️ Admin | `admin@wg.com` | Admin rights in the WG |
| ⚡ Super Admin | `super@wg.com` | System panel access |
| 🆕 New User | `new@wg.com` | Starts in WG Finder / Onboarding |

---

## 🎨 Design System

The app uses a custom **Material 3 Design System** with a purple/violet primary palette.  
See [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) for the complete specification including:
- Color palette & semantic colors
- Spacing system (4dp grid)
- Typography hierarchy
- Animation tokens & transitions
- Component styles (buttons, cards, chips)

---

## 📐 Flow Diagram

See [ABLAUFDIAGRAMM.md](ABLAUFDIAGRAMM.md) for the complete app architecture and flow diagram with Mermaid visualizations.

---

## 👤 Author

**Jean Yves Nkwane**  
🎓 B.Sc. Business Informatics (*Wirtschaftsinformatik*) @ Hochschule für Wirtschaft und Recht Berlin (HWR Berlin)  
- 💼 [LinkedIn](https://www.linkedin.com/in/yves-nkwane-587ab720b)  
- 📂 [GitHub Profile](https://github.com/Nejy190501)  
- ✉️ [jynkwa@gmail.com](mailto:jynkwa@gmail.com)  

**Academic Supervisor:** Prof. Holger Zimmermann — HWR Berlin  

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Made with 💜 using Kotlin & Jetpack Compose · HWR Berlin · 2026
</p>


---

## 🔒 Security & Production Notes

- **Demo Data Only:** `firebase_database.json` and the prefilled login credentials (`1234`) are strictly academic demonstration fixtures using fictional accounts.
- **Backup Hardening:** `android:allowBackup="false"` is enabled in `AndroidManifest.xml` to prevent unintended local data extraction via ADB.
- **Production Checklist:** Before deploying outside a university demo, enable full **Firebase Authentication** (replacing client-side demo passwords), enforce authenticated **Firebase Realtime Database Rules** (`auth != null`), and encrypt sensitive *Vault* fields with Android Keystore / `EncryptedSharedPreferences`.
