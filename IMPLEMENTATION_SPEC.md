# FixIt: Neighborhood Issue Reporting Mobile App — Implementation Spec

> Source: [FixIt Capstone Figma UI & Prototyping Assignment.pdf](FixIt%20Capstone%20Figma%20UI%20%26%20Prototyping%20Assignment.pdf)

---

## 1. Project Overview & Figma File Setup

- **Figma File Name:** `FixIt – Neighborhood Issue App` (Figma Starter / Free Tier)
- **Core Product Workflow:** **Spot → Snap → Pin → Track**
  - **Spot & Categorize:** Select category (*Roads / Pothole, Streetlights, Waste / Garbage, Water / Water Leak, Parks*).
  - **Snap & Pin:** Attach photo + confirm exact street location (with nearby duplicate check).
  - **Submit & Track:** Receive Ticket ID (e.g., `#FIX-2049`) and track status (`Submitted` → `In Progress` → `Fixed`).
- **Required 3-Page Architecture:**
  1. `01 – Product Planning`
  2. `02 – Wireframes`
  3. `03 – UI & Prototype`
- **Deliverable:** Figma file link + formal **Version 1.0** commit.

---

## 2. Stage 1 — `01 – Product Planning` (2×2 Executive Grid)

Generate content with ChatGPT or Gemini using the **7 Ingredients of Prompt Engineering** (*Role, Context, Task, Constraints, Examples, Output Format, Success Criteria*), then lay out 4 cards in a clean **2×2 grid**:

| Card | Required Content |
| :--- | :--- |
| **Card 1 – Problem & Goal** | Define the civic reporting bottleneck (hard-to-find phone numbers, complex web forms) and MVP V1 scope boundaries. |
| **Card 2 – User Persona** | Resident persona (e.g., *Rohan*, a daily commuter reporting a broken streetlight) with goals and pain points. |
| **Card 3 – Requirements Matrix** | Functional requirements (categorize, photo upload, GPS pin, duplicate upvote, status tracking) & Non-Functional requirements (mobile-first speed, accessibility, clarity). |
| **Card 4 – User Flow Diagram** | **Happy Path:** New report submitted end-to-end.<br>**Alternative Path:** Duplicate issue already reported nearby → user upvotes/confirms instead of creating a duplicate. |

---

## 3. Stage 2 — `02 – Wireframes` (8 Grayscale Mobile Screens)

- **Frame Specs:** `393 × 852 px`, grayscale only, arranged horizontally with **`40px` spacing**.
- **Required Screens:**

| Screen | Required Structural Elements & UX Purpose |
| :--- | :--- |
| **`01 – Home`** | `FixIt` app header, quick-report CTA banner, 5 category tiles, recent neighborhood updates feed, bottom nav. |
| **`02 – Select Category`** | Visual grid of 5 categories (*Pothole, Streetlight, Garbage, Water Leak, Park*) + Search filter bar. |
| **`03 – Nearby Reports`** | Duplicate-check list of issues already reported on that street + **`Upvote / Confirm Issue`** button + option to proceed with a new report. |
| **`04A – Report Details (Empty)`** | Empty photo upload placeholder, street location pin, empty description field, and **Disabled** Submit button. |
| **`04B – Report Details (Ready)`** | Photo thumbnail attached, verified street address, filled description, and **Enabled / Default** Submit button. |
| **`05 – Review Report`** | Summary card showing category, photo, GPS address, priority tag, and **`Submit Ticket`** CTA. |
| **`06 – Ticket Confirmation`** | Full-screen confirmation with checkmark badge, Ticket ID (`#FIX-2049`), and expected response time. |
| **`07 – My Reports`** | Tabbed list (**Active** vs. **Resolved**) displaying issue cards with status badges (`Submitted`, `In Progress`, `Fixed`). |

---

## 4. Stage 3 — `03 – UI & Prototype` (Design System, Components & Wiring)

Duplicate the 8 wireframe frames onto `03 – UI & Prototype` and upgrade them:

1. **Visual Design System**
   - Define cohesive **Primary Brand Color**, **Accent Color**, **Neutral Surfaces**, and **Semantic Status Colors** (`Submitted`, `In Progress`, `Fixed`).
   - Typography: **Inter** with clear hierarchy (Page Title, Section Header, Card Title, Body, Caption/Label).
   - Imagery & Icons: Real issue photos from **Unsplash** + consistent vector icons.

2. **Auto Layout & Layer Hygiene**
   - Apply nested **Auto Layout (`Shift + A`)** to all buttons, status pills, issue cards, form inputs, and bottom navigation bar.
   - Rename all layers semantically (no `Rectangle 5`, `Frame 12`, etc.).

3. **Master Components, Variants & Text Properties**
   - **Button Component:**
     - Variants: `State = Default`, `State = Disabled`, `Type = Secondary Outline`
     - Text Property: `Label` (editable from the right properties panel)
     - Usage: `04A` uses `State = Disabled`; `04B` switches to `State = Default`.
   - **Status Badge Component:**
     - Variants: `Submitted`, `In Progress`, `Fixed`.

4. **Interactive Prototype Wiring**
   - Set **`01 – Home`** as the **Flow Starting Point**.
   - Wire the full journey:
     - `01 – Home` → `02 – Select Category` → `03 – Nearby Reports` → `04A – Report Details (Empty)`
     - On **`04A`**: tapping the **photo upload box** transitions to **`04B – Report Details (Ready)`**
     - `04B` → `05 – Review Report` → `06 – Ticket Confirmation` → `07 – My Reports`
   - Wire all **Back (`<`) arrows** and **bottom navigation tabs** (`Home`, `Report`, `My Reports`) so there are **no dead ends** in Present mode (`▶`).

---

## 5. Version History Commit & Pre-Submission Checklist

Save a milestone in Figma via **File → Save to version history...** (`Cmd + Option + S` / `Ctrl + Alt + S`):
- **Title:** `Version 1.0 – FixIt Capstone App (Planning, 8 Wireframes, Component System & Prototype)`
- **Description:** `Completed 7-ingredient AI product planning board, 8 grayscale wireframes including 04A/04B photo validation states, custom UI design system with Auto Layout, reusable Button & Status Badge components with Variants and Text Properties, and full clickable prototype flow.`

### Final Rubric Check
- [ ] **Planning & UX Logic:** 2×2 product brief on Page 1; Spot → Snap → Pin → Track workflow with duplicate handling.
- [ ] **Auto Layout & Layer Hygiene:** Clean layer names; proper Auto Layout padding/alignment across all 8 screens.
- [ ] **Variants & Text Properties:** Master Button & Status Badge components used properly (`04A` = `Disabled`, `04B` = `Default`); `Label` text property configured.
- [ ] **Prototype & Version Commit:** Smooth end-to-end Present mode (`▶`) click-through with zero dead ends + saved `Version 1.0` checkpoint.
