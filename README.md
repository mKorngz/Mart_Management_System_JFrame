<div align="center">

🛒 MartManagement

A comprehensive Java desktop application for managing supermarket and retail mart operations.

[![Java](https://img.shields.io/badge/Java-JDK%2017%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![IDE](https://img.shields.io/badge/IDE-NetBeans%20%7C%20IntelliJ%20%7C%20Eclipse-1B6AC6?style=for-the-badge&logo=apache-netbeans-ide&logoColor=white)](https://netbeans.apache.org/)
[![Database](https://img.shields.io/badge/Database-UCanAccess%20%28MS%20Access%29-A4373A?style=for-the-badge&logo=microsoftaccess&logoColor=white)](https://ucanaccess.sourceforge.net/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](#license)

Features • Getting Started • Project Structure • Product Catalog • Contributing

</div>



📋 Overview

MartManagement is an end-to-end retail and supermarket management system built in Java and backed by Microsoft Access via UCanAccess. Designed to streamline daily store workflows, it provides store administrators and cashiers with intuitive interfaces to track stock levels, process point-of-sale transactions, and manage customer and employee records.



✨ Features

📦 Inventory & Product Management: Add, update, categorize, and monitor product stock levels in real time.
💳 Sales & Point of Sale (POS): Record sales transactions, generate itemized receipts, and track order histories.
👥 Customer & Staff Records: Maintain customer profiles and manage employee roles, credentials, and store access.
🏪 Daily Store Operations: Support routine administrative workflows, stock adjustments, and catalog browsing.



⚙️ Requirements

Before running the project, ensure you have the following installed:

Java Development Kit (JDK): JDK 8 or higher (JDK 17+ recommended)
Java IDE: Apache NetBeans (recommended for Swing/GUI forms), IntelliJ IDEA, or Eclipse
Database Driver: UCanAccess JDBC driver and its required dependency JARs (ucanaccess, jackcess, hsqldb, commons-lang3, commons-logging)
Database File: Microsoft Access database (.accdb or .mdb)



🚀 Getting Started

Follow these steps to set up and run the project locally:

Clone the repository


git clone https://github.com/mKorngz/Mart_Management_System_JFrame.git
cd Mart_Management_System_JFrame

Open in your IDE

Launch NetBeans or your preferred Java IDE.
Select File > Open Project and choose the cloned MartManagement directory.

Configure UCanAccess & Database Path

Verify that all UCanAccess library JARs are added to your project's classpath/libraries.
Update the .accdb or .mdb file path in your JDBC connection string:


String url = "jdbc:ucanaccess://path/to/your/database.accdb";

Build and Run

Clean and build the project (Shift + F11 in NetBeans).
Run the main application entry class (F6 in NetBeans).



📂 Project Structure

While exact package names may vary depending on your build setup, the codebase follows a standard modular Java architecture:

MartManagement/
├── src/
│   ├── model/          # Data entities (Product, Sale, Customer, Staff)
│   ├── dao/            # UCanAccess JDBC persistence & database connection
│   ├── service/        # Core business logic & calculations
│   └── ui/             # Swing/JavaFX GUI forms, menus, and screens
├── database/           # Microsoft Access database file (.accdb / .mdb)
├── lib/                # UCanAccess & dependency JAR libraries
├── Product Photo/      # Sample catalog imagery (41 JPG assets)
└── README.md



🖥️ Usage

Start the application from your IDE or run the compiled .jar executable.
Log in using a valid staff or administrator account.
Navigate through the main dashboard menus to:
Browse or restock items in Inventory.
Process customer checkouts in Sales / POS.
Register or update records in Customers & Staff.



🖼️ Product Photos

The Product Photo/ directory includes 41 sample JPG product images organized by department prefix for easy catalog seeding and UI testing:

Category
Prefixes
Included Items
Bakery
ba1–ba3
Bread, cookie, fruit pie
Beverages
be1–be7
Water, juice, cola, tea, coffee
Dairy
d1–d5
Milk, cheese, yoghurt, butter, cream
Grains
g1–g5
Rice, pasta, cereal, wheat flour, oat flour
Household
h1–h6
Detergent, shampoo, soap, lotion, toothpaste, tissue
Instant Foods
i1–i5
Noodle, pasta, pizza, burger, fried rice
Meat & Seafood
m1–m5
Chicken, beef, pork, fish, seafood
Vegetables
v1–v5
Carrot, potato, onion, spinach, tomato

Tip: All product filenames follow the convention <prefix><ProductName>.jpg (for example, ba1Bread.jpg), making it straightforward to map image paths dynamically in Java.



🤝 Contributing

Contributions, issues, and feature requests are welcome!

Fork the repository.
Create your feature branch (git checkout -b feature/AmazingFeature).
Commit your changes (git commit -m 'Add some AmazingFeature').
Push to the branch (git push origin feature/AmazingFeature).
Open a Pull Request with a clear description of your updates.



📝 License

Distributed under the MIT License. See LICENSE for more information 
