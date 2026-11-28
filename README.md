[README.md](https://github.com/user-attachments/files/35552266/README.md)
<div align="center">

# 📐 Software Modeling – UML

### An interactive study website covering the essential UML diagrams — with a diagram for every section

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Mermaid](https://img.shields.io/badge/Mermaid-FF3670?style=for-the-badge&logo=mermaid&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-Mobile%20%7C%20Desktop-2456a6?style=for-the-badge)
![Theme](https://img.shields.io/badge/Theme-Light%20%2F%20Dark-111827?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-2ea44f?style=for-the-badge)

[🌐 **View Live Website**](https://claude.ai/artifact/RnuihKy3g1tiDHMN9R3u8B) &nbsp;•&nbsp; [📄 **Source Code**](./uml-modeling.html) &nbsp;•&nbsp; [📚 **Reference**](#-references)

</div>

---

## 📑 Table of Contents

1. [Submission Details](#-submission-details)
2. [About the Project](#-about-the-project)
3. [Objectives](#-objectives)
4. [Features](#-features)
5. [Sections & Diagrams at a Glance](#-sections--diagrams-at-a-glance)
6. [Detailed Section Guide](#-detailed-section-guide)
7. [UML Notation Cheat Sheet](#-uml-notation-cheat-sheet)
8. [Code Examples](#-code-examples)
9. [Tech Stack](#-tech-stack)
10. [Project Structure](#-project-structure)
11. [Getting Started](#-getting-started)
12. [Design Decisions](#-design-decisions)
13. [Key Takeaways](#-key-takeaways)
14. [Future Improvements](#-future-improvements)
15. [References](#-references)
16. [Author](#-author)

---

## 📋 Submission Details

| Field | Details |
|:------|:--------|
| 🎓 **Course Title** | Software Engineering & Project Management |
| 👨‍🎓 **Submitted by** | Isratul Wasi |
| 🆔 **Student ID** | IT24056 |
| 👨‍🏫 **Submitted to** | Dr. Ziaur Rahman |
| 🏛️ **Designation** | Professor, Department of Information and Communication Technology (ICT) |
| 🏫 **Institution** | Mawlana Bhashani Science and Technology University (MBSTU), Santosh, Tangail |

---

## 📖 About the Project

This project converts the lecture material **“Software Modeling – UML”** into a clean, single-page website. Instead of static slides, every concept is explained in short, exam-friendly language and paired with a **rendered diagram** so the idea can be *seen*, not just read.

The page covers the full journey of modeling a software system:

```mermaid
flowchart LR
    A[Requirements] --> B[Use Case Diagrams]
    B --> C[Package Diagrams]
    C --> D[Class Diagrams]
    D --> E[Sequence Diagrams]
    E --> F[State Diagrams]
    F --> G[Activity Diagrams]
```

---

## 🎯 Objectives

- Understand **why** software is modeled before it is coded.
- Learn the **notation and purpose** of eight core UML diagram types.
- See how **diagrams relate to code** (aggregation vs composition, generalization, interfaces).
- Practice reading diagrams: actors, multiplicity, guards, fragments, forks and joins.
- Present the material in a format that is **easy to revise before exams**.

---

## ✨ Features

| Feature | Description |
|:--------|:------------|
| 🧩 **8 topic sections** | Each with a short explanation and at least one diagram |
| 📊 **Text-based diagrams** | Written in Mermaid, so they stay sharp at any zoom level |
| 🧭 **Sticky navigation bar** | Jump to any section instantly; scrolls smoothly |
| 🌗 **Auto light / dark mode** | Follows the device’s theme preference |
| 📱 **Fully responsive** | Wide diagrams and tables scroll inside their own container |
| ⚡ **Zero dependencies to build** | One self-contained HTML file, no framework, no build step |
| 🧾 **Specification tables** | Use case specs presented as readable tables |
| 💻 **Java snippets** | Short code to show how UML maps to implementation |

---

## 🗂️ Sections & Diagrams at a Glance

| # | Section | Purpose | Diagram(s) Included |
|:-:|:--------|:--------|:--------------------|
| 1 | **Use Case Diagrams** | Show what the system does for whom | Mail order system |
| 2 | **Use Case Specification** | Describe each use case step by step | PayVAT table, DisplayBasket branching flow |
| 3 | **Package Diagrams** | Group elements, show dependencies | AddressBook View / Control / Model |
| 4 | **Class Diagrams** | Show static structure | Class, associations, aggregation, composition, generalization, interface |
| 5 | **Sequence Diagrams** | Show object collaboration over time | `opt`, `alt`, `loop` |
| 6 | **Advanced Use Cases** | Reuse and refine use cases | Generalization, `«include»`, `«extend»` |
| 7 | **State Diagrams** | Show life cycle of an object/system | Tic-tac-toe, traffic light, entry/exit/do |
| 8 | **Activity Diagrams** | Model processes and concurrency | Course registration with fork/join |

---

## 🔍 Detailed Section Guide

### 1️⃣ Use Case Diagrams

Show **actors** (outside the system), **use cases** (inside the **system boundary**) and **communication relationships**.

```mermaid
flowchart LR
    Cu[Customer]
    subgraph S[Mail order system]
        PO([PlaceOrder])
        CO([CancelOrder])
        CS([CheckOrderStatus])
        SC([SendCatalog])
        SP([ShipProduct])
    end
    SH[Shipping Company]
    DI[Dispatcher]
    Cu --- PO & CO & CS & SC
    SP --- SH
    SP --- DI
```

### 2️⃣ Use Case Specification

A use case is documented with: **name, ID, actors, preconditions, flow of events, postconditions**.

| Field | PayVAT (UC1) |
|:------|:-------------|
| Actors | Company, Government |
| Precondition | It is the end of a business quarter |
| Flow | 1. Company starts → 2. System computes VAT owed → 3. System sends electronic payment |
| Postcondition | Government receives the correct amount of VAT |

**Branching comes in two ways:**
- 🔀 *In the normal process* — an `If` step inside the main flow.
- ⚠️ *Anywhere during the process* — an **alternative flow** (e.g., “customer may leave at any time”).

Loops (`for` / `while`) are possible but used **rarely**.

### 3️⃣ Package Diagrams

Packages group classes and other packages. A **dependency A → B** means *A relies on B*, so **changing B may affect A**.

```mermaid
flowchart TB
    V["«subsystem»<br/>AddressBookView"]
    C["«subsystem»<br/>AddressBookControl"]
    M["«subsystem»<br/>AddressBookModel"]
    V -.-> C
    C -.-> V
    C -.-> M
    V -.-> M
```

### 4️⃣ Class Diagrams

Cover the **static structure**: classes, attributes, operations and relationships.

```mermaid
classDiagram
    Employee "*" --> "1" Company : worksFor
    Office "0..1" --> "*" Employee : allocatedTo
    AdministrativeAssistant "*" -- "1..*" Manager : supervisor
    Order o-- "1" Address
    Building "1" *-- "*" Room
    Animal <|-- AquaticAnimal : habitat
    Animal <|-- LandAnimal : habitat
    class Cashier{
        <<interface>>
        withdraw()
        deposit()
    }
    Cashier <|.. Employee
    Cashier <|.. ATM
```

| Relationship | Meaning | In code |
|:-------------|:--------|:--------|
| **Association** | Objects collaborate; multiplicity at each end | Reference, parameter, created object |
| **Aggregation** ◇ | Part–whole, **parts can be shared** | Field set from outside (constructor/setter) |
| **Composition** ◆ | Strong aggregation, **parts not shared** | Whole creates parts, exposes no getters |
| **Generalization** △ | Subclass specializes superclass | `extends` |
| **Interface** ◯ | Contract any class can fulfil | `implements` |

### 5️⃣ Sequence Diagrams

A class diagram does not show *how objects collaborate* to realize a use case — sequence diagrams do.

```mermaid
sequenceDiagram
    participant G as :GUI
    participant CS as :CourseSection
    participant S as aStudent:Student
    participant C as :Course
    participant R as :Registration
    G->>CS: requestToRegister(aStudent)
    CS->>C: getPrerequisite()
    CS->>S: hasPassedCourse(prereq)
    opt hasPrerequisite
        CS-->>R: create
        R->>S: addToSchedule()
        R->>CS: addToRegistrationList()
    end
    CS-->>G: done
```

| Fragment | Use |
|:---------|:----|
| `opt` | Optional interaction (if condition is true) |
| `alt` | Alternative flows (if / else if / else) |
| `loop` | Repeated interaction |

### 6️⃣ Advanced Use Case Features

```mermaid
flowchart BT
    SA[System Administrator] -->|is-a| OU[Ordinary User]
    OU --- OF([Open file])
    OT([Open file by typing name]) -->|specializes| OF
    OB([Open file by browsing]) -->|specializes| OF
    NE([Attempt to open file that does not exist]) -. "«extend»" .-> OT
    OB -. "«include»" .-> BF([Browse for file])
```

- **Generalization** — refines an abstract step (e.g., *Open file*).
- **`«extend»`** — a *branching flow* that is complex or reused.
- **`«include»`** — a *part of the normal flow* that is complex or reused in more than one use case.

### 7️⃣ State Diagrams

Transitions use the label format **`trigger [guard] / action`**. States can define `entry`, `exit` and `do` behaviour.

```mermaid
stateDiagram-v2
    [*] --> XTurn
    XTurn --> OTurn
    OTurn --> XTurn
    XTurn --> XWin
    XTurn --> Tie
    OTurn --> Tie
    OTurn --> OWin
    XWin --> [*]
    Tie --> [*]
    OWin --> [*]
```

```mermaid
stateDiagram-v2
    [*] --> RedLight
    RedLight --> GreenLight : after(30s)
    GreenLight --> YellowLight : after(25s)
    YellowLight --> RedLight : after(5s)
```

### 8️⃣ Activity Diagrams

Best for **process / algorithm modelling** and especially **concurrent activities**. Swimlanes assign steps to classes.

```mermaid
flowchart TD
    S((Start)) --> R[CourseSection: Receive registration request]
    R --> F{{Fork}}
    F --> P[Student: Check prerequisites]
    F --> V[CourseSection: Verify course not full]
    P -->|hasPrereqs| J
    P -->|doesNotHavePrereqs| SP[Student: Check special permission]
    SP -->|hasPermission| J
    SP -->|noPermission| X1((End))
    V -->|notFull| J
    V -->|full| X2((End))
    J{{Join}} --> CR[CourseSection: Complete registration] --> E((End))
```

| Element | Meaning |
|:--------|:--------|
| **Fork** | One incoming, many outgoing — splits into concurrent threads |
| **Join** | Many incoming, one outgoing — waits for all threads |
| **Rendezvous** | Many in, many out — all in must occur before any out |

---

## 🧾 UML Notation Cheat Sheet

| Diagram | Key Symbols |
|:--------|:------------|
| Use case | Stick figure = actor · Oval = use case · Rectangle = system boundary |
| Package | Tabbed folder · Dashed arrow = dependency |
| Class | `-` private · `+` public · `*` many · `0..1` optional · `1..*` one or more |
| Sequence | Lifeline (dashed) · Activation bar · Solid arrow = call · Dashed arrow = create/return |
| State | Black dot = start · Ringed dot = end · Rounded box = state |
| Activity | Diamond = decision · Thick bar = fork/join · Rounded box = action |

---

## 💻 Code Examples

**Aggregation — parts can be shared**

```java
class Order {
    private Address addr;
    public Order(Address a) { addr = a; }
}

Address a = new Address();
Order o1 = new Order(a);   // shared address
Order o2 = new Order(a);
```

**Composition — parts are owned**

```java
class Building {
    private Room livingRoom;
    public Building() { livingRoom = new Room(); }  // created by the whole
    // no getter exposing livingRoom
}

Building b1 = new Building();   // each building has its own rooms
Building b2 = new Building();
```

---

## 🛠️ Tech Stack

| Technology | Role |
|:-----------|:-----|
| **HTML5** | Page structure and semantic sections |
| **CSS3** | Layout, sticky nav, responsive design, light/dark theme via CSS variables |
| **[Mermaid](https://mermaid.js.org/)** | Text-to-diagram rendering for all UML diagrams |

---

## 📁 Project Structure

```
.
├── uml-modeling.html    # Complete website (HTML + CSS + Mermaid diagrams)
└── README.md            # Project documentation
```

---

## 🚀 Getting Started

**Option 1 — Open directly**

```bash
open uml-modeling.html        # macOS
start uml-modeling.html       # Windows
xdg-open uml-modeling.html    # Linux
```

**Option 2 — Local server**

```bash
python -m http.server 8000
# visit http://localhost:8000/uml-modeling.html
```

> **ℹ️ Diagrams not showing?** Outside the hosted page, add this before `</body>`:
>
> ```html
> <script type="module">
>   import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@10.9.1/dist/mermaid.esm.min.mjs";
>   mermaid.initialize({ startOnLoad: true });
> </script>
> ```

---

## 🧠 Design Decisions

- **Diagrams as text** — easy to edit, version and keep consistent with the content.
- **Single file** — simple to submit, share and open anywhere.
- **Theme variables** — colors defined once on `:root`, with dark values under `prefers-color-scheme`.
- **Scrollable wide content** — diagrams and tables never break the mobile layout.
- **One section per diagram family** — mirrors the order of the lecture for easy revision.

---

## 🏁 Key Takeaways

1. **Use cases** capture *what* the system does; **specifications** capture *how it behaves step by step*.
2. **Class diagrams** show structure, **sequence diagrams** show collaboration — both are needed.
3. **Aggregation** shares parts; **composition** owns them.
4. **`«include»`** = mandatory reuse, **`«extend»`** = optional branch.
5. **State diagrams** model an object’s life cycle; **activity diagrams** model workflows and concurrency.

---

## 🔮 Future Improvements

- [ ] Add a printable / PDF-friendly version
- [ ] Add quiz questions at the end of each section
- [ ] Add a worked example project (e.g., library management system)
- [ ] Add a theme toggle button
- [ ] Add deployment on GitHub Pages

---

## 📚 References

- Lethbridge, T. C. & Laganière, R. (2005). *Object-Oriented Software Engineering: Practical Software Development using UML and Java.*
- Lecture slides: *Software Modeling – UML* (course material).
- Mermaid documentation — <https://mermaid.js.org/>

---

## 👤 Author

<div align="center">

**Isratul Wasi**
ID: IT24056 · Department of ICT, MBSTU

*Submitted to* **Dr. Ziaur Rahman**, Professor, Dept. of ICT, MBSTU
Course: **Software Engineering & Project Management**

⭐ *If this helped you revise, consider giving the repo a star!* ⭐

</div>
