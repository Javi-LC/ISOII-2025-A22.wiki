# ⚙️ Steps done in `Iteration 9` 
> 🧑‍💻 By **Sardor Kurbonmurodov**

- The following Functional Requirements were mapped to Use case 6 defined in [Iteration 0](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Iteration-0-(v-2.1)/e304e6da2bcb6f510102a4251bba422fabe0a550).

  - **FR.12** - Manage recommended reading lists for courses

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

<img width="705" height="304" alt="Снимок экрана 2025-12-04 в 01 46 39" src="https://github.com/user-attachments/assets/62be18ff-114b-44ed-9925-4de47fd62b80" />

- Textual requirement analysis completed.
- User stories derived for use case (recommended reading lists for courses)

---

### 📌 Use Case Diagram

- ☁️ Server  

<img width="824" height="355" alt="Снимок экрана 2025-12-04 в 01 32 25" src="https://github.com/user-attachments/assets/8859b3a1-77f8-4ed4-a5b6-862471f279a4" />

- 💻 Client 

<img width="662" height="347" alt="Снимок экрана 2025-12-04 в 01 25 19" src="https://github.com/user-attachments/assets/1a5e4199-6e52-41e4-8ada-cf030e022c04" />

- **Basic Workflow**

  - ☁️ Server

<img width="779" height="116" alt="Снимок экрана 2025-12-04 в 01 31 45" src="https://github.com/user-attachments/assets/a4b984cb-92b8-4c2b-b0e5-df2c95df0b9f" />

  - 💻 Client

<img width="769" height="114" alt="Снимок экрана 2025-12-04 в 01 22 21" src="https://github.com/user-attachments/assets/81d9ad33-588e-4bb7-91f9-58dbc3270c80" />

---

## 2. 🟡 Analysis

### 🔍 Static View – Class Diagram

- ☁️ Server  

<img width="827" height="669" alt="Снимок экрана 2025-12-04 в 23 35 18" src="https://github.com/user-attachments/assets/6bdfcd97-6413-40ba-ae30-af2aa3e76ce5" />

- 💻 Client  

<img width="761" height="475" alt="Снимок экрана 2025-12-04 в 23 45 26" src="https://github.com/user-attachments/assets/452700d9-157a-4835-9054-df327915aca3" />

---

### 🔁 Dynamic View – Sequence Diagram

- ☁️ Server  

<img width="1144" height="242" alt="Снимок экрана 2025-12-05 в 00 17 39" src="https://github.com/user-attachments/assets/0c8e5765-acf5-4dd1-8c4d-86ccd6b613cf" />

- 💻 Client  

<img width="1175" height="205" alt="Снимок экрана 2025-12-05 в 00 29 52" src="https://github.com/user-attachments/assets/72e7c07b-abd3-4c99-8c37-dbc3fef6c814" />

---

## 3. 🟢 Design

> Server responsibility: Validation, business logic, domain rules, persistence. 
> Client responsibility: UI interaction, request preparation, sending requests, rendering results.

- **Static View Design Class Diagram**

  - ☁️ Server

<img width="1041" height="660" alt="Снимок экрана 2025-12-19 в 12 57 13" src="https://github.com/user-attachments/assets/ab78b490-d4f6-4ff2-8464-cf0c813e5d33" />

  - 💻 Client

<img width="1111" height="222" alt="Снимок экрана 2025-12-19 в 18 43 50" src="https://github.com/user-attachments/assets/734bbdd0-d684-4110-9287-e681eebcf3cc" />

- **Dynamic View Sequence Diagram**

  - ☁️ Server

<img width="1149" height="520" alt="Снимок экрана 2025-12-19 в 20 06 56" src="https://github.com/user-attachments/assets/1074af45-9cb4-4e7d-9f91-efecc9488472" />

  - 💻 Client

<img width="1216" height="419" alt="Снимок экрана 2025-12-19 в 20 27 16" src="https://github.com/user-attachments/assets/a74ef3f5-5b4c-490b-abf6-ef287a4afdcb" />

---

## 4. 🔵 Implementation

Forwarding engineering has been applied to generate the initial source code and the programme has been implemented:

- ☁️ Server
  
<img width="307" height="243" alt="Снимок экрана 2025-12-19 в 21 01 55" src="https://github.com/user-attachments/assets/1d3a539c-be0c-432b-b39f-09690b70fc18" />

- 💻 Client

<img width="304" height="245" alt="Снимок экрана 2025-12-19 в 21 02 52" src="https://github.com/user-attachments/assets/7c028789-513a-499e-a7d1-7ff131ecadfd" />

---

## 5. 🟣 Testing

The following tests have been generated:

- ☁️ Server
- 💻 Client

<img width="274" height="290" alt="Снимок экрана 2025-12-19 в 21 15 33" src="https://github.com/user-attachments/assets/54310be4-ccba-482a-a080-d6ccafae6de9" />

---

## 📊 Imputation Table

| Phase            | Hours  | Cost (€)  |
|------------------|--------|-----------|
| Requirements     | 4 hrs  | € 280     |
| Analysis         | 8 hrs  | € 400     |
| Design           | 12 hrs | € 420     |
| Implementation   | 16 hrs | € 400     |
| Testing          | 16 hrs | € 112     |
| **Total So Far** | **57** hrs | **€ 1612** |
