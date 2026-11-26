# Android Mobile Applications

[![Language: Kotlin](https://img.shields.io/badge/Language-Kotlin-7F52FF.svg?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84.svg?logo=android&logoColor=white)](https://developer.android.com/)
[![Build: Gradle](https://img.shields.io/badge/Build-Gradle-02303A.svg?logo=gradle&logoColor=white)](https://gradle.org/)
[![UI: Jetpack & Material](https://img.shields.io/badge/UI-Jetpack%20%26%20Material-4285F4.svg?logo=google&logoColor=white)](https://material.io/develop/android)

A consolidated monorepo housing native Android mobile applications built with **Kotlin**. Each application explores core Android software engineering concepts—ranging from dynamic layout management and adaptive UI grids to real-time reactive calculations and rich cultural content presentation.

---

## 📱 Consolidated Applications Overview

| Project | Description & Core Features | Key Android Components & APIs | Showcase |
| :--- | :--- | :--- | :--- |
| **[BookList](projects/BookList)** | **Book Catalog & Reader UI:** Designed a book catalog app featuring scrollable lists in both linear and grid layouts. Integrated detailed book profiles with cover images, author information, and metadata, enabling seamless navigation between views. | `RecyclerView`, dynamic `GridLayoutManager` (3-column) vs `LinearLayoutManager` toggling, `Intent` data propagation, custom `ItemAdapter` | <img src="projects/BookList/assets/image_1.png" width="90" alt="BookList Linear"/> <img src="projects/BookList/assets/image_2.png" width="90" alt="BookList Grid"/> |
| **[CurrencyExchange](projects/CurrencyExchange)** | **Dynamic Multi-Currency Converter:** Developed a dynamic currency conversion app supporting multiple currencies with real-time calculations. Implemented interactive input fields and country flags for an intuitive user experience. | `TextWatcher` reactive input tracking, live bidirectional conversion engine, country flag asset mapping | <img src="projects/CurrencyExchange/assets/image_1.png" width="90" alt="CurrencyExchange Blank"/> <img src="projects/CurrencyExchange/assets/image_2.png" width="90" alt="CurrencyExchange Active"/> |
| **[FaleHafez](projects/FaleHafez)** | **Fortune-Telling & Poetry App:** Created a fortune-telling app leveraging Hafez’s poetry, featuring random poem generation, a themed UI, and an "About" section for app details. | Hafez Divan poem randomization, `ScrollingMovementMethod`, custom application theme & launcher icons, modal About dialog | <img src="projects/FaleHafez/assets/image_1.png" width="90" alt="FaleHafez Home"/> <img src="projects/FaleHafez/assets/image_2.png" width="90" alt="FaleHafez Poem"/> |

---

## 📖 Deep Dives

### 1. [BookList](projects/BookList)
Designed a book catalog app featuring scrollable lists in both linear and grid layouts. Integrated detailed book profiles with cover images, author information, and metadata, enabling seamless navigation between views.
- **Dynamic Layout Switching:** Seamless runtime toggle between single-column `LinearLayoutManager` (for detailed linear browsing) and a 3-column `GridLayoutManager` (for high-density visual scanning).
- **Multi-Activity Navigation:** Inter-activity navigation using explicit Android `Intent`s, bundling book metadata (`NameStringResourceId`, `WriterStringResourceId`, `yearStringResourceId`, `editionStringResourceId`, `summeryStringResourceId`, `imageResourceId`).
- **Dynamic View Inflation:** Programmatic traversal and population of nested `LinearLayout` view hierarchies in `BookDetailsActivity`.

<p align="center">
  <img src="projects/BookList/assets/image_1.png" width="220" alt="Linear Mode" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="projects/BookList/assets/image_2.png" width="220" alt="Grid Mode" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="projects/BookList/assets/image_3.png" width="220" alt="Book Details" />
</p>

---

### 2. [CurrencyExchange](projects/CurrencyExchange)
Developed a dynamic currency conversion app supporting multiple currencies with real-time calculations. Implemented interactive input fields and country flags for an intuitive user experience.
- **Live Reactive Calculation:** Listens to user keystrokes dynamically via input listeners, recalculating cross-rates instantly across 6 supported currencies:
  - Iranian Rial (IRR)
  - US Dollar (USD)
  - Canadian Dollar (CAD)
  - British Pound (GBP)
  - Euro (EUR)
  - UAE Dirham (AED)
- **Flag Asset Mapping:** Visual association of each currency field with its respective nation flag for clean user experience.

<p align="center">
  <img src="projects/CurrencyExchange/assets/image_1.png" width="230" alt="Currency Exchange Initial" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="projects/CurrencyExchange/assets/image_2.png" width="230" alt="Currency Exchange Active Conversion" />
</p>

---

### 3. [FaleHafez](projects/FaleHafez)
Created a fortune-telling app leveraging Hafez’s poetry, featuring random poem generation, a themed UI, and an "About" section for app details.
- **Poetry Randomization Engine:** Algorithmic selection and display of ghazals from the Divan of Hafez upon user interaction.
- **Persian Typography & Scroll Physics:** Integration of `ScrollingMovementMethod` with scrollable text views to handle long poetic stanzas gracefully.
- **Custom App Branding:** Custom application theme, color palette, launcher icons, and an informative metadata modal ("About" dialog).

<p align="center">
  <img src="projects/FaleHafez/assets/image_1.png" width="180" alt="Home Screen" />
  &nbsp;&nbsp;
  <img src="projects/FaleHafez/assets/image_2.png" width="180" alt="Random Ghazal" />
  &nbsp;&nbsp;
  <img src="projects/FaleHafez/assets/image_3.png" width="180" alt="About Dialog" />
  &nbsp;&nbsp;
  <img src="projects/FaleHafez/assets/image_4.png" width="180" alt="App Theme and Icon" />
</p>

---

## 🏗️ Repository Architecture

```text
android-mobile-applications/
├── .gitignore
├── README.md                                # Root monorepo overview
└── projects/
    ├── BookList/                            # Scrollable list & grid catalog application
    │   ├── README.md                        # Original project documentation (preserved)
    │   ├── assets/                          # Localized image assets (3 screenshots)
    │   ├── build.gradle                     # Project-level Gradle build script
    │   ├── settings.gradle
    │   └── app/
    │       └── src/main/java/com/example/booklist/
    │           ├── MainActivity.kt          # RecyclerView & layout toggle logic
    │           ├── BookDetailsActivity.kt   # Intent receiver & dynamic layout inflation
    │           ├── adaptor/ItemAdapter.kt   # ViewHolder and list item binding
    │           ├── DataSource/              # Book catalog data definitions
    │           └── model/Book.kt            # Data model
    ├── CurrencyExchange/                    # Multi-currency live conversion app
    │   ├── README.md                        # Original project documentation (preserved)
    │   └── assets/                          # Localized image assets (2 screenshots)
    └── FaleHafez/                           # Fortune-telling & Hafez poetry app
        ├── README.md                        # Original project documentation (preserved)
        ├── assets/                          # Localized image assets (4 screenshots)
        ├── build.gradle                     # Project-level Gradle build script
        ├── settings.gradle
        └── app/
            └── src/main/java/com/example/falehafiz/
                └── MainActivity.kt          # Randomization, scrolling & dialog listeners
```

---

## 🛠️ Development & Tooling

- **Language:** Kotlin
- **Build System:** Gradle (Android Gradle Plugin 7.3+)
- **Target Platform:** Android SDK (API Level 24+ recommended)
- **Supported IDEs:** [Android Studio Electric Eel+](https://developer.android.com/studio) or IntelliJ IDEA with Android plugin

### Opening a Project in Android Studio
Each project inside `projects/` contains its own Gradle build configuration. To open any sub-project:
1. Launch **Android Studio**.
2. Select **File > Open...**.
3. Navigate to `android-mobile-applications/projects/<ProjectName>` (e.g., `projects/BookList`).
4. Wait for Gradle sync to complete, then connect a physical device or launch an Android Emulator (AVD).
5. Click **Run > Run 'app'** (`Shift + F10`).

---

## 📜 Commit History & Preservation Note
All projects in this monorepo were consolidated using `git subtree`, retaining their complete, un-squashed Git commit history and author metadata from their original standalone repositories.
