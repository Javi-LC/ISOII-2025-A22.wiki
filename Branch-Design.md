# 🌿 Branch Design & Standardisation

## 🧭 Branch Design

To ensure a clean, traceable and consistent workflow across the development of the **UCLM Library Management System**, we have defined a hierarchical branching model based on **components** and **systems**.  

### 🔹 Main Branches Overview

The project is structured following a top-down hierarchy:
```mermaid
gitGraph
  commit id: "Initial_commit"
  
  %% ===== Develop =====
  branch develop
  checkout develop
  commit id: "Sync_develop"

  %% ===== Component N =====
  branch Component_N
  checkout Component_N
  commit id: "Component_N_Init"

  %% ---- Component_N_System ----
  branch Component_N_Server
  branch Component_N_Client

  %% ---- Server work ----
  checkout Component_N_Server
  commit id: "Component_N_Server_Requirements_Phase"
  commit id: "Component_N_Server_Design_Phase"
  branch Component_N_Server_fix
  checkout Component_N_Server_fix
  commit id: "Fixed the functionality of"
  checkout Component_N_Server
  merge Component_N_Server_fix

  checkout Component_N
  merge Component_N_Server

  %% ---- Client work ----
  checkout Component_N_Client
  commit id: "Component_N_Client_Requirements_Phase"
  commit id: "Component_N_Client_Design_Phase"

  branch Component_N_Client_fix
  checkout Component_N_Client_fix
  commit id: "Fixed the functionality of client"
  checkout Component_N_Client
  merge Component_N_Client_fix

  checkout Component_N
  merge Component_N_Client

  %% ---- Integrate component into develop and release ----
  checkout develop
  merge Component_N
  checkout main
  merge develop
  commit id: "v0_1_0"

```
### 🔸 Functionality of Each Branch

- **`main`**  
  This is the stable branch containing production-ready code. Only tested and verified versions are merged here.  
  Each release corresponds to a version tag following **Semantic Versioning (SemVer)**.

- **`develop`**  
  The integration branch where all validated components are merged before preparing a new release.  
  It reflects the current global state of the project in development.

- **`Component_N`**  
  Each component branch groups the development of a specific module of the system (for example, authentication, catalog, loans, etc.).  
  - `N` corresponds to the component number.  
  - From this branch, we derive two sub-branches, one for each system (Client and Server).

- **`Component_N_Server`**  
  Branch dedicated to the implementation of the **Server-side** logic of component `N`.  

- **`Component_N_Client`**  
  Branch dedicated to the **Client-side** logic of component `N`.  

- **`Component_N_Server_fix` / `Component_N_Client_fix`**  
  Temporary fix branches created from the corresponding `Component_N_Server` or `Component_N_Client` branch to address bugs, issues, or quick corrections during any development phase.  
  - These branches are short-lived and merged back into their parent system branch once the fix is verified.  
  - They allow isolated debugging without polluting the main phase commits.

### 🔹 Merge Flow Summary

1. Work starts from `develop`.
2. Create or update the corresponding `Component_N` branch.
3. From `Component_N`, create `Component_N_Server` or `Component_N_Client`.
4. If a fix is needed during development, create `Component_N_Server_fix` or `Component_N_Client_fix` from the active system branch.
5. Work and commit changes within that branch (including fix branches).
6. When the component’s part (or fix) is stable:
   - Merge fix branches back into their parent system branch (`Component_N_Server` or `Component_N_Client`).
   - Merge back into `Component_N`.
   - Merge `Component_N` into `develop`.
   - After validation, `develop` merges into `main` for release.

This hierarchy allows **parallel development**, **clear separation of concerns**, **traceability** across client and server modules, and **safe handling of fixes** without disrupting phase-based workflows.


---

## 🧩 Standardisation

To maintain clarity and uniformity across commits, all contributors must follow the same naming and commit structure within each branch.  

### 🔸 Branch Naming Rules

- All **component branches** must follow the format:

`Component_N_System`

where:
- `N` → the number of the component.  
- `System` → either `Server` or `Client`.  

- All **fix branches** must follow the format:

`Component_N_System_fix`

where:
- `N` and `System` follow the same rules as above.  
- These are created only when needed for bug fixes or corrections.

**Examples:**  
- `Component_4_Server`  
- `Component_4_Client`  
- `Component_4_Server_fix`  
- `Component_4_Client_fix`

---

### 🔸 Commit Naming Rules

Each component branch (`Component_N_System`) will contain **five main commits**, corresponding to the main development phases:

`Component N System <Phase> Phase`

Where:
- `N` → number of the component.  
- `System` → `Client` or `Server`.  
- `<Phase>` → one of the following:  
  - Requirements  
  - Analysis
  - Design  
  - Implementation  
  - Testing    

**Examples:**
- `Component 4 Server Requirements Phase`
- `Component 4 Server Analysis Phase`  
- `Component 4 Server Design Phase`
- `Component 4 Server Implementation Phase`
- `Component 4 Server Testing Phase`  

**Fix branch commits** can use descriptive messages (e.g., `Fixed the functionality of authentication endpoint`), as they are temporary and not part of the phased structure.

---

### 🔸 Labeling Policy

Initially, we considered labeling main commits to indicate their phase (e.g., `v1.0-Requirements`).  
However, we discarded this approach since Git tags cannot repeat names and it would result in overly long and redundant tags.  
For clarity and simplicity, **no labels** are used on commits — only on releases in the `main` branch following **Semantic Versioning** (e.g., `v1.0.0`, `v1.1.0`, etc.).

---

### ✅ Summary Table

| Type              | Format                        | Example                          |
|-------------------|-------------------------------|----------------------------------|
| Component Branch  | `Component_N_System`          | `Component_4_Server`             |
| Fix Branch        | `Component_N_System_fix`      | `Component_4_Server_fix`         |
| Main Commit       | `Component N System <Phase> Phase` | `Component 4 Server Design Phase` |

---

This branch and commit structure ensures **consistency**, **traceability**, and **collaborative alignment** across all contributors working on both client and server components of the UCLM Library Management System.