# ⚙️ Steps done in `Iteration 12` 
> 🧑‍💻 By **Sardor Kurbonmurodov**

- The following Functional Requirements were mapped to Use case 12 defined in [Iteration 0](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Iteration-0-(v-2.1)/e304e6da2bcb6f510102a4251bba422fabe0a550).
  - **FR.20** – Manage loans and returns  
  - **FR.21** – Control reservations and renewals  

These features are implemented on both the **Client Application** 💻 and **Server Application** ☁️.

---

# 📚 Index
1. 🔴 [Requirements](#1--requirements)  
2. 🟡 [Analysis](#2--analysis)  
3. 🟢 [Design](#3--design)  
4. 🔵 [Implementation](#4--implementation)  
5. 🟣 [Testing](#5--testing)  

---

## 1. 🔴 Requirements

> Common for both Client and Server

- Textual requirement analysis completed.
- User stories derived for each use case (Loan / Return / Reservation / Renewal)

---

### 📌 Use Case Diagram

- ☁️ Server  
  ![Server Use Case Diagram](sandbox:/mnt/data/use_case_diagram.png)

- 💻 Client  
  *(Follows similar structure with client-side interactions like scan input, confirm UI, etc.)*

---

## 2. 🟡 Analysis

### 🔍 Static View – Class Diagram

- ☁️ Server  
  ![Server Class Diagram](sandbox:/mnt/data/class_diagram.png)

- 💻 Client  
  *Mirrors data representation and calls service interfaces, but no DB models*

---

### 🔁 Dynamic View – Sequence Diagram

- ☁️ Server  
  ![Server Sequence Diagram](sandbox:/mnt/data/sequence_diagram.png)

- 💻 Client  
  *User input triggers methods like `requestLoan()` or `requestRenewal()`, then sends REST requests to the server*

---

## 3. 🟢 Design

- Interfaces created: `LoanService`, `ReservationService`  
- Client UI integrates with service layer using MVC design  
- Server follows layered architecture using DAO + Service patterns

---

## 4. 🔵 Implementation

Implementation details are tracked in these GitHub Issues:
- `#23`: Implement LoanService logic
- `#24`: REST Controller for loan/reservation
- `#25`: Client-side loan form and validation

---

## 5. 🟣 Testing

Planned test coverage with:
- JUnit tests for `LoanService`, `ReservationService`
- Jacoco report will be attached in Test Phase
- Client tested using simulated user actions (e.g., reserving/returning books)

---

## 📊 Imputation Table

| Phase           | Hours | Cost (€) |
|------------------|--------|-----------|
| Requirements     | 4 hrs  | €280      |
| Analysis         | 10 hrs | €500      |
| Design           | 14 hrs | €490      |
| Implementation   | ⏳ TBD | –         |
| Testing          | ⏳ TBD | –         |
| **Total So Far** | **28** hrs | **€1270** |

---

> 🗨️ *"I am sorry but I have to tell this in Spanish"*  
> — Ismael, 2025
