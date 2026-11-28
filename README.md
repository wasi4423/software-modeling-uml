<div align="center">

# 📐 Software Modeling – UML

**A single-page study website covering the core UML diagrams, with a diagram for every section.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Mermaid](https://img.shields.io/badge/Mermaid-FF3670?style=for-the-badge&logo=mermaid&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-Light%20%7C%20Dark-2456a6?style=for-the-badge)

[🌐 **Live Page**](https://claude.ai/artifact/RnuihKy3g1tiDHMN9R3u8B) · [📄 Source: `uml-modeling.html`](./uml-modeling.html)

</div>

---

## 📋 Submission Details

| | |
|---|---|
| **Course** | Software Engineering & Project Management |
| **Submitted by** | Isratul Wasi |
| **Student ID** | IT24056 |
| **Submitted to** | Dr. Ziaur Rahman, Professor, Dept. of ICT, MBSTU |

---

## ✨ Overview

This project turns the lecture slides *“Software Modeling – UML”* into an easy-to-read website. Each topic is explained briefly and paired with a rendered diagram.

## 🗂️ Sections & Diagrams

| # | Section | Diagram(s) |
|:-:|---------|------------|
| 1 | **Use Case Diagrams** | Mail order system (actors, boundary, use cases) |
| 2 | **Use Case Specification** | PayVAT table, branching flow (DisplayBasket) |
| 3 | **Package Diagrams** | AddressBook View / Control / Model dependencies |
| 4 | **Class Diagrams** | Class notation, associations & multiplicity, aggregation vs composition, generalization, interfaces |
| 5 | **Sequence Diagrams** | `opt`, `alt` and `loop` fragments |
| 6 | **Advanced Use Cases** | Generalization, `«include»`, `«extend»` (Open file) |
| 7 | **State Diagrams** | Tic-tac-toe, traffic light, entry / exit / do behaviour |
| 8 | **Activity Diagrams** | Course registration with fork, join and decisions |

## 🛠️ Tech Stack

- **HTML5 + CSS3**: one self-contained file, no build step
- **[Mermaid](https://mermaid.js.org/)**: diagrams written as text and rendered in the browser
- **Responsive design**: mobile-friendly with automatic light/dark theme

## 🚀 Run Locally

```bash
# 1. Open the file directly
open uml-modeling.html

# 2. Or serve it
python -m http.server 8000
# then visit http://localhost:8000/uml-modeling.html
```

> **Note:** If you open the file outside the hosted page, add the Mermaid script before `</body>`:
>
> ```html
> <script type="module">
>   import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@10.9.1/dist/mermaid.esm.min.mjs";
>   mermaid.initialize({ startOnLoad: true });
> </script>
> ```

## 📁 Project Structure

```
.
├── uml-modeling.html   # the entire website
└── README.md
```

## 📚 Reference

Lethbridge & Laganière, *Object-Oriented Software Engineering: Practical Software Development using UML and Java*, 2005.

---

<div align="center">

Made with ☕ by **Isratul Wasi** · IT24056 · MBSTU

</div>
