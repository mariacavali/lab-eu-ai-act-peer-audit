# Intellectus — Independent GDPR Peer Audit Report

**Auditors:** Marija Kavaliauskaite and Elza Paegle<br>
**Project builders:** Gretel and Paola<br>
**Recommendation:** Proceed with conditions

## 1. Scope and system summary

Intellectus turns public organisational research and a consultant's intake into an evidence-based briefing for a client conversation. Inputs include organisation details, a free-text challenge, country, research dates, and potentially future documents. A live n8n workflow performs research and transformation; the consultant reviews evidence, adds private notes, and marks the result Draft or Ready. This audit assesses the documented MVP and identifies production conditions where facts are missing.

## 2. Personal data and lawful basis

The standard fields mainly concern organisations, but free text, public research, source links, logs, notes, and future documents can relate to identifiable people. Publicly available information remains personal data. No intentional special-category processing is evidenced, although it could occur incidentally.

Legitimate interests is the most plausible provisional Article 6 basis for necessary, proportionate B2B research, but the controller must document purpose, necessity, balancing, safeguards, and the right to object. Contract may apply to necessary consultant account/service data. Neither basis has been confirmed, and no Article 9 condition is evidenced. Intellectus should prohibit unnecessary sensitive or confidential inputs rather than assume consent.

## 3. Role and vendor assessment

The production allocation is not documented. The consulting firm would likely be controller for its client research because it selects the purpose and subjects. The Intellectus entity may be its processor for that workflow while acting as controller for its own administration and security. n8n, AI/model, research, hosting, logging, and storage providers are likely processors or subprocessors, but the final vendors and contracts are unknown. Any vendor reusing inputs for its own purposes may instead be an independent or joint controller for that activity.

The parties must record the real allocation and execute Article 28 agreements before production. Those terms should cover documented instructions, confidentiality, security, subprocessors, rights support, breach assistance, deletion/return, and audits.

## 4. International transfers

Transfer compliance cannot be verified because provider identities, regions, support locations, subprocessors, and retention/training terms are missing. The controller must create a destination-level transfer map. Where data leaves the EEA, it should document adequacy or another Chapter V safeguard, use the current SCCs where appropriate, complete a transfer impact assessment, and apply necessary supplementary measures. Until that work is complete, production handling of personal data should not proceed.

## 5. Compliance findings

### Finding 1 — Accountability and lawful basis

**Severity:** Significant<br>
**Description:** No record of processing, confirmed controller allocation, lawful-basis assessment, legitimate-interest balancing test, or DPIA screening is evidenced.<br>
**Recommended action:** Define purposes and roles, minimise fields, document Article 6 bases, prevent unnecessary Article 9 data, create the processing record, and complete a DPIA threshold assessment.<br>
**Escalation needed?** Yes — privacy lead or counsel and the product owner.

### Finding 2 — Transparency, accuracy, and rights

**Severity:** Significant<br>
**Description:** No Articles 13/14 notice or operational access, correction, erasure, restriction, objection, and complaint process is evidenced. Research about people can be incomplete or wrong, while the session-only MVP cannot retain a durable correction trail.<br>
**Recommended action:** Provide layered notices, define any Article 14 exception carefully, offer a rights contact, trace data across vendors, test rights requests, and let consultants flag/correct disputed personal data.<br>
**Escalation needed?** Yes — controller privacy owner.

### Finding 3 — Retention and processor governance

**Severity:** Significant<br>
**Description:** n8n may retain execution data, but retention for requests, reports, logs, backups, and future uploads is not defined. Final vendors, DPAs, subprocessors, and model-training reuse are unknown.<br>
**Recommended action:** Approve purpose-specific retention, disable unnecessary execution storage, prohibit unapproved training reuse, execute Article 28 terms, and test deletion through every processor and backup path.<br>
**Escalation needed?** Yes — n8n administrator, procurement, and privacy owner.

### Finding 4 — International transfers

**Severity:** Significant<br>
**Description:** No evidence identifies where vendors process data or which Chapter V mechanism applies.<br>
**Recommended action:** Complete the transfer map and vendor due diligence; document adequacy or SCCs, transfer impact assessments, and supplementary measures before personal-data processing in production.<br>
**Escalation needed?** Yes — privacy counsel and vendor owners.

### Finding 5 — Security and data protection by design

**Severity:** Significant before production<br>
**Description:** The browser calls an n8n webhook directly and cannot protect a secret. Authentication, authorization, restricted CORS, rate/size limits, redacted logs, secure deletion, and tested incident handling are not evidenced.<br>
**Recommended action:** Add an authenticated server-side gateway, least privilege, encryption, secret management, redacted monitoring, request controls, a breach process, and security tests before release.<br>
**Escalation needed?** Yes — security engineer and platform owner.

## 6. Overall recommendation

**Proceed with conditions.** The controlled demo may continue with synthetic or organisation-only data and no confidential uploads. Production processing of personal data should wait until the controller and vendor roles are confirmed, lawful bases and notices are documented, retention and rights workflows are tested, transfer safeguards are verified, and the authenticated security boundary is implemented. The assessment should be revisited if uploads, sensitive data, systematic profiling, or consequential decisions are added.

## 7. Disclaimer

This is a desk-based educational peer audit using the documentation available in this repository's history. It is not legal advice, a formal DPIA, a security test, certification, or proof of GDPR compliance. The controller should validate the conclusions with qualified privacy counsel before production deployment.
