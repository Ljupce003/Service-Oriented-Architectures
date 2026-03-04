# Tactical Domain-Driven Design

> Focus: the concrete building blocks we talked about – how to implement rich domain models inside a bounded context.

---

## 1. Tactical DDD vs Strategic DDD

- **Strategic DDD**:
    - Understand the business.
    - Define **bounded contexts**, their **ubiquitous languages**, and **relationships** (Customer–Supplier, Conformist, etc.).
- **Tactical DDD**:
    - Inside one bounded context, design the **domain model** using:
        - Entities
        - Value Objects
        - Aggregates
        - Domain Events
        - Repositories
        - Domain/Application Services
        - (Optionally) Event Sourcing, Sagas

Tactical DDD is about **how you code** the model you defined strategically.

---

## 2. Entity

**Definition**

- Has a **stable identity** over time (id).
- Represents a domain concept that changes state (Course, Submission, User, Product, Note).
- In DDD, an entity **encapsulates behavior and rules**, not just data.

**Key points**

- Same “things” as in CRUD, but:
    - No more “dumb” anemic entities.
    - Use methods like `course.enrollStudent(...)`, `submission.grade(...)` instead of `setX()` everywhere.
- Entity methods enforce:
    - Business rules.
    - Invariants.
    - Protection of fields that must not change freely.

**Your mapping**

- CRUD style: JPA/Eloquent entities = tables + getters/setters; logic in services/controllers.
- DDD style: entities = **rich objects** with methods that enforce rules.

---

## 3. Value Object

**Definition**

- Defined by its **values**, not identity.
- **Immutable**; no id.
- If all properties are equal, the value object is equal.

**Usage**

- Wrap primitives to express domain concepts and centralize validation:
    - `EmailAddress`
    - `Grade`
    - `Money`
    - `DateRange`
    - `FullName`
- Enforce rules in one place:
    - `EmailAddress::fromString($raw)` validates format.
    - `Grade::fromInt($v)` enforces allowed range.

**Benefits**

- Avoids **primitive obsession**.
- Makes illegal states hard/impossible to represent.
- Makes code self-documenting (types carry meaning, not just `string`/`int`).

---

## 4. Aggregate and Aggregate Root

**Aggregate**

- A **consistency boundary**:
    - Small cluster of entities + value objects that must be consistent together.
- Defines what is updated in **one transaction** from the domain perspective.

**Aggregate Root**

- The **single entity** at the top of the aggregate:
    - Has global identity (e.g. `courseId`, `orderId`).
    - Only entry point for outside code.
    - Enforces **all invariants** inside the aggregate.

**Rules**

- Outside code:
    - Loads aggregate root from repository.
    - Calls methods on root.
    - Does not directly manipulate child entities.
- Aggregates expose behaviors like:
    - `course.addAssignment(...)`
    - `course.addMaterial(...)`
    - `submission.attachFile(...)`

**Example (Learning platform)**

- `Course` aggregate:
    - Root: `Course`.
    - Inside: `CourseAssignment`, `CourseMaterial`, maybe `Enrollment`.
    - Invariants:
        - No two assignments with same title in the course.
        - No two materials with same title/file for the course.
    - Methods on `Course` enforce these invariants.

Key idea: **aggregate = boundary**, **root = gatekeeper**.

---

## 5. Invariants

**Definition**

- Business rules that must **always be true** for an aggregate at the end of a transaction.

**Examples**

- Course:
    - No duplicate assignment titles within a course.
    - No duplicate material titles/files within a course.
- Submission:
    - Cannot be graded twice without explicit re-grade.
    - Attachments count cannot exceed allowed maximum.

**Where they live**

- Inside aggregate root methods and children, not in controllers or random services.

---

## 6. Domain Events

**Definition**

- A domain event describes **something that has already happened** in the domain, important to the business.

**Characteristics**

- Named in past tense:
    - `StudentEnrolledInCourse`
    - `SubmissionGraded`
    - `AssignmentCreated`
- Typically raised by **aggregate roots** when state changes.

**Usage**

- Aggregate method:
    - Changes its state.
    - Records domain event(s).
- After saving the aggregate:
    - Events are published to other parts of the system (same bounded context or others).

**Purpose**

- Decouple side effects:
    - Notifying Messaging context.
    - Updating read models.
    - Triggering workflows (Sagas).

---

## 7. Event Sourcing (optional, advanced)

**Definition**

- Persistence model where you store **all domain events** for each aggregate and treat the event stream as the **source of truth**.

**How it works**

- Instead of storing only current state row(s), you store events:
    - `CourseCreated`
    - `StudentEnrolled`
    - `AssignmentAdded`
    - `SubmissionGraded`
- To rebuild current state:
    - Start from an empty aggregate.
    - Replay all its events in order.

**Benefits**

- Full audit history.
- Can rebuild projections/read models.
- Strong temporal debugging.

**Cost**

- More design complexity.
- Harder versioning of events.
- You must treat event history as immutable.

You can do DDD **with or without** event sourcing.

---

## 8. Sagas (Process Managers)

**Definition**

- A pattern for implementing **long-running business processes** that span multiple services/aggregates and cannot be done in a single ACID transaction.

**How they work**

- Break one big “business transaction” into **local transactions**.
- Coordinate them by listening to **events** and sending **commands**.

**Event vs Command**

- **Event**: fact – “X has happened.”
    - `EnrollmentRequested`
    - `PaymentSucceeded`
- **Command**: instruction – “do X.”
    - `ChargePayment`
    - `ActivateEnrollment`
    - `RejectEnrollment`

**Example – Enroll & Pay in Learning platform**

1. Teaching emits `EnrollmentRequested`.
2. Saga receives event, sends command `ChargePayment` to Billing.
3. Billing emits `PaymentSucceeded` or `PaymentFailed`.
4. Saga:
    - On success → `ActivateEnrollment`.
    - On failure → `RejectEnrollment`, `NotifyFailure`.

**Goal**

- **Eventual consistency** across bounded contexts, with compensations on failure (no distributed ACID transaction).

---

## 9. Repository

**Definition**

- Abstraction for **collection-like access to aggregates**.

**Responsibilities**

- Provide methods like:
    - `courseRepository.byId(courseId)`
    - `courseRepository.save(course)`
- Hide persistence details (ORM, SQL, etc.).
- Work in terms of **aggregates**, not tables or raw rows.

**Rules**

- One repository per aggregate root (typical).
- Application services use repositories to load/save aggregates.

---

## 10. Application Services vs Domain Services

### 10.1 Application Service

**Role**

- Represents **use cases / API operations** (CRUD or more complex workflows).

**Responsibilities**

- Orchestrate:
    - Get input from controllers (DTOs, IDs).
    - Load aggregates via repositories.
    - Call **aggregate methods** and **domain services**.
    - Save aggregates.
    - Handle transactions.
    - Call infrastructure (email, queues, external APIs).
- Map between DTOs and domain objects.

**Must NOT**

- Hold core business logic long-term (that lives in domain layer).

### 10.2 Domain Service

**Role**

- Encapsulates **domain logic that doesn’t naturally belong to a single aggregate**.

**Characteristics**

- Lives in the **domain layer**.
- Works only with domain types (aggregates, value objects).
- No HTTP/JSON/DTO/infra concerns.

**Examples**

- `EnrollmentPolicy.canEnroll(student, course, now)` – uses multiple aggregates.
- `PricingService.calculatePrice(cart)` – needs several entities/value objects.

**Guideline**

- If logic clearly belongs to *one* aggregate’s state → put it on the aggregate.
- Use a domain service only when it really spans multiple aggregates or is truly “standalone” domain logic.

---

## 11. Event Storming (quick note)

**Purpose**

- Workshop technique to **discover domain events and flows** with domain experts and devs.
- People write events like “SubmissionGraded”, “AssignmentCreated”, “StudentEnrolled” on sticky notes and arrange them on a timeline.

**Outcome**

- Better understanding of:
    - Core processes.
    - Boundaries between bounded contexts.
    - Candidates for aggregates, domain services, and sagas.

---

## 12. From CRUD to Tactical DDD in your apps

**Where you were**

- Framework-driven design:
    - Controllers → Services → Repositories → Anemic Entities.
    - Entities mostly data.
    - Services / Actions hold business logic.
- Domain-themed names (Course, Assignment, Product)
    - But behavior not inside entities.

**Moving toward Tactical DDD**

- Keep layers (controller, application service, domain, infrastructure).
- Change responsibilities:
    - Put core rules in **entities/aggregates** and **domain services**.
    - Make **application services** thin orchestrators.
- Introduce:
    - Value objects instead of raw strings/ints.
    - Aggregates with explicit invariants.
    - Domain events where things happen that others care about.
    - Sagas for multi-context processes when needed.

---
