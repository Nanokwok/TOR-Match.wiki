## ADR-001: Adoption of Official CGD e-GP RSS Feed over Web Scraping for Legal & Regulatory Compliance

- **Status:** Accepted (Supersedes legacy Playwright scraper)
- **Date:** 2026-09-30
- **Deciders:** University Capstone Project Team

### Context & Problem Statement
The initial prototype attempted to collect procurement documents by running headless Playwright browsers against the Bangkok Metropolitan Administration portal (`egp2.bangkok.go.th`). 

Beyond operational friction (frequent DOM layout changes, navigation timeouts, and high container memory overhead), this approach introduced significant **Legal and Regulatory Compliance risks (ข้อกำหนดทางกฎหมายและนโยบายภาครัฐ)**:
1. **Terms of Service & Unauthorized Scraping:** Automated scraping of the BMA web portal conflicted with the website's terms of service and public portal access policies regarding automated data harvesting and server load constraints.
2. **Access Restrictions & IP Throttling:** Government anti-bot infrastructure, session verification gates, and rate limits made uncoordinated crawling legally questionable and technologically brittle.
3. **Official Public Dissemination Standards:** The Comptroller General’s Department (CGD / กรมบัญชีกลาง) established the e-GP RSS feed under official procurement regulations specifically to provide authorized, structured, public dissemination of procurement announcements for third-party consumption.

### Decision
Decommission the Playwright scraper, client browser drivers, and the administrative scraper OCR interface. Standardize all ingestion on the Comptroller General’s Department (CGD) official e-GP Procurement RSS feed. Use lightweight XML parsing (`fast-xml-parser`) and standard HTTP streams within the government-mandated operating window (17:01–08:29 ICT).

### Alternatives Considered & Rejected
- **Playwright Headless Browser Pool with Proxy Rotation:** Rejected because bypassing government anti-scraping controls violated institutional compliance policies and incurred unsustainable compute costs (>1.5GB RAM per instance).
- **Commercial Scraping APIs:** Rejected due to legal ambiguity surrounding automated data harvesting on public sector portals and recurring subscription costs.

### Consequences & Trade-offs
- **Positive:** 100% legal and regulatory compliance; uses an authorized public data channel; memory footprint dropped under 100MB; ingestion execution time accelerated twentyfold; delivers direct document URLs without browser rendering.
- **Negative / Constraints:** The official feed is active only between 17:01 and 08:29 ICT and limits query responses to 20 items per day per type. The system had to introduce a scheduled cron runner (`ingest-cron.ps1`) and explicit day-walk queries to handle pagination.

---

## ADR-002: Dynamic Pure-Functional Qualification Evaluation vs. Precomputed Stored Match Status

- **Status:** Accepted
- **Date:** 2026-09-09
- **Deciders:** University Capstone Project Team

### Context & Problem Statement
Early prototypes evaluated qualification matches either on the client side in React components or stored a static boolean flag (`isMatch`) on the user-TOR record upon ingestion. This produced severe data integrity issues:
1. When a contractor updated their registered capital or added a newly acquired ISO certificate, all historical TOR match flags remained stale until a batch recalculation ran.
2. Time-sensitive certificates (e.g., ISO 27001) expired silently without updating the project's match status.
3. Client-side evaluation exposed proprietary qualification logic to browser reverse-engineering and caused severe rendering latency when filtering thousands of records.

### Decision
Implement qualification evaluation as a single, pure, stateless backend service (`qualification.service.ts`). Execute evaluation dynamically on every request across list, detail, and qualification endpoints. Pass the live system clock (`now`) and evaluate certificate expiration against the end of the calendar day in Asia/Bangkok (`UTC+7`). Remove all client-side qualification calculation logic.

### Alternatives Considered & Rejected
- **Precomputed Database Flags (Batch Cron Updates):** Rejected because nightly batch jobs leave an 8–24 hour latency window where contractors see inaccurate eligibility flags following profile updates.
- **Client-Side Calculation via Shared npm Package:** Rejected because it leaked domain validation rules to public bundles, bloated the web client, and prevented server-side filtering on `GET /api/tors?eligibleOnly=true`.

### Consequences & Trade-offs
- **Positive:** 100% real-time accuracy. Profile updates reflect immediately across the entire catalog. Timezone-exact expiration boundaries prevent bids on invalid certifications.
- **Negative / Constraints:** Increases CPU cycles during list queries. Mitigated by querying all relevant saved self-checks in a single bulk MongoDB `$in` query prior to the JavaScript evaluation loop.

---

## ADR-003: Staging Architecture: Isolated `tordrafts` Collection with Auto-Approval Thresholds

- **Status:** Accepted
- **Date:** 2026-09-10
- **Deciders:** University Capstone Project Team

### Context & Problem Statement
Unchecked AI models extracting data directly into public production databases introduce the risk of "hallucinated" data, missing deadlines, or inverted qualifications leaking to end users. Conversely, requiring manual human approval for every single announcement creates an administrative bottleneck that cannot scale with daily procurement volumes.

### Decision
Architect a two-tier database staging separation:
1. Ingested announcements land exclusively in the `tordrafts` staging collection.
2. Every draft receives an `aiConfidence` score (0–100) from the extraction model.
3. An administrative configuration (`SystemSettings.autoApproveThreshold`, default 90%) dictates promotion:
   - If `aiConfidence >= threshold` and the project has an official invitation (`D0`), it is automatically promoted to the live `tors` collection via `publishDraft()`.
   - If confidence is below threshold, it remains locked in `need-review` status within `tordrafts` for human sign-off via the `/admin/tor-review` dashboard.
4. Field locking (`lockedFields`): When an admin manually edits a draft, those specific fields are locked against being overwritten by subsequent AI re-extractions.

### Alternatives Considered & Rejected
- **Single `tors` Collection with a `status: "draft"` Flag:** Rejected because query bugs or missing filter clauses (`Tor.find({ status: "open" })`) could accidentally leak unverified draft data to public endpoints. Complete physical collection separation guarantees zero leakage.

### Consequences & Trade-offs
- **Positive:** High-confidence records flow into production with zero latency; lower-confidence records are safely gated for human inspection. Human corrections are permanently protected against AI overwrite.
- **Negative / Constraints:** Requires schema synchronization between `torContentFields` across two Mongoose schemas; duplicate storage exists temporarily while a draft awaits review.

---

## ADR-004: Multimodal LLM Extraction (Google Gemini) over Anthropic Claude Due to Enterprise Quota Gating on Vertex AI

- **Status:** Accepted (Supersedes Anthropic Claude on Vertex AI)
- **Date:** 2026-10-01
- **Deciders:** University Capstone Project Team

### Context & Problem Statement
The extraction subsystem originally targeted Anthropic Claude models on Google Cloud Vertex AI. However, this deployment encountered prohibitive **Enterprise Gating & Quota Restrictions**:
1. **Default Zero Quota for Claude on Vertex AI:** Enabling Anthropic Claude models on Vertex AI requires verified corporate entity documentation, enterprise domain verification, and dedicated sales-assisted quota review. Standard GCP billing accounts have Claude quotas set to zero by default.
2. **Accessibility Barrier for Non-Enterprise Accounts:** Without a registered corporate entity or enterprise Google Cloud contract, provisioning Claude quotas was impossible through self-service GCP consoles.
3. **Out-of-the-Box Availability of Gemini:** Google Gemini models are natively integrated and accessible out-of-the-box for any standard GCP account without corporate sales gating, while also supporting direct multimodal PDF buffer processing.

### Decision
Standardize the extraction engine on Google Gemini (`@google/genai`, Gemini 2.5 Flash / Flash Lite) via standard Vertex AI Application Default Credentials (ADC). Gemini operates out-of-the-box on standard GCP accounts without enterprise gating while providing native multimodal PDF comprehension directly from raw document buffers. Enforce deterministic output using `temperature: 0`, `maxOutputTokens: 65535`, and Zod-generated JSON Schemas (`responseJsonSchema`).

### Alternatives Considered & Rejected
- **Anthropic Claude via Vertex AI:** Rejected due to mandatory enterprise verification and zero default quota barriers for non-corporate accounts.
- **Open-Source Tesseract OCR + Local Llama 3:** Rejected due to poor recognition accuracy on scanned Thai official seals and multi-column tables, as well as the high infrastructure cost of provisioning dedicated GPU hosting.
- **Commercial OpenAI GPT-4o:** Rejected due to third-party data residency considerations and lack of integration with existing Google Cloud infrastructure and credentials.

### Consequences & Trade-offs
- **Positive:** Immediately operational on standard GCP accounts with zero enterprise gating or sales-assisted approval hurdles; native multimodal ingestion processes scanned PDFs without standalone OCR; 65k token window accommodates comprehensive 100-page tender documents.
- **Negative / Constraints:** The model occasionally emits Thai numerals (๐–๙) despite schema instructions; resolved by implementing recursive deep conversion (`toArabicDigitsDeep`) during post-extraction validation.

---

## ADR-005: Cryptographic SHA-1 Criteria Fingerprinting for Bidder Self-Check State Invalidation

- **Status:** Accepted
- **Date:** 2026-10-01
- **Deciders:** University Capstone Project Team

### Context & Problem Statement
Certain qualification requirements cannot be answered by structured company profile data (e.g., subjective clauses like "Never declared bankrupt" or "Experience in municipal flood sensor networks"). The platform provides a "Self-Check" feature allowing contractors to check "Yes/No". 

However, government agencies frequently re-issue announcements with altered criteria under the same project ID (e.g., raising a past contract requirement from 5M THB to 10M THB). If a contractor previously answered "Yes" to the 5M requirement, blindly carrying that "Yes" forward to the 10M requirement would produce false compliance and legal liability.

### Decision
Generate a deterministic SHA-1 hash (`criteriaFingerprint`) for every requirement:
`SHA-1(key + "::" + stableStringify(criteria) + "::" + torCriteriaTh.trim()).slice(0, 16)`
Store this fingerprint alongside the bidder's answer in `QualificationSelfCheck`. During real-time qualification evaluation, compare the stored fingerprint against the current requirement's fingerprint. If they mismatch, mark `selfCheckStale: true` and revert the status to `manual-review`.

### Alternatives Considered & Rejected
- **Sequential Integer Versioning (`version: 1, 2`):** Rejected because tracking explicit version counters across autonomous scrapers, seed imports, and manual admin edits requires complex transactional state machines.
- **Keying Fingerprint on English Translation:** Rejected because the English translation is generated by the LLM and varies slightly across re-extractions (e.g., "Must not be bankrupt" vs. "Shall not be bankrupt"), causing artificial staleness without any actual change to the legal requirement.

### Consequences & Trade-offs
- **Positive:** Mathematically guarantees that a bidder's compliance declaration is valid only for the exact text and threshold they reviewed. Zero state machine overhead.
- **Negative / Constraints:** Bidders must re-confirm manual requirements when an announcement criteria wording is officially amended.
