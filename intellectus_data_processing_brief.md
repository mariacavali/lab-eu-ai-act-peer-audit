# Intellectus — Data Processing Brief and Evidence Log

**Project builders:** Gretel and Paola<br>
**Auditors:** Marija Kavaliauskaite and Elza Paegle<br>
**Evidence date:** 18 August 2026

## 1. Teammate data processing brief

Intellectus is a Social Impact Intelligence tool that researches public information about an organisation and prepares a starting point for a consultant's next client conversation. A consultant provides the organisation name, website, country, current challenge, and research dates. The reviewed intake schema also contains an empty document-reference array, although uploads were not part of the evidenced workflow.

The live workflow sends the request to n8n, conducts public research, assembles evidence, and transforms it into findings, unknowns, contradictions, validation questions, recommendations, KPIs, and a roadmap. The consultant decides what to use, adds private notes, and marks the brief Draft or Ready. The browser state is session-only: review status and notes are not stored remotely or in browser persistence by the reviewed MVP. However, the available documentation warns that n8n may retain workflow execution data.

Most inputs describe organisations rather than people. Personal data can still enter through the free-text `current_challenge` field, public sources about identifiable employees, founders or beneficiaries, future document uploads, technical logs, and consultant notes. Public availability does not remove these data from GDPR scope. No deliberate special-category processing is documented, but free text or research could reveal it incidentally.

The browser currently connects directly to an n8n webhook. The project documentation says production needs authentication, a server-side gateway, restricted CORS, rate and request-size controls, redacted logs, idempotency, and deletion/cancellation controls. The final AI model, research API, hosting region, retention terms, subprocessors, and production legal entities have not been identified in the reviewed material.

This brief is reconstructed from the technical evidence previously supplied for the independent peer audit. It does not add teammate answers that were not documented.

## 2. Evidence reviewed

- `apps/intellectus-web/README.md`
- `apps/intellectus-web/docs/INFORMATION_ARCHITECTURE.md`
- `apps/intellectus-web/docs/N8N_INTEGRATION_CONTRACT.md`
- `apps/intellectus-web/docs/REPORT_MAPPING.md`
- `apps/intellectus-web/src/app/initialIntake.ts`
- `apps/intellectus-web/src/schemas/diagnosticTransport.ts`
- `apps/intellectus-web/src/fixtures/demoDiagnostic.ts`
- `fixtures/intellectus_71_live_request.json`
- `docs/ARCHITECTURE_FREEZE.md`
- `workflows/WORKFLOW_MAP.md`

These source files were part of the builders' project documentation reviewed for the earlier peer audit; they are not copied into this lab repository.

## 3. Personal data summary

| Data or likely category | Data subjects | Source | Purpose | Provisional lawful basis | Storage / retention evidence |
| --- | --- | --- | --- | --- | --- |
| Names or work details entered in `current_challenge` | Client contacts, employees, founders, beneficiaries, or other mentioned people | Consultant free text | Define the organisation's challenge and research scope | Legitimate interests may apply to necessary B2B analysis, subject to a documented balancing test | n8n execution retention is possible; period not evidenced |
| Identifiable information in public research and source links | People connected to the researched organisation | Public websites and research services | Build evidence and findings for consulting preparation | Legitimate interests may apply, but necessity, reasonable expectations, accuracy, and Article 14 notice rules need assessment | Workflow/vendor retention not evidenced |
| Consultant identity, review status, and private notes | Consultant | User interaction | Operate and review the brief | Contract may apply to account/service data; legitimate interests may apply to audit records | Notes/status are session-only in the reviewed MVP; production retention is undefined |
| IP address, request data, correlation IDs, and logs if enabled | Consultant and other users | Browser, gateway, hosting, and n8n | Security, debugging, and abuse prevention | Legitimate interests, with minimisation and short retention | Production controls and retention not evidenced |
| Future uploaded documents | People named in client documents | Client upload | Additional research context | Not determined; depends on content, purpose, and controller instructions | Upload feature and retention not evidenced |
| Special-category or confidential data submitted incidentally | Any person mentioned in free text, sources, or future documents | Consultant or public/client material | Not required for the documented purpose | No Article 9 condition is evidenced; unnecessary collection should be prevented | Handling and deletion rules not evidenced |

Organisation-only information is not personal data unless it identifies or relates to a natural person, including a sole trader.

## 4. Controller, processor, and vendor role map

| Party | Provisional GDPR role | Reason and required action |
| --- | --- | --- |
| Consulting firm using Intellectus | Likely controller for client research | It would normally determine why the research is done and which organisations or people are examined. It must define purposes, lawful bases, notices, retention, rights handling, and processor instructions. The actual deployer is not identified. |
| Gretel and Paola's team / future Intellectus entity | Controller for its own demo/product administration; potentially processor for a consulting firm's client research | Final role depends on who decides purposes and essential means in production. Document the Article 26 or 28 allocation rather than relying on labels. |
| Individual consultant | Authorised user acting under the controller's authority | Must follow input restrictions, minimise personal data, validate findings, and use approved outputs only. |
| n8n / n8n hosting operator | Likely processor or subprocessor | It handles workflow requests and may retain executions. Confirm legal entity, hosting model, region, DPA, subprocessors, security, and deletion controls. |
| AI model provider | Likely processor; independent-controller activity is possible if it reuses data | Provider is unidentified. Confirm instructions, training use, retention, DPA, subprocessors, regions, and deletion support. |
| Public-research/search provider | Likely processor or independent controller depending on service design | Provider is unidentified. Confirm queries received, logs, contractual role, source terms, retention, and transfers. |
| Gateway, hosting, logging, and storage providers | Likely processors/subprocessors | Production vendors are not identified. Complete due diligence and Article 28 contracts before launch. |
| Public source publishers | Usually independent controllers | Their publication does not remove Intellectus's duties for its separate collection and reuse. |

## 5. International transfer assessment

The available evidence does not identify the production vendors, legal entities, hosting regions, support-access locations, subprocessors, or model/research data routes. Therefore, no conclusion that data remains in the EEA—or that any third-country transfer is lawful—can be made.

Before production, the controller should map every destination and remote-access location. For each transfer outside the EEA, record whether an adequacy decision applies; otherwise put an appropriate safeguard such as the current Standard Contractual Clauses in place, complete a transfer impact assessment, assess supplementary measures, and make transfer information available to data subjects. Article 28 terms must cover subprocessor approval, deletion/return, assistance with rights and incidents, and audit information. An EEA region alone is not enough if non-EEA support or subprocessor access remains possible.

**Current status:** Not evidenced / open production condition.

## 6. Clarifying questions and provisional assumptions

| # | Information requested | Why it matters | Provisional assumption without an answer | Status |
| --- | --- | --- | --- | --- |
| 1 | Which entity will operate Intellectus, which consulting firm will use it, and who decides the research purposes and essential means? | Determines controller, joint-controller, and processor allocation and who answers data-subject requests. | The consulting firm is controller for client research; the Intellectus entity is its processor, while remaining controller for its own product administration. | Pending teammate response |
| 2 | Can consultants enter names, employee or beneficiary details, confidential information, or special-category data in free text, and can research collect such information? | Determines scope, minimisation, lawful basis, Article 9 handling, notices, and DPIA screening. | Personal data may enter incidentally; special-category data is not required and should be blocked or removed where possible. | Pending teammate response |
| 3 | Which AI model, research service, n8n deployment, hosting region, and subprocessors are used, and do any reuse inputs for training? | Required for Article 28 contracts, transparency, security, retention, and international-transfer assessment. | Third-party services process requests and may retain data; regions, reuse, and transfer safeguards are unverified. | Pending teammate response |
| 4 | What data is kept in n8n executions, logs, generated reports, backups, and future uploads, for how long, and how is deletion propagated? | Required for storage limitation, security, erasure, and processor instructions. | Upstream workflow copies may persist even though browser notes are session-only; no approved retention/deletion schedule exists. | Pending teammate response |
| 5 | How will privacy notices, access/correction/deletion requests, accuracy challenges, incidents, and mandatory human approval work in production? | Tests transparency, data-subject rights, accountability, accuracy, security, and governance. | These processes are not implemented or evidenced; the Draft/Ready control is not a durable approval record. | Pending teammate response |
