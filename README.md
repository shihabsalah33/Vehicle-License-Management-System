<div align="center">
  <h1>🚗 DVLD (Driving & Vehicle License Department) Management System</h1>
  <p><i>A robust, enterprise-grade desktop application for managing vehicle and driving licenses.</i></p>
  
  [![.NET](https://img.shields.io/badge/.NET-Framework-512BD4?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/)
  [![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)](https://docs.microsoft.com/en-us/dotnet/csharp/)
  [![SQL Server](https://img.shields.io/badge/SQL_Server-CC292B?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)](https://www.microsoft.com/sql-server)
  [![Windows Forms](https://img.shields.io/badge/Windows_Forms-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://docs.microsoft.com/en-us/dotnet/desktop/winforms/)
</div>

<br/>

## 📖 Overview
The **DVLD (Driving and Vehicle License Department)** System is a comprehensive Windows-based desktop application designed to streamline the operations of a vehicle licensing authority. It handles the complete lifecycle of driving license issuance, from managing people and users to conducting tests and issuing international/local licenses.

This project was built following industry-standard **3-Tier Architecture** and robust **Object-Oriented Programming (OOP)** principles to ensure separation of concerns, scalability, and maintainability.

---

## 🎯 Key Features

- **People & User Management:** Centralized hub to manage all registered individuals and system users with tailored permissions.
- **Application Processing:** Seamless workflow for local and international driving license applications.
- **Test Management:** Schedule, track, and record Vision, Written, and Practical driving tests.
- **License Issuance & Renewal:** Full lifecycle management including first-time issuance, renewals, replacements (Lost/Damaged), and detaining/releasing licenses.
- **Driver Profiles:** Detailed history and tracking of driver records, infractions, and active licenses.
- **Robust Authentication:** Secure login system with role management.

---


---

## 📸 Screenshots

<div align="center">
  <h3>Main Dashboard</h3>
  <img src="./Screenshots/main_dashboard.png" alt="Main Dashboard" width="800px">
  <br/>
  
  <h3>Login Page</h3>
  <img src="./Screenshots/login_screen.png" alt="Application Form" width="800px">
  <br/>
  
  <h3>License Preview</h3>
  <img src="./Screenshots/license_details.png" alt="License Card" width="400px">
</div>

---

## 🏗 System Architecture
This system is strictly designed using a **Layered (3-Tier) Architecture** to ensure low coupling and high cohesion:

1. **`DVLD` (Presentation Layer - UI):** Contains all Windows Forms, user controls, and graphical interfaces.
2. **`DVLD_Buisness` (Business Logic Layer - BLL):** Houses the core domain logic, algorithms, and validation rules. It acts as the intermediary connecting the UI and Data Access layers.
3. **`DVLD_DataAccess` (Data Access Layer - DAL):** Exclusively manages all interactions with the database using ADO.NET. It directly executes CRUD operations and provides a decoupled interface for the BLL.

---

## 🛠 Tech Stack

| Component               | Technology / Tool        | Description                               |
|-------------------------|--------------------------|-------------------------------------------|
| **Programming Language**| C#                       | Core application language                 |
| **UI Framework**        | Windows Forms (WinForms) | Desktop user interface                    |
| **Database**            | Microsoft SQL Server     | Relational database management            |
| **Data Access**         | ADO.NET                  | Database communication & query execution  |
| **IDE**                 | Visual Studio 2022+      | Primary development environment           |

---

## 🚀 Getting Started & Database Setup

To run this application locally, you must restore the included SQL Server database and configure the connection string.

### 1. Database Configuration
1. Open **Microsoft SQL Server Management Studio (SSMS)**.
2. Locate the attached SQL database script or backup (`.bak` or `.sql`) provided with this repository.
3. If it's an SQL script, execute it against your local database server to generate the scheme and initial data (Expected Database Name: `DVLD`).
4. If it's a `.bak` file, perform a database restore using SSMS.

### 2. Connection String Update
The application expects a specific connection. You can modify it to match your local SQL Server instance.
1. Open the solution in Visual Studio.
2. Navigate to `Project/DVLD_DataAccess/clsDataAccessSettings.cs`.
3. Update the `ConnectionString` variable with your server settings:
   ```csharp
   public static string ConnectionString = "Server=YOUR_SERVER_NAME;Database=DVLD;User Id=sa;Password=YOUR_PASSWORD;";
   ```
   *(For Windows Authentication, use `Server=.;Database=DVLD;Integrated Security=True;`)*

### 3. Build & Run
1. Rebuild the solution globally (Ctrl + Shift + B).
2. Ensure the startup project is set to **`DVLD`** (Presentation Layer).
3. Hit `Start` (F5) to launch the app! 

---

## 📂 Folder Structure

```text
DVLD-Project/
├── Project/
│   ├── DVLD/                   # UI Layer (Forms, UserControls, Resources)
│   ├── DVLD_Buisness/          # Business Layer (Core Application Logic)
│   └── DVLD_DataAccess/        # Data Layer (ADO.NET Data handling classes)
├── DVLD.sln                    # Visual Studio Solution File
├── .gitignore                  # Professional Git Ignore File
└── README.md                   # This Readme file
```

---

<br/>
<div align="center">
  <i>Developed with ❤️ for clean code & scalable system design.</i>
</div>
