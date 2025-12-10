# 📝 Project Wiki Modifications Record

This page focuses on the record of all the modifications of the project wiki.

> [!IMPORTANT]
> All that you find here are just **modifications**, not **additions** to the wiki.

---

## 🔄 Iteration #0

| Version | Objective | Date | Issue Related | Relevant Changes (Changelog) |
| :---: | :--- | :---: | :--- | :--- |
| `v1.0` | Initialization of project | 23/10/2025 | [🔗 Link to v1.0 issue](https://github.com/Javi-LC/ISOII-2025-A22/issues/1) | • Initial representation of Use Cases in Visual Paradigm.<br>• Creation of tables with the FR and UC with estimated times. |
| `v2.0` | Re-planning | 06/11/2025 | [🔗 Link to v2.0 issue](https://github.com/Javi-LC/ISOII-2025-A22/issues/13) | **Major Change (Structural):**<br>• Because of the high number of iterations, we decided to map N FR to 1 UC to represent this change.<br><br>**New Artifacts (Management):**<br>• Added project Agenda.<br>• Added Budget.<br>• Added Hour Estimation. |
| `v2.1` | Alpha Date Revision | 12/11/2025 | [🔗 Link to v2.1 issue](https://github.com/Javi-LC/ISOII-2025-A22/issues/24) | • Change in the Alpha release date because of extra complexity in testing and new branch design. |
| `v3.0` | Beta Agenda Fix | 03/12/2025 | [🔗 Link to v3.0 issue](https://github.com/Javi-LC/ISOII-2025-A22/issues/44) | • Reworked the Agenda for Beta Version in order to have planned the weekly hours. |
| `v4.0` | Beta Agenda Fix | 03/12/2025 | [🔗 Link to v4.0 issue](https://github.com/Javi-LC/ISOII-2025-A22/issues/45#issue-3699997058) | • Remove the components 9 and 16 to integrate them to the v2.0 of components 7 and 14.<br>• Modify the agenda to represent the correct hours and names (It6_v2.0 and It7_v2.0).<br>• Add the dependencies and relations within the components. |

---

## 🔄 Branching Design

### Version 1 -> Version 2

After one of our weekly meetings, we reviewed the branching design and realised that the name we were giving it did not match the one reflected in the branches. We therefore reached a consensus on the new definitive version of the branching design and assigned this new version to it.

The first version can be found [here](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Branch-Design/9f0fe7c)

### Version 2 -> Version 3

After one of the classes in which the teacher analyses the repositories and comments on the things he likes and dislikes, we realised that in our case we had not taken into account important branches such as the fix branch. Moreover, we took the opportunity to reflect on the standardisation of commits and the use of branches.

The older version of the wiki can be found [here](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Branch-Design/c6bf9c66b6cbb278ad335b1f052236b15805c805)

---

## 🔄 Software Quality

### Version 1.0 -> Version 1.2 
We identified that while our quality decisions were documented, the **reasoning and consequences** (implications) were missing. We updated the page to explicitly analyze the trade-offs of our decisions.

* **Added:** "Project Implications" blocks for Capability, Maturity, Portability, and Security sections.
* **Key Update:** Explicit justification for architectural decisions (e.g., JPA, Modularity), explaining how we prioritized **Maintainability** and **Future-proofing** over initial speed or raw performance.

The first version can be find [here](https://github.com/Javi-LC/ISOII-2025-A22/wiki/Software-Quality/8f700b02ec353c86b3c6bcbe8c7626733e55b294)