# ⚙️Steps done in `Iteration 15`
> By Marcos Galán Rodríguez

* The following Functional Requirements were mapped to Use case 15 defined in [Iteration 0](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Iteration-0-(v-2.1)).
  * **FR.26** Audit activities.
  * **FR.28** Generate global statistics and usage reports.


# 📚Index
1. 🔴 Requirements phase - [Go to](#1--Requirements)
2. 🟡 Analysis phase - [Go to](#2--Analysis)
3. 🟢 Design phase - [Go to](#3--Design)
4. 🔵 Implementation phase - [Go to](#4--Implementation)
5. 🟣 Testing phase - [Go to](#5--Testing)


***
## 1. 🔴 Requirements
> This phase includes the development of the following task on our visual paradigm file.
* **Textual analysis** of the requirements. Equal for 💻 Client and ☁️ Server.
<img width="706" height="145" alt="image" src="https://github.com/user-attachments/assets/2288c9a2-801d-45bf-a167-3a0183d3a2b7" />
<img width="1573" height="251" alt="image" src="https://github.com/user-attachments/assets/56a7e93a-f947-4b04-9113-9d0b9fca5215" />


* **Use Case Diagrams** 
    * ☁️ Server

    <img width="699" height="429" alt="image" src="https://github.com/user-attachments/assets/f33b8cd3-ebc7-456e-8927-fb55d2879a9c" />

    * 💻 Client

    <img width="772" height="301" alt="image" src="https://github.com/user-attachments/assets/f8f3bf6f-660f-4fd9-8066-dc5438a48afa" />


* **Basic Workflow**
    * ☁️ **Server**
        1. Receives the request from the Client to audit activities or generate reports.
        2. Validates administrator permissions and instructs the DBMS.
        3. DBMS queries the logs, calculates statistics, or retrieves usage data
        4. Returns the generated report or audit data to the Client.Clubs* data.
    
    * 💻 **Client**
        1. System Administrator sends a request to the Server (e.g., "View Audit Logs", "Generate Usage Report").
        2. Receives and displays the report or data visualization.
---
## 2. 🟡 Analysis
> This phase includes the development of the following task on our visual paradigm file.

- **Static View Class Diagram**

  - ☁️ Server

    <img width="661" height="289" alt="image" src="https://github.com/user-attachments/assets/7c7c92fc-86cb-424d-8633-e07c9a26b00e" />
  - 💻 Client

    <img width="729" height="280" alt="image" src="https://github.com/user-attachments/assets/193e9968-72b1-4d8f-b8c7-4ef0f32d232e" />

- **Dynamic View Communication Diagram**

  - ☁️ Server

    <img width="901" height="193" alt="image" src="https://github.com/user-attachments/assets/d5ce876e-10de-4ce1-867d-9da9b89cc6b5" />

  - 💻 Client

    <img width="846" height="230" alt="image" src="https://github.com/user-attachments/assets/ff6d2212-391a-4811-bb4d-401e4db82a82" />
---
## 3. 🟢 Design
> This phase includes the development of the following task on our visual paradigm file.

- **Static View Design Class Diagram**

  - ☁️ Server

    <img width="1287" height="497" alt="image" src="https://github.com/user-attachments/assets/d369f79c-9374-4185-b612-64cd7929168a" />

  - 💻 Client

    <img width="1257" height="562" alt="image" src="https://github.com/user-attachments/assets/26479e5d-6f09-491c-985e-b4e88bbf14e1" />

- **Dynamic View Sequence Diagram**

  - ☁️ Server

    <img width="845" height="442" alt="image" src="https://github.com/user-attachments/assets/7685adc4-9a4d-40e0-b17f-1fe704852f7c" />

  - 💻 Client

    <img width="1006" height="645" alt="image" src="https://github.com/user-attachments/assets/8aebb89d-dd59-4fae-b78e-b087435c1246" />
---
## 4. 🔵 Implementation

Forwarding engineering has been applied to generate the initial source code and the programme has been implemented:

- ☁️ Server
  
  <img width="340" height="483" alt="image" src="https://github.com/user-attachments/assets/2c54451d-5f04-4737-a370-2429a94a6e37" />

- 💻 Client

  <img width="330" height="483" alt="image" src="https://github.com/user-attachments/assets/0a64ed41-0f57-4b98-90be-579f349467aa" />

---
## 5. 🟣 Testing

The following tests have been generated:

- ☁️ Server

  
  <img width="331" height="562" alt="image" src="https://github.com/user-attachments/assets/09fd801e-2e17-4c09-941e-365cacef6c5e" />


- 💻 Client

  
  <img width="341" height="405" alt="image" src="https://github.com/user-attachments/assets/766145d1-c4e2-4421-a6fd-60ffc552d1bd" />



# Imputation table
> Here is stated the Imputation Table for this iteration. It will be updated with the progress of the component.

| Requirements | Analysis | Design | Implementation | Testing | **Total** |
|--------------|--------------|--------------|--------------|--------------|--------------|
| 5 hours | 10 hours | 10 hours | 20 hours | 16 hours | **61hours** |
| 350€ | 460€ | 460€ | 500€ | 160€ | **2060€** |