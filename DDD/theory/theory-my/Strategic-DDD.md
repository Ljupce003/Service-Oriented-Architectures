# Strategic Domain-Driven Design

> Focus: the parts we discussed – problem understanding, bounded contexts, ubiquitous language, and relationships between contexts.

---

## 1. Goal of Strategic DDD

- Understand the **real business problem** by working closely with domain experts and developers.
- Avoid a **Big Ball of Mud**: one huge, tangled model where everything depends on everything and no one understands the boundaries.
- Design the **high-level structure** of the system:
    - Split into **bounded contexts**.
    - Define **how those contexts relate and communicate**.

---

## 2. Domain, Subdomains, and Core Domain

- **Domain**: The overall business problem space (e.g., “Online Learning Platform”).
- **Subdomains**:
    - Core subdomain (most valuable, competitive advantage) – e.g., “Teaching / Learning”.
    - Supporting subdomains – e.g., “Messaging”, “Billing”.
    - Generic subdomains – e.g., “Authentication”, “Logging”.
- Strategic DDD: focus most attention and best design effort on the **core** subdomain.

---

## 3. Bounded Contexts

- A **bounded context** is:
    - A *clear boundary* (team, codebase, model) where a particular **model and language are consistent**.
    - Inside a bounded context, terms like `Course`, `User`, `Enrollment` have **precise, agreed meanings**.
- Different bounded contexts:
    - Can use the **same word** with different meanings.
    - Have **separate models**, even if they share some concepts.

### Examples (Learning Platform)

- **Teaching/Learning context**:
    - `Course`, `Assignment`, `Submission`, `Enrollment`, `CourseMaterial`.
- **Messaging context**:
    - `Conversation`, `Message`, `Notification`.
- **Identity/Access context**:
    - `User`, `Role`, `Permission`.

---

## 4. Ubiquitous Language

- A **shared vocabulary** used by domain experts and developers.
- Defined **per bounded context**, not globally for the whole company.
- Drives:
    - Entity names (`Course`, `Enrollment`).
    - Method names (`enrollStudent`, `gradeSubmission`).
    - Event names (`SubmissionGraded`, `AssignmentCreated`).
- Code should mirror how domain experts talk:
    - Instead of `create_record`, use `enrollStudent`.
    - Instead of `flag=true`, use `markAsGraded`.

---

## 5. Context Maps

- A **context map** shows:
    - All bounded contexts in the system.
    - The **relationships** between them.
    - The **direction of dependencies** (who depends on whom).

Example (simplified):

- Teaching (Learning) → Messaging
- Teaching → Reporting
- Teaching ↔ Identity

Arrows show who **depends on** whose model or API.

---

## 6. Relationship Patterns Between Bounded Contexts

### 6.1 Customer–Supplier

- **Supplier (upstream)**:
    - Provides a model/API/events used by others.
    - Collaborates with customers and adjusts the model to support their needs.
- **Customer (downstream)**:
    - Depends on the supplier.
    - Can negotiate changes and influence the supplier’s roadmap.

**Your platform example**:
- Learning/Teaching = **Supplier**.
- Messaging = **Customer**.
- Learning emits events/data; Messaging consumes them.

---

### 6.2 Conformist

- Like Customer–Supplier, but:
    - The **customer has no influence** over the supplier.
    - Supplier is legacy / external / politically strong.
- Customer must **adapt to the supplier’s model** even if it’s ugly.
- Use when:
    - Changing the supplier is not realistic.
    - You accept their model and live with it.

---

### 6.3 Shared Kernel

- Two contexts share a **small, carefully selected subset** of the model.
- That shared subset is **co-owned**:
    - Changes require close coordination.
- The shared part must be:
    - As **small** and **stable** as possible.
    - If the shared part grows too big, it’s often a sign those contexts should be **merged**.

---

### 6.4 Anti-Corruption Layer (ACL)

- Used when:
    - Two contexts must integrate.
    - Their models/languages are **different** or the upstream model is **messy**.
- The consumer side builds a **translator layer**:
    - Adapters, facades, mappers.
    - Converts external model → internal model.
- Benefits:
    - Protects the internal domain from pollution.
    - When external API changes, **only the ACL adjusts**, not the core domain.

---

### 6.5 Open Host Service (OHS)

- A context exposes a **clear, stable protocol/API** for other contexts:
    - Well-documented endpoints or message contracts.
    - Designed to be used by multiple clients.
- It’s a strategic decision to:
    - Treat your context as a **service provider** with a stable public interface.
    - Encourage others to integrate through that interface (not via DB/implementation hacks).

---

### 6.6 Published Language

- A **shared, agreed contract** used for communication between contexts:
    - Event schemas.
    - Message formats.
    - DTO definitions.
- Often paired with OHS or event-driven integration.
- Important distinction:
    - **Ubiquitous Language**: internal to a bounded context.
    - **Published Language**: external contract between contexts.

**Your choice**:
- Learning emits events like `SubmissionGraded` using a **Published Language**.
- Messaging (and any future context) consumes those events using the same schema.

---

### 6.7 Separate Ways

- Used when:
    - Integration is not worth the cost/complexity.
    - Contexts can solve their problems **independently**.
- Decision:
    - No integration, no coupling.
    - Each context evolves separately.

---

## 7. Applying Strategic DDD to Your Learning Platform

- **Bounded contexts**:
    - Teaching/Learning.
    - Messaging/Communication.
    - Identity/Access.
- **Ubiquitous language** inside Teaching:
    - `Course`, `Assignment`, `Submission`, `Enrollment`, `enrollStudent`, `gradeSubmission`.
- **Relationship example**:
    - Teaching (Supplier, upstream) → Messaging (Customer, downstream).
    - Integration style:
        - Customer–Supplier relationship.
        - Plus a **Published Language** for events like:
            - `SubmissionGraded`
            - `AssignmentDueSoon`
- Other contexts (e.g., Reporting) could also consume the same events, reusing the Published Language.

---

## 8. Strategic DDD vs Tactical DDD

- **Strategic DDD** (what this file covers):
    - Problem understanding.
    - Core vs supporting vs generic subdomains.
    - Bounded contexts.
    - Context maps and relationships.
- **Tactical DDD** (what we hinted at earlier):
    - Entities, Value Objects, Aggregates, Repositories, Domain Services, Domain Events, etc.
    - How to model behavior inside a single bounded context.

Both are needed:
- Strategic: **where to draw boundaries and how they talk**.
- Tactical: **how to design the model inside one boundary**.
