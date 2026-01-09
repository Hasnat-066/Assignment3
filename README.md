# MAD Assignment 3 - Android Application with REST API & SQLite

This Android application fulfills the requirements for Assignment 3 as instructed by **Instructor Muhammad Azhar**. It demonstrates proficiency in user authentication, network operations using Retrofit, local data persistence with SQLite, and dynamic UI theme management.

## 🚀 Key Features

* **Persistent User Authentication:** Implements a login system where the `isLoggedIn` state is saved using **SharedPreferences**, ensuring the user remains logged in after restarting the app.
* **Dynamic Theme Management:** Provides a user-friendly Options Menu to switch between **Light**, **Dark**, and **Custom** themes dynamically.
* **REST API Integration:** Fetches live data from the `jsonplaceholder` public API using the **Retrofit** library and **GSON** converter.
* **Offline Data Persistence (SQLite):** To ensure functionality without internet access, all fetched API data is automatically mirrored into a local **SQLite database**.
* **Advanced UI Components:**
    * **RecyclerView:** Displays the post list efficiently.
    * **Custom Adapter:** Binds the database/API data to a custom `CardView` layout.
* **Menu Implementations:** Includes **Options Menus** for settings, **Context Menus** for item-specific actions (like deletion), and **Popup Menus**.
* **In-App WebView:** Enhances the user experience by opening post details in a dedicated `WebViewActivity` using an internal browser.

## 🛠️ Technical Stack

* **Programming Language:** Java
* **Networking:** Retrofit 2.9.0 & GSON
* **Database:** SQLite (SQLiteOpenHelper)
* **Local Storage:** SharedPreferences
* **UI Framework:** Android Material Design Components (CardView, RecyclerView)

## 📱 Navigation Flow

1.  **Welcome/Login Screen:** Authenticates the user and checks for existing sessions.
2.  **Main Post List:** The primary interface displaying titles and descriptions.
    * **Sync Logic:** Fetches from the web first; if the network fails, it automatically pulls data from the local SQLite database.
    * **Long-Press Action:** Opens a Context Menu for specific list item interactions.
3.  **WebView Activity:** Launched via Intent to display external post details.

## 📸 Screenshots

Here are glimpses of the application in action, demonstrating the login screen, main interface, and theme switching capabilities across Light and Dark modes.

| Login Screen |
| :---: |
| <img src="screenshots/1.jpg" width="300" alt="Login Screen Light" /> |

| Main Activity (Light Theme) | Options Menu (Light Theme) |
| :---: | :---: |
| <img src="screenshots/3.jpg" width="300" alt="Main Activity Light" /> | <img src="screenshots/2.jpg" width="300" alt="Menu Light" /> |

| Main Activity (Dark Theme) | Options Menu (Dark Theme) |
| :---: | :---: |
| <img src="screenshots/4.jpg" width="300" alt="Main Activity Dark" /> | <img src="screenshots/5.jpg" width="300" alt="Menu Dark" /> |


## ⚙️ Project Configuration & Installation

1.  Clone the repository to your local machine.
2.  Open the project in **Android Studio (Giraffe or newer)**.
3.  Ensure your `settings.gradle` and `build.gradle` files are synced to download the necessary dependencies (Retrofit, GSON, Material Design).
4.  Run the application on an emulator with API Level 24 or higher.

---

