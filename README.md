<div align="center">

# 🎓🤖 AI-Assisted Exam Proctoring with Human Review

### *The AI raises a hand. A human makes the call.*

**A fair, transparent, privacy-first remote proctoring system for Nile International University**

![Course](https://img.shields.io/badge/C--SW312-Software%20Engineering-1f6feb?style=for-the-badge)
![Course](https://img.shields.io/badge/C--DE312-Database%20Systems-8250df?style=for-the-badge)
![Team](https://img.shields.io/badge/Team-16-f78166?style=for-the-badge)
![Project](https://img.shields.io/badge/Project-22-2da44e?style=for-the-badge)

![Semester](https://img.shields.io/badge/Semester-Fall%202026-informational?style=flat-square)
![University](https://img.shields.io/badge/Egypt%20University%20of%20Informatics-EUI-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Analysis%20%26%20Design-yellow?style=flat-square)
![Diagrams](https://img.shields.io/badge/Diagrams-StarUML%20%7C%20draw.io-orange?style=flat-square)

[The Problem](#-the-problem) •
[Our Idea](#-the-big-idea) •
[How It Works](#-how-it-works) •
[Features](#-features) •
[Data Model](#-data-model) •
[Deliverables](#-deliverables) •
[Repo Map](#-repository-map) •
[Team](#-team)

</div>

---

## 😬 The Problem

Nile International University runs remote exams for students across many governorates and countries. They tried commercial proctoring tools and… it didn't go well.

| 😤 What went wrong | 💥 Why it hurt |
|---|---|
| The AI **accused students directly**, for looking away or for background noise | Students felt judged by a machine, and some were wrongly accused |
| Tools **collected far more personal data** than needed | Real privacy and legal risk for students recorded at home |
| No clear process for **accommodations, disconnections, or appeals** | Every case was handled differently, with no audit trail |

> 📬 *"We want a proctoring system where AI only flags events, and humans make every decision that affects a student."*
> — Prof. Dalia Rashwan, Vice President for Academic Affairs (our client)

---

## 💡 The Big Idea

> **AI watches. Humans decide.** No student is ever penalized because of an AI flag alone.

Our system is built on four promises:

- ⚖️ **Fair:** the AI only *flags*; a human Reviewer and the Academic Integrity Committee make every decision
- 🔍 **Transparent:** students see exactly what's recorded *before* the exam and give consent
- 🔒 **Privacy-first:** tiered proctoring levels collect only what's needed, and recordings are deleted after the appeal period
- 🔗 **Connected:** integrates with the university LMS, so instructors set up exams once

---

## 🎚️ Proctoring Levels

Not every quiz needs a room scan. Instructors choose the level that fits the exam:

| Level | 🖥️ Screen | 📷 Webcam | 🏠 Room Scan | 🎙️ Audio | Typical use |
|:---:|:---:|:---:|:---:|:---:|---|
| **1** | ✅ | ❌ | ❌ | ❌ | Low-stakes quizzes |
| **2** | ✅ | ✅ | ❌ | ❌ | Most exams |
| **3** | ✅ | ✅ | ✅ | ✅ | High-stakes finals |

> 📏 **The 30% rule:** any exam worth **more than 30%** of the grade must use **Level 2 or higher**. (Exactly 30%? Level 1 is still allowed. Yes, we tested that boundary 😉)

---

## 🔄 How It Works

The full journey of an exam, from setup to final decision:

```mermaid
flowchart LR
    A["👩‍🏫 Instructor<br/>creates exam<br/>+ picks level"] --> B["📝 Student<br/>reviews data<br/>& consents"]
    B --> C["🧪 System check<br/>+ ID verification"]
    C --> D["✍️ Exam in progress"]
    D -->|"AI spots something"| E["🚩 Event flagged<br/>clip + severity"]
    E -->|"high severity"| F["👀 Live Proctor<br/>alerted"]
    D --> G["📤 Submitted"]
    G --> H["🧑‍⚖️ Reviewer checks<br/>every flag"]
    H -->|"no / minor issue"| I["✅ Closed"]
    H -->|"suspected misconduct"| J["🏛️ Integrity<br/>Committee"]
    J --> K["📨 Student responds<br/>& may appeal"]
    K --> L["⚖️ Final decision"]
```

### 🧭 The three stages

<details>
<summary><b>1️⃣ Before the exam: Setup & Pre-Exam</b></summary>

- 👩‍🏫 Instructor creates the exam (course, date, duration, allowed materials, proctoring level)
- ♿ Registered accommodations (like extra time) are applied **automatically**
- 📋 Student sees exactly what data will be collected and gives consent; **no consent, no start**
- 🧪 System check of device, camera, microphone, and connection
- 🪪 Student shows their ID card; the AI compares it with their photo. If it fails, a **live Proctor checks manually**
- 🏫 No suitable device or internet? Book a seat at a **campus testing center**

</details>

<details>
<summary><b>2️⃣ During the exam: Monitoring</b></summary>

- 🚩 The AI watches for: a **second face**, **leaving the camera view**, a **phone**, **another window**, or **voices**
- 🎞️ Each event is saved with a **short clip** and a **severity score**
- 🛑 The AI **never stops an exam**. Ever.
- 🚨 High-severity events alert a **live Proctor**, who may send a warning
- 📶 Disconnections are recorded **separately** from AI events; recording continues offline and uploads later
- ⏱️ Offline for **more than 10 minutes**? The instructor decides on a retake

</details>

<details>
<summary><b>3️⃣ After the exam: Review, Cases & Reporting</b></summary>

- 🧑‍⚖️ A Reviewer looks at **every flagged session** and marks each event as **no issue**, **minor issue**, or **suspected misconduct**
- 📊 Review results reach the instructor **within 3 days**, so grades can be published
- 🏛️ Suspected cases go to the **Academic Integrity Committee**
- ✉️ The student can respond in writing (**7 days**), and appeal a decision (**10 days**)
- 🗑️ Recordings are **deleted after the appeal period**, except for open cases
- 📈 Executives get reports on flag accuracy, possible bias, committee outcomes, and disconnections

</details>

### ⚖️ Life of an integrity case

```mermaid
stateDiagram-v2
    [*] --> Flagged: AI detects event
    Flagged --> UnderReview: Session submitted
    UnderReview --> Closed: No issue / minor issue
    UnderReview --> Referred: Suspected misconduct
    Referred --> AwaitingResponse: Student notified in writing
    AwaitingResponse --> CommitteeReview: Response received or 7 days pass
    CommitteeReview --> Decided: Decision within 21 days
    Decided --> Appealed: Appeal within 10 days
    Appealed --> Decided: Appeal decided
    Decided --> Closed: Appeal period ends
    Closed --> [*]: Eligible recordings deleted
```

---

## ✨ Features

| | Feature | What it does |
|:---:|---|---|
| 🗓️ | **Smart exam scheduling** | Proctoring levels with the 30% rule enforced automatically |
| ♿ | **Automatic accommodations** | Extra time and adjusted settings, no manual setup |
| 📋 | **Informed consent** | Level-specific data disclosure, timestamped consent |
| 🪪 | **Identity verification** | AI face match with a human fallback |
| 🏫 | **Testing-center booking** | Equal access for students without a device or internet |
| 🚩 | **AI event flagging** | Clips + severity scores, never a verdict |
| 🚨 | **Live proctor alerts** | Humans step in on high-severity events |
| 📶 | **Disconnection tracking** | Logged separately, with a 10-minute retake rule |
| 🧑‍⚖️ | **Human review queue** | Every flagged session gets human eyes |
| 🏛️ | **Integrity case management** | Responses, committee decisions, appeals, full audit trail |
| 🗑️ | **Timed data deletion** | Recordings removed after the appeal period |
| 📈 | **Bias & accuracy reports** | Flag confirmation rates and flag rates by student group |
| 🔗 | **LMS integration** | Courses and enrolments imported; single sign-on via LTI |

---

## 👥 Who Uses It

```mermaid
flowchart TB
    subgraph Actors["🎭 System Actors"]
        S["🎓 Student"]
        I["👩‍🏫 Instructor"]
        LP["👀 Live Proctor"]
        R["🧑‍⚖️ Reviewer"]
        CM["🏛️ Committee Member"]
        DS["♿ Disability Services<br/>Coordinator"]
        IT["🛠️ IT Staff"]
        EX["📊 Executive<br/>(VP Academic Affairs)"]
        LMS["🔗 LMS"]
    end
    Actors --> SYS(["🤖 AI-Assisted Exam Proctoring System"])
```

> ℹ️ The Data Protection Authority, the Ministry of Higher Education, the AI & cloud provider, and testing-center staff are **stakeholders**, but they don't use the system directly, so they're not actors.

---

## 📌 Use Cases at a Glance

We found **22 use cases** using the **Event Decomposition Technique**:

| Type | Count | Examples |
|---|:---:|---|
| 🟦 **External events** (an actor asks) | 15 | Create Exam, Record Student Consent, Review Flagged Session, Generate Flag Report |
| 🟨 **Temporal events** (the clock says so) | 2 | Provide Exam Review Results, Delete Eligible Recordings |
| 🟩 **State events** (something changes inside) | 5 | Flag Exam Event, Alert Live Proctor, Record Disconnection, Queue Flagged Session |

<details>
<summary><b>📜 See all 22 use cases</b></summary>

| ID | Use Case | Actor | Trigger |
|:---:|---|---|:---:|
| UC-1 | Create Exam | Instructor | E01 |
| UC-2 | Register Student Accommodations | Disability Services Coordinator | E02 |
| UC-3 | Import LMS Data | IT Staff, LMS | E03 |
| UC-4 | Record Student Consent | Student | E04 |
| UC-5 | Check Student System | Student | E05 |
| UC-6 | Verify Student Identity | Student, Live Proctor | E06 |
| UC-7 | Book Testing-Center Seat | Student | E07 |
| UC-8 | Take Exam | Student | E08 |
| UC-9 | Send Proctor Warning | Live Proctor | E09 |
| UC-10 | Record Retake Decision | Instructor | E10 |
| UC-11 | Review Flagged Session | Reviewer | E11 |
| UC-12 | Respond to Misconduct Case | Student | E12 |
| UC-13 | Record Committee Decision | Committee Member | E13 |
| UC-14 | View Case File and Audit Trail | Committee Member | E14 |
| UC-15 | Generate Flag Report | Instructor, Executive | E15 |
| UC-16 | Provide Exam Review Results | Instructor | TE01 |
| UC-17 | Delete Eligible Recordings | *(internal)* | TE02 |
| UC-18 | Flag Exam Event | *(internal)* | SE01 |
| UC-19 | Alert Live Proctor | Live Proctor | SE02 |
| UC-20 | Record Disconnection | *(internal)* | SE03 |
| UC-21 | Notify Instructor of Long Disconnection | Instructor | SE04 |
| UC-22 | Queue Flagged Session for Review | Reviewer | SE05 |

</details>

---

## 🗄️ Data Model

Everything lives in **one database**. The core entities:

```mermaid
erDiagram
    COURSE ||--o{ EXAM : has
    STUDENT ||--o{ EXAM_SESSION : takes
    EXAM ||--o{ EXAM_SESSION : has
    STUDENT ||--o{ CONSENT : gives
    EXAM_SESSION ||--o{ AI_EVENT : "may have"
    EXAM_SESSION ||--o{ DISCONNECTION : "may have"
    AI_EVENT ||--o{ PROCTOR_ACTION : triggers
    AI_EVENT ||--o| REVIEW : "gets"
    STUDENT ||--o{ INTEGRITY_CASE : "may face"
    EXAM ||--o{ INTEGRITY_CASE : "relates to"
```

> 🖼️ The complete ERD, with all attributes and relationships, is here:
> [`artifacts/diagrams/FULL_ERD_Image.jpg`](artifacts/diagrams/FULL_ERD_Image.jpg) · editable source: [`Entity_Relationship_Diagram_ERD.drawio`](artifacts/diagrams/Entity_Relationship_Diagram_ERD.drawio)

### ❓ Questions the system answers

- ✔️ How often are AI flags **confirmed** by human reviewers?
- 📉 Are flags more frequent for some **groups of students** (a sign of bias)?
- 🏛️ How many cases reached the **committee** this semester, and what were the outcomes?
- 📶 Which exams had the most **technical disconnections**?

---

## 📦 Deliverables

### 🛠️ Software Engineering (C-SW312)

| # | Deliverable | What's inside | Status |
|:---:|---|---|:---:|
| 1 | **Information Gathering & Requirements Engineering** | System vision, stakeholder analysis, functional requirements, elicitation techniques, interview agendas, operational-user questionnaire (Google Form), 2 activity diagrams | ✅ |
| 2 | **User Stories & Use Cases** | User stories for all 4 stakeholder categories with acceptance criteria and INVEST, event decomposition (external, temporal, state), Event–Use Case table, UML use case diagrams for 3 subsystems | ✅ |
| 3 | **Domain Modelling & Behavioural Models + SRS** | Noun technique, domain class diagram, CRUD matrix, activity diagrams, system sequence diagrams, state machine diagrams, Volere SRS | 🚧 |

### 🗃️ Database Systems (C-DE312)

| # | Deliverable | What's inside | Status |
|:---:|---|---|:---:|
| 1 | **Project Description & ERD** | Use case description identifying all entities and interactions, full Entity-Relationship Diagram | ✅ |

---

## 🗺️ Repository Map

```text
📁 artifacts/
├── 📁 diagrams/          🎨 All diagram sources (.mdj, .drawio) + exports (PDF, JPG)
│   ├── Activity Diagram_1 / _2          → exam setup & review workflows
│   ├── Use Case Diagrams.mdj            → 3 subsystem UC diagrams
│   ├── Domain Model Class Diagram       → Deliverable #3
│   └── Entity_Relationship_Diagram_ERD  → the database design
├── 📁 docs/              📝 Working documents, organised by deliverable
│   ├── SWE_Deliverable_#1/
│   ├── SWE_Deliverable_#2/
│   ├── SWE_Deliverable_#3/
│   ├── Database_Systems_Deliverable_#1/
│   ├── SWE Project Deliverables Requirements/   → the brief for each deliverable
│   └── Team 16 (Project 22) Project Resource Pack/  → client request & case files
└── 📁 reports/           📘 Final, submitted technical reports (PDF)
```

### 🚀 Quick links

| I want to… | Go here |
|---|---|
| 📖 Read the client's original request | [`00 Project Request.docx`](<artifacts/docs/Team 16 (Project 22) Project Resource Pack/00 Project Request.docx>) |
| 📘 Read the Requirements Engineering report | [`Information_Gathering_&_Requirements_Engineering_Technical_Report.pdf`](<artifacts/reports/Information_Gathering_&_Requirements_Engineering_Technical_Report.pdf>) |
| 🗃️ Read the ERD report | [`Project_Description_&_ERD_Technical_Report.pdf`](<artifacts/reports/Project_Description_&_ERD_Technical_Report.pdf>) |
| 📌 See every event & use case | [`All System Events and Use Cases.pdf`](<artifacts/docs/SWE_Deliverable_#2/All System Events and Use Cases.pdf>) |
| 🎨 Open the diagrams | [`artifacts/diagrams/`](artifacts/diagrams) |

---

## 🧰 Tools We Use

<div align="center">

![StarUML](https://img.shields.io/badge/StarUML-UML%20Diagrams-ff6f00?style=for-the-badge)
![draw.io](https://img.shields.io/badge/draw.io-ERD-f08705?style=for-the-badge&logo=diagramsdotnet&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-Timeline-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Collaboration-181717?style=for-the-badge&logo=github&logoColor=white)
![Discord](https://img.shields.io/badge/Discord-Team%20Meetings-5865F2?style=for-the-badge&logo=discord&logoColor=white)
![Google Forms](https://img.shields.io/badge/Google%20Forms-Questionnaire-7248B9?style=for-the-badge&logo=googleforms&logoColor=white)
![Canva](https://img.shields.io/badge/Canva-Report%20Design-00C4CC?style=for-the-badge)
![NetBeans](https://img.shields.io/badge/NetBeans-IDE-1B6AC6?style=for-the-badge&logo=apachenetbeanside&logoColor=white)

</div>

> 💡 **Opening the diagrams:** `.mdj` files open in [StarUML](https://staruml.io/), `.drawio` files open in [draw.io / diagrams.net](https://app.diagrams.net/). PDF exports are included for quick viewing.

---

## 👨‍💻 Team

**Team 16** · Egypt University of Informatics · Faculty of Computing and Information Sciences

| Member | Role |
|---|---|
| *Name* | System Analysis |
| *Name* | Requirements Elicitation |
| *Name* | Workflow & Project Coordination |

> 🔄 Roles rotate between deliverables, so everyone gets hands-on with every part of the process. Each report's contributions section lists exactly who did what.

---

## 🙏 Acknowledgements

- 🏛️ **Prof. Dalia Rashwan** and **Nile International University**, our (fictional) client, for the case study
- 📚 *Systems Analysis and Design in a Changing World* (Satzinger, Jackson & Burd), our main SE reference
- 🗃️ *Fundamentals of Database Systems* (Elmasri & Navathe), our main database reference
- 👩‍🏫 Our C-SW312 and C-DE312 instructors and TAs for their guidance and feedback

---

<div align="center">

### ⭐ If you liked our approach to fair AI proctoring, drop a star!

*Built with ☕, Discord calls, and a lot of StarUML arrows by Team 16*

**AI flags. Humans decide. Students are treated fairly.** 🤝

</div>
