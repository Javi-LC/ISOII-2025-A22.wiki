# ⚙️ Steps done in `Iteration 5` 
> 🧑‍💻 By **Sardor Kurbonmurodov**

- The following Functional Requirements were mapped to Use case 12 defined in [Iteration 0](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Iteration-0-(v-2.1)/e304e6da2bcb6f510102a4251bba422fabe0a550).
  - **FR.20** – Manage loans and returns  
  - **FR.21** – Control reservations and renewals  

These features are implemented on both the **Client Application** 💻 and **Server Application** ☁️.

---

# 📚 Index
1. 🔴 **Requirements** phase - [Go to](#1--requirements)
1. 🟡 **Analysis** phase - [Go to](#2--analysis)
1. 🟢 **Design** phase - [Go to](#3--design)
1. 🔵 **Implementation** phase - [Go to](#4--implementation)
1. 🟣 **Testing** phase - [Go to](#5--testing)  

---

## 1. 🔴 Requirements

> Common for both Client and Server

<img width="571" height="461" alt="Снимок экрана 2025-11-20 в 09 00 07" src="https://github.com/user-attachments/assets/8d1f54c8-acad-4316-8eb2-943249252e47" />

- Textual requirement analysis completed.
- User stories derived for each use case (Loan / Return / Reservation / Renewal)

---

### 📌 Use Case Diagram

- ☁️ Server  

<img width="861" height="349" alt="Снимок экрана 2025-11-20 в 09 16 02" src="https://github.com/user-attachments/assets/54095ba6-7ce7-41ed-98c3-9b0d532118e1" />

- 💻 Client 
 
<img width="835" height="407" alt="Снимок экрана 2025-11-20 в 09 17 29" src="https://github.com/user-attachments/assets/4030b051-f2af-4c92-b70e-a7ba8b28cbb5" />


- **Basic Workflow**

  - ☁️ Server

<img width="794" height="188" alt="Снимок экрана 2025-11-20 в 09 15 03" src="https://github.com/user-attachments/assets/496ed99e-170a-4320-9b68-12ab2a662f4b" />


  - 💻 Client

<img width="485" height="113" alt="Снимок экрана 2025-11-20 в 09 09 39" src="https://github.com/user-attachments/assets/bec6e1db-babf-48e2-851a-ac3ca09e1c3a" />


---

## 2. 🟡 Analysis

### 🔍 Static View – Class Diagram

- ☁️ Server  

<img width="770" height="693" alt="Снимок экрана 2025-11-20 в 09 40 48" src="https://github.com/user-attachments/assets/cf50561c-62f2-4a1d-a138-2b7679823f19" />

- 💻 Client  

<img width="1005" height="690" alt="Снимок экрана 2025-11-20 в 09 33 03" src="https://github.com/user-attachments/assets/721e02b4-dbda-43f7-a3d5-18c226a37160" />

---

### 🔁 Dynamic View – Sequence Diagram

- ☁️ Server  

<img width="1013" height="430" alt="Снимок экрана 2025-11-20 в 10 34 08" src="https://github.com/user-attachments/assets/88241b11-c38c-402a-b11b-4eac17ea7adf" />

- 💻 Client  

<img width="933" height="246" alt="Снимок экрана 2025-11-20 в 10 10 14" src="https://github.com/user-attachments/assets/ea0f7644-11d4-4f89-a8ab-9a4a1d4af371" />

---

## 3. 🟢 Design

> Interfaces created: `LoanService`, `ReservationService`  
> Client UI integrates with service layer using MVC design  
> Server follows layered architecture using DAO + Service patterns

- **Static View Design Class Diagram**

  - ☁️ Server

<img width="1279" height="388" alt="Снимок экрана 2025-11-20 в 12 08 41" src="https://github.com/user-attachments/assets/641a1bd0-4c8e-4338-95a7-c5c964cfebf4" />

  - 💻 Client

<img width="1130" height="365" alt="Снимок экрана 2025-11-20 в 11 33 42" src="https://github.com/user-attachments/assets/e15a318f-0485-4a6e-bcd5-48ac8d778da5" />

- **Dynamic View Sequence Diagram**

  - ☁️ Server

<img width="1106" height="428" alt="Снимок экрана 2025-11-20 в 20 51 52" src="https://github.com/user-attachments/assets/51bfee2a-ae75-4246-9bf3-58a27e703ff4" />

  - 💻 Client

<img width="1214" height="419" alt="Снимок экрана 2025-11-20 в 21 19 41" src="https://github.com/user-attachments/assets/f131a175-6e69-4572-89dc-e49620a56d43" />

---

## 4. 🔵 Implementation

Forwarding engineering has been applied to generate the initial source code and the programme has been implemented:

- ☁️ Server
  
<img width="240" height="264" alt="Снимок экрана 2025-12-03 в 22 29 07" src="https://github.com/user-attachments/assets/fd6f023b-e385-472e-b2bd-97cb8ed2c1fa" />

- 💻 Client

<img width="236" height="203" alt="Снимок экрана 2025-12-03 в 22 30 40" src="https://github.com/user-attachments/assets/c5bd73d7-06e3-4796-8c8a-3e9942b619c1" />

---

## 5. 🟣 Testing

The following tests have been generated:

- ☁️ Server



- 💻 Client

  <img width="437" height="358" alt="image" src="https://github.com/user-attachments/assets/ca95afba-5457-431c-bf0e-96b2a2233967" />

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
