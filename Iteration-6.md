# `Iteration 6`
> <img src="https://img.shields.io/badge/DONE%20BY%3A-GONZALO%20LÓPEZ-E3C2A6?style=flat-square&labelColor=555555" alt="Done By Gonzalo López">
## What has been done in this iteration?
The Use Case 14 has been mapped with the Functional Requirements: 24,25 and 29 , defined at [Iteration #0](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Iteration-0-(v-2.1)#4-for-system-administrators). This Use Case will be used in both our Client Application (Desktop Application) and our Server Application.

Since this iteration is part of Elaboration Phase, it means it is being developed one of the most critical use cases. In this case we will be adding the functionalities of Configure system parameter, Manage: roles and permissions by one side and  system updates by another one.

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

<img width="717" height="169" alt="image" src="https://github.com/user-attachments/assets/0a255fcc-fecd-4fa0-ab53-7925d3d8b4d7" />

<img width="374" height="141" alt="image" src="https://github.com/user-attachments/assets/5ca5f30b-78d2-4afa-8c4f-9d871e0e4bd6" />

### USE CASE DIAGRAMS
* CLIENT

<img width="928" height="441" alt="image" src="https://github.com/user-attachments/assets/8b69cb50-79d3-4890-8745-a961204c7b07" />

* SERVER

<img width="928" height="441" alt="image" src="https://github.com/user-attachments/assets/1033f637-dcb1-41bf-9f14-3667f5138d02" />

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

<img width="655" height="437" alt="image" src="https://github.com/user-attachments/assets/2258bcd2-b95f-41fb-b713-3b8b9b4a2109" />


* Client

<img width="655" height="437" alt="image" src="https://github.com/user-attachments/assets/5a2d8b5b-1ade-4ea9-acbf-e561f07128d2" />


### Dynamic View's Communication Diagram
* Server

    * Manage System Update:

      <img width="903" height="202" alt="image" src="https://github.com/user-attachments/assets/5d1dd94b-99df-4403-a40c-576fd1527b1d" />

    * Manage Role:

      <img width="903" height="202" alt="image" src="https://github.com/user-attachments/assets/683a67dd-70e3-4260-95dc-d0cbd1ed6170" />

    * Configure System Parameters:

      <img width="903" height="202" alt="image" src="https://github.com/user-attachments/assets/323b809c-47bc-4a68-a5b9-f8284c6a3ff5" />


* Client
    * Manage Role:

      <img width="903" height="202" alt="image" src="https://github.com/user-attachments/assets/4a928898-53e4-41a0-b1c1-a62503e7ab7b" />

    * Manage System Update:

      <img width="903" height="202" alt="image" src="https://github.com/user-attachments/assets/cd986851-9413-45ce-905b-3dce632f3827" />

    * Configure System Parameters:

      <img width="903" height="202" alt="image" src="https://github.com/user-attachments/assets/c2d0c8a0-c786-42d0-b36e-1be4cd706699" />


---
## 3. 🟢 Design

### Static 

* Server

<img width="1538" height="637" alt="image" src="https://github.com/user-attachments/assets/26f84d05-1bd1-4101-a987-d636861eb4fd" />


* Client

<img width="1538" height="637" alt="image" src="https://github.com/user-attachments/assets/b14bd7ac-2f68-4bbb-9830-7c78c0f0a976" />


###  Dynamic

* Server
    * Manage Role:

      <img width="812" height="509" alt="image" src="https://github.com/user-attachments/assets/5071fbe8-2fbd-4bcc-a64e-3558c77a239b" />

    * Manage System Update:

      <img width="812" height="509" alt="image" src="https://github.com/user-attachments/assets/1f4c1dc8-9880-41d6-9349-c09217d2b45b" />

    * Configure System Parameters:

      <img width="812" height="509" alt="image" src="https://github.com/user-attachments/assets/d90029ba-43fb-4693-9b9e-34d3608fae7d" />

* Client
    * Manage Role:

      <img width="812" height="509" alt="image" src="https://github.com/user-attachments/assets/35ec5ba0-7eb7-43e7-b049-36bd806b09f0" />

    * Manage System Update:

      <img width="812" height="509" alt="image" src="https://github.com/user-attachments/assets/99f7c177-6ea4-40ce-bce3-faef88628adf" />

    * Configure System Parameters:

      <img width="812" height="509" alt="image" src="https://github.com/user-attachments/assets/cee7fa56-5f15-4afe-8528-c84531c02a2a" />


---
## 4. 🔵 Implementation

Forwarding engineering has been applied to generate the initial source code and the programme has been implemented:

<img width="238" height="238" alt="image" src="https://github.com/user-attachments/assets/689378f6-5c49-4498-a116-7f3c9e9728f3" />
<img width="238" height="238" alt="image" src="https://github.com/user-attachments/assets/547f29a2-4242-4713-af60-24efaad92ae3" />


### Allocated time

| Date | Start-Time | End-Time | Total Time | Concept | Iterationn |
|--------------|--------------|--------------|--------------|--------------|--------------|
| 14/11/25 | 16:00 | 18:00 | 2h | Fast Forwarding | it 6 |
| 15/11/25 | 15:00 | 22:00 | 7h | Implementation functionalities | it 6 |
| 16/11/25 | 11:00 | 20:00 | 9h | End implementation | it 6 |

---
## 5. 🟣 Testing

---
# Imputation table
> Here is stated the Imputation Table for this iteration. It will be updated with the progress.

| Requirements | Analysis | Design | Implementation | Testing | **Total** |
|--------------|--------------|--------------|--------------|--------------|--------------|
| 3 hours | 10 hours | 14 hours | 18 | No Data | **27 hours** |
| 210€ | 500€| 490€ | No Data | 450 | **1650€** |
