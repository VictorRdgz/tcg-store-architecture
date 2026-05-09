# TCGStore - Systems Architecture & Design

This repository serves as the **Technical Documentation and Architectural Overview** for the TCGStore project. 

> **Note:** The core source code is maintained in a private repository for commercial development purposes. This documentation is intended for architectural review and to demonstrate the engineering principles applied in the system.

---

## 🎯 Project Overview
TCGStore is a high-performance management system designed specifically for the Trading Card Game market. It addresses complex business logic such as volatile price tracking, high-concurrency inventory management, and financial balance integrity.

## 🏗️ Architectural Pattern: Clean Architecture
The system is built using **Clean Architecture** to ensure a decoupled, testable, and maintainable codebase.

### Layers:
1. **Domain:** Contains Enterprise logic, Entities, and Value Objects. Pure C# with no external dependencies.
2. **Application:** Orchestrates business rules via Use Cases (Services). Implementation of the **CQRS** pattern for clear separation of Read/Write concerns.
3. **Infrastructure:** Implementation of external concerns (SQL Server via EF Core, Identity, External API integrations for TCG prices).
4. **API / Web:** ASP.NET Core RESTful API acting as the entry point, and a modern **React** frontend for the administrative dashboard.

## 🛠️ Tech Stack
- **Backend:** .NET 8 (C#)
- **Database:** SQL Server / Entity Framework Core
- **Frontend:** React (TypeScript)
- **Principles:** SOLID, DRY, and Repository Pattern.

## 🚀 Key Engineering Challenges Solved
- **Data Integrity:** Implementing the Unit of Work pattern to ensure transactional consistency during inventory updates.
- **Scalability:** Designing a modular data layer capable of handling thousands of SKU variations with real-time price synchronization.
- **Frontend State Management:** Building a responsive dashboard to handle complex inventory data grids and real-time balance tracking.

---
*For more information about my professional background or to discuss the technical implementation of this project, feel free to reach out via [LinkedIn](https://www.linkedin.com/in/victorrodriguezcam).*
