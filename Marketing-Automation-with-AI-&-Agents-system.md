An AI-assisted marketing system: agents draft campaign content and audiences from customer data; a human approves before anything is published.
Diagram: [Use-Case Flow Views (.drawio)](https://github.com/abdelmoneimali68-afk/ai-architecture-portfolio/blob/main/Use-Case%20Flow%20Views%20for%20the%20Marketing%20Automation%20System.drawio)

## 1. Architecture Principles

Principles are **ranked**. When two conflict, the higher rank wins.

### P1 — Security
Protect customer data and secure access to APIs and AI agents.

**Business Goal:** Protect customer information and build customer trust.

### P2 — Simplicity
Keep the architecture simple by minimizing unnecessary components and complexity.

**Business Goal:** Reduce development time and maintenance costs.

### P3 — Scalability
Design the system to handle increasing users, data, and marketing campaigns without major architectural changes.

**Business Goal:** Support business growth and increasing campaign volumes.

**Trade-off rule (P2 vs. P3):** start with the simplest option that meets today's volume, and keep a clear upgrade path. A component is added for scale only when measured load needs it. Example: ADR-02 picks pgvector now; Qdrant stays the upgrade path.

## 2. Architecture Decision Records (ADRs)

### ADR-01: LLM Hosting (Accepted)

- **Options:** External LLM API vs. Self-hosted LLM.
- **Trade-off:** API is easier to maintain; self-hosting provides more control.
- **Decision:** Use an external LLM API with these data protection controls:
  - an in-region endpoint, with a contract that the provider does not train on our data or retain it;
  - a PII filter before every call: names, phones and emails are replaced with placeholders, and the real values are filled back in only after the human approves;
  - only segment-level or masked customer data is sent, never raw customer records.
- **Security / Privacy / Cost:** Security: API keys in a secrets vault, TLS. Privacy: PII filter and in-region endpoint (above). Cost: pay per token, with a monthly budget and alert.
- **Consequences:**
  - + Fast to build, no GPU to run, best model quality.
  - − Depends on the provider's region and terms (re-check at each renewal), and costs grow per call.
  - − If PDPL review rejects the external API, fall back to a self-hosted model behind the same interface.

### ADR-02: Vector Database (Accepted)

- **Options:** Qdrant vs. PostgreSQL with pgvector.
- **Trade-off:** Qdrant specializes in vector search; pgvector simplifies the database stack.
- **Decision:** Use pgvector to reduce infrastructure complexity.
- **Security / Privacy / Cost:** Security and Privacy: vectors inherit PostgreSQL roles and row-level access; no separate store to secure. Cost: no extra database licence or server.
- **Consequences:**
  - + One database to run, back up and secure; customer data and vectors share the same access control.
  - − Vector search shares load with the main database.
  - Upgrade path: move to Qdrant if search P95 exceeds the target or vectors pass ~5 million.

### ADR-03: Campaign Processing (Accepted)

- **Options:** Real-time vs. Batch processing.
- **Trade-off:** Real-time is faster; batch is more cost-efficient for bulk campaigns.
- **Decision:** Use batch processing for scheduled campaigns.
- **Security / Privacy / Cost:** Security: batch jobs run under one service account with least privilege. Privacy: batches are deleted after the retention period. Cost: off-peak, batch-priced LLM calls.
- **Consequences:**
  - + Lower cost (batch / off-peak pricing), and easy to retry and audit per batch.
  - − No instant, event-triggered messages. Those can be added later as a separate real-time path if needed.

### ADR-04: Human Approval Before Publishing (Accepted)

- **Options:** Agents publish directly vs. Agents draft and a human approves.
- **Trade-off:** Direct publishing is faster; approval protects the brand and customers from wrong or unsafe content.
- **Decision:** Agents can only **draft** (content, audience, schedule). Publishing is a separate action that needs a marketer's approval, and the publishing service does not accept agent credentials.
- **Security / Privacy / Cost:** Security: agents cannot publish (no publish credentials). Privacy: the reviewer sees masked customer data until approval. Cost: reviewer time per campaign, kept low by batching approvals.
- **Consequences:**
  - + No AI-written message reaches customers unreviewed, and every approval is logged.
  - − Adds review time to each campaign.

## 3. ARB Checklist

| # | Question | Answer | Evidence |
|---|----------|--------|----------|
| 1 | **Security:** Are authentication and access control in place for APIs and agents? | Yes | Company SSO for users; agents use scoped service accounts with draft-only rights (ADR-04). |
| 2 | **Privacy:** Do we meet PDPL and minimize data? | Partly (needs compliance sign-off) | PII filter before the LLM; masked/segment data only; in-region endpoint (ADR-01). |
| 3 | **Evals:** Do we test output quality and factual accuracy? | Yes | A golden set of campaign briefs and expected facts runs before each prompt or model change. Brand and factual checks happen at human review. |
| 4 | **Cost:** Are there usage budgets and spending monitoring? | Yes | Monthly LLM budget with an alert at 80%; batch processing keeps cost per campaign low (ADR-03). |
| 5 | **Human Oversight:** Is approval required before a campaign is published? | Yes | ADR-04: draft-only agents; approval is logged with user and time. |

Design checklist, not legal advice. The compliance team confirms the PDPL items.

## 4. Automated Guardrail (Optional)

A CI check on every pull request: each ADR must have **Security**, **Privacy** and **Cost** notes, plus a **Consequences** section, or the build fails.

Example rule: for each `### ADR-` section in this page (or each file in an `adr/` folder), fail if any of the words `Security`, `Privacy`, `Cost` or `Consequences` is missing.
