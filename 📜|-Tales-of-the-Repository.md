Welcome to the History of the project, enjoy!

---

## 🚀 Inception Phase

### 🗓️ 15/10/2025 - 16/10/2025
**📌 Key Points:**
* **Repo Setup:** Creation of the Home page.
* **First Project Meeting (16/10):**
    * Initial distribution of Functional Requirements (FR) among the 7 team members.
    * **Workload:** All members began the analysis and mapping of assignments (FR 1-29).

### 🗓️ 22/10/2025 - 23/10/2025
**📌 Key Points:**
* **Second Project Meeting (22/10):**
    * Fused mapped FRs with Use Cases (UC) and estimated times.
    * Closed [issue #2](https://github.com/Javi-LC/ISOII-2025-A22/issues/2).
    * Established the **First Milestone** for the Inception Phase.
    * Decision to work incrementally on VP representation.
* **Iteration 0 - v1.0 (23/10):** [🔗 Link to v1.0 issue](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Iteration-0)
    * Initialization of the project.
    * Initial representation of Use Cases in Visual Paradigm.
    * Creation of tables with FR and UC estimations.

### 🗓️ 31/10/2025
**📌 Key Points:**
* **Third Project Meeting:**
    * Modified Visual Paradigm representation for Iteration 0.
    * Closed [issue #3](https://github.com/Javi-LC/ISOII-2025-A22/issues/3), completing the Inception milestone.
    * Set the release date for the first version (November 14th).

### 🗓️ 05/11/2025 - 06/11/2025
**📌 Key Points:**
* **Fourth Project Meeting (05/11):**
    * **Project Restructuration:** Decided to reduce the number of UCs ([issue #11](https://github.com/Javi-LC/ISOII-2025-A22/issues/11)).
    * **New Assignments:** Tasks reassigned based on priority (UC 1, 2, 10, 11, 12, 14, 7).
    * Unified new tables, VP diagrams, and agenda into [issue #12](https://github.com/Javi-LC/ISOII-2025-A22/issues/12).
* **Iteration 0 - v2.0 (06/11):** [🔗 Link to v2.0 issue](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Iteration-0-(v-2.1))
    * **Re-planning:** Mapped N FR to 1 UC.
    * **New Artifacts:** Added Project Agenda, Budget, and Hour Estimation.

**⚠️ Issues & Adjustments:**
* **Structural Complexity:** Because of the high number of iterations initially planned, we identified a bottleneck. We decided to map N Functional Requirements (FR) to 1 Use Case (UC) to represent this change and streamline the workflow.

---

## 🛠️ Development & Alpha Preparation

### 🗓️ 10/11/2025 - 12/11/2025
**📌 Key Points:**
* **Branch Design:** First version of branch design implemented (10/11).
* **Wiki Updates:** Home page updated to fix the logo.
* **Fifth Project Meeting (12/11):**
    * **Delay Announced:** Alpha version delivery pushed to **21/11/2025**.
    * **Branch Design Fix:** Added `Component_N_Client_fix` and server fix branches; standardized commits.
    * **Software Quality:** Wiki created ([issue #22](https://github.com/Javi-LC/ISOII-2025-A22/issues/22)).
    * **Iteration 0 - v2.1:** Alpha date revision formalized ([issue #24](https://github.com/Javi-LC/ISOII-2025-A22/issues/24)).

**⚠️ Issues & Adjustments:**
* **Planning Reality Check (v2.1):** Changed the Alpha release date due to extra complexity discovered in testing and the need for a new branch design.
* **Branching Design (v1 -> v2):** Reviewed the branching design and realized the documented naming convention did not match the actual branches created. Reached consensus on a definitive version.
* **Branching Design (v2 -> v3):** After class analysis, we realized we had not taken into account important branches such as the `fix` branch. We also took the opportunity to reflect on and standardize commit messages.

### 🗓️ 13/11/2025
**📌 Key Points:**
* **Software Quality:** Wiki updated.

### 🗓️ 19/11/2025
**📌 Key Points:**
* **Sixth Project Meeting:**
    * **Theoretical Work:** Discussed the second theoretical exercise and the [Testing Repository](https://github.com/Aitor42/ISO2-2025-GrupoA2.2-Testing.git).
    > ⚠️ **NOTICE** - That repository is no longer in use, since we corrected the fact that it's needed 3 separated repositories for the exercises.
    * **Branching Decision:** Decided to maintain the current design to avoid delays, ensuring the Alpha release remains on 21/11.

---

## ✨ Elaboration Phase

### 🗓️ 26/11/2025
**📌 Key Points:**
* **Seventh Project Meeting:**
    * **Pull Requests:** All PRs accepted (except Component 7 due to an error).
    * **Merge:** Development merged to Main.
    * **Beta Assignments:** New UCs assigned for the elaboration phase (UC 3, 13, 4, 8, 6, 5, 15).

### 🗓️ 03/12/2025 - 04/12/2025
**📌 Key Points:**
* **Eight & Ninth Project Meetings:**
    * **Agenda Redesign:** Key changes to reflect working hours for each day.
    * **Iteration 0 - v3.0 / v4.0:** Updated Agenda for Beta Version ([issue #45](https://github.com/Javi-LC/ISOII-2025-A22/issues/45)).
    * **Wiki Expansions:**
        * Created **History page** ([issue #46](https://github.com/Javi-LC/ISOII-2025-A22/issues/46)).
        * Created **Component version** page ([issue #47](https://github.com/Javi-LC/ISOII-2025-A22/issues/47)).
        * Updated **Software Quality** to v1.2 ([issue #48](https://github.com/Javi-LC/ISOII-2025-A22/issues/48)).
    * **Reuse Strategy:** Beta components will now reuse objects/interfaces from Alpha components.

**⚠️ Issues & Adjustments:**
* **Agenda Planning (v3.0):** Reworked the Agenda for the Beta Version to strictly plan weekly hours.
* **Component Structure (v4.0):**
    * Removed components 9 and 16 to integrate them into v2.0 of components 7 and 14.
    * Modified the agenda to represent the correct hours and names (It6_v2.0 and It7_v2.0).
    * Added dependencies and relations within the components.
* **Software Quality (v1.0 -> v1.2):** We identified that while quality decisions were documented, the **reasoning and consequences** were missing. We explicitly updated the page to analyze trade-offs (e.g., explaining how we prioritized **Maintainability** and **Future-proofing** over initial speed in architectural decisions like JPA/Modularity).

### 🗓️ 05/12/2025 - 19/12/2025
**📌 Key Points:**
* **Testing & Infrastructure:**
    * Development of the Testing repositories and the shared [CommandLine](https://github.com/Javi-LC/ISO2-2025-GrupoA2.2-Testing-CommandLine) component, establishing their **Maintenance Plan**.
    * **Testing Repositories:**
        * [Testing Exercise 1](https://github.com/Javi-LC/ISO2-2025-GrupoA2.2-Testing-Exe1)
        * [Testing Exercise 2](https://github.com/Javi-LC/ISO2-2025-GrupoA2.2-Testing-Exe2)
        * [Testing Exercise 3](https://github.com/Javi-LC/ISO2-2025-GrupoA2.2-Testing-Exe3)
    * **Shared Component:**
        * [CommandLine Repo](https://github.com/Javi-LC/ISO2-2025-GrupoA2.2-Testing-CommandLine)
* **Beta Milestone:**
    * The **Agenda** was fulfilled correctly according to the plan.
    * **Beta Version:** Development finished and ready for final delivery, standing by for client opinion 😏.