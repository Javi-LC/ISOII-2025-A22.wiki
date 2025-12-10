# ⚙️| Software Process Quality
Software Process Quality focuses on defining, measuring, controlling, and continuously improving the processes used to develop, maintain, and operate software systems. As stated in the course materials (T.03.02), **"the quality of the product depends on the quality of the process"**. Using reference models such as **CMMI-DEV**, **ISO 33000**, and **MMIS 2.0 (AENOR-AQCLab)**, this project adopts a structured approach to process maturity and capability.

Our development follows an **iterative, agile-inspired lifecycle** with **weekly meetings**, **branching standards**, **per-iteration documentation**, and **traceability of changes**. This wiki evaluates the **process quality** through **four key aspects**: **Capability**, **Maturity**, **Assessment**, and **Improvement**.

### 📉 Project Implications: Agile Lifecycle & Reference Models
* **Quality vs. Overhead:** Adopting structured models (CMMI/ISO) ensures **predictability** and reduces risk, but increases the **management overhead** (time spent on documentation vs. coding).
* **Iterative Approach:** Reduces the risk of "big bang" failures at the end of the project but requires **constant stakeholder engagement** and strict time-boxing to avoid scope creep.

---
# Capability

Process **capability** measures how well individual processes achieve their goals consistently and predictably. According to **ISO 33000**, capability levels range from 0 (Incomplete) to 5 (Optimizing). Our project targets **Level 2 (Managed)** for core processes.

### Process Performance (Level 1)

All processes are performed and produce expected outcomes:
- **User stories** are defined in **GitHub Issues** and assigned per iteration.
- Each team member delivers a **complete iteration** with diagrams, code, and testing evidence.
- **Weekly meetings** ensure alignment and task completion.

> **🔍 Implication:** Defining strict deliverables per iteration ensures **traceability** (Quality), but creates a rigid schedule that reduces flexibility if unforeseen technical challenges arise (Schedule Risk).

### Process Management (Level 2)

Work products are controlled and monitored:
- **Branching model** (`main`, `dev`, `component_N`, `fix`) enforced via **GitHub Pull Requests**.
- **Code reviews** required before merging (minimum 1 approval).
- **Time tracking per iteration** documented in the wiki (e.g., "4h modeling, 6h coding").

> **🔍 Implication:**
> * **Code Reviews:** Drastically improve **maintainability** and knowledge sharing, but introduce a **bottleneck** in the development flow, potentially delaying feature integration.
> * **Time Tracking:** Adds administrative effort but provides essential data for **estimation accuracy** in future sprints.

### Process Definition

Standard templates ensure repeatability:
- **Iteration pages** follow a fixed structure: *Requirements → Analysis → Design → Implementation → Testing*.
- **Meeting minutes** include: *date, attendees, decisions, action items*.

---

# Maturity

**Maturity** reflects organizational process integration. Per **CMMI-DEV**, all processes must reach a uniform capability level. We aim for **Maturity Level 2 (Managed)**.

### Organizational Alignment

Processes support project goals:
- **Branch design page** defines commit conventions and merge strategy.
- **Old Versions page** documents **modifications only**, with justification and lessons learned.
- **Wiki** serves as central process repository.

### Generic Practices (Level 2)

| GP | Practice | Implementation |
|----|---------|----------------|
| 2.1 | Establish policy | Branching & meeting rules defined |
| 2.2 | Plan the process | Iteration planning in wiki |
| 2.3 | Provide resources | GitHub, VS Code, Eclipse |
| 2.4 | Assign responsibility | One owner per iteration |
| 2.8 | Monitor & control | PR status, meeting follow-up |

### Maturity Profile

| Process Area | Capability Level |
|--------------|------------------|
| Requirements Management | 2 |
| Project Planning | 2 |
| Configuration Management | 2 |
| Verification | 1 → 2 (in progress) |

**Current status**: **80% of processes at Level 2** → **Maturity Level 2 achieved**

### 📉 Project Implications: Maturity Goal
Targeting **Level 2** implies a shift from "hero-based" success (individual effort) to **process-based** success.
* **Cost:** Initial investment in setting up policies and templates is high.
* **Benefit:** Reduces the **"Bus Factor"** risk; if a team member leaves, the process ensures the project continues without chaos.

---

# Portability

Portability ensures the software operates across different environments with minimal adaptation. Based on **ISO/IEC 25010**, we focus on **adaptability**, **installability**, and **replaceability**.

### Adaptability

Code is structured for cross-platform compatibility:
- **Java-based backend** (Spring Boot) runs on any JVM.
- **Frontend** uses **JavaFX**, compatible with Windows, macOS, Linux.

> **🔍 Implication:**
> * **Java Ecosystem:** Ensures extremely high **portability** (write once, run anywhere), reducing the cost of adapting to different OSs.
> * **Trade-off:** Requires the user to have the **JRE installed** (or bundling it), which increases the **installer size** compared to native compiled languages.

### Installability

Simple deployment process:
- **Executable JAR** generated via Maven: `mvn package`
- **Installation guide** in wiki: *“Run `java -jar app.jar`”*
- No external dependencies beyond JRE 17.

### Replaceability

Modular design enables component substitution:
- **Database layer** abstracted via JPA → easy switch from H2 to MySQL.
- **UI components** decoupled from logic → future migration to web possible.
- **Maven modules** allow independent updates.

> **🔍 Implication:**
> * **JPA Abstraction:** Decoupling the DB allows for switching vendors with minimal code changes (**Future-proofing**), but introduces a slight **performance overhead** compared to raw SQL queries.
> * **Modularity:** Increases initial **architectural complexity** but significantly reduces **maintenance costs** (Technical Debt) in the long run.
> * **Strategic Decision:** We prioritized **Maintainability (ISO 25010)**, accepting higher initial setup time and slight performance overhead to drastically reduce future human maintenance effort.
---

# Security

Security ensures protection against unauthorized access and data breaches. We implement **confidentiality**, **integrity**, and **authenticity** principles (T.03.01).

### Confidentiality

Sensitive data is protected:
- **User credentials** hashed with **BCrypt** before storage.
- **Database connections** use encrypted protocols (if configured).
- **Local development** uses in-memory H2 with restricted access.

> **🔍 Implication:**
> * **BCrypt Hashing:** While mathematically secure, hashing is a CPU-intensive operation. This impacts **login performance** slightly (latency) in exchange for securing user data against rainbow table attacks.

### Integrity

Data consistency is maintained:
- **Input validation** in all forms (regex, bounds checking).
- **Transactions** managed via Spring `@Transactional`.
- **Immutable entities** where appropriate.

> **🔍 Implication:**
> * **Strict Validation:** Prevents data corruption and injection attacks (SQLi), but requires maintaining complex validation logic which can lead to **usability friction** if too restrictive for the user.

### Authenticity & Non-Repudiation

User actions are traceable:
- **Login system** with role-based access (admin, user).
- **Audit log** in database: `user_id`, `action`, `timestamp`.
- **Session management** via secure tokens (planned for future iterations).

> **🔍 Implication:**
> * **Audit Logging:** Critical for security forensics and accountability. However, it increases **storage requirements** and database write operations (I/O), impacting scalability if not managed (e.g., log rotation).

---

## References

- ISO 33000:2015 – Process Assessment  
- CMMI for Development v1.3  
- ISO/IEC 25010:2011 – System and Software Quality Models  
- Course Slides: **T.03.01** (Product Quality), **T.03.02** (Process Quality)

---