<p align="center">
  <img src="screenshots/icon.png" alt="FoodOrderApp Icon" width="96" />
</p>

<h1 align="center">FoodOrderApp</h1>

<p align="center">
  An Android food ordering application built with <strong>Java</strong>, <strong>Android Studio</strong>, <strong>RecyclerView</strong>, <strong>View Binding</strong>, and <strong>SQLite</strong> for local order persistence.
</p>

---

## Features

- **Menu Browsing:** Displays food items with images, prices, and descriptions using `RecyclerView` (`MainActivity`, `MainAdapter`, `MainModel`).
- **Item Details & Ordering:** View full item details, select quantity, enter customer details, and place orders (`DetailActivity`).
- **Order Management (CRUD):** View all placed orders (`OrderActivity`, `OrdersAdapter`, `OrdersModel`), update existing orders, and delete orders with confirmation prompts.
- **Local Persistence:** Stores and manages all orders locally in an on-device SQLite database (`DBHelper.java`).
- **Clean UX:** Material Design components, View Binding, and exit confirmation dialog.

---

## Tech Stack

- **Language:** Java (JDK 11)
- **IDE & Build:** Android Studio, Gradle Kotlin DSL (`build.gradle.kts`)
- **UI:** XML Layouts, View Binding, Material Design, ConstraintLayout, RecyclerView
- **Database:** SQLite (`SQLiteOpenHelper`)
- **SDK:** `minSdk 24` (Android 7.0) &bull; `compileSdk / targetSdk 35`

---

## App Screenshots

| Menu Screen | Item Details | Place Order | Order List |
| :---: | :---: | :---: | :---: |
| ![Main Menu](screenshots/1-main.jpg) | ![Item Details 1](screenshots/2-detail1.jpg) | ![Item Details 2](screenshots/2-detail2.jpg) | ![Order List](screenshots/3-order.jpg) |

| Update Order | Delete Order | Delete Confirmation | Exit Dialog |
| :---: | :---: | :---: | :---: |
| ![Update Order](screenshots/4-update.jpg) | ![Delete Order 1](screenshots/5-delete1.jpg) | ![Delete Order 2](screenshots/5-delete2.jpg) | ![Exit Confirmation](screenshots/6-exit.jpg) |

---

## Documentation & Release Assets

- **Project Proposal:** [FoodOrderApp-Proposal.pdf](docs/FoodOrderApp-Proposal.pdf)
- **APK & Demo Video:** Available under [GitHub Releases (`v1.0`)](https://github.com/Muhammad-Ahsan-089265/FoodOrderApp/releases/tag/v1.0)

---

## Project Structure

```text
app/src/main/java/com/example/foodorderapp/
├── DBHelper.java            # SQLite database helper (Create, Read, Update, Delete orders)
├── MainActivity.java        # Food menu screen
├── DetailActivity.java      # Item details, place order & update order screen
├── OrderActivity.java       # Placed orders list & delete actions
├── Adapters/
│   ├── MainAdapter.java     # RecyclerView adapter for menu items
│   └── OrdersAdapter.java   # RecyclerView adapter for placed orders
└── Models/
    ├── MainModel.java       # Menu item model
    └── OrdersModel.java     # Order record model
```

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Muhammad-Ahsan-089265/FoodOrderApp.git
   ```
2. Open the project in **Android Studio**.
3. Let Gradle sync dependencies, then run on an Android emulator or physical device (Android 7.0+ / API 24+).
