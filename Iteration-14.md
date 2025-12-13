# ⚙️Steps done in `Iteration 14`
> By Gonzalo López

* The following Functional Requirements were mapped to Use case 5 defined in [Iteration 0](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Iteration-0-(v-2.1)).
  * **FR.10** Access study groups organized by course/topic.
  * **FR.11** Access general and specialized reading clubs.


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
<img width="600" height="153" alt="image" src="https://github.com/user-attachments/assets/c6d4c241-9e15-428e-a023-39d8dc400906" />
<img width="391" height="153" alt="image" src="https://github.com/user-attachments/assets/165c70c7-d827-428e-a854-19b9f162a406" />

* **Use Case Diagrams** 
    * ☁️ Server

    <img width="991" height="634" alt="image" src="https://github.com/user-attachments/assets/d533ae52-aaf0-4828-8cb5-04b4ccf2ce88" />

    * 💻 Client

    <img width="991" height="584" alt="image" src="https://github.com/user-attachments/assets/3a1d62ac-0e7f-4f9c-9882-d7436ad93b42" />


* **Basic Workflow**
    * ☁️ **Server**
        1. The server app **receives a request** from the client app.
        2. The server app **validates the user token** and checks if the user has the necessary permissions.
        3. If the user has **no permission**, an error is sent back.
        4. If the user **has permission**, the server contacts the **DBSM** to query the *Study Groups* (applying filters if present) or the *Reading Clubs* data.
        5. The server **generates a response** containing the structured list of groups or clubs.
        6. The server **sends the reply** to the client app.
    
    * 💻 **Client**
        1. The User **selects the option** to access *Study Groups* or *Reading Clubs*.
        2. If **Study Groups (FR.10)** is selected, the User may choose a specific *Course* or *Topic* filter.
        3. The app **sends a request** to the server with the selected criteria.
        4. The app **receives the lists** from the server.
        5. The results are **displayed on screen**, organized by Course/Topic for groups, or categorized into General/Specialized for clubs.

***

## 2. 🟡 Analysis
> This phase includes the development of the following task on our visual paradigm file.

- **Static View Class Diagram**

  - ☁️ Server

    <img width="636" height="396" alt="image" src="https://github.com/user-attachments/assets/1bf4f494-1972-42ce-b4f6-cb30d81ec66f" />

    
  - 💻 Client
  
    <img width="636" height="396" alt="image" src="https://github.com/user-attachments/assets/cb3a5e8f-2e45-4883-8ed3-6b09f0a12a09" />


- **Dynamic View Communication Diagram**
>To avoid having to make duplicate diagrams where only one class changes, such as reading club or study group in the following diagrams in entity classes or wherever necessary, messages, descriptions, etc., '/' will be used to denote that it refers to both functional requirements.

   - ☁️ Server

    
      <img width="910" height="375" alt="image" src="https://github.com/user-attachments/assets/b2705af2-3ea0-40fc-b439-a05e57829567" />


   - 💻 Client
      
      <img width="910" height="375" alt="image" src="https://github.com/user-attachments/assets/a99b71bf-5afa-41cc-898a-7c2f70276ef8" />
 

***
## 3. 🟢 Design

- **Class Diagram**

  - 💻 Client

    <img width="1438" height="454" alt="image" src="https://github.com/user-attachments/assets/eee0b8b7-3405-4191-b6c9-12d403c31dc4" />

  - ☁️ Server

    <img width="1438" height="454" alt="image" src="https://github.com/user-attachments/assets/40938b8b-13fa-4b92-a9c0-dc6deefda198" />

- **Sequence Diagram**

  > Needs to be mentioned the fact that it is gonna be shown how to do it whit Study Groups, but it applies the same case for Reading Clubs

  - 💻 Client

    <img width="956" height="740" alt="image" src="https://github.com/user-attachments/assets/35ba62f3-c241-4e99-a33a-b0a42402a078" />

  - ☁️ Server

    <img width="956" height="740" alt="image" src="https://github.com/user-attachments/assets/2ef4b8cd-bf22-43ea-a071-cc1158b295bf" />


***
## 4. 🔵 Implementation
> Forwarding engineering has been applied to generate the initial source code and the program has been implemented:

<img width="290" height="491" alt="image" src="https://github.com/user-attachments/assets/956c7747-c86a-4d74-9b5a-de6f5acab0ca" />

***
## 5. 🟣 Testing

<img width="495" height="381" alt="image" src="https://github.com/user-attachments/assets/d0ce643b-5eba-43f5-a854-d599b7623ab4" />


## Imputation table
> Here is stated the Imputation Table for this iteration. It will be updated with the progress.

| Requirements | Analysis     | Design       | Implementation | Testing      | Total        |
|--------------|--------------|--------------|--------------  |--------------|--------------|
| 6 hours      | 8 hours     | 12 hours     | 20 hours       | 12 hours     | 12 hours     |
| 420 €         | 400 €         | 420€         | 500€           | 120 €         | 1860€        |

