# Intellectus — GDPR Obligations Checklist

Statuses are conservative: **Met** means supported by reviewed evidence, **Partial** means some design support exists, and **Not evidenced** means confirmation or implementation is still required.

| GDPR area | Status | Evidence / required action |
| --- | --- | --- |
| Scope and data inventory | Partial | Organisation fields are documented; free text, public research, logs, notes, and future uploads can contain personal data. Complete a production data-flow map. |
| Controller/processor allocation | Not evidenced | Confirm the consulting controller, Intellectus entity, n8n deployment, and all vendor roles; document Articles 26/28 arrangements as applicable. |
| Purpose limitation | Partial | Consulting preparation is described, but secondary analytics, model training, and vendor reuse are not defined. |
| Data minimisation | Partial | Dedicated intake fields are narrow and browser notes are session-only; constrain free text and future documents and avoid sensitive data. |
| Article 6 lawful basis | Not evidenced | Document contract where strictly necessary and/or a legitimate-interests assessment for B2B research. |
| Article 9 special-category condition | Not evidenced | No need or condition is shown. Prevent incidental sensitive input and define a safe handling/deletion rule. |
| Articles 13/14 transparency | Not evidenced | Provide controller identity, purposes, bases, sources, recipients, transfers, retention, rights, complaint route, and relevant automation information. |
| Data-subject rights | Not evidenced | Assign ownership and test access, rectification, erasure, restriction, portability where applicable, and objection across vendors. |
| Accuracy | Partial | Evidence, unknowns, contradictions, and human validation support accuracy; add correction/escalation and durable version records. |
| Storage limitation | Not evidenced | Define schedules for requests, executions, outputs, logs, notes, documents, caches, and backups; test deletion. |
| Article 28 processor contracts | Not evidenced | Identify vendors and execute DPAs with required instructions, security, subprocessor, assistance, deletion, and audit terms. |
| Chapter V transfers | Not evidenced | Map regions and remote access; document adequacy or safeguards, SCCs/TIA where needed, and supplementary measures. |
| Article 32 security | Partial | The documentation identifies production risks, but the authenticated gateway and related controls are not implemented. |
| Data protection by design/default | Partial | Session-only notes and structured uncertainty are useful controls; production defaults, access controls, retention, and deletion remain open. |
| Records of processing | Not evidenced | Create controller and processor Article 30 records as applicable. |
| DPIA screening | Not evidenced | Screen against Article 35 after confirming scale, monitoring, profiling, sensitive data, matching, and intended users. |
| Breach response | Not evidenced | Document detection, processor escalation, risk assessment, evidence, and 72-hour notification decision-making. |
| Human review / automated decisions | Partial | The consultant reviews outputs and makes the Draft/Ready decision. Confirm that no Article 22 solely automated significant decision occurs and make production approval auditable. |
| Accountability and training | Not evidenced | Name owners, approve policies, retain decisions and tests, and train consultants on safe data entry and validation. |

## Launch conditions

1. Confirm roles, vendors, regions, lawful bases, and transfer mechanisms.
2. Publish the privacy notice and implement tested rights and deletion workflows.
3. Put n8n behind an authenticated gateway and complete security/incident tests.
4. Approve retention, input restrictions, human-review records, and processor contracts.
5. Complete and record the DPIA screening decision before production.
