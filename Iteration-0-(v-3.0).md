## Introduction

**Iteration 0** was the initial setup phase for our project. The primary goal was not to write code, but to establish a clear and shared understanding of *what* we are building.

During this "foundation" iteration, our team focused on defining the project's scope and functional boundaries.

### Key Activities Completed:
* **Analyzed Functional Requirements (FRs):** We reviewed the initial list of project requirements to understand the system's expected behaviors.
* **Mapped Requirements to Use Cases (UCs):** We translated these functional requirements into a set of formal Use Cases. This process helped us identify the key actors (users) and the specific interactions they will have with the system.
* **Defined Project Scope:** By completing the Use Cases, we created a clear boundary for the project, allowing us to plan our development iterations (Iteration 1, 2, etc.) effectively.

**Outcome:** We now have a solid Use Case Model that will guide the design, development, and testing for the rest of the project.

# Funcional Requirements (FRs)

## 1. For Students
* FR.1: Browse the bibliographic catalog
* FR.2: Browse bibliographic materials relevant to each enrolled course
* FR.3: Reserve and renew loans of library materials.
* FR.4: Access resources with permission management.
* FR.5: Manage loan history.
* FR.6: Request the acquisition of bibliographic materials, both general and course-specific.
* FR.7: Receive notifications regarding loan due dates and reservation availability.
* FR.8: Request the use of physical spaces such as meeting rooms or study areas.
* FR.9: Request the use and loan of specific hardware
* FR.10: Access study groups organized by course/topic
* FR.11: Access general and specialized reading clubs

## 2. For Faculty and Researchers
* FR.12: Manage recommended reading lists for courses
* FR.13: Manage bibliographic resources and subscriptions for research projects
* FR.14: Manage study groups
* FR.15: Access usage statistics for student resources or research group members
* FR.16: Extended access to restricted resources funded by research projects.
* FR.17: Request bibliometric studies of R&D activity for specific calls (e.g., applications for Research Assessment Exercises or ANECA accreditations).

## 3. For Library Staff
* FR.18: Create, update, and delete library user accounts.
* FR.19: Create, update, and delete bibliographic records.
* FR.20: Manage loans and returns.
* FR.21: Control reservations and renewals.
* FR.22: Maintain inventory and track physical materials.
* FR.23: Generate operational reports on the use of hardware and electronic resources.

## 4. For System Administrators 
* FR.24: Configure system parameters (loan policies, schedules, etc.). 
* FR.25: Manage roles and permissions.
* FR.26: Audit activities.
* FR.27: Integrate with other university systems (e.g., academic system).
* FR.28: Generate global statistics and usage reports.
* FR.29: Manage system updates

# Application Architecture
For this application, we have decided to use a client-server architecture, where the client provides the interface for the different user roles (students, library staff, etc.), while the server manages the business logic and data access.

The MVC (Model–View–Controller) pattern is used to maintain a clear and modular structure:

* Model: data and business rules.

* View: interface presented to the user.

* Controller: coordinates requests between view and model.

This architecture facilitates scalability, maintenance, and integration with other university systems.

# Mapping FRs into Use Cases (UCs)

- The priority is in the format 1(high), 2(medium), 3(low)
- We have decided to group them by final user functionalities (i.e. UC1 groups FR.1, FR.2 and FR.4 because they all refer to access to and consultation of bibliographic resources)

## **Client Side** Use Case Map
| U.C. | FR(s)     | PRIOR | R | A | D | I | T | Total hours |
|------|------------|--------|------------|------------|------------|------------|------------|--------------|
| 1    | 1, 2, 4    | 1      | 3          | 5          | 7          | 9          | 8          | 32           |
| 2    | 3, 5, 7    | 2      | 3          | 6          | 8          | 8          | 9          | 34           |
| 3    | 6          | 2      | 3          | 5          | 7          | 8          | 8          | 31           |
| 4    | 8, 9       | 2      | 4          | 5          | 7          | 9          | 7          | 32           |
| 5    | 10, 11     | 3      | 3          | 4          | 6          | 9          | 6          | 28           |
| 6    | 12         | 2      | 2          | 4          | 6          | 8          | 8          | 28           |
| 7    | 13, 16     | 1      | 4          | 5          | 6          | 8          | 7          | 30           |
| 8    | 14         | 2      | 3          | 5          | 7          | 8          | 6          | 29           |
| 9    | 15, 17     | 3      | 3          | 5          | 7          | 8          | 5          | 28           |
| 10   | 18         | 1      | 3          | 5          | 8          | 9          | 6          | 31           |
| 11   | 19, 22     | 1      | 3          | 5          | 8          | 9          | 7          | 32           |
| 12   | 20, 21     | 1      | 4          | 6          | 8          | 8          | 8          | 34           |
| 13   | 23         | 2      | 3          | 6          | 7          | 8          | 7          | 31           |
| 14   | 24, 25, 29 | 1      | 2          | 7          | 8          | 9          | 6          | 32           |
| 15   | 26, 28     | 2      | 3          | 6          | 9          | 9          | 5          | 32           |
| 16   | 27         | 3      | 1          | 5          | 8          | 9          | 6          | 29           |

## **Server Side** Use Case Map

| U.C. | FR(s)     | PRIOR | R | A | D | I | T | Total hours |
|------|------------|--------|------------|------------|------------|------------|------------|--------------|
| 1    | 1, 2, 4    | 1      | 3          | 5          | 7          | 9          | 8          | 32           |
| 2    | 3, 5, 7    | 2      | 3          | 6          | 8          | 8          | 9          | 34           |
| 3    | 6          | 2      | 3          | 5          | 7          | 8          | 8          | 31           |
| 4    | 8, 9       | 2      | 4          | 5          | 7          | 9          | 7          | 32           |
| 5    | 10, 11     | 3      | 3          | 4          | 6          | 9          | 6          | 28           |
| 6    | 12         | 2      | 2          | 4          | 6          | 8          | 8          | 28           |
| 7    | 13, 16     | 1      | 4          | 5          | 6          | 8          | 7          | 30           |
| 8    | 14         | 2      | 3          | 5          | 7          | 8          | 6          | 29           |
| 9    | 15, 17     | 3      | 3          | 5          | 7          | 8          | 5          | 28           |
| 10   | 18         | 1      | 3          | 5          | 8          | 9          | 6          | 31           |
| 11   | 19, 22     | 1      | 3          | 5          | 8          | 9          | 7          | 32           |
| 12   | 20, 21     | 1      | 4          | 6          | 8          | 8          | 8          | 34           |
| 13   | 23         | 2      | 3          | 6          | 7          | 8          | 7          | 31           |
| 14   | 24, 25, 29 | 1      | 2          | 7          | 8          | 9          | 6          | 32           |
| 15   | 26, 28     | 2      | 3          | 6          | 9          | 9          | 5          | 32           |
| 16   | 27         | 3      | 1          | 5          | 8          | 9          | 6          | 29           |

### Use Case Diagram per role:
* For Student (UC 1, 2, 3, 4, 5)
<img width="646" height="341" alt="image" src="https://github.com/user-attachments/assets/e22a94e9-e142-41ca-9618-3cb1f0699c20" />

* For Faculty/Researcher (UC 6, 7, 8, 9)
<img width="598" height="355" alt="image" src="https://github.com/user-attachments/assets/c4993a65-a616-4195-8ee5-849b2a04302d" />

* For Library Staff (UC 10, 11, 12, 13)
<img width="641" height="321" alt="image" src="https://github.com/user-attachments/assets/a795ae09-39dd-4a21-bf64-12cb96dc2888" />

* For System Administrators (UC 14, 15, 16)
<img width="609" height="370" alt="image" src="https://github.com/user-attachments/assets/b1434c41-b848-4887-8364-d2c7e5eeb0f9" />

# Agenda for the project
The project will be divided in the 4 phases seen in UDP:

1.- The first part, Inception, named as it0,  is done in this Wiki Page.

2.- After the Elaboration part, the objective is having the System Architecture. In our problem, this is having all Functional Requirements with Priority 1. This will last 7 iterations, one per each uc with prio 1 (it1 - it7)

3.- Then, in Construction phase, all the rest of functional requirements can be found. This will be the longest phase including 9 iterations (it8 - it16).

4.- Finally, in the Transition part, final version and deployment can be found (it 17).

* Agenda agreed: [RADIT.xlsx](https://github.com/user-attachments/files/23904646/RADIT.xlsx)

<img width="2560" height="384" alt="diagrama_RADIT (1)" src="https://github.com/user-attachments/assets/ce814389-8bb9-4ee8-b387-f8b76c4613ee" />

| Component   | 8    | 9    | 10    | 11    | 12   | 13   | 14    | 15    | 16   |
|-------------|------|------|------|------|------|------|------|------|------|
| Total Hours |  60  | 62   | 64   | 56   | 62   | 64   | 56   | 56   | 58   |
| Total Price | 1970 | 2140 | 1660 | 1970 | 2050 | 2200 | 1810 | 1910 | 1770 |
| Version of the Software   | 1.1  | 1.2  | 1.3  | 1.4  | 1.5  | 1.6  | 1.7  | 1.8  | 1.9  |



> [!NOTE]
> **Schedule Update:** We need to adjust our timeline. Due to some necessary changes we are making after identifying errors in parts of the initial design, we must postpone the alpha version delivery by one week.
>
> The new planned delivery date is **21/11/25**.

> [!NOTE]
> **Schedule Update 2:** The Agenda was updated to adjust it to Ismael's inquiries and the changes will affect the BETA version of the project.
> - This Agenda only represents the BETA version. **For the previous Agenda representing the Alpha version**, the specific week planning was not present, however **you can check it [here](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Iteration-0-(v-2.1))**.

* Budget info per phase:

| Phase           | Total Hours | Price per Hour | Total Price  |
|-----------------|--------------:|----------------:|--------------:|
| Requirements    | 94          | 70,00 €         | 6.850,00 €    |
| Analysis        | 168          | 50,00 €         | 8.400,00 €    |
| Design          | 234          | 35,00 €         | 8.190,00 €   |
| Implementation  | 272          | 25,00 €         | 6.800,00 €   |
| Testing         | 222          | 10,00 €         | 2.200,00 €    |
| Inception       | —            | —               | 1.000,00 €    |
| Transition      | —            | —               | 2.000,00 €    |
| **TOTAL BUDGET**|              |                 | **35.190,00 €** |

-We have supposed that it0 has a time cost of 20h and it 17 a cost o 30h-

Therefore, to sum up our project has:
* Total hours: 1040 h
* Total cost: 35190€
