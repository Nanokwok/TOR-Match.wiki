## 1. Overview of Critical Business Flows

TOR-Match centers around three mission-critical workflows that span external government systems, multimodal artificial intelligence, pure functional domain modeling, and distributed asynchronous execution:

1. **Automated Procurement Ingestion & Multimodal Extraction Pipeline:** Crawls the Comptroller General’s Department (CGD) e-GP RSS feed, performs zero-cost title screening, decompresses and ranks tender document archives, executes multimodal Gemini AI extractions with dual-pass specialized prompts, merges lifecycle events, and selectively promotes drafts to the live catalog.
2. **Dynamic Real-Time Qualification Matching & Fingerprinted Self-Check:** Evaluates contractor profiles against multidimensional criteria in real time without caching, enforces Asia/Bangkok certificate calendar boundaries, and detects criteria wording changes via cryptographic fingerprints to invalidate stale self-declarations.
3. **Dual-Channel Authentication & Session Authorization Lifecycle:** Coordinates secure user registration, email/password bcrypt verification, Google OAuth 2.0 PKCE-style state exchanges, HTTP-only secure cookie issuance, and Server-Action-to-Backend JWT propagation.

---

## 2. Flow 1: Automated Procurement Ingestion & Extraction Pipeline

### 2.1 Description
Government tenders are published as multiple disparate notices across time. The ingestion system runs on an automated cron schedule (targeting the official 17:01–08:29 ICT feed window). It pulls raw XML announcements, filters out non-software work using lexical analysis, unpacks multi-file ZIP bundles in-memory, invokes Gemini 2.5 via Vertex AI using strict JSON Schemas, extracts official deadlines and median prices in dedicated passes, stores drafts in `tordrafts`, and auto-publishes if the extraction clears the administrative confidence threshold.

### 2.2 Sequence Diagram

![End-to-End Ingestion Sequence](Image/02-ingestion-extraction-sequence.svg)

---

## 3. Flow 2: Dynamic Qualification Matching & Fingerprinted Self-Check

### 3.1 Description
To prevent stale evaluation flags when company profiles change or certificates expire, qualification matching is implemented as a pure, stateless function executed dynamically on every request. Criteria fall into two categories:
1. **Automated Criteria:** Registered capital, largest past project contract value, ISO/CMMI certificates, e-GP registration, and company size.
2. **Manual / Self-Check Criteria:** Subjective or unverified requirements (e.g., non-bankruptcy declaration, specialized domain experience).

When a bidder self-certifies a manual requirement, the system generates a SHA-1 `criteriaFingerprint` of the Thai requirement clause. If an administrator edits the TOR criteria or a re-extraction updates the clause, the fingerprint diverges, and the system immediately marks the bidder’s self-check as `stale`, preventing false compliance claims.

### 3.2 Sequence Diagram

![Dynamic Qualification Sequence](Image/02-qualification-self-check-sequence.svg)

---

## 4. Flow 3: Dual-Channel Authentication & Session Authorization Lifecycle

### 4.1 Description
Authentication supports both direct email/password credential pairs (with bcrypt hashing) and Google OAuth 2.0 federated identity. Sessions are established via cryptographically signed JSON Web Tokens (JWT) stored in HTTP-only, secure cookies. The Next.js BFF layer mediates browser interactions, securely forwards tokens via `Authorization: Bearer` to the backend Express API, and verifies role authorizations (`user` vs `admin`).

### 4.2 Sequence Diagram

![Authentication and Session Lifecycle](Image/02-auth-session-lifecycle-sequence.svg)
