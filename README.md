# KAIROVA

**Your Life. Organized. In One Place.**

> Produced by **YUGAI** · CEO & Founder: **Yugant Patil**

**KAIROVA** is a 100% offline-first, privacy-focused native Android personal life-management application built with **Kotlin**, **Jetpack Compose**, **Material 3**, and **Room SQLite**. It unifies daily reminders, personal lending/borrowing records, shopping lists, product warranties, and quick notes into a sleek obsidian dark interface—with **no internet permission, no cloud dependency, no accounts, and no ads**.

---

## Key Features

### 1. Unified Command Dashboard
- Time-of-day greeting, current date, and Today's Overview (`Due Today`, `Overdue`, `Expiring Soon`)
- Live snapshots for **Money Owed to Me**, **Money I Owe**, **Upcoming Reminders**, **Active Shopping Lists**, **Expiring Warranties**, and **Recent Quick Captures**
- Floating **Quick Capture** button accessible from main screens

### 2. Smart Reminders
- Create, edit, complete, and delete reminders with categories (`Personal`, `Work`, `Shopping`, `Payments`, `Important`, `Other`)
- Filter by `Upcoming`, `Overdue`, `Completed`, or `All`
- Local notifications via `AlarmManager` with `Mark Done` notification action, duplicate prevention, and automatic rescheduling across device reboots and timezone changes
- Transparent permission checks for `POST_NOTIFICATIONS` and `SCHEDULE_EXACT_ALARM` with approximate fallback handling

### 3. Money Tracker
- Record money **Lent** or **Borrowed** with person name, date, optional due date, and notes
- Supports **Unpaid**, **Partially Paid**, and **Paid** statuses with partial payment increments
- Exact decimal currency calculations using `BigDecimal` (INR `₹` default, configurable multi-currency in Settings)

### 4. Shopping Lists
- Create and manage multiple shopping lists
- Add items with custom quantities, optional estimated prices, and purchase check-offs
- Automatic live calculation of total and remaining estimated costs

### 5. Warranty & Expiry Vault
- Track product name, brand, purchase date, warranty duration, expiry date, price, serial number, and notes
- Filter by `Active`, `Expiring Soon`, and `Expired`, plus offline search
- Attach purchase receipt photos via Android's System Photo Picker, stored privately inside app storage
- Periodic local expiry alerts powered by `WorkManager`

### 6. Quick Capture
- One-tap instant capture for notes, ideas, important info, quick tasks, and personal snippets
- Pin important notes, categorize, search, and edit offline

### 7. Global Search & Local Backup
- **Global Offline Search:** Search across Reminders, Money Records, Shopping Lists/Items, Warranties, and Quick Notes
- **JSON Backup & Restore:** Export and restore all records and preferences via Android's Storage Access Framework (`Merge` or `Replace All` inside Room transactions)

---

## Privacy & Offline Architecture

- **Zero Internet Permission:** `android.permission.INTERNET` is not declared in the app manifest
- **Local-Only Storage:** All data and receipt images remain strictly on-device in Room/SQLite, Preferences DataStore, and private internal storage
- **Works in Airplane Mode:** All core features operate fully offline

---

## Tech Stack

- **Language:** Kotlin 2.1.0
- **UI:** Jetpack Compose + Material 3 (Dark Obsidian default, optional Light & System modes)
- **Architecture:** Clean Data / Domain / UI layers with `ViewModel` & `StateFlow`
- **Database:** Room 2.6.1 (SQLite) + KSP
- **Preferences:** Jetpack DataStore
- **Background & Alarms:** `AlarmManager`, `BroadcastReceiver` (boot/timezone), `WorkManager`
- **Minimum SDK:** Android 8.0 (API 26) · **Target SDK:** Android 15 (API 35)

---

## Build & Run

1. Open the project in Android Studio (or configure `JAVA_HOME` to JDK 17 and `ANDROID_HOME` to Android SDK 35).
2. Run unit tests:
   ```bash
   ./gradlew testDebugUnitTest
   ```
3. Build the debug APK:
   ```bash
   ./gradlew assembleDebug
   ```
   The APK is generated at `app/build/outputs/apk/debug/app-debug.apk`.

---

## Credits

- **Produced by:** YUGAI
- **CEO & Founder:** Yugant Patil
