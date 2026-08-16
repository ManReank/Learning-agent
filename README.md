# Learning Agent

Personal AI orchestration assistant for managing daily activities, learning, knowledge, and personal workflows.

Learning Agent menerima **intent dari user**, memahami konteks yang relevan, kemudian membuat dan menjalankan workflow melalui berbagai layanan eksternal.

## Concept

```text
                         User
                          |
                     Intent / Request
                          |
                          v
                   Learning Agent
                          |
                    Orchestrator
                          |
        +-----------------+-----------------+
        |                 |                 |
        v                 v                 v
     Calendar          Learning         Knowledge
        |                 |                 |
        v                 v                 v
    Schedule          Planner           Notion
    Reminder          Material
                      Exercise
                      Progress
                          |
                          v
                       Telegram
```

Agent bukan hanya chatbot. Ia bertindak sebagai **orchestrator** yang mengubah permintaan menjadi action dan workflow.

---

## Main Capabilities

### Personal Assistant

* [ ] Create calendar events
* [ ] Manage schedules
* [ ] Deadline tracking
* [ ] Automated reminders
* [ ] Daily schedule
* [ ] Task management

Example:

```text
"Ada tugas Cloud Computing,
deadline Jumat."

        ↓

Task
+
Calendar Event
+
Reminder H-1
```

### Learning Assistant

* [ ] Learning goal management
* [ ] Learning plan generation
* [ ] Schedule learning activities
* [ ] Generate learning material
* [ ] Generate exercises
* [ ] Evaluate answers
* [ ] Track learning progress
* [ ] Review learning history

Example:

```text
"Aku mau belajar Microservices."

        ↓

Learning Plan
        ↓
Topics
        ↓
Tasks
        ↓
Experiments
        ↓
Schedule
```

### Knowledge Assistant

* [ ] Receive learning material
* [ ] Summarize material
* [ ] Explain material
* [ ] Extract important concepts
* [ ] Organize knowledge
* [ ] Store knowledge in Notion
* [ ] Retrieve previous knowledge

Example:

```text
Material
   ↓
Agent
   ↓
Summarize
   ↓
Organize
   ↓
Notion
```

### Context-Aware Planning

Agent should consider existing commitments before creating a new plan.

```text
New Learning Goal
       +
College Schedule
       +
Assignments
       +
Deadlines
       +
Available Time
       ↓
Learning Planner
       ↓
Realistic Schedule
```

The system should avoid creating schedules that conflict with existing activities.

---

## Target Architecture

```text
                           User
                            |
                         Telegram
                            |
                            v
                     Agent Interface
                            |
                            v
                      Orchestrator
                            |
          +-----------------+-----------------+
          |                 |                 |
          v                 v                 v
       Planner           Scheduler         Task Manager
          |                 |                 |
          +-----------------+-----------------+
                            |
                          Workers
                            |
       +--------------------+--------------------+
       |                    |                    |
       v                    v                    v
      LLM                Calendar              Notion
   Provider             Integration          Integration
       |                    |                    |
       +--------------------+--------------------+
                            |
                            v
                         Database
```

## Infrastructure Target

```text
                     Git Repository
                           |
                          CI/CD
                           |
                           v
                          VPS
                           |
              +------------+------------+
              |                         |
              v                         v
         Application                 Worker
              |                         |
              +------------+------------+
                           |
                        Database
```

Architecture dikembangkan secara incremental. Tidak semua komponen harus langsung tersedia.

---

## Core Workflow

### Task / Deadline

```text
User
 ↓
Task + Deadline
 ↓
Orchestrator
 ↓
Database
 ├── Calendar
 └── Reminder
        ↓
      Telegram
```

### Learning

```text
Learning Interest
 ↓
Planner
 ↓
Learning Plan
 ↓
Tasks + Experiments
 ↓
Calendar
 ↓
Learning Session
 ↓
Exercise / Material
 ↓
Progress
```

### Knowledge

```text
Material
 ↓
LLM
 ↓
Summary / Notes
 ↓
Knowledge Storage
 ↓
Notion
```

---

## Integrations

| Service      | Purpose                       | Status  |
| ------------ | ----------------------------- | ------- |
| Telegram     | User interface & notification | Planned |
| LLM Provider | Reasoning & generation        | Planned |
| Calendar     | Schedule & deadline           | Planned |
| Notion       | Knowledge & learning data     | Planned |
| Database     | Application state             | Planned |

---

## Implementation Priority

```text
1. Core Agent
      ↓
2. Task + Calendar + Reminder
      ↓
3. Learning Planner
      ↓
4. Notion / Knowledge Management
      ↓
5. Learning Interaction
      ↓
6. Advanced Orchestration
```

Infrastructure follows actual requirements rather than the target architecture.

```text
Simple
  ↓
Functional
  ↓
Automated
  ↓
Reliable
  ↓
Scalable
```

Resource constraints are part of the design. New services or infrastructure components should only be introduced when there is a clear requirement for them.

---

## Progress

| Component             | Planned | Actual |
| --------------------- | ------- | ------ |
| Agent Core            | Planned | —      |
| Orchestrator          | Planned | —      |
| Task Management       | Planned | —      |
| Calendar              | Planned | —      |
| Reminder              | Planned | —      |
| Learning Planner      | Planned | —      |
| Learning Material     | Planned | —      |
| Exercise / Evaluation | Planned | —      |
| Knowledge Management  | Planned | —      |
| Notion                | Planned | —      |
| Telegram              | Planned | —      |
| LLM                   | Planned | —      |
| Database              | Planned | —      |
| Docker                | Planned | —      |
| CI/CD                 | Planned | —      |
| VPS                   | Planned | —      |
| Monitoring            | Planned | —      |

> **Planned** = target capability/design
> **Actual** = current implementation state

This document represents the intended state of the project and is updated as the implementation evolves.

## Data & Source of Truth

Learning Agent menggunakan pemisahan antara **operational state** dan **knowledge/content**.

```text
                         OpenClaw
                       Orchestrator
                            |
          +-----------------+-----------------+
          |                 |                 |
          v                 v                 v
       SQLite           Google Calendar     Notion
   Operational State      Scheduling       Knowledge
          |
          v
      Automation
          |
          v
       Telegram
