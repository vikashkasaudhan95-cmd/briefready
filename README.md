# BriefReady

**BriefReady** is a lightweight web application that turns raw, ambiguous client project requests (from chat messages or emails) into clear,
editable project briefs—separating **Confirmed** facts from **Unclear** wording and **Missing** decisions without inventing assumptions.

------------------

## Problem Solved

Freelancers and small teams often receive incomplete requests such as *"Build a modern website quickly"* that omit page count, core features,
content ownership, deadlines, and acceptance criteria. Guessing missing details causes scope misalignment and rework.
BriefReady audits the request first so builders clarify open questions before starting work.

----------------

## Key Features

- **Side-by-Side Original Request Quote:** Displays the unaltered client message alongside the structured review with highlighted cited phrases.
- **Confirmed / Unclear / Missing Audit:** Classifies deliverables, features, constraints, timelines, and responsibilities with direct phrase quotes and
  status filters.
- **Vague Wording & Unsettled Decisions Flagging:** Detects subjective terms like `"modern"`, `"simple"`, `"quickly"`, and `"ASAP"` and
  explains why each needs clarification.
- **Editable Brief & Deliverables Checklist:** Populates fields strictly with confirmed details and marks unresolved items as **`To be confirmed`**.
- **Prioritised Client Questions:** Generates a ready-to-send P1–P3 clarification list that can be edited inline and copied in one click.
- **Zero-Setup Dual-Mode Engine:** Works immediately out of the box using a deterministic client-side grounded parser,
  with optional Google Gemini (`gemini-2.5-flash`) API support and automatic `localStorage` draft saving.

--------------

## Tech Stack

- **Frontend:** HTML5, Tailwind CSS (CDN), Vanilla JavaScript (ES6+)
- **State Persistence:** Browser `localStorage`
- **Extraction Engine:** Built-in client-side grounded NLP/heuristic parser + optional Google Gemini REST API (`gemini-2.5-flash` with JSON schema output)

---------------------

## Project Structure

```text
briefready/
├── index.html   # Complete self-contained web application (UI, styles, and grounded audit engine)
└── README.md    # Project overview, setup instructions, and feature documentation
```

-------------------------------

## How to Run Locally or Deploy

1. **Run Locally:** Open `index.html` directly in any modern browser (or via VS Code Live Server).
2. **Deploy on GitHub Pages:**
   - Push `index.html` and `README.md` to the `main` branch of a **Public** GitHub repository (`https://github.com/vikashkasaudhan95-cmd/briefready`).
   - Go to **Settings → Pages**, select **Deploy from a branch** (`main` / `/ (root)`), and save.

----------

## Author

- **Vikash Kasaudhan** — Solo Developer (Frontend, Extraction Logic, UI/UX, and Documentation)
