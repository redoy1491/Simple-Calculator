# Easy Calculator — Android App (Java)

[![Platform](https://img.shields.io/badge/Platform-Android%20(API%2021%E2%80%9334)-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Language](https://img.shields.io/badge/Language-Java%208-ED8B00?logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Gradle](https://img.shields.io/badge/Build-Gradle-02303A?logo=gradle&logoColor=white)](https://gradle.org/)

Lightweight native Android calculator application built in Java with XML Material layouts, supporting chained arithmetic operations, decimal validation, single-character backspace (`DEL`), full clear (`C`), divide-by-zero Toast protection, and day/night themes (`values-night`).

---

## Features & Implementation

- **Arithmetic & Chaining (`MainActivity.java`):** Supports addition (`+`), subtraction (`-`), multiplication (`*`), and division (`/`) including continuous chained expressions via `onOperatorClick` and `onEqualClick`.
- **Safe Input Validation:** Prevents duplicate decimal points (`onDotClick`), handles single-digit backspace (`onDeleteClick`), resets accumulator state on clear (`onClearClick`), and catches division by zero (`Toast` warning).
- **Custom Drawable UI (`res/layout/activity_main.xml`):** Styled keypad drawables (`button_bg.xml`, `operator_bg.xml`, `calculator_bg.xml`) with dark mode support (`res/values-night/themes.xml`).
- **SDK Compatibility:** `minSdk 21` (Android 5.0 Lollipop) through `compileSdk / targetSdk 34` (Android 14).

---

## Project Structure

```text
Simple-Calculator/
├── app/
│   ├── build.gradle                                      # Android dependencies & SDK config (API 21-34)
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/redoy1491/easycalculator/MainActivity.java
│       └── res/
│           ├── drawable/                                 # Custom button, operator & background shapes
│           ├── layout/activity_main.xml                  # Calculator UI layout
│           └── values/ & values-night/                   # Colors, strings, light/dark themes
├── build.gradle
├── gradle/ & gradlew / gradlew.bat
├── .gitignore
└── README.md
```

---

## Build & Run

1. Clone the repository:
   ```bash
   git clone https://github.com/redoy1491/Simple-Calculator.git
   cd Simple-Calculator
   ```
2. Open in **Android Studio** (or build via Gradle CLI):
   ```bash
   # Build debug APK (requires Android SDK configured in local.properties / ANDROID_HOME)
   ./gradlew assembleDebug
   ```
3. Run on an Android emulator or physical device (API 21+).

---

## Author

**Ashraful Islam Redoy** — Medical AI Researcher & Final-Year CSE Student, Daffodil International University

- Portfolio: [redoy1491.vercel.app](https://redoy1491.vercel.app/)
- GitHub: [@redoy1491](https://github.com/redoy1491)
- LinkedIn: [linkedin.com/in/redoy1491](https://www.linkedin.com/in/redoy1491/)
