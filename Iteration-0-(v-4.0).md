# 📑 Table of Contents
1. [Introduction](#introduction)
2. [Functional Requirements (FRs)](#-functional-requirements-frs)
3. [Application Architecture](#-application-architecture)
4. [Dependencies & Component Collaboration](#-dependencies--component-collaboration)
5. [Mapping FRs into Use Cases](#-mapping-frs-into-use-cases-ucs)
6. [Agenda for the Project](#-agenda-for-the-project)
7. [Budget Info](#-budget-info-per-phase)

---

## Introduction

**Iteration 0** was the initial setup phase for our project. The primary goal was not to write code, but to establish a clear and shared understanding of *what* we are building.

During this "foundation" iteration, our team focused on defining the project's scope and functional boundaries.

### 🎯 Key Activities Completed:
* **Analyzed Functional Requirements (FRs):** We reviewed the initial list of project requirements to understand the system's expected behaviors.
* **Mapped Requirements to Use Cases (UCs):** We translated these functional requirements into a set of formal Use Cases. This process helped us identify the key actors (users) and the specific interactions they will have with the system.
* **Defined Project Scope:** By completing the Use Cases, we created a clear boundary for the project, allowing us to plan our development iterations (Iteration 1, 2, etc.) effectively.

> **Outcome:** We now have a solid Use Case Model that will guide the design, development, and testing for the rest of the project.

---

## 📋 Functional Requirements (FRs)

### 🎓 1. For Students
* `FR.1`: Browse the bibliographic catalog.
* `FR.2`: Browse bibliographic materials relevant to each enrolled course.
* `FR.3`: Reserve and renew loans of library materials.
* `FR.4`: Access resources with permission management.
* `FR.5`: Manage loan history.
* `FR.6`: Request the acquisition of bibliographic materials, both general and course-specific.
* `FR.7`: Receive notifications regarding loan due dates and reservation availability.
* `FR.8`: Request the use of physical spaces such as meeting rooms or study areas.
* `FR.9`: Request the use and loan of specific hardware.
* `FR.10`: Access study groups organized by course/topic.
* `FR.11`: Access general and specialized reading clubs.

### 🧑‍🏫 2. For Faculty and Researchers
* `FR.12`: Manage recommended reading lists for courses.
* `FR.13`: Manage bibliographic resources and subscriptions for research projects.
* `FR.14`: Manage study groups.
* `FR.15`: Access usage statistics for student resources or research group members.
* `FR.16`: Extended access to restricted resources funded by research projects.
* `FR.17`: Request bibliometric studies of R&D activity for specific calls (e.g., applications for Research Assessment Exercises or ANECA accreditations).

### 📚 3. For Library Staff
* `FR.18`: Create, update, and delete library user accounts.
* `FR.19`: Create, update, and delete bibliographic records.
* `FR.20`: Manage loans and returns.
* `FR.21`: Control reservations and renewals.
* `FR.22`: Maintain inventory and track physical materials.
* `FR.23`: Generate operational reports on the use of hardware and electronic resources.

### ⚙️ 4. For System Administrators
* `FR.24`: Configure system parameters (loan policies, schedules, etc.).
* `FR.25`: Manage roles and permissions.
* `FR.26`: Audit activities.
* `FR.27`: Integrate with other university systems (e.g., academic system).
* `FR.28`: Generate global statistics and usage reports.
* `FR.29`: Manage system updates.

---

## 🏛️ Application Architecture

For this application, we have decided to use a **client-server architecture**, where the client provides the interface for the different user roles (students, library staff, etc.), while the server manages the business logic and data access.

The **MVC (Model–View–Controller)** pattern is used to maintain a clear and modular structure:

* **Model:** Data and business rules.
* **View:** Interface presented to the user.
* **Controller:** Coordinates requests between view and model.

This architecture facilitates scalability, maintenance, and integration with other university systems.

---

## 🗺️ Mapping FRs into Use Cases (UCs)

* **Priority Format:** 1 (High), 2 (Medium), 3 (Low).
* **Grouping Strategy:** Functionalities are grouped by final user needs (e.g., UC1 groups FR.1, FR.2, and FR.4 as they all refer to access/consultation of resources).

### Client Side Use Case Map

| U.C. | FR(s) | PRIOR | R | A | D | I | T | Total Hours |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | 1, 2, 4 | 1 | 3 | 5 | 7 | 9 | 8 | **32** |
| **2** | 3, 5, 7 | 2 | 3 | 6 | 8 | 8 | 9 | **34** |
| **3** | 6 | 2 | 3 | 5 | 7 | 8 | 8 | **31** |
| **4** | 8, 9 | 2 | 4 | 5 | 7 | 9 | 7 | **32** |
| **5** | 10, 11 | 3 | 3 | 4 | 6 | 9 | 6 | **28** |
| **6** | 12 | 2 | 2 | 4 | 6 | 8 | 8 | **28** |
| **7(v2)**| 13, 16, 15, 17 | 1 | 4 | 5 | 6 | 8 | 7 | **30** |
| **8** | 14 | 2 | 3 | 5 | 7 | 8 | 6 | **29** |
| **10** | 18 | 1 | 3 | 5 | 8 | 9 | 6 | **31** |
| **11** | 19, 22 | 1 | 3 | 5 | 8 | 9 | 7 | **32** |
| **12** | 20, 21 | 1 | 4 | 6 | 8 | 8 | 8 | **34** |
| **13** | 23 | 2 | 3 | 6 | 7 | 8 | 7 | **31** |
| **14(v2)**| 24, 25, 29, 27 | 1 | 2 | 7 | 8 | 9 | 6 | **32** |
| **15** | 26, 28 | 2 | 3 | 6 | 9 | 9 | 5 | **32** |

### Server Side Use Case Map

| U.C. | FR(s) | PRIOR | R | A | D | I | T | Total Hours |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | 1, 2, 4 | 1 | 3 | 5 | 7 | 9 | 8 | **32** |
| **2** | 3, 5, 7 | 2 | 3 | 6 | 8 | 8 | 9 | **34** |
| **3** | 6 | 2 | 3 | 5 | 7 | 8 | 8 | **31** |
| **4** | 8, 9 | 2 | 4 | 5 | 7 | 9 | 7 | **32** |
| **5** | 10, 11 | 3 | 3 | 4 | 6 | 9 | 6 | **28** |
| **6** | 12 | 2 | 2 | 4 | 6 | 8 | 8 | **28** |
| **7(v2)**| 13, 16, 15, 17 | 1 | 4 | 5 | 6 | 8 | 7 | **30** |
| **8** | 14 | 2 | 3 | 5 | 7 | 8 | 6 | **29** |
| **10** | 18 | 1 | 3 | 5 | 8 | 9 | 6 | **31** |
| **11** | 19, 22 | 1 | 3 | 5 | 8 | 9 | 7 | **32** |
| **12** | 20, 21 | 1 | 4 | 6 | 8 | 8 | 8 | **34** |
| **13** | 23 | 2 | 3 | 6 | 7 | 8 | 7 | **31** |
| **14(v2)**| 24, 25, 29, 27 | 1 | 2 | 7 | 8 | 9 | 6 | **32** |
| **15** | 26, 28 | 2 | 3 | 6 | 9 | 9 | 5 | **32** |

> [!NOTE]
> **Tables updated**: Fixed the hours so they match the new Agenda.

### Use Case Diagrams per Role

| **Student** (UC 1-5) | **Faculty/Researcher** (UC 6-9) |
| :---: | :---: |
| <img width="100%" alt="Student UC" src="https://github.com/user-attachments/assets/e22a94e9-e142-41ca-9618-3cb1f0699c20" /> | <img width="100%" alt="Faculty UC" src="https://github.com/user-attachments/assets/c4993a65-a616-4195-8ee5-849b2a04302d" /> |

| **Library Staff** (UC 10-13) | **System Administrators** (UC 14-16) |
| :---: | :---: |
| <img width="100%" alt="Staff UC" src="https://github.com/user-attachments/assets/a795ae09-39dd-4a21-bf64-12cb96dc2888" /> | <img width="100%" alt="Admin UC" src="https://github.com/user-attachments/assets/b1434c41-b848-4887-8364-d2c7e5eeb0f9" /> |

---

## 🔗 Dependencies & Component Collaboration

Based on the Functional Requirements analysis, we have identified several shared components and dependencies. This ensures code reusability and a consistent behavior across the system.

```mermaid
graph TD
    %% Actors
    ST(Student)
    FA(Faculty)
    LB(Library Staff)
    AD(Admin)

    %% Shared Presentation Layer
    subgraph Presentation_Layer [Shared Presentation Layer]
        UI[Shared UI Components & Auth System]
    end

    %% Logic Layer / Modules
    subgraph Domain_Logic [Domain Logic Shared Modules]
        CAT[Catalog & Search Module<br/>FR.1, FR.12, FR.19]
        CIRC[Circulation Engine<br/>FR.3, FR.20, FR.7]
        RES[Resource Mgmt<br/>FR.8, FR.23]
        REP[Reporting & Analytics<br/>FR.15, FR.28]
    end

    %% Infra Layer
    subgraph Infrastructure [Infrastructure]
        API[Unified API Gateway / Data Access]
        DB[(Central Database)]
    end

    %% Connections
    ST --> UI
    FA --> UI
    LB --> UI
    AD --> UI

    UI --> CAT
    UI --> CIRC
    UI --> RES
    UI --> REP

    CAT --> API
    CIRC --> API
    RES --> API
    REP --> API

    API --> DB

    %% Styling
    style Presentation_Layer fill:#f9f9f9,stroke:#333,stroke-width:2px
    style Domain_Logic fill:#e1f5fe,stroke:#0277bd,stroke-width:2px
    style Infrastructure fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
```

### 1. Infrastructure Layer (Shared Data Access)
Regardless of the user role (Student, Staff, or Admin), the connection to the data source is unified.
* **API Gateway / Data Access Layer:** We will implement a centralized API. Both the "Student Client" and the "Library Staff Client" will consume the **same endpoints** to retrieve book details or check availability.
    * *Example:* When a Student searches for a book (`FR.1`) and a Staff member updates a record (`FR.19`), both communicate with the central `CatalogRepository`.

### 2. Presentation Layer (Shared UI Components)
Although roles have different permissions, they share a common visual language and interface structures.
* **Design System:** A shared library of UI components (Buttons, Forms, Alerts, Navigation Bars) will be used across all views to maintain consistency.
* **Authentication Module:** The login screen and session management (`FR.25`) are a single component shared by all actors. The system serves different content based on the token, but the entry point is identical.

### 3. Domain Logic Collaboration (Shared Business Rules)
Analyzing the FRs, we identified "Modules" where business logic is shared between different actors:

#### A. The Catalog & Search Module
* **Collaborators:** Students (`FR.1`, `FR.2`), Faculty (`FR.12`), Staff (`FR.19`).
* **Dependency:** The *Faculty View* relies on the same search engine as the *Student View*. When a Researcher manages a reading list (`FR.12`), they are essentially querying the same catalog object used by Staff for inventory (`FR.19`).

#### B. The Circulation Engine (Loans & Reservations)
* **Collaborators:** Students (`FR.3`, `FR.5`), Staff (`FR.20`, `FR.21`), System (`FR.7`).
* **Dependency:** This is a producer-consumer relationship.
    * A student creates a **Reservation Request** (`FR.3`).
    * This entity is consumed by the Staff Interface to approve/deny the loan (`FR.20`).
    * Finally, the Notification System (`FR.7`) observes this transaction to send alerts.

#### C. Resource Management (Spaces & Hardware)
* **Collaborators:** Students (`FR.8`, `FR.9`), Staff (`FR.23`).
* **Dependency:** The logic for "checking availability" is shared. The calendar component used by students to book a room (`FR.8`) is the same data source used by Staff to generate utilization reports (`FR.23`).

#### D. Reporting & Analytics Core
* **Collaborators:** Faculty (`FR.15`), Administrators (`FR.28`), Staff (`FR.23`).
* **Dependency:** A centralized "Stats Engine" component. While the *view* differs (Faculty sees their group, Admin sees global), the underlying calculation logic and database queries are shared to ensure data integrity.

---

## 📅 Agenda for the Project

The project will be divided into the 4 phases seen in UDP:

1.  **Inception (it0):** Done in this Wiki Page.
2.  **Elaboration:** The objective is having the **System Architecture**. In our problem, this is having all Functional Requirements with Priority 1. This will last 7 iterations, one per each UC with prio 1 (it1 - it7).
3.  **Construction:** All the rest of functional requirements can be found. This will be the longest phase including 9 iterations (it8 - it16).
4.  **Transition:** Final version and deployment can be found (it17).

📥 **Agenda agreed:** [RADIT.xlsx](https://github.com/user-attachments/files/23904646/RADIT.xlsx)

<img width="100%" alt="diagrama_RADIT" src="https://github.com/user-attachments/assets/ce814389-8bb9-4ee8-b387-f8b76c4613ee" />

#### Breakdown per Iteration/Component

| Component | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Total Hours** | 60 | 62 | 64 | 56 | 62 | 64 | 56 |
| **Total Price** | 1970 | 2140 | 1660 | 1970 | 2050 | 2200 | 1810 |
| **Software Ver.** | 1.1 | 1.2 | 1.3 | 1.4 | 1.5 | 1.6 | 1.7 |

> [!IMPORTANT]
> **Schedule Update:** We need to adjust our timeline. Due to some necessary changes we are making after identifying errors in parts of the initial design, we must postpone the alpha version delivery by one week.
>
> The new planned delivery date is **21/11/25**.

> [!NOTE]
> **Schedule Update 2:** The Agenda was updated to adjust it to Ismael's inquiries and the changes will affect the BETA version of the project.
> - This Agenda only represents the BETA version. **For the previous Agenda representing the Alpha version**, the specific week planning was not present, however **you can check it [here](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Iteration-0-(v-2.1))**.

---

## 💰 Budget Info per Phase

| Phase | Total Hours | Price per Hour | Total Price |
| :--- | :---: | :---: | ---: |
| Requirements | 94 | 70,00 € | 6.850,00 € |
| Analysis | 168 | 50,00 € | 8.400,00 € |
| Design | 234 | 35,00 € | 8.190,00 € |
| Implementation | 272 | 25,00 € | 6.800,00 € |
| Testing | 222 | 10,00 € | 2.200,00 € |
| Inception | — | — | 1.000,00 € |
| Transition | — | — | 2.000,00 € |
| **TOTAL** | | | **35.190,00 €** |

*Assumption: it0 has a time cost of 20h and it17 a cost of 30h.*

### 📊 Project Summary
* **Total Hours:** 1040 h
* **Total Cost:** 35,190.00 €