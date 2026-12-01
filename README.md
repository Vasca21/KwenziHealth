# KwenziHealth
An ASP.NET MVC application built with C# for managing Employee Share Ownership Plans, featuring role-based access control and session management.
# KweziHealth ESOP

**Employee Share Ownership Plan Management System**

## 📌 Project Overview

KweziHealth ESOP is an ASP.NET MVC web application designed to support the management of an Employee Share Ownership Plan (ESOP). The system provides role-based access for administrators and staff members, allowing users to access functionality according to their assigned roles.

The application demonstrates the implementation of MVC architecture, session management, role-based access control, and service-based data management using C# and ASP.NET.

## 🚀 Features

- **User Access Management:** Supports different user roles, including System Administrator and Staff Member.
- **Role-Based Access Control:** Restricts access to functionality based on user permissions.
- **Administrator Management:** Provides administrative functionality through the AccessController.
- **Staff Management:** Handles staff-related functionality through the StaffController.
- **Session Management:** Implements session-based user management with a 30-minute session timeout.
- **In-Memory Data Management:** Uses an InMemoryDbContext to manage application data during runtime.
- **MVC Architecture:** Separates application logic, user interface, and data management.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| C# | Backend development |
| ASP.NET MVC | Web application framework |
| .NET | Application platform |
| Razor Views | User interface development |
| HTML & CSS | Frontend structure and styling |
| In-Memory Data Context | Runtime data management |
| Visual Studio | Development environment |

## 🏗️ Project Structure

```text
KweziHealth.ESOP/
│
├── Controllers/
│   ├── AccessController.cs
│   └── StaffController.cs
│
├── Services/
│   └── InMemoryDbContext.cs
│
├── Views/
│   ├── Access/
│   └── Staff/
│
├── Models/
│
├── Program.cs
│
└── KweziHealth.ESOP.csproj
```

*Note: This is a representative project structure. Adjust it to match your actual repository.*

## 👥 User Roles

### 1. System Administrator
- Accesses administrative functionality.
- Manages relevant system operations.
- Has administrator-level permissions.

### 2. Staff Member
- Accesses staff-related functionality.
- Interacts with the system according to assigned permissions.

## ⚙️ Installation and Setup

### Prerequisites

- Visual Studio 2022 or compatible IDE.
- .NET SDK compatible with the project.
- Basic knowledge of C# and ASP.NET MVC.

### Steps to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/KweziHealth-ESOP.git
```

2. Navigate to the project directory:

```bash
cd KweziHealth.ESOP
```

3. Open the `.csproj` file using Visual Studio.

4. Restore the required dependencies:

```bash
dotnet restore
```

5. Build the application:

```bash
dotnet build
```

6. Run the application:

```bash
dotnet run
```

7. Open the local URL displayed in the terminal or browser.

## 🔐 Session Management

The application implements session-based management with a configured session timeout of 30 minutes.

## 🧠 Technical Concepts Demonstrated

- Model-View-Controller (MVC) architecture.
- Object-Oriented Programming (OOP).
- C# backend development.
- Role-Based Access Control (RBAC).
- Session configuration and management.
- Dependency Injection.
- Service-based application design.
- In-memory data handling.

## 🎯 Project Objectives

The primary objective of KweziHealth ESOP is to demonstrate the development of a structured web application using ASP.NET MVC while applying software engineering principles, maintainable code practices, and secure role-based access.

## 👨‍💻 Developer

**Blessing**

Software Engineering Student | Aspiring Software Engineer


---
