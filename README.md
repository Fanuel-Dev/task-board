# 📌 Corkboard — Tactile Sticky Note Kanban Task Engine

[![Stack](https://img.shields.io/badge/Stack-HTML5%20%7C%20CSS3%20%7C%20JavaScript-d97706?style=for-the-badge&logoColor=fff)](https://github.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-3b82f6?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![UX Design](https://img.shields.io/badge/UI-Tactile%20Corkboard%20%2F%20Kanban-92400e?style=for-the-badge)](https://github.com/)

> **"A tactile, visual workspace for agile task management and sticky-note workflow tracking."**

**Corkboard** is a client-side Kanban task board application engineered to blend skeuomorphic sticky note aesthetics with agile project management functionality. Designed around a warm cork backdrop with 3D pushpin indicators, it features multi-column workflow tracking (*Inbox*, *In Progress*, *Review*, *Done*), priority filtering, subtask progress meters, due date tracking with overdue alerts, and real-time search indexing.

[Explore Live Workspace](https://yourusername.github.io/corkboard) • [Report a Bug](https://github.com/yourusername/corkboard/issues) • [Request Feature](https://github.com/yourusername/corkboard/issues)

---

## 📸 Interface Preview & Gallery

### Sticky Note Kanban Columns & Task Metadata
<!-- Replace this placeholder URL with your real cropped screenshot once uploaded to GitHub -->
![Corkboard Interface Workspace](photo.png)

### 🎥 Interactive Kanban Walkthrough
> **Watch Corkboard in action:** Click the workspace preview below to see task creation, column state progression, priority filtering, subtask progress tracking, and local storage data persistence.

[![Corkboard Interactive Walkthrough](https://raw.githubusercontent.com/yourusername/corkboard/main/assets/screenshots/video-thumbnail.png)](https://github.com/yourusername/corkboard "Watch Walkthrough")

---

## ✨ Core Engineering & Feature Set

* **📋 Agile Multi-Column Workflow:** Organize tasks across structured lifecycle columns (`Inbox`, `In Progress`, `Review`, and `Done`) with live task counters per column.
* **🏷️ Task Metadata & Subtask Progress:** Tracks category tags (*comms*, *design*, *bug*, *urgent*, *docs*), completion metrics (*1/2 done* with visual progress bars), and target completion dates (*Jul 30*, *Aug 8*).
* **⚠️ Overdue & Status Monitoring:** Header dashboard tracks total workspace stats (`5 tasks · 1 done · 1 overdue`) with automatic visual alert tags on overdue cards (`⚠️ Jul 28`).
* **🔍 Priority Filtering & Real-Time Search:** Instant search input combined with quick priority filter toggles (`All`, `High`, `Med`, `Low`) to isolate key deliverables effortlessly.
* **🎨 Tactile Skeuomorphic UI:** Styled with warm cork textures, pastel paper note hues (cyan, yellow, rose, purple, green), subtle tilt angles, drop shadows, and colorful 3D pushpin head accents.
* **💾 Local State Persistence:** All task creation, editing, column moves, and deletions sync instantly to browser `localStorage` to retain project state across reloads.

---

## 🛠 Tech Stack Matrix

| Module | Selected Technologies | Architectural Mandate |
| :--- | :--- | :--- |
| **Structure** | HTML5 | Accessible task columns, modal creation forms, inline input fields, action buttons |
| **Styling** | CSS3 Grid / Flexbox | Custom skeuomorphic card tilts, cork background texturing, progress bar components |
| **Engine** | Vanilla JavaScript | Drag-and-drop state updates, search/filter algorithms, DOM node manipulation, `localStorage` |

---

## 📦 Rapid Local Setup

### 1. Repository Clone
```bash
[git clone [https://github.com/yourusername/corkboard.git](https://github.com/yourusername/corkboard.git)
cd corkboard](https://github.com/Fanuel-Dev/task-board.git)
