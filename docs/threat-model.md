# Threat Model – TaxSecure Portal

This document applies **STRIDE** to the client portal demonstration. It lists the main assets, trust boundaries and threats, and maps every threat to a control that exists in this repository (or is explicitly out of scope for the demo).

> Scope: the public, fictional-data demo. It is not a production tax-processing service; see [`public-demo-scope.md`](public-demo-scope.md).

## Assets and trust boundaries

| Asset | Why it matters |
|---|---|
| Documents (PDF / JPG / PNG) | Confidential client material; leakage is the worst-case business impact |
| Document metadata and workflow state | Reveals who is in a client relationship with the firm |
| Session / identity | Whoever controls a session controls the documents |
| Audit evidence chain | Has to stay tamper-evident for later investigation |
| Secrets (Graph / Teams credentials) | Compromise enables the firm to impersonate the portal |

Trust boundaries: **browser → server**, **client role ↔ caseworker / firm admin**, **portal ↔ external systems (Teams / Graph)**, **storage ↔ database**, and the **access layer (Zscaler Private Access)**.

## STRIDE analysis

| STRIDE | Threat | Control in this repo |
|---|---|---|
| **S**poofing | A client impersonates another client or a caseworker | Server-side session and role checks; document retrieval requires an active firm membership or the *owning* client profile (`getDocumentForActor` in `server/db.ts`, surfaced as `FORBIDDEN` by the tRPC router); workflow role rules are unit-tested |
| **T**ampering | Someone silently edits or deletes audit events | Hash-linked evidence chain – each event carries the previous hash; content is never stored in the chain. Production adds restricted write access, independent retention and alerts on chain-validation failures |
| **T**ampering | Malicious or disguised upload replaces a legitimate file | Allow-list PDF/JPG/PNG only, 10 MB size boundary, filename validation on the **server** (the client preview is convenience only); bytes go to storage, the database keeps references |
| **R**epudiation | User claims "I never changed that status" | Every upload, protected access, status change and integration event is recorded with actor and timestamp |
| **I**nformation disclosure | Leak through the Teams handoff | Data-minimised payload: workflow event, document reference and portal URL only – no invoices, attachments, banking data or tax identifiers |
| **I**nformation disclosure | Leak through logs or client bundle | No document content in logs or audit entries; no credentials in the browser bundle (CI secret checks) |
| **D**enial of service | Oversized uploads exhaust server memory or storage | Upload size limit enforced before processing; storage offloaded to object storage |
| **D**enial of service | Resource abuse via automation | Out of scope for the demo; production would add rate limiting at the edge |
| **E**levation of privilege | Client escalates from `submitted` to `completed` | Workflow transitions are validated server-side; clients may only respond to an existing query |
| **E**levation of privilege | Corporate-network or "trusted location" bypasses the access layer | Zscaler Private Access: 443 only, `bypass_type = NEVER`, no ICMP, device-posture condition, short re-authentication window; `server/zscaler/policy.ts` denies non-compliant devices even from the corporate network, and CI fails if a guardrail is weakened |

## Attack scenarios walked through

1. **IDOR on a document URL** – A client guesses or receives a link to another client's document. The server procedure resolves the document and checks ownership/membership before returning bytes; a missing profile or membership results in a deny (`getDocumentForActor`).
2. **Weaponised upload** – An `.exe` renamed to `.pdf`, or a 50 MB file. Server-side type and size checks reject both; nothing is written to storage.
3. **Teams as an exfiltration channel** – An integration bug pushes invoice data to a Teams channel. The payload builder only accepts the allow-listed fields, and the policy test fails if extra fields are added.
4. **Audit edit after the fact** – An insider deletes a `query` event. Changing or removing an event breaks the hash chain; in production, retention is mirrored to an independent target and validation failures raise an alert.

## Out of scope (and what production would add)

MFA / Conditional Access, rate limiting, WAF, key rotation, DLP for outbound content, legal retention requirements for tax records and a formal penetration test.
