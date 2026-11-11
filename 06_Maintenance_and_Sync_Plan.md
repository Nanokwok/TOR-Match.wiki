## 1. Project Team Structure & Ownership

As an undergraduate software engineering course project, documentation maintenance and architectural governance are shared among the project team members according to their technical domains:

### 1.1 Team Members & Primary Ownership Domains

1. **Thitirat Somsupangsri (`Thitirat`)**
   - **Primary Domain:** Document Flow Architecture & Pipeline Routing (Designed the classification workflow: categorizing incoming procurement document types and determining processing/extraction paths).
   - **Associated Subsystems:** Pure functional qualification matching engine (`qualification.service.ts`), notification and email digest delivery services (`digest.service.ts`, `match-notification.service.ts`), and in-memory database test harness.

2. **Pattadon Udompaipeuk (`BossPattadon`)**
   - **Primary Domain:** Data Ingestion Pipeline, Scraper Architecture & AI Model Integration (Implemented the Comptroller General's Department e-GP RSS feed crawler, streaming archive unpacker, Google Gemini Vertex AI multimodal extraction, announcement lifecycle backfill utilities, and scheduled PowerShell cron runners).
   - **Associated Subsystems:** `egp-rss.ts`, `tor-documents.ts`, `extract.ts`, `announcement-lifecycle.service.ts`, `software-filter.ts`, and CLI maintenance commands.

3. **Atikarn Kruaykriangkrai (`AtikarnKr`, `NanoKwok`)**
   - **Primary Domain:** Fullstack Web Architecture, Frontend BFF & Workspace User Experience (Architected the Next.js App Router BFF, Kanban drag-and-drop workspace, TOR detail views and stepper components, administrative configuration console, and client-side preference/state persistence).
   - **Associated Subsystems:** `frontend/src/app/*`, `workspace.service.ts`, `@dnd-kit` Kanban integration, `SystemSettings.model.ts`, `admin-settings.controller.ts`, and API client utilities.

---

### 1.2 RACI Matrix

| Documentation Section | Primary Owner | Peer Reviewer |
| :--- | :--- | :--- |
| **01 System Architecture & Overview** | Atikarn Kruaykriangkrai | Thitirat & Pattadon |
| **02 Critical Flows & Sequences** | Pattadon & Thitirat | Atikarn Kruaykriangkrai |
| **03 Data Architecture & Storage** | Pattadon Udompaipeuk | Thitirat & Atikarn |
| **04 API Contracts & Interfaces** | Atikarn Kruaykriangkrai | Thitirat Somsupangsri |
| **05 Maintenance & Governance** | Thitirat Somsupangsri | Atikarn & Pattadon |
---

## 2. Automated Validation & Consistency Tooling

To ensure that code and documentation never drift silently, automated checks are integrated into the continuous integration (CI) pipeline:

![CI/CD Pipeline Flow](Image/06-ci-cd-pipeline-flow.svg)

1. **Schema-to-Taxonomy Invariant Testing:** Tests in `backend/tests/qualification-keys.test.ts` programmatically assert that every key in `QUALIFICATION_KEYS` corresponds to an entry in `QUALIFICATION_TAXONOMY` and a matching validator in `qualificationCriteriaSchema`.
2. **Zod JSON Schema Export Testing:** `backend/tests/extract-schema.test.ts` exports `extractionSchema` using `z.toJSONSchema` and verifies that the output schema conforms to Google Gemini's structured output specifications.

---

## 4. Team Review & Cadence

| Cadence | Activity | Primary Objective | Participants |
| :--- | :--- | :--- | :--- |
| **Per PR (Continuous)** | Peer Review | Check code, API contracts, and schema consistency before merging into `main` (requires at least 1 peer approval). | Thitirat, Pattadon, Atikarn |
| **Weekly / As Needed** | Team Sync | Quick check-in to track progress, unblock technical issues, and align tasks across subsystems. | Thitirat, Pattadon, Atikarn |
| **Course Milestones** | Project Demo & Submission | Deliver working features and present progress according to the course grading criteria. | Team & Course Instructor |