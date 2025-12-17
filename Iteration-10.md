# ⚙️ Steps done in `Iteration 10`
> By **Jesús Alises Rico**
- The following Functional Requirements were mapped to Use case 4 defined in [Iteration 0](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Iteration-0-(v-2.1)/e304e6da2bcb6f510102a4251bba422fabe0a550#1-for-students).

  - **FR.8:** Request the use of physical spaces such as meeting rooms or study areas.
  - **FR.9:** Generate operational reports on the use of hardware and electronic resources.

This use case will be used in both 💻 Client and ☁️ Server Applications.

# 📚 Index
1. 🔴 **Requirements** phase - [Go to](#1--requirements)
1. 🟡 **Analysis** phase - [Go to](#2--analysis)
1. 🟢 **Design** phase - [Go to](#3--design)
1. 🔵 **Implementation** phase - [Go to](#4--implementation)
1. 🟣 **Testing** phase - [Go to](#5--testing)
---
## 1. 🔴 Requirements
> This phase includes the development of the following task on our visual paradigm file.

- **Textual Analysis** of the requirements. Equal for 💻 Client and ☁️ Server

  - FR.8: Request the use of physical spaces such as meeting rooms or study areas.
  - FR.9: Request the use and loan of specific hardware
  
  
  <img width="1076" height="143" alt="image" src="https://github.com/user-attachments/assets/6319b56e-1885-40fe-8c45-3548c035d3e5" />


  <img width="485" height="126" alt="image" src="https://github.com/user-attachments/assets/6eae8d90-3d86-4020-a0f4-fee0c664b100" />
- **Use Case Diagram**

  - ☁️ Server

    <img width="808" height="490" alt="image" src="https://github.com/user-attachments/assets/0a3b428e-9eb9-4d8e-8771-8b512bce2ca9" />

  - 💻 Client

    <img width="760" height="478" alt="image" src="https://github.com/user-attachments/assets/035e2780-5954-4e05-851a-fb6fa53a87d2" />

- **Basic Workflow**

  -💻 Client

       1. The User initiates an action (Book Space or Request Resource/Report).

       2.The application collects the request details (date, resource, type of space, etc.).

       3.The application sends the request to the server.

       4.The application receives the response (confirmation, denial, or the report content) and displays it to the user.

  -☁️ Server

       1.The Server receives the request from the client.

       2.It validates the user's token and permissions.

       3.If the user has permission, it queries the DBSM to:

         -Process and confirm the space reservation (FR.8).

         -Gather data to generate the report or process the resource loan (FR.9).

       4.The Server generates and sends the response back to the client.

***

## 2. 🟡 Analysis
> This phase includes the development of the following task on our visual paradigm file.

- **Static View Class Diagram**

  - ☁️ Server

    <img width="870" height="272" alt="image" src="https://github.com/user-attachments/assets/cb363863-deae-4f36-b02f-f5df65bee1e8" />

    
  - 💻 Client
  
    <img width="950" height="167" alt="image" src="https://github.com/user-attachments/assets/783d0625-34dd-4a41-a983-c44909b31c1b" />


- **Dynamic View Communication Diagram**
>To avoid having to make duplicate diagrams where only one class changes, such as reading club or study group in the following diagrams in entity classes or wherever necessary, messages, descriptions, etc., '/' will be used to denote that it refers to both functional requirements.

   - ☁️ Server

    
      <img width="899" height="250" alt="image" src="https://github.com/user-attachments/assets/e4b2a9bf-a81a-471b-ace6-689623d409ea" />


   - 💻 Client
      
      <img width="953" height="228" alt="image" src="https://github.com/user-attachments/assets/30f3e528-ebda-4f4a-bc98-78af199d9734" />
 

***
---
## 3. 🟢 Design
> This phase includes the development of the following task on our visual paradigm file.

- **Static View Design Class Diagram**

  - ☁️ Server

    <img width="1450" height="421" alt="image" src="https://github.com/user-attachments/assets/a6ff6331-7e8d-4979-9941-6ee3e192ec88" />


  - 💻 Client

    <img width="1417" height="456" alt="image" src="https://github.com/user-attachments/assets/56666dba-6268-4950-9a60-e683bd98f892" />

- **Dynamic View Sequence Diagram**

  - ☁️ Server
 
    <img width="1151" height="566" alt="image" src="https://github.com/user-attachments/assets/116f985f-577e-4961-baa3-49def4dfa49f" />


  - 💻 Client

    <img width="1151" height="566" alt="image" src="https://github.com/user-attachments/assets/de4743f8-aa2e-4c7d-9800-020ed25f74a6" />
---
## 4. 🔵 Implementation

   Forwarding engineering has been applied to generate the initial source code and the programme has been implemented:

   <img width="399" height="452" alt="image" src="https://github.com/user-attachments/assets/e8f0f223-acf3-48a1-a9fd-5b2cc0ec56d9" />

---
## 5. 🟣 Testing

   The following tests has been generated.

    
   <img width="380" height="681" alt="image" src="https://github.com/user-attachments/assets/b190a35b-4c08-487b-9a67-2fd42b99ce5e" />


---
    
---
# Imputation table
> Here is stated the Imputation Table for this iteration. It will be updated with the progress of the component.

| Requirements | Analysis | Design | Implementation | Testing | **Total** |
|--------------|--------------|--------------|--------------|--------------|--------------|
| 6 hours | 8 hours | 12 hours | 18 hours | 14 hours | ** 58 hours** |
| 580€ | 400€ | 420€ | 450€ | 140€ | **1990€** |
