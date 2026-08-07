# 📱 Android Activity Lifecycle

A simple Android application developed using **Kotlin** that demonstrates the **Android Activity Lifecycle**. This project helps beginners understand how Android activities transition between different lifecycle states by displaying lifecycle callback events.

---

## 📖 Overview

The Android Activity Lifecycle defines how an activity behaves from the moment it is created until it is destroyed. This project demonstrates the execution of the lifecycle callback methods:

- `onCreate()`
- `onStart()`
- `onResume()`
- `onPause()`
- `onStop()`
- `onRestart()`
- `onDestroy()`

Understanding these methods is essential for managing application state, user interactions, and system resources efficiently. :contentReference[oaicite:0]{index=0}

---

## ✨ Features

- Built using **Kotlin**
- Demonstrates the complete Activity Lifecycle
- Beginner-friendly Android project
- Uses AndroidX libraries
- Simple and easy-to-understand code

---

## 🛠️ Technologies Used

| Technology | Version |
|------------|---------|
| Language | Kotlin |
| IDE | Android Studio |
| UI Design | XML |
| Layout | ConstraintLayout |
| Build Tool | Gradle (Kotlin DSL) |
| Minimum SDK | 24 |
| Target SDK | 34 |

---

## 📂 Project Structure

```
Android_Lifecycle/
│
├── app/
│   ├── manifests/
│   ├── kotlin+java/
│   │   └── MainActivity.kt
│   ├── res/
│   │   ├── layout/
│   │   │   └── activity_main.xml
│   │   ├── drawable/
│   │   ├── mipmap/
│   │   ├── values/
│   │   └── xml/
│   └── AndroidManifest.xml
│
├── Gradle Scripts/
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Android Studio
- Android SDK 34
- JDK 17 or later

### Installation

Clone the repository:

```bash
git clone https://github.com/swarupa-2003/Android_Lifecycle.git
```

Open the project in Android Studio, sync Gradle, and run it on an Android emulator or a physical device.

---

## 📸 Screenshots

Create a folder named **screenshots** inside your repository and add your screenshots.

### Android Studio

```markdown
![Android Studio](screenshots/project.png)
```

### Application Output

```markdown
![Application Output](screenshots/app.png)
```

---

## 🔄 Android Activity Lifecycle

```
onCreate()
      ↓
onStart()
      ↓
onResume()
      ↓
-------------------------
App Running
-------------------------
      ↓
onPause()
      ↓
onStop()
      ↓
onRestart()
      ↓
onStart()
      ↓
onResume()
      ↓
onDestroy()
```

The lifecycle callbacks are invoked automatically by the Android operating system as the activity moves between different states. :contentReference[oaicite:1]{index=1}

---

## 📚 Learning Outcomes

After completing this project, you will understand:

- Android Activity Lifecycle
- Lifecycle callback methods
- Activity state transitions
- Basic Android application structure
- Running applications using Android Emulator

---

## 🔮 Future Enhancements

- Display lifecycle events using Toast messages
- Show lifecycle logs in a TextView
- Add multiple activities
- Demonstrate Intent navigation
- Include Fragment Lifecycle example

---

## 👩‍💻 Author

**Swarupa S**

- MCA Student
- Jain (Deemed-to-be University)

GitHub: https://github.com/swarupa-2003

---

## 📄 License

This project is created for educational purposes.

---

⭐ If you found this project helpful, consider giving it a **Star** on GitHub!
