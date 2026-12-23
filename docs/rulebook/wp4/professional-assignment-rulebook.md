# Professional Assignment Attestation

**Rulebook v0.1** · Draft

**Author:** Hedi Hidouri, IN Groupe

## 1 Introduction

### 1.1 Scope and purpose

A Professional Assignment Attestation (PAA) states who was asked to do what, on which resources, in which settings and at what times. It describes the limits of one approved engagement. It can cover several activities and resources without disclosing the full work order.

**PAA-S01.** An assignment SHALL apply to one assignee and one assigning organisation. It SHALL NOT be treated as proof of employment, professional competence, completion of work or permission to enter a place or use a system.

### 1.2 Supported uses

A client may ask a professional to review a document, maintain equipment, or perform a recurring service. The verifier checks the exact action and time requested. Separate windows do not authorise the gap between them. The host checks any additional permission independently.

Where professional evidence matters, request Professional Standing, Professional Certification or both under the relevant policy. Do not copy their credential identifiers into the assignment. A staff member can receive an exceptional assignment without turning routine duties into a permanent mission.

### 1.3 Terminology

| Term | Meaning |
| --- | --- |
| Target | The resource or object on which work is performed. |
| Scope | A physical, digital or organisational setting for an activity. |
| Host | Party responsible for the resource or service. The host may also act as the verifier. |
| Condition | A prerequisite to verify. Listing a condition does not show that it has been met. |

### 1.4 Interpretation

SHALL and SHALL NOT indicate requirements, SHOULD a recommendation and MAY an option. Appendix A gives illustrative examples. Appendix B defines conformance checks.

## 2 Attestation attributes and metadata

### 2.1 Data model and notation

**PAA-D01.** Each assignment SHALL identify one assigner, one assignee and one approved revision. Each activity selects a single target and at most one scope. Group activities only if the holder, host context, vocabulary and common restrictions are the same.

The requirement column uses **REQUIRED**, **OPTIONAL** and **REQUIRED if**. For conditional fields, the definition states when the field is required. Nested fields apply within their parent. Examples of objects and lists summarise their meaning.

**PAA-D02.** Reject duplicate keys, unknown fields, nulls and repeated list entries. The limits below apply to the assignment claims, not to the underlying wallet format.

| Type | Definition |
| --- | --- |
| Text | Non-blank Unicode, at most 160 characters, without control characters. |
| Code | 1 to 64 ASCII letters, digits, dots, underscores or hyphens. Start with a letter or digit. No wildcards. |
| Opaque ID | 16 to 64 ASCII letters, digits, underscores or hyphens. |
| URI | HTTPS identifier without user information, up to 200 characters. |
| Instant | UTC to whole seconds: YYYY-MM-DDThh:mm:ssZ. |

### 2.2 Mandatory assignment attributes

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `credential_type` | Code | REQUIRED | Fixed business type. | `professional_assignment` |
| `assignment_id` | Opaque ID | REQUIRED | Stable across revisions, not a person identifier. | a4K7t2M9p8Rs6Yx3 |
| `revision` | Integer | REQUIRED | Approved revision, 1 to 9999. | 2 |
| `approved_at` | Instant | REQUIRED | Assigner approval time, not host admission. | `2027-03-01T10:00:00Z` |
| `assigned_by` | Object | REQUIRED | Organisation assigning the work. | Review office |
| `assignee` | Object | REQUIRED | Person assigned the work. | Local reference |
| `terms` | Object | REQUIRED | Vocabulary identifier and version. | Review terms v1 |
| `period` | Object | REQUIRED | Outer bounds of the assignment. | One month |
| `targets` | List | REQUIRED | 1 to 64 objects of the work. | Proposal 42 |
| `activities` | List | REQUIRED | 1 to 64 bounded tasks. | Review |
| `conditions` | Rule list | REQUIRED | Shared prerequisites, possibly empty. | Confidentiality |
| `prohibited_actions` | Rule list | REQUIRED | Express exclusions, possibly empty. | Do not publish |

### 2.3 Optional and conditional assignment attributes

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `host` | Object | REQUIRED if | Required for a host-scoped assignee reference or work tied to one host. Not the protocol audience. | Client organisation |
| `external_reference` | Object | OPTIONAL | Pointer to a related source record. No assertion of host approval. | Work order 42 |
| `scopes` | List | REQUIRED if | 1 to 64 settings. Include all applicable boundaries if the work is scoped. | Project workspace |
| `extensions` | Object | OPTIONAL | At least one of the supporting details in §2.4. No change to the work or its limits. | Supervising role |

**PAA-D03.** The assigner SHALL confirm local terms with their owner before issuing a host-specific assignment. An assignment SHALL NOT carry the host’s access categories, permissions or clearance decisions. The host checks these independently. Record necessary prerequisites as conditions, not as evidence of compliance.

### 2.4 Organisations, roles and related records

**`assigned_by` and host.** The host operates the affected resource or service. It may differ from the verifier. Their respective identifiers come from trusted registration information.

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `identifier` | URI | REQUIRED | Registered organisation identifier. | `https://org.example` |
| `name` | Text | OPTIONAL | Readable label, not a matching key. | Review office |

**extensions.** Keep personal contacts and reporting details outside the attestation. If supervision is mandatory, express that separately as a condition.

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `responsible` | Object | OPTIONAL | Accountable function. | Project lead |
| `supervisor` | Object | OPTIONAL | Supervising function. | Team coordinator |
| `role` | Text | REQUIRED | Only member of either function object. Does not verify presence. | Project lead |
| `purpose` | Text | OPTIONAL | Short explanation of the work. | Review a proposal |

**`external_reference`.** The three members identify one record together.

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `type` | Code | REQUIRED | Record kind. | `work_order` |
| `reference` | Code | REQUIRED | Exact key within that kind and organisation. | WO-42 |
| `organisation` | URI | REQUIRED | Registered record keeper, not necessarily the host. | `https://org.example` |

### 2.5 Assignee and professional evidence

**PAA-D04.** Use either a named assignee or a reference scoped to this assignment and host. The named form SHALL include at least one name and preserve all recorded names, including a single name. Never infer missing data. A reference excludes names and `birth_date`.

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `given_name` | Text | REQUIRED if | Given names when present in the verified name record. | Given names |
| `family_name` | Text | REQUIRED if | Family names when present in the verified name record. | Family names |
| `birth_date` | Date | REQUIRED if | Verified full date only for required date matching. No later than the UTC date of approval. | `1992-06-18` |
| `reference` | Opaque ID | REQUIRED if | Used instead of names for an established host relationship. Must differ from `assignment_id`. | p6Xs8Lm4Tq1v2Yb9 |

**PAA-D05.** A reference SHALL resolve to the verified assignee under the named host’s enrolment process. It SHALL NOT be a reusable cross-client identifier. If the host cannot establish this relationship, use an approved identification process or leave the match unconfirmed.

The assignment identifies the subject of the work. It contains neither a professional `certificate_number` nor an identifier of a professional credential copy. The verifier obtains required professional facts independently under §4.5. Renewal of a professional proof alone does not require the assignment to be reissued.

### 2.6 Vocabulary, targets and scopes

**Terms.** `terms.identifier` identifies the approved vocabulary. `terms.version` fixes the exact revision agreed for the assignment. The verifier SHALL use that revision from its trusted configuration, not silently substitute a newer one.

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `identifier` | URI | REQUIRED | Vocabulary identifier, not a retrieval instruction. | `https://terms.example` |
| `version` | Code | REQUIRED | Exact immutable vocabulary revision. | 1 |

**Each target or scope.** A target is what the person works on. A scope is the physical, digital or organisational setting. An equipment set or collection may be one target only if its membership is explicit and stable for the revision.

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `type` | Code | REQUIRED | Kind of target or setting. | `workspace` |
| `code` | Code | REQUIRED | Exact identifier under the stated terms. | `project-17` |
| `name` | Text | REQUIRED | Approved display label for the type and code. | Project 17 |

**PAA-D06.** Codes SHALL be unique within each list, including across types. Every declared target and scope SHALL be used. No parent, adjoining resource or broader context is included by implication.

**Resolving a scope.** A scope code is not globally unique. Resolve it in the agreed host context, where applicable, using the vocabulary identifier, version, category (`scope`), type and code. Two organisations may both use `zone-01` without referring to the same place. Within one assignment, `scope_code` must still select one entry even when types differ. Check the role and action separately. Neither changes the meaning of the scope.

| Selection | Required match within one activity |
| --- | --- |
| One target or scope | Omission selects the single value. An explicit selector must match it exactly. |
| More than one | Select exactly one declared code in the corresponding list. Separate the other combinations into distinct activities. |
| No scopes | Omit `scope_code`. An unscoped activity cannot satisfy a scoped request. |

### 2.7 Activities and restrictions

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `action` | Code | REQUIRED | Specific task. | `review` |
| `name` | Text | REQUIRED | Approved action label. | Review document |
| `target_code` | Code | REQUIRED if | Required for multiple targets. | `proposal-42` |
| `scope_code` | Code | REQUIRED if | Required for multiple scopes. | `project-17` |
| `role` | Code | OPTIONAL | Capacity in this task, not a qualification. | `adviser` |
| `windows` | List | REQUIRED | 1 to 366 distinct intervals. | Two sessions |
| `conditions` | Rule list | REQUIRED | Additional prerequisites, possibly empty. | Review complete |

**period and each window.** The overall period sets a boundary. Only activity windows describe assigned time.

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `starts_at` | Instant | REQUIRED | Inclusive start. | `2027-03-08T08:00:00Z` |
| `ends_at` | Instant | REQUIRED | Exclusive end. | `2027-03-08T10:00:00Z` |

**PAA-D07.** Approval SHALL precede or coincide with the period start. Each interval SHALL have positive duration. Every window SHALL fall wholly within the period. Windows for the same action, role, target and scope SHALL NOT overlap, even across activities. A gap never confers continuous coverage.

**PAA-D08.** Every rule list SHALL contain 0 to 12 entries with distinct codes. An empty list means no additional rule at that level. Omission is invalid. All common and local conditions apply together. No assigned action may contradict a prohibition.

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `code` | Code | REQUIRED | Exact condition or prohibited action. | `publish` |
| `name` | Text | REQUIRED | Approved wording preserving the restriction. | Do not publish |

### 2.8 Attestation metadata

**PAA-D09.** The issuer SHALL protect the claims and their metadata together. The following are logical functions outside the business JSON. Their representation depends on the selected format. The assignment identifier denotes the work record, not a credential copy.

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| Type and profile | Identifier | REQUIRED | Technical type and profile version consistent with `credential_type`. | PAA profile 1 |
| Issuer | Identifier | REQUIRED | Authorised signing entity. | Issuer 01 |
| Issued at | Instant | REQUIRED | Time of issuance, not before approval. | `2027-03-01T10:30:00Z` |
| Validity | Interval | REQUIRED | Credential validity ends no later than the period end. It never expands the work windows. | Seven days |
| Holder binding | Proof data | REQUIRED | Verification material binding the credential to the holder’s device. | Key binding |
| Status reference | Locator | REQUIRED | Authenticated status service and reference for this copy. | Status list and index |
| Issuer proof | Proof data | REQUIRED | Integrity and origin of the claims and protected metadata. | Signature |
| Audience limit | Identifier | REQUIRED if | Required if reliance is restricted to a designated verifier or group. | Client verifier |
| Display data | Text | OPTIONAL | Presentation label that cannot change the claims. | Work assignment |

**PAA-D10.** Enforce any issuer-imposed audience limit separately from the fresh presentation’s verifier binding. A named host is neither the protocol client identifier nor permission to disclose data to an arbitrary verifier.

## 3 Attestation encoding

### 3.1 Business claims

**PAA-E01.** Each Appendix A object represents the complete business claims before signing. It is not a signed credential. Select the expected type from the verified issuer metadata and request, not solely from a self-declared field. Reject a mismatch between the type and the payload. Apply the corresponding schema to the full claim set at issuance.

Use [professional-assignment.schema.json](../../schema/wp4/professional-assignment.schema.json) for `professional_assignment`. Verify the signed terms identifier and version against the host-approved vocabulary. The pair is a lookup key, not permission to load a remote document supplied by the holder.

Use UTF-8 JSON. Detect duplicate names during parsing. Reject duplicate members, unknown properties, invalid dates and implicit type conversions. Use JSON Schema Draft 2020-12 with format checks enabled. Preserve identifiers exactly. The structural test does not authenticate a claim or its issuer.

### 3.2 Disclosure integrity

**PAA-E02.** A complete signed group is the unit of disclosure for work terms, activities and restrictions. A verifier SHALL distinguish an authenticated empty list from an undisclosed or missing list. Never reconstruct a missing list as empty. A list is not complete if individual elements can be concealed.

Do not apply the issuance schema to a partial presentation. Verify the issuer proof, the disclosure groups and the decision-specific requirements. Reject a malformed complete set. If completeness cannot be proved, do not rely on the disclosure.

### 3.3 Format mapping

**PAA-E03.** For SD-JWT VC, keep the complete decision group together. Nested members and array entries inside it SHALL NOT be separately concealable. For mdoc, use one issuer-signed data element for that group, required by the verifier. Request a narrower, independently signed statement if the complete group would disclose unrelated data.

**PAA-E04.** For offline proximity, the issuer SHALL issue an ISO/IEC 18013-5 mdoc. Use a distinct `docType` and namespace per credential type. In that namespace map `assignee.given_name` and `assignee.family_name` to separate issuer-signed text elements `given_name` and `family_name`. Map `assignee.birth_date` to a separate `birth_date` element of type full-date (YYYY-MM-DD in the examples). Preserve the recorded names exactly.

For the reference form, use only the `assignee_reference` text element in place of all three identity fields. The deployment profile defines the document types, namespaces and element mappings. Appendix A shows business claims, not encoded mdocs.

## 4 Attestation usage

### 4.1 Actors and responsibilities

The assigning organisation approves the work. The issuer is that organisation or a verified delegate. The assignee receives and presents the attestation as holder. The verifier checks the evidence. The host controls the resource and makes the operational decision. One party MAY perform several roles but SHALL maintain the checks for each.

### 4.2 Preconditions and issuance

**PAA-U01.** Verify the assigner and its authority. Where host rules apply, obtain or confirm the vocabulary, targets, scopes and restrictions with the host or its delegate. A current host-approved catalogue or contract can suffice. Resolve any external reference through a trusted channel and compare the record and terms. A reference is not approval.

**PAA-U02.** The issuer SHALL match the assignee to the approved source record using verified identity data or trusted enrolment, verify any included names and date of birth against that evidence, establish device binding and validate the full record. Reject unknown codes, conflicting terms and ambiguous overlaps. Defer issuance if a necessary check is unavailable. Show the holder the work and its limits.

**PAA-U03.** Notify a participating host of the assigner, issuer, assignment identifier, revision, effective terms, changes and withdrawals via the agreed channel. For first visits, send the work record without the assignee’s personal details. No prior personnel record is required. Keep operational permissions and enrolment records outside the credential.

### 4.3 Presentation and disclosure

**PAA-U04.** The verifier SHALL request the minimum reliable evidence. The holder MAY decline. For a work decision, require the complete signed work terms, including empty restriction lists. Never infer absence of a restriction from a missing field. If narrower evidence is needed, obtain a separately approved extract that preserves every applicable limit.

**PAA-U05.** Check authenticity, issuer mandate, holder control, validity, status and current revision. Verify the presentation’s audience and fresh request binding. Authenticate the verifier’s relationship to any restricted audience. Reject a replay or audience mismatch.

### 4.4 Vocabulary and display

**PAA-U06.** The verifier SHALL resolve the signed vocabulary identifier and version against the approved catalogue. Interpret each code within the correct category and compare every supplied name with the approved text. Reject conflicting labels. Unavailable trusted definitions leave the check unconfirmed. For display, the application MAY select an approved translation by vocabulary, version, category, type where applicable, code and language. If only a translation is missing, show the signed `name`. Never change the signed value or use a translated label to grant permission.

| Value | Meaning for the decision |
| --- | --- |
| Action or setting | Use the exact coded value. A readable label cannot enlarge its scope. |
| Condition | Display what must be verified. Listing a prerequisite does not prove that it is met. |
| Prohibition | Preserve negative wording in every language. No condition overrides an exclusion. |

**Disclosure by field.** For a work decision, bind the type, assignment ID, revision, approval time, assigner, terms, period, targets, activities, conditions and prohibited actions together with any host and scopes. Each name component and `birth_date` SHALL be separately disclosable. Request only the fields needed for the stated check. Disclose an external reference as one unit if required for reconciliation. The purpose and each role in extensions may be withheld independently. They cannot carry mandatory limits.

### 4.5 Independent and combined use

**PAA-U07.** A PAA alone can establish what was assigned. If professional evidence is required, the relying party’s policy SHALL specify the necessary facts, acceptable alternatives, issuers and applicable restrictions. Verify each required Standing or Certification proof in the same fresh transaction. An unrelated professional record is unnecessary.

A certification’s `scope` describes competence. The assignment’s `scopes` describe where or in what context the person may perform the assigned work. Use an approved mapping between the certified competence and the requested activity. Identical codes in different vocabularies do not establish equivalence.

**PAA-U08.** Check the presenter separately from the work. For a first visit under §5.3, compare the named assignee and each required professional subject with the PID. For a previously enrolled assignee identified by reference, use §2.5. Never infer a unique identity from matching attributes or a shared session.

### 4.6 Activity verification and decision

**PAA-U09.** The verifier SHALL perform the following checks on the same approved revision.

1. Establish the assigner, issuer, host where applicable, `assignment_id` and current revision. Check the vocabulary and any trusted work record. Reject conflicts.
2. Check the period and match exactly one activity and window at the requested instant. Match action, target, scope and role together. Never combine one row’s time with another row’s target or setting.
3. Check every prohibition, common condition, activity condition and professional prerequisite. Where applicable, compare them with the current source record. A missing restriction from a known record is a conflict.

**PAA-U10.** Report the assigned work, supporting evidence and host decision separately.

| Outcome | Response |
| --- | --- |
| Confirmed | The requested fact was established within its limits. This is not permission. |
| Not accepted | The evidence is invalid, conflicts with trusted information or does not cover the request. |
| Unconfirmed | A necessary check is unavailable or ambiguous. Pause reliance and offer review. |

**PAA-U11.** The host SHALL separately check current permission for the person, resource, time and setting. Recheck all applicable local prerequisites on every use. A valid assignment never overrides a refusal.

**Checking conditions.** The host defines who checks each condition, which evidence is acceptable and when it must be checked. A system, a designated person or both may perform the check. The approved vocabulary defines the requirement. The work record confirms which conditions apply, not whether they are satisfied. Apply both shared and activity-specific conditions.

If a condition fails, do not start or continue the activity. If evidence is missing, stale or ambiguous, mark the check unconfirmed and pause for review. Neither outcome alone invalidates the assignment. Recheck ongoing conditions throughout the activity. See Appendix A.4 for an example.

### 4.7 Recurrence, replacement and cancellation

**PAA-U12.** Use separate windows for repeated work. If the task or restrictions differ, use separate activities. Do not infer a full roster from the overall period. Keep operational schedules and usage counts with the host. Routine staff duties MAY rely on current employment and standing permissions without a permanent assignment.

**PAA-U13.** For amendments, approve a higher revision covering only remaining work with a new period starting no earlier than approval. Invalidate all superseded copies and preserve prior use counts. Cancel withdrawn work immediately. Issue a new assignment for a different assignee or host. Recheck renewed professional evidence at use without changing an otherwise unaffected assignment.

## 5 Trust anchors and subject matching

### 5.1 Who may issue

**PAA-T01.** The verifier SHALL validate the signature, trust chain or registered public key, and the issuer’s current mandate against independently trusted configuration. A valid signature alone is not authority to make a claim. A claimed URL is never its own trust anchor.

Match the authenticated issuer to `assigned_by` through the agreed organisation register. If they differ, verify a published delegation for that assigner, this type, scope and issue time. Do not infer this authority from a service contract, a host reference or a display name. Check any withdrawal of the mandate under the applicable policy.

Reject a known unauthorised issuer. If an authoritative check is required but unavailable, return unconfirmed. Verify the requesting party’s registration and entitlement to receive the requested information before disclosure.

### 5.2 Verifying one person across several proofs

**PAA-T02.** At issuance, match the person to the correct source record under §4.2. At presentation, verify each credential independently. For remote OpenID4VP, check the intended verifier and request nonce on every proof. Neither control of the keys nor a common session establishes that the records concern one person.

### 5.3 Offline proximity verification and subject matching

**PAA-T03.** A first visit can be checked without a prior personnel file or a live issuer query when the verifier has current, trusted records and the applicable policy permits offline checks. For a named identity check, the verifier SHALL:

1. Request the PID and necessary attestations in one fresh proximity session. For each mdoc, verify issuer authority, signature, disclosed data integrity, validity, status and device authentication bound to that session. Apply §6 to cached information.
2. Check the presenter separately, for example by supervised comparison with an authenticated PID portrait when available. Compare the signed names and, where required, the full birth date in each record with the PID.
3. Report matching fields as consistent, not unique proof of identity. Reject a known conflict. If a necessary field or check is unavailable, or identity remains ambiguous, return unconfirmed and offer review. Never infer access from this comparison.

## 6 Validity, status and revocation

### 6.1 What remains current

**PAA-L01.** Each credential type SHALL be revocable. Use an issuer-authorised signed status list and a protected reference for this credential. For mdoc verification, support both attestation status lists and attestation revocation lists. Specify the distribution point, verification keys, refresh interval and maximum acceptable age in the approved profile. Never use a status index to identify or link people.

| Check | Rule |
| --- | --- |
| Credential | Technical expiry SHALL be no later than the end of the overall assignment. The signed issue time cannot predate approval of that revision. |
| Revision | Check the current record for the assigner and assignment ID. An authentic signature on an older revision is not sufficient. |
| Activity | Require a matching window within the overall period. Recheck every prerequisite, required professional proof and host permission at use. |

### 6.2 Freshness and failure

**PAA-L02.** Check the list signature, authorised publisher, reference, publication time and expiry. Reject an invalid proof or a known suspension or revocation. An unavailable or stale result is unconfirmed, not approval. A cached list is usable only within the earlier of its freshness limit and expiry. Apply any stricter requirement for live verification.

**Offline checks.** Distribute trusted issuer information and signed lists to readers in advance. Check their authenticity and freshness against a reliable clock. Require a current, authenticated local work record for the revision check. A stale record cannot confirm the work. When a live check is mandatory but unavailable, return unconfirmed.

**Status freshness.** Apply the maximum age defined by the applicable profile. Reject future-dated status evidence. If the publisher specifies a next update, the current status evidence is no longer sufficient at or after that time.

### 6.3 Change notification and replacement

**PAA-L03.** When work changes, approve a new revision, invalidate all copies of the old revision and notify the host through the agreed channel. Cancellation invalidates the affected work without a replacement. Preserve consumed limits. Pause if the host record and issuer update are out of sync. Routine wallet renewal does not itself change the work revision.

## 7 Security and privacy

### 7.1 Data minimisation

**PAA-P01.** Request only evidence required for the declared decision. Explain the requester, purpose and proposed disclosure. Do not retain `birth_date` just to log a match or combine personal fields into a tracking key. Offer a correction or assisted route without lowering the evidence standard. If the person declines, do not treat that as a failed identity check.

A host may require proof of a prerequisite without receiving the underlying file. Keep personnel rosters, operating logs, private contact details, host access levels and access decisions out of the assignment. Supervisory duties do not evidence actual supervision.

Do not embed raw identity documents, biometric samples, medical records, criminal records or vetting reports. Use separate, purpose-specific evidence when justified. Do not store a reusable reference to another credential instance.

### 7.2 Records and recovery

**PAA-P02.** Limit retained records to the decision, policy version, check time and necessary reason for review. Avoid raw presentations. Restrict access, approve a retention schedule and delete data no longer needed. On suspected compromise suspend reliance on affected evidence and follow the issuer’s recovery procedure.

## 8 Compliance and traceability

| Area | Evidence required for deployment |
| --- | --- |
| Semantics | Trace §2 to the corresponding schema and issuer mandate. Test correct use and all material failures in Appendix B. |
| Trust and status | Record the source, trust anchor, delegated authority and status publisher. Test revocation propagation, recovery, stale evidence and offline operation. |
| Privacy | Document roles, purpose, legal basis, minimum disclosure, retention, review rights and any required impact assessment. Check that the selected format preserves every decisive limit. |
| Governance | Document the legal category, responsible authority and dispute procedure for each type. Record any departures from the applicable standards, their rationale, risks, approval and compensating measures. |

## 9 References

### 9.1 Technical specifications

- [RFC 8259, JSON](https://www.rfc-editor.org/rfc/rfc8259.html), §§4 and 8. Representation of objects and text. Reject duplicate member names in a JSON object.
- [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12/json-schema-validation). Apply the constraints in [professional-assignment.schema.json](../../schema/wp4/professional-assignment.schema.json) to complete claims. Enable date and URI validation explicitly.
- [EUDI PID Rulebook, §§2.2 and 3](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/blob/main/rulebooks/pid/pid-rulebook.md). Reference for name components and `birth_date`. The need to disclose a birth date depends on the verification purpose.
- [OpenID for Verifiable Presentations 1.0, §14.1.2](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#section-14.1.2). Applies when this protocol is selected. A fresh proof of control alone cannot establish that two records concern the same person.

### 9.2 Architecture and alignment

- [European Digital Identity Wallet attestation rulebook template](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/blob/main/template/attestation-rulebook-template.md). Structure, attribute definitions, encoding, usage, trust and revocation.
- [EUDI Architecture and Reference Framework 3.0, Annex 2](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/), OIA_01–02, ARB_02 and VCR_11–15. Proximity exchange, device authentication, offline mdoc format and status checks.
- [ARF 3.0, §6.6.3.10](https://eudi.dev/3.0.0/main/06-trust-model/#66310-relying-party-instance-verifies-combined-presentation-of-attributes). Treatment of combined presentations. A combined response does not by itself resolve a subject mismatch.

### 9.3 Design and regulatory references

- [W3C PROV-O](https://www.w3.org/TR/prov-o/), [ODRL Information Model](https://www.w3.org/TR/odrl-model/) and [SKOS labels](https://www.w3.org/TR/skos-reference/#labels). Design references for roles, activities, conditions, prohibitions and readable labels. This JSON does not implement these models.
- [GDPR, Articles 5 and 25](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/) and [European Digital Identity Framework](https://eur-lex.europa.eu/eli/reg/2024/1183/oj/eng). Review data protection by design and determine the applicable attestation category. No legal classification follows from the document title.

## Appendix A — Illustrative JSON examples

These fictional examples show the complete business claims. They omit the signed envelope, proofs and status data. They cannot be used to obtain access.

### A.1 Single document review

One document, one activity and one window. The assignment states that there are no additional conditions or prohibitions. It does not grant system access.

```json
{
  "credential_type": "professional_assignment",
  "assignment_id": "asn_wK8N5UfXt9DeQy2R",
  "revision": 1,
  "approved_at": "2027-03-01T10:00:00Z",
  "assigned_by": {
    "identifier": "https://assigner.example.org"
  },
  "assignee": {
    "given_name": "Camille",
    "family_name": "Martin"
  },
  "terms": {
    "identifier": "https://terms.example.org/review",
    "version": "1"
  },
  "period": {
    "starts_at": "2027-03-08T08:00:00Z",
    "ends_at": "2027-03-08T10:00:00Z"
  },
  "targets": [
    {
      "type": "document",
      "code": "proposal-42",
      "name": "Proposal 42"
    }
  ],
  "activities": [
    {
      "action": "review",
      "name": "Review document",
      "windows": [
        {
          "starts_at": "2027-03-08T08:00:00Z",
          "ends_at": "2027-03-08T10:00:00Z"
        }
      ],
      "conditions": []
    }
  ],
  "conditions": [],
  "prohibited_actions": []
}
```

### A.2 Two remote review sessions

The assignment uses a locally resolvable assignee reference. There is no assigned work between sessions. The host checks workspace access independently.

```json
{
  "credential_type": "professional_assignment",
  "assignment_id": "asn_6bzmSqVhB1K7qkAz",
  "revision": 1,
  "approved_at": "2027-03-01T10:00:00Z",
  "assigned_by": {
    "identifier": "https://assigner.example.org"
  },
  "assignee": {
    "reference": "psn_Qp4rBDt2xvRj9LfW"
  },
  "terms": {
    "identifier": "https://terms.example.org/review",
    "version": "1"
  },
  "period": {
    "starts_at": "2027-03-08T08:00:00Z",
    "ends_at": "2027-03-15T10:00:00Z"
  },
  "targets": [
    {
      "type": "document",
      "code": "proposal-42",
      "name": "Proposal 42"
    }
  ],
  "activities": [
    {
      "action": "review",
      "name": "Review document",
      "windows": [
        {
          "starts_at": "2027-03-08T08:00:00Z",
          "ends_at": "2027-03-08T10:00:00Z"
        },
        {
          "starts_at": "2027-03-15T08:00:00Z",
          "ends_at": "2027-03-15T10:00:00Z"
        }
      ],
      "conditions": []
    }
  ],
  "conditions": [
    {
      "code": "confidentiality-confirmed",
      "name": "Confidentiality agreement required"
    }
  ],
  "prohibited_actions": [
    {
      "code": "publish",
      "name": "Do not publish"
    }
  ],
  "host": {
    "identifier": "https://client.example.org"
  },
  "scopes": [
    {
      "type": "workspace",
      "code": "project-17",
      "name": "Project 17"
    }
  ]
}
```

### A.3 Two resources and two settings

Only the specified combinations apply. Reviewing the proposal does not include presenting it to the board. The report can be presented only after review is confirmed.

```json
{
  "credential_type": "professional_assignment",
  "assignment_id": "asn_cJ4r97H6KU87tDxR",
  "revision": 1,
  "approved_at": "2027-03-01T10:00:00Z",
  "assigned_by": {
    "identifier": "https://assigner.example.org"
  },
  "assignee": {
    "given_name": "Camille",
    "family_name": "Martin"
  },
  "terms": {
    "identifier": "https://terms.example.org/review",
    "version": "1"
  },
  "period": {
    "starts_at": "2027-03-08T08:00:00Z",
    "ends_at": "2027-03-08T12:00:00Z"
  },
  "targets": [
    {
      "type": "document",
      "code": "proposal-42",
      "name": "Proposal 42"
    },
    {
      "type": "document",
      "code": "report-17",
      "name": "Report 17"
    }
  ],
  "activities": [
    {
      "action": "review",
      "name": "Review document",
      "windows": [
        {
          "starts_at": "2027-03-08T08:00:00Z",
          "ends_at": "2027-03-08T10:00:00Z"
        }
      ],
      "conditions": [],
      "target_code": "proposal-42",
      "scope_code": "project-17"
    },
    {
      "action": "present",
      "name": "Present report",
      "target_code": "report-17",
      "scope_code": "review-board-17",
      "windows": [
        {
          "starts_at": "2027-03-08T11:00:00Z",
          "ends_at": "2027-03-08T12:00:00Z"
        }
      ],
      "conditions": [
        {
          "code": "review-complete",
          "name": "Review must be complete"
        }
      ]
    }
  ],
  "conditions": [],
  "prohibited_actions": [
    {
      "code": "publish",
      "name": "Do not publish"
    }
  ],
  "scopes": [
    {
      "type": "workspace",
      "code": "project-17",
      "name": "Project 17"
    },
    {
      "type": "group",
      "code": "review-board-17",
      "name": "Review board 17"
    }
  ]
}
```

### A.4 Airport example: installation and testing

The airport requires Lina’s [technician certification](professional-identity-rulebook.md#a6-airport-example-technician-certification), not a professional licence. It maps the certified skills to the requested work under its own policy. A matching code alone is insufficient. Both visits need current host checks. All codes are fictional. [Schiphol’s access policy](https://assets.ctfassets.net/biom0eqyyi6b/7JkWik92WdsNJst26G2Dht/05674dc25ae975429c1d1b169f1f876d/Access_Policy_Amsterdam_Airport_Schiphol_-_v2.5_-_January_2026.pdf#page=24) and the [pass illustrations, p. 21](https://www.schiphol.nl/en/download/1681975346/1Ak77kez6OOAYEjjSgKJvV.pdf#page=21) illustrate local access controls. The example does not reproduce an airport’s actual operating procedure.

**Before the visit.** The airport and integrator agree on the equipment, areas, schedule, conditions and vocabulary. The integrator issues the assignment and sends the airport the work details without Lina’s identity. The work order and vocabulary are host records, not additional credentials in the wallet.

**Scope and display.** The airport resolves `t1-test-bay-02` as an `area` under its work vocabulary, version `5`. It cannot use a similarly named area from a different host. A French label for `escort-required`, such as “Accompagnement obligatoire pendant toute l’intervention”, affects display only.

**Activity windows.** On 8 March 2027, installation runs from 07:00 to 16:00 UTC in Gate Bay 04. On 9 March, isolated tests run from 08:00 to 12:00 UTC in Test Bay 02. Each window includes its start and excludes its end.

#### How the airport checks conditions

The work order establishes what is required. The airport uses independent evidence to decide whether those requirements are met.

| Condition | Applies to | Who checks what and when |
| --- | --- | --- |
| `permit-to-work` | Both activities | The airport’s permit system or an authorised officer checks the person, equipment, activity, area and time against a current permit before work and throughout its validity. |
| `escort-required` | Both activities | The site officer verifies the authorised escort is present at the start and remains with the technician. Stop work if the escort leaves. |
| `installation-completion-confirmed` | Testing only | Before testing, the supervisor checks the installation record for both gates. A scheduled end time is not evidence of completion. |
| `synthetic-test-data-only` | Testing only | The test lead verifies isolation and synthetic data before testing and maintains those controls throughout. |

If the permit record is unavailable or stale, pause the activity for review. A valid assignment does not replace that check.

#### Offline decision

The reader checks the presenter and credentials as in Professional Identity A.6 and compares the assignment with the current work order. A known conflict fails the check. Missing or stale evidence or an unresolved identity match leaves the result unconfirmed. Pause for review.

At 09:00 UTC on 9 March 2027, only isolated testing in Test Bay 02 is in scope. At 12:00 UTC the test window has ended. In neither case does the assignment itself grant entry. The airport decides access separately. No action allows live activation, processing passenger data, unauthorised recording or final sign-off.

#### Assignment claims

```json
{
  "credential_type": "professional_assignment",
  "assignment_id": "asn_Gp82Wv5kL7tN3Rs9",
  "revision": 7,
  "approved_at": "2027-03-05T16:30:00Z",
  "assigned_by": {
    "identifier": "https://integrator.example.org"
  },
  "assignee": {
    "given_name": "Lina",
    "family_name": "Moreau",
    "birth_date": "1992-06-18"
  },
  "host": {
    "identifier": "https://airport.example.org"
  },
  "external_reference": {
    "type": "work_order",
    "reference": "WO-2027-00482",
    "organisation": "https://airport.example.org"
  },
  "terms": {
    "identifier": "https://airport.example.org/work-terms",
    "version": "5"
  },
  "period": {
    "starts_at": "2027-03-08T07:00:00Z",
    "ends_at": "2027-03-09T12:00:00Z"
  },
  "targets": [
    {
      "type": "equipment-set",
      "code": "biometric-boarding-gates-bg01-bg02",
      "name": "Biometric boarding gates BG-01 and BG-02"
    }
  ],
  "scopes": [
    {
      "type": "area",
      "code": "t1-gate-bay-04",
      "name": "Terminal 1 - Gate Bay 04"
    },
    {
      "type": "area",
      "code": "t1-test-bay-02",
      "name": "Terminal 1 - Test Bay 02"
    }
  ],
  "activities": [
    {
      "action": "install",
      "name": "Install the biometric gates",
      "scope_code": "t1-gate-bay-04",
      "windows": [
        {
          "starts_at": "2027-03-08T07:00:00Z",
          "ends_at": "2027-03-08T16:00:00Z"
        }
      ],
      "conditions": []
    },
    {
      "action": "perform-acceptance-tests",
      "name": "Run isolated acceptance tests",
      "scope_code": "t1-test-bay-02",
      "windows": [
        {
          "starts_at": "2027-03-09T08:00:00Z",
          "ends_at": "2027-03-09T12:00:00Z"
        }
      ],
      "conditions": [
        {
          "code": "installation-completion-confirmed",
          "name": "Installation confirmed for both gates"
        },
        {
          "code": "synthetic-test-data-only",
          "name": "Use synthetic test data only"
        }
      ]
    }
  ],
  "conditions": [
    {
      "code": "permit-to-work",
      "name": "Valid permit-to-work required"
    },
    {
      "code": "escort-required",
      "name": "Authorised escort required throughout"
    }
  ],
  "prohibited_actions": [
    {
      "code": "production-activation",
      "name": "Do not activate the gates for live use"
    },
    {
      "code": "passenger-data-processing",
      "name": "Do not process passenger data"
    },
    {
      "code": "unauthorised-recording",
      "name": "Do not record without authorisation"
    },
    {
      "code": "final-acceptance-approval",
      "name": "Do not sign off final acceptance"
    }
  ],
  "extensions": {
    "responsible": {
      "role": "Project manager"
    },
    "supervisor": {
      "role": "Site supervisor"
    }
  }
}
```

## Appendix B — Conformance checks

Validate each complete example in Appendix A against its own schema and confirm that the other two schemas reject it. Check code uniqueness separately: `uniqueItems` compares entire objects, so the same code can appear twice with different labels.

These checks assess evidence, not permission to enter or act. Tests with unsigned JSON or simulated results do not establish interoperability with signed credentials. Verify the selected format with signed samples on a wallet and reader.

| Test ID | Input or condition | Expected result |
| --- | --- | --- |
| PAA-01 | An activity has an authenticated empty list of conditions. | Still enforce common conditions and host rules. |
| PAA-02 | The activity list of conditions is missing or one required item is concealed. | Reject a malformed claim set. Do not accept incomplete disclosure. |
| PAA-03 | Two targets; an activity omits the target selector. | Reject ambiguity. Never infer all combinations. |
| PAA-04 | A request falls in the gap between two windows or at an exclusive end. | No activity is available in that interval. |
| PAA-05 | Approved vocabulary and supplied labels disagree. | Reject a conflict. An unavailable vocabulary leaves the result unconfirmed. |
| PAA-06 | A new revision supersedes a signed earlier one. | Reject the earlier revision even if the original period has not ended. |
| PAA-07 | The signer lacks authority to act for the assigner. | Reject the mandate. A supplied organisation ID is not a delegation. |
| PAA-08 | A prerequisite is listed but not met. | The work may be assigned. Do not let the action proceed. |
| PAA-09 | Credentials share a nonce but the subjects cannot be matched. | Unconfirmed. A fresh request alone is insufficient. |
| PAA-10 | Status is stale, unavailable or due for refresh. | Unconfirmed until current evidence is available. |
| PAA-11 | A device proof belongs to another session. | Reject the replay. Test with signed mdocs. |
| PAA-12 | A required `birth_date` is absent or conflicts with the PID. | Missing: unconfirmed. Conflict: not accepted. |
| PAA-13 | The reader has a stale copy of the work order. | Unconfirmed. Do not rely on an old revision. |
| PAA-14 | Two hosts use the same local scope code. | Resolve the approved host and vocabulary revision before matching. Never assume equivalent scopes. |
| PAA-15 | Two scopes in one list share a code but have different types or names. | Reject the ambiguous list, even if the objects differ. |
| PAA-16 | Only a translation is missing for a recognised condition. | Display the signed label. If the required definition itself is unavailable, the check is unconfirmed. |
| PAA-17 | A required check lacks current evidence, or an ongoing condition ceases to hold. | Pause for missing evidence. Stop the activity for a failed condition. Keep the work and access decisions separate. |
