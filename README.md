# InCampus — Admissions Decision-Support & Anti-Broker Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Web-blue.svg)](index.html)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20(Pure%20HTML%2FJS)-brightgreen.svg)](index.html)
[![Methodology](https://img.shields.io/badge/Methodology-Stanford%20d.school%20Design%20Thinking-orange.svg)](docs/)

> **Design Thinking Project Submission**  
> *Targeted at Eliminating Student Admission Uncertainty and Commercial Broker Spam in Higher Education.*

---

## 🏛️ System Architecture: Single Self-Contained Platform

This platform is engineered as a **single, 100% self-contained web platform** (`index.html`) featuring an **in-file embedded database** and **zero external server dependencies**.

```mermaid
graph TD
    A["Single Self-Contained index.html"] --> B["Home View: Clean Private College Showcase (Matrix View)"]
    A --> C["Header: 'Portal Login / Sign In' Modal"]
    
    C --> D["Option 1: 🎓 Student Access"]
    D --> D1["Sign In (Student ID / Email & Password)"]
    D --> D2["New User? Sign Up (Name, Email, 12th PCM %, Rank)"]
    D1 & D2 --> D3["Student Portal: Academic Profile, Eligibility Matcher, Free Application Wizard"]
    D3 --> D4["100% Free Direct Institutional Submission (Zero Application Fee)"]
    D3 --> D5["Instant Watermarked PDF Receipt & Offer Letter Generator"]
    
    C --> E["Option 2: 🏛️ College Access"]
    E --> E1["Institutional Sign In (College ID & Password)"]
    E --> E2["New College? Onboard / Register (College Name, State, Fees, Quota)"]
    E1 & E2 --> E3["College Admissions Desk: Real-time Candidate Queue & Merit Offer Letters"]
    
    A --> F["Embedded Local Database (localStorage + in-memory JSON)"]
    F -.->|"Zero external server or SQLite required"| A
```

---

## 🚀 How to Run & Test

### 1. Direct Browser Launch (Zero Installation)
- Open [`index.html`](index.html) directly in any modern web browser (Chrome, Edge, Firefox, Safari).
- **No server, Node.js, or database installation is required!** All data persists in browser `localStorage`.
- Alternatively, this repository can be served via **GitHub Pages** directly from the root of the `main` branch.

### 2. Demo Testing Credentials
- **🎓 Student Access**:
  - **Email**: `student.applicant@wbjee.edu.in`
  - **Password**: `student123`
  - *(Or click **"New User? Register"** to create a custom student applicant profile)*
- **🏛️ College Access**:
  - **College ID**: `hit-kolkata` (Heritage Institute of Technology)
  - **Password**: `college123`
  - *(Other pre-seeded institutions: `mit-manipal`, `vit-vellore`, `iem-saltlake`, or click **"New College? Register"** to onboard a new institution)*

---

## 📂 Project Structure

```
InCampus/
├── .gitattributes                               # Git line ending and binary normalization
├── .gitignore                                   # Standard repository ignores (cache, OS, secrets)
├── LICENSE                                      # MIT License
├── README.md                                    # Comprehensive project documentation
├── index.html                                   # Consolidated, self-contained web platform
├── assets/                                      # Brand emblems and persona/hero artwork
│   ├── ananya_persona.jpg                       # Target user persona photograph
│   ├── crest-icon.svg                           # Brand crest emblem
│   ├── incampus_hero_visual.jpg                 # Hero visual artwork
│   └── logo.png / logo.svg                      # Official InCampus logo marks
└── docs/                                        # Stanford d.school Design Thinking Documentation
    ├── 01-problem-and-scope.md                  # Problem definition & domain constraints
    ├── 02-user-research.md                      # Qualitative & quantitative research findings
    ├── 03-persona-and-empathy-map.md            # Primary persona (Ananya) & empathy map
    ├── 04-user-journey.md                       # Current journey vs. InCampus ideal journey
    ├── 05-ideation-and-hmw.md                   # How Might We questions & feature prioritization
    ├── 06-prototype-decisions.md                # Architecture & UI/UX prototyping trade-offs
    ├── 07-usability-testing-and-iterations.md   # User test sessions & iterative refinements
    └── 08-success-metrics-and-ethics.md         # Key performance metrics & ethical guardrails
```

---

## 📚 Design Thinking Academic Documentation

Detailed documentation following the 5-stage Stanford d.school framework is cataloged in the [`docs/`](docs/) directory:
1. [Stage 1: Empathize — Problem & Scope](docs/01-problem-and-scope.md)
2. [Stage 1: Empathize — User Research](docs/02-user-research.md)
3. [Stage 2: Define — Persona & Empathy Map](docs/03-persona-and-empathy-map.md)
4. [Stage 2: Define — User Journey Mapping](docs/04-user-journey.md)
5. [Stage 3: Ideate — Ideation & HMW Framework](docs/05-ideation-and-hmw.md)
6. [Stage 4: Prototype — Prototype Decisions & Architecture](docs/06-prototype-decisions.md)
7. [Stage 5: Test — Usability Testing & Iteration Log](docs/07-usability-testing-and-iterations.md)
8. [Impact & Ethics: Success Metrics & Guardrails](docs/08-success-metrics-and-ethics.md)

---

## 👤 Creator

- **Sahnik Marik**

---

## 📄 License

This project is open-source and released under the [MIT License](LICENSE).
