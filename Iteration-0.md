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

# Mapping FRs into Use Cases (UCs)

- The priority is in the format 1(high), 2(medium), 3(low)
- For every FR only one UC is elaborated.

| Req# | UC | PRIORITY | R | Analysis | Design | Implementation | Testing |
|---|---|---|---|---|---|---|---|
| 1 | UC.1 | 3 | 2 | 5 | 11 | 26 | 77 |
| 2 | UC.2 | 2 | 3 | 6 | 12 | 24 | 74 |
| 3 | UC.3 | 3 | 1 | 4 | 9 | 22 | 68 |
| 4 | UC.4 | 3 | 1 | 5 | 13 | 27 | 81 |
| 5 | UC.5 | 2 | 1 | 4 | 3 | 5 | 8 |
| 6 | UC.6 | 2 | 3 | 4 | 5 | 7 | 10 |
| 7 | UC.7 | 2 | 2 | 3 | 5 | 10 | 15 |
| 8 | UC.8 | 1 | 3 | 6 | 3 | 5 | 10 |
| 9 | UC. 9 | 2 | 2 | 5 | 6 | 6 | 18 |
| 10 | UC. 10 | 1 | 3 | 6 | 6 | 10 | 20 |
| 11 | UC. 11 | 1 | 3 | 6 | 6 | 6 | 20 |
| 12 | UC. 12 | 2 | 2 | 5 | 10 | 10 | 22 |
| 13 | UC. 13 | 2 | 1 | 7 | 10 | 15 | 30 |
| 14 | UC. 14 | 1 | 2 | 5 | 7 | 12 | 20 |
| 15 | UC. 15 | 1 | 4 | 8 | 9 | 15 | 25 |
| 16 | UC. 16 | 1 | 4 | 5 | 6 | 10 | 15 |
| 17 | UC. 17 | 1 | 3 | 6 | 5 | 8 | 15 |
| 18 | UC. 18 | 3 | 1 | 5 | 6 | 10 | 20 |
| 19 | UC. 19 | 3 | 1 | 6 | 7 | 12 | 25 |
| 20 | UC. 20 | 3 | 2 | 7 | 8 | 15 | 30 |
| 21 | UC. 21 | 3 | 1 | 7 | 4 | 8 | 10 |
| 22 | UC. 22 | 3 | 2 | 7 | 5 | 9 | 12 |
| 23 | UC. 23 | 2 | 2 | 6 | 4 | 8 | 10 |
| 24 | UC. 24 | 3 | 1 | 7 | 4 | 9 | 11 |
| 25 | UC. 25 | 3 | 1 | 5 | 6 | 10 | 15 |
| 26 | UC. 26 | 2 | 2 | 5 | 7 | 9 | 17 |
| 27 | UC. 27 | 3 | 3 | 6 | 6 | 10 | 14 |
| 28 | UC. 28 | 2 | 2 | 3 | 4 | 10 | 15 |
| 29 | UC. 29 | 3 | 1 | 5 | 5 | 8 | 15 |

# Visual Paradigm

## Client Diagram

![Use Case Diagram1](https://github.com/user-attachments/assets/215d1f29-ea4b-431c-927e-27c12eb0c23d)

## Server Diagram

![Use Case Diagram2](https://github.com/user-attachments/assets/03497b41-8e88-4205-9bf2-f78d2c6e62ef)
