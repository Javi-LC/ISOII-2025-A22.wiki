# `Iteration 6`
> <img src="https://img.shields.io/badge/DONE%20BY%3A-GONZALO%20LÓPEZ-E3C2A6?style=flat-square&labelColor=555555" alt="Done By Gonzalo López">
## What has been done in this iteration?
The Use Case 14 has been mapped with the Functional Requirements: 24,25 and 29 , defined at [Iteration #0](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Iteration-0-(v-4.0)#4-for-system-administrators). This Use Case will be used in both our Client Application (Desktop Application) and our Server Application.

Since this iteration is part of Elaboration Phase, it means it is being developed one of the most critical use cases. In this case we will be adding the functionalities of Configure system parameter, Manage: roles and permissions by one side and  system updates by another one.

> [!IMPORTANT]
> **This is the V2.0 of the use case 14** for the V1.0 you can go [here](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Iteration-6)
> In this new version the FR 27 is going to be added to the existing clases and diagrams 

# 📚 Index
1. 🔴 **Requirements** phase - [Go to](#1--requirements)
1. 🟡 **Analysis** phase - [Go to](#2--analysis)
1. 🟢 **Design** phase - [Go to](#3--design)
1. 🔵 **Implementation** phase - [Go to](#4--implementation)
1. 🟣 **Testing** phase - [Go to](#5--testing)
---
## 1. 🔴 Requirements
### TEXTUAL ANALYSIS
In this case the client and the server app servers the same cases:

<img width="726" height="194" alt="image" src="https://github.com/user-attachments/assets/758204af-3d34-4e1d-844e-01d7922ab652" />

<img width="383" height="184" alt="image" src="https://github.com/user-attachments/assets/fca5ad47-b13f-4517-a1c2-cd2569590592" />

### USE CASE DIAGRAMS
* CLIENT

<img width="964" height="604" alt="image" src="https://github.com/user-attachments/assets/264c297b-2b55-454e-b5f1-5e891486a09f" />

* SERVER

<img width="873" height="479" alt="image" src="https://github.com/user-attachments/assets/a8c20fa9-9691-4b62-8a59-1f799d5bba34" />

### BASIC WORKFLOW

* **Client**
    1.  The System Admin selects the option Manage System Updates, Role, Permissions or Configure the System Parameters.
    2.  The app displays the corresponding interface related to the selected functionality.
    3.  The user selects an action and the app sends a request to the server.
    4.  The app receives the results from the server.
    5.  The results are displayed on screen.

* **Server**
    1.  The server app receives a request from the client app.
    2.  The server app validates the user token and checks if the user has the necessary permissions.
    3.  If the user has no permission an error is sent back.
    4.  If the user has permission the server contacts the DBSM to perform the required action.
    5.  The server generates a response with the actual results of the action.
    6.  The server sends the reply to the client app.

---
## 2. 🟡 Analysis

### Static View's Class Diagram:
* Server

<img width="713" height="445" alt="image" src="https://github.com/user-attachments/assets/4ea173ce-d1c4-4a11-b433-0cfd994e62e3" />


* Client

<img width="764" height="384" alt="image" src="https://github.com/user-attachments/assets/9a11a121-e185-4f60-a9ae-9557f1dac40f" />


### Dynamic View's Communication Diagram
* Server

    * Manage System Update:

      <img width="903" height="202" alt="image" src="https://github.com/user-attachments/assets/5d1dd94b-99df-4403-a40c-576fd1527b1d" />

    * Manage Role:

      <img width="903" height="202" alt="image" src="https://github.com/user-attachments/assets/683a67dd-70e3-4260-95dc-d0cbd1ed6170" />

    * Configure System Parameters:

      <img width="903" height="202" alt="image" src="https://github.com/user-attachments/assets/323b809c-47bc-4a68-a5b9-f8284c6a3ff5" />

    * Integrate Systems:

      <img width="776" height="144" alt="image" src="https://github.com/user-attachments/assets/81bdf7e6-036c-448c-80a4-6b40673c3506" />

* Client
    * Manage Role:

      <img width="903" height="202" alt="image" src="https://github.com/user-attachments/assets/4a928898-53e4-41a0-b1c1-a62503e7ab7b" />

    * Manage System Update:

      <img width="903" height="202" alt="image" src="https://github.com/user-attachments/assets/cd986851-9413-45ce-905b-3dce632f3827" />

    * Configure System Parameters:

      <img width="903" height="202" alt="image" src="https://github.com/user-attachments/assets/c2d0c8a0-c786-42d0-b36e-1be4cd706699" />

    * Integrate Systems:

      <img width="748" height="152" alt="image" src="https://github.com/user-attachments/assets/2b7b3397-24fd-4fc5-9460-42b675d6a8a0" />


---
## 3. 🟢 Design

### Static 

* Server

<img width="1446" height="651" alt="image" src="https://github.com/user-attachments/assets/690e29d0-e397-4080-ac35-e3171bab4231" />


* Client

<img width="1468" height="703" alt="image" src="https://github.com/user-attachments/assets/485e6b59-e805-49db-b395-e87d7ac1865d" />


###  Dynamic

* Server
    * Manage Role:

      <img width="812" height="509" alt="image" src="https://github.com/user-attachments/assets/5071fbe8-2fbd-4bcc-a64e-3558c77a239b" />

    * Manage System Update:

      <img width="812" height="509" alt="image" src="https://github.com/user-attachments/assets/1f4c1dc8-9880-41d6-9349-c09217d2b45b" />

    * Configure System Parameters:

      <img width="812" height="509" alt="image" src="https://github.com/user-attachments/assets/d90029ba-43fb-4693-9b9e-34d3608fae7d" />

    * Integrate System:

      <img width="750" height="520" alt="image" src="https://github.com/user-attachments/assets/b47154a1-e5d5-405b-a51d-f9a772c2193d" />

* Client
    * Manage Role:

      <img width="812" height="509" alt="image" src="https://github.com/user-attachments/assets/35ec5ba0-7eb7-43e7-b049-36bd806b09f0" />

    * Manage System Update:

      <img width="812" height="509" alt="image" src="https://github.com/user-attachments/assets/99f7c177-6ea4-40ce-bce3-faef88628adf" />

    * Configure System Parameters:

      <img width="812" height="509" alt="image" src="https://github.com/user-attachments/assets/cee7fa56-5f15-4afe-8528-c84531c02a2a" />

    * Integrate System:

      <img width="812" height="509" alt="image" src="https://github.com/user-attachments/assets/cee7fa56-5f15-4afe-8528-c84531c02a2a" />


---
## 4. 🔵 Implementation


Forwarding engineering has been applied to generate the initial source code and the programme has been implemented:

- ☁️ Server
  
  <img width="314" height="420" alt="image" src="https://github.com/user-attachments/assets/c629d9ae-ec09-47ae-978a-fe481891a229" />

- 💻 Client

  <img width="313" height="416" alt="image" src="https://github.com/user-attachments/assets/13181582-1b87-4894-b0af-6a0e10c14520" />

---
## 5. 🟣 Testing

The following tests have been generated:

- ☁️ Server

  <img width="321" height="340" alt="image" src="https://github.com/user-attachments/assets/eb5d4679-0e04-4441-8f9a-eee586946ffc" />

- 💻 Client

  <img width="301" height="264" alt="image" src="https://github.com/user-attachments/assets/2b982b2a-1269-4700-b9ef-7d597097d154" />

---
# Imputation table
> Here is stated the Imputation Table for this iteration. It will be updated with the progress.

| Requirements | Analysis | Design | Implementation | Testing | **Total** |
|--------------|--------------|--------------|--------------|--------------|--------------|
| 6 hours | 10 hours | 14 hours | 16 hours | 10 hours | **56 hours** |
| 420€ | 500€| 490€ | 400€ | 100€ | **1910€** |
