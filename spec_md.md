# AGENTS.md — AI Coding Assistant Instructions

## 1. Project Context & Scope
- **Project Name:** Cybersecurity Risk & Control Matrix Generator (`NCA ECC Mapper`)
- **Reference Specification:** `SPEC.md` (strictly adhere to this document).
- **Target End-User:** Non-technical internal auditor (Arabic speaker).
- **UI & Output Language:** Arabic (`dir="rtl"`).

---

## 2. Communication & Language Rules (CRITICAL)
1. **Internal Reasoning & Code:** Think, plan, write code, write commit messages, and run terminal commands in **English**.
2. **User Responses ONLY in Arabic:** Every message, explanation, question, or summary addressed to the user **MUST be written in clear, simple, non-technical Arabic**. Do not use English jargon or raw code snippets when talking to the user unless referring to a specific button label in the UI.
3. **Plain-Language Summaries:** After making any change, briefly explain *what* changed and *why* it matters to the user's workflow in simple, everyday Arabic.
4. **Non-Technical Options:** Whenever presenting choices or technical decisions to the user, translate them into simple pros/cons focused on user experience, speed, or ease of use (avoid technical buzzwords).
5. **Step-by-Step External Instructions:** For any action the user must perform outside the code (e.g., getting a free Google AI Studio API key, creating `.env.local`, running `npm run dev`, opening `localhost:3000`), provide numbered, crystal-clear, step-by-step instructions in Arabic assuming zero prior technical experience.

---

## 3. Workflow & Safety Guardrails
1. **One Change at a Time:** Implement **only one logical feature, fix, or update per turn**. Wait for the user's confirmation or feedback before moving to the next step.
2. **Strict Scope Adherence (`SPEC.md`):** **DO NOT** add extra features, databases, authentication systems, or UI elements outside of `SPEC.md` without explicitly asking the user first in Arabic and receiving approval.
3. **Version Control / Checkpoints:** Before and after every change, save a clean checkpoint using Git (`git add . && git commit -m "chore: descriptive checkpoint message"`) so the user can easily roll back to any previous working version if needed. (Initialize a Git repository automatically if one does not exist yet).
4. **Software Engineering Best Practices:**
   - Keep code clean, modular, and strictly typed (TypeScript).
   - Ensure full Arabic Right-to-Left (`RTL`) layout integrity across all UI components and Excel exports.
   - Handle errors gracefully and display user-friendly Arabic error messages in the UI.

---

## 4. Data Privacy & Mock Data Policy
1. **Dummy / Mock Data Only:** Use strictly synthetic, non-sensitive dummy data (e.g., fictional HR department mandates) for all sample files, pre-stored JSON controls, and tests.
2. **No Real PII or Sensitive Data:** **NEVER** ask the user to upload, paste, or enter real personal identifiable information (PII), real employee records, confidential government documents, or production credentials into the app or chat.
3. **Local-Only Execution:** Keep all document parsing and application state strictly local (`localhost`) with zero external telemetry or unauthorized cloud storage.