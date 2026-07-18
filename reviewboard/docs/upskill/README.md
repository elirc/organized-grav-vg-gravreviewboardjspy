# Review Board Codebase Training Lab — Welcome

Welcome to the **Review Board Codebase Training Lab**. This lab is designed specifically for a professional JavaScript/TypeScript developer who is learning Python and looking to master production-grade full-stack systems engineering. It prepares you to handle mid-to-senior-level full-stack and backend roles at enterprise, Fortune-500-style engineering teams by using a real-world, high-traffic product as your training ground.

---

## What is Review Board?

Review Board is a powerful, production-proven web application designed for comprehensive, multi-platform code and document reviews. Built by Beanbag, Inc., it integrates deeply with numerous version control systems including Git, Perforce, SVN, and Mercurial. The application is built on a highly modular and extensible architecture, utilizing a **Python Django** backend paired with a structured **Backbone.js and TypeScript** frontend. Rather than using generic frameworks like Django REST Framework (DRF), Review Board demonstrates how large scale systems construct specialized, robust REST APIs via custom layers (`WebAPIResource`). It includes extensive extension capability, real-time comment tracking, issue-resolution workflows, diff parsing engines, and automated notification systems.

---

## Transitioning from JS/TS to Python: The Learning Pathways

This training suite leverages what you already know about JavaScript, TypeScript, and web engineering, and bridges it directly to Python equivalents.

### Suggested Study Tracks

Depending on your schedule and current background, choose one of these three tracks to consume this lab:

| Pathway | Duration | Focus Area | Weekly Time |
| :--- | :--- | :--- | :--- |
| **The Weekend Sprint** | 2 Days | Fast-track setup, tracing core request flows, and practicing minor patches | 12 - 16 hours |
| **The Two-Week Deep Dive** | 14 Days | Deep-diving into the language bridges, fullstack contract, testing, and debugging | 1.5 - 2 hours / day |
| **The Enterprise Prep** | Ongoing | Exhausting the code-reading gym, mock reviews, and practicing system design prompts | Self-paced |

### Recommended Path by Starting Level

*   **Junior Pathway**: Focus on `00-fast-track.md` and basic CRUD models. Understand how frontend components make API requests that map directly to database queries. Complete the "Good First" contribution tickets.
*   **Mid-Level Pathway**: Focus on `03-language-bridge/`, `04-fullstack-contract.md`, and `05-architecture/`. Study transaction boundaries, custom caching strategies, and validation layers.
*   **Senior Pathway**: Concentrate on the architectural critique (`06-architecture-critique.md`), scale-out mechanics, security audits, and the full system design prompts in `10-interview-prep.md`.

---

## 🧠 The Senior Mindset: Shifting Perspectives

As you go through this training lab, keep in mind how different engineering levels approach the codebase:

> **Junior Engineer**: *"How do I make this code work and pass the tests?"*
> Focuses on syntax, localized logic, and immediate task completion.
>
> **Mid-Level Engineer**: *"Is this the right pattern? How does this component connect to the rest of the application?"*
> Focuses on readability, design patterns, reuse, and adherence to codebase conventions.
>
> **Senior Staff Engineer**: *"What does this commit us to? Who pays the maintenance cost in two years? What is the blast radius if this fails under high load, and how do we monitor it?"*
> Focuses on lifecycle risk, performance overhead, operational overhead, observability boundaries, and system stability.

---

## How the Modules Connect

The **20 files** in this upskill suite form a highly connected, self-guided learning graph:
We start with the **Upskill Manifest** (`_progress.md`) and this **Orientation Manual** (`README.md`) to guide your trajectory, leading into the **Fast Track** (`00-fast-track.md`) to secure a working environment and an immediate quick win. From there, the lab branches into **Codebase Cartography** (`01-cartography/`), providing structural and tooling roadmaps, before plunging into the **Request Flows** centerpiece (`02-request-flows/`), which traces core operations in slow-motion replay. Next, the **Language Bridge** (`03-language-bridge/`) and **Fullstack Contract** (`04-fullstack-contract.md`) ground Python concepts into their JS equivalents. The **Architecture** modules (`05-architecture/` and `06-architecture-critique.md`) critique design trade-offs, which feeds into **Quality Engineering** (`07-quality/`), detailing test rigs and security models. Finally, the **Gym** (`08-code-reading-gym.md`), **Contribution Ladder** (`08-contribution-practice.md`), **Interview Prep** (`10-interview-prep.md`), and **Reference Guide** (`11-reference.md`) equip you with verified commands and behavioral templates to ace enterprise hiring loops.
