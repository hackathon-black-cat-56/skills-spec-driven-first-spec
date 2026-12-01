# Inbound document intake capability

## Purpose
Provide intake staff and systems with clear guidance on what to do with faxed and scanned documents from Fabrikam beyond the happy path: how to handle unreadable, incomplete, misrouted, and duplicate documents, what stays unattached, who acts next, and how receipt time and every page stay accounted for across handoffs.

## Requirements

### Requirement: Readable, complete documents are classified and routed
The system MUST classify readable documents with complete member and claim information and route them to the appropriate queue.

#### Scenario: Readable claim form with member ID and claim number
- **GIVEN** a faxed Fabrikam claim form (FAX-20261124-0101) received at 2026-11-24T09:30:00Z with 3 pages, member ID CHP-0007731, and claim CLM-2026-000512, all text is legible
- **WHEN** intake staff scan and upload the document to the system
- **THEN** the system classifies it as a claim, extracts member ID and claim number, routes it to the claims queue, records receipt time 2026-11-24T09:30:00Z with all 3 pages accounted for, and provides intake staff visibility into the routing decision (HTTP 200, document ID assigned, e.g., DOC-intake-20261124-0101)

---

### Requirement: Unreadable documents are quarantined and escalated
The system MUST NOT guess or attempt OCR on unreadable documents; instead, escalate to human review.

#### Scenario: Scan too dark to read
- **GIVEN** a scanned document (FAX-20261124-0102) received at 2026-11-24T09:45:00Z with 2 pages, both pages too dark to read and no visible text
- **WHEN** intake staff upload the document
- **THEN** the system flags it as unreadable, quarantines it in an unreadable-documents queue, records receipt time 2026-11-24T09:45:00Z with 2 pages accounted for, creates a task for intake staff to review/rescan, and does not attempt routing or attachment (HTTP 200, status = QUARANTINED_UNREADABLE, task created for follow-up)

#### Scenario: Partial unreadability—some pages legible, some not
- **GIVEN** a document with 4 pages: pages 1 and 2 are legible (member ID CHP-0008201, claim CLM-2026-000515) but pages 3 and 4 are too dark to read
- **WHEN** intake staff upload the document
- **THEN** the system routes the legible pages (1–2) to the claims queue with member/claim info, quarantines the unreadable pages (3–4) for manual review, records receipt time and all 4 pages accounted for across two queues, and notifies intake staff that pages 3–4 require follow-up (HTTP 200, status = PARTIAL_UNREADABLE, pages split across queues with cross-reference)

---

### Requirement: Incomplete documents (missing member ID or claim number) are held pending clarification
The system MUST NOT guess member or claim identity; incomplete documents are held until clarified.

#### Scenario: Prior-authorization form with no member ID or claim number
- **GIVEN** a prior-authorization form (FAX-20261124-0103) received at 2026-11-24T10:00:00Z with 1 page, all text legible, but neither member ID nor claim number is present
- **WHEN** intake staff upload the document
- **THEN** the system flags it as incomplete (missing identifiers), holds it in an incomplete-documents queue, records receipt time 2026-11-24T10:00:00Z with 1 page accounted for, creates a task for intake staff to contact Fabrikam or search related queues for context, and does not route to a claims queue (HTTP 200, status = HELD_INCOMPLETE, requires_action = "identify_member_and_claim")

---

### Requirement: Misrouted documents are detected and rerouted
The system MUST identify documents sent to the wrong queue and reroute them to the correct one.

#### Scenario: Appeal letter sent to claims queue instead of appeals queue
- **GIVEN** an appeal letter (FAX-20261124-0104) received at 2026-11-24T10:15:00Z with 2 pages, legible text, member ID CHP-0007731, and claim CLM-2026-000512, but the document header indicates it is an appeal (not a claim)
- **WHEN** intake staff upload the document
- **THEN** the system classifies it as an appeal (not a claim), detects that it was initially routed to the claims queue, reroutes it to the appeals queue, records receipt time 2026-11-24T10:15:00Z with 2 pages accounted for, maintains a trail showing initial misroute and correction, and notifies intake staff of the reroute (HTTP 200, status = REROUTED, original_queue = "claims", correct_queue = "appeals", audit trail recorded)

---

### Requirement: Duplicate documents are identified and held pending deduplication
The system MUST identify and hold duplicates; deduplication is a business decision for intake staff.

#### Scenario: Second copy of a document received 40 minutes later
- **GIVEN** a second copy of FAX-20261124-0101 (now labeled FAX-20261124-0105) received at 2026-11-24T10:10:00Z with 3 pages, member ID CHP-0007731, claim CLM-2026-000512, same content as FAX-20261124-0101 (received at 2026-11-24T09:30:00Z)
- **WHEN** intake staff upload FAX-20261124-0105
- **THEN** the system compares it against previously processed documents, detects it matches FAX-20261124-0101 (same member, claim, and content), holds FAX-20261124-0105 in a potential-duplicates queue, records receipt time 2026-11-24T10:10:00Z with 3 pages accounted for, links it to the original document (FAX-20261124-0101), and creates a task for intake staff to decide whether to merge, attach as a new document, or discard (HTTP 200, status = HELD_DUPLICATE_DETECTED, matched_original = "FAX-20261124-0101", requires_action = "deduplication_decision")

---

### Requirement: Documents outside scope are quarantined
The system MUST identify and quarantine documents that are not member/claim documents.

#### Scenario: Marketing flyer is not a member document
- **GIVEN** a Proseware marketing flyer (FAX-20261124-0106) received at 2026-11-24T10:30:00Z with 1 page, clearly marked as marketing material, not addressed to Contoso member services
- **WHEN** intake staff upload the document
- **THEN** the system flags it as outside scope (not a member/claim/appeal document), quarantines it in a non-member-documents queue, records receipt time 2026-11-24T10:30:00Z with 1 page accounted for, and notifies intake staff (HTTP 200, status = OUT_OF_SCOPE, reason = "not_member_document", disposition_options = ["discard", "escalate"])

---

### Requirement: Receiving queue unavailability is handled gracefully
The system MUST NOT lose documents if a receiving queue is temporarily unavailable.

#### Scenario: Claims queue is temporarily unavailable
- **GIVEN** a readable claim form (similar to FAX-20261124-0101) classified for routing to the claims queue at 2026-11-24T10:45:00Z
- **WHEN** the claims queue is unreachable (downstream system temporarily down)
- **THEN** the system returns HTTP 503 Service Unavailable to intake staff, holds the document in a pending-delivery queue, records receipt time 2026-11-24T10:45:00Z with all pages accounted for, retries delivery at intervals, and notifies ops/support of the outage (HTTP 503, status = PENDING_DELIVERY, reason = "receiving_queue_unavailable", retry_scheduled = "2026-11-24T10:50:00Z")

#### Scenario: Receiving queue recovers and document is delivered
- **GIVEN** a document held in pending-delivery queue since 2026-11-24T10:45:00Z due to claims queue unavailability, and the claims queue is now back online
- **WHEN** the system retries delivery at 2026-11-24T10:50:00Z
- **THEN** the document is successfully routed to the claims queue, receipt time remains 2026-11-24T10:45:00Z (original receipt is preserved), status changes to ROUTED, and intake staff and ops are notified of successful delivery (HTTP 200, status = ROUTED, receipt_time_preserved = "2026-11-24T10:45:00Z")

---

## Open Questions

1. **Document type classification scope**: Which document types (claim, appeal, prior-auth, referral, other) are in scope for automatic classification? Are there types that should always be manually reviewed?

2. **Member/claim matching rules**: When a document has a member ID and claim number, is a simple lookup in the system sufficient to verify they match, or are there additional validation rules (e.g., member status, claim status, date ranges)?

3. **Duplicate detection threshold**: How much variation (typos, minor differences) triggers a "not a duplicate"? Is exact match required, or fuzzy matching?

4. **Deduplication decision ownership**: After the system flags a potential duplicate, who decides to merge, attach, or discard? Intake staff, a supervisor, or automated rules based on time/status?

5. **Receipt clock across handoffs**: When a document is rerouted or held in a queue, does the receipt time remain the original intake time, or does it reset for each queue/handoff?

6. **Page accounting across splits**: When an unreadable document is split (legible pages to one queue, unreadable pages quarantined), how are pages tracked and cross-referenced? What prevents a page from being processed twice or lost?

7. **Receiving queue failure thresholds**: How many retries before escalating to ops? What is the maximum hold time in pending-delivery before manual escalation?

8. **Non-member document disposition**: Should out-of-scope documents (marketing, bills, etc.) be automatically discarded, archived, or held for manual review? Who decides?

9. **Fabrikam contact escalation**: For incomplete documents or unclear misroutes, should the system attempt to contact Fabrikam, or is that always manual intake staff responsibility?

10. **Audit and compliance**: What level of audit trail is required (who processed, when, what decisions, page-level tracking)? How long must documents and their audit trails be retained?
