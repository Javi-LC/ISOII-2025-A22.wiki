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
  
    <img width="827" height="361" alt="image" src="https://github.com/user-attachments/assets/ca55e110-15f8-4799-9460-bfb23c665125" />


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

    <img width="1444" height="456" alt="image" src="https://github.com/user-attachments/assets/15e354ff-b2fa-4e0a-880d-cf3905cb4b92" />


  - 💻 Client

    <img width="1656" height="477" alt="image" src="https://github.com/user-attachments/assets/f83a43fb-d380-4165-9e0c-23382d67eff1" />

- **Dynamic View Sequence Diagram**

  - ☁️ Server
 
    <img width="1436" height="580" alt="image" src="https://github.com/user-attachments/assets/8c8c6de7-0562-4aba-b2ee-e4fee5ca0480" />


  - 💻 Client

    <img width="1349" height="560" alt="image" src="https://github.com/user-attachments/assets/ea5cf574-0700-46ca-80f0-f205ab362544" />
---
## 4. 🔵 Implementation
---
## 5. 🟣 Testing
---
    
---
# Imputation table
> Here is stated the Imputation Table for this iteration. It will be updated with the progress of the component.

| Requirements | Analysis | Design | Implementation | Testing | **Total** |
|--------------|--------------|--------------|--------------|--------------|--------------|
| 6 hours | 8 hours |  hours |  hours |  hours | ** hours** |
| 580€ | € | € | € | € | **580€** |
