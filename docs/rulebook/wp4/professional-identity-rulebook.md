# Professional Identity

**Rulebook v0.1** · Draft

**Author:** Hedi Hidouri, IN Groupe

## 1 Introduction

### 1.1 Scope and purpose

Professional Identity is the name of a family of attestations. There is no separate credential called Professional Identity. Its two types answer different questions.

| Credential | Question | Appropriate issuer |
| --- | --- | --- |
| Professional Standing | Is the person registered or licensed, for what activities and under what limits? | A competent authority or a delegate authorised for that profession and territory. |
| Professional Certification | What training or competence has the awarding body certified, and within what limits? | An awarding body or an assessor authorised for that certification. |

**PIA-S01.** Each type SHALL have a distinct validation schema, issuer mandate and status record. A single organisation may issue both only under separate mandates. No generic Professional Identity payload is accepted.

### 1.2 Supported uses

A person may hold more than one profession. Issue separate Standing credentials for unrelated professions or independently governed records. A verifier may ask for one relevant fact without learning the others. A certification can stand alone without a regulated profession or an assignment.

A qualification can be reused across clients. If an authorisation applies only to one employer, state that restriction. For diplomas, prefer a recognised education credential. Self-declaration, attendance or work experience alone does not establish certified competence.

### 1.3 Interpretation and boundaries

Professional Standing does not establish a contract. Professional Certification does not grant a licence. Neither assigns work or permits access. The Professional Assignment Attestation (PAA) covers work; the host controls its resources.

SHALL and SHALL NOT indicate requirements, SHOULD a recommendation and MAY an option. Appendix A gives illustrative examples. Appendix B defines conformance checks.

## 2 Attestation attributes and metadata

### 2.1 Two credential types

**PIA-D01.** Professional Identity is a family, not a credential type. Each credential SHALL conform to exactly one schema. The verifier SHALL select that schema from the authenticated type and profile, check the matching `credential_type` and reject a conflict. An untrusted payload cannot choose its own trust rules.

| Type | Meaning and limit |
| --- | --- |
| `professional_standing` | One registration or licence in one profession. Only the competent authority or its authorised delegate can attest it. |
| `professional_certification` | One specific award, assessment or training outcome. The awarding body or its authorised delegate attests that outcome, not a regulated right to practise. |

**PIA-D02.** A person MAY hold several independent credentials for different professions, rights or awards. An assignment, employer relationship, client, audience, employment record or self-declaration SHALL NOT be included. An organisation may issue an award within its mandate without attesting current employment.

### 2.2 Common claims

The requirement column uses **REQUIRED**, **OPTIONAL** and **REQUIRED if**. For conditional fields, the definition states when the field is required. These tables describe complete claims before signing. Nested requirements apply within their parent. Examples of objects and lists summarise their meaning.

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `credential_type` | Enum | REQUIRED | One exact value from §2.1. | `professional_standing` |
| `subject` | Object | REQUIRED | Verified name and, where required, date of birth. | Named holder |
| `restrictions` | List | REQUIRED | All limits applying to the credential, using terms from §2.3. Empty only if none apply. | Supervision |

Members of **subject**:

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `given_name` | Text | REQUIRED if | Given name or names when recorded. | Sam |
| `family_name` | Text | REQUIRED if | Family name or names when recorded. | Rivera |
| `birth_date` | Date | REQUIRED if | Verified full date only for uses requiring date matching. | `1992-06-18` |

**PIA-D03.** Include at least one name and preserve all recorded components, including a single name. Never infer a missing component or date. A birth date SHALL be a real calendar date no later than `checked_on` for Standing or `awarded_on` for Certification.

### 2.3 Professional Standing

**PIA-D04.** The following claims apply only to Standing. A registration records a register entry, a licence records a licensing decision. Neither implies an unrestricted right. Require explicit evidence for each requested right.

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `profession` | Concept | REQUIRED | Profession under the competent authority's scheme. | Architect |
| `competent_authority` | Body | REQUIRED | Authority responsible for the record, even if a delegate signs. | Board |
| `jurisdiction` | Territory | REQUIRED | Jurisdiction of the issuing decision, not nationality. | XA |
| `territorial_scope` | List | REQUIRED | One or more distinct territories covered by that decision. | XA-01 |
| `standing_type` | Enum | REQUIRED | registration or licence. | `licence` |
| `practice_status` | Enum | REQUIRED | practising or `not_practising` as recorded, not credential validity. | `practising` |
| `checked_on` | Date | REQUIRED | Date the issuer checked the authoritative source. | `2027-02-15` |
| `entitlements` | List | REQUIRED | Explicit entries under §2.4. Empty if none attested. | Specialist title |

**Shared structures.** A term has code and name. A concept adds scheme. A body has identifier and name. Each member of the relevant structure is mandatory.

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `code` | Code | REQUIRED | Exact term or concept key. | ARCH |
| `name` | Text | REQUIRED | Approved label or body name. | Architect |
| `scheme` | URI | REQUIRED | Versioned classification of a concept. | `urn:example:jobs:v1` |
| `identifier` | URI | REQUIRED | Registered body identifier, not a trust anchor. | `urn:example:board` |

**PIA-D05.** A territory is a two-letter upper-case country code, optionally followed by a hyphen and a one-to-three character upper-case or numeric subdivision. Use the profile's agreed ISO 3166 codes. XA is reserved here for fiction. Never infer recognition in another jurisdiction or extend a right to a wider territory.

### 2.4 Entitlements and restrictions

**PIA-D06.** A Standing issuer SHALL attest an entitlement only within its mandate for that profession, jurisdiction and right. The entry inherits the authority, territory and common restrictions. Where these differ, issue separate credentials. A specialty or endorsement SHALL NOT be treated as a general right to practise.

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `type` | Enum | REQUIRED | `practice_right`, `specialist_title` or endorsement. | `practice_right` |
| `code` | Code | REQUIRED | Exact entitlement in the agreed vocabulary. | `practice` |
| `name` | Text | REQUIRED | Approved readable label. | Clinical practice |
| `valid_from` | Date | REQUIRED if | First applicable day when specified. | `2027-01-01` |
| `valid_until` | Date | REQUIRED if | Last applicable day when specified. | `2027-12-31` |
| `restrictions` | List | REQUIRED | Every limit specific to this entry. Use terms. Empty only if none apply. | Supervision |

**PIA-D07.** Verify every applicable limit together. If no entitlement is attested, no right can be inferred. For a request to practise, require practising status, the relevant current `practice_right` and all required endorsements. A non-practising registration may still prove a register entry. Missing or concealed restrictions are not an empty list.

**Common syntax.** Text is non-blank Unicode, at most 160 characters, without control characters. A code has 1 to 64 ASCII letters, digits, dots, underscores or hyphens and starts with a letter or digit. A URI is an HTTP or HTTPS identifier without user information, or a URN, up to 240 characters. Treat it as an identifier, not a command to fetch data.

**PIA-D08.** Terms use the authenticated profile's versioned vocabulary. Require unique codes per term list, unique type and code pairs per entitlement list, and unique scheme and code pairs per concept list. Reject conflicting names or unknown terms. Do not repair signed labels or grant rights from translated text.

**Localised labels.** Keep the signed `name` as the default. For a certification, the application MAY display an approved translation for the versioned `certification.scheme`, `certification.code` and preferred language. For a scope or restriction, use the corresponding term category and code in the approved vocabulary. If only the translation is missing, display the signed label. A translation never replaces the signed value or determines acceptance.

### 2.5 Professional Certification

**PIA-D09.** The following claims apply only to Certification. The issuer SHALL establish the precise award and its scope. It SHALL NOT include professional standing, licensing rights, entitlement entries or an assertion of current employment. An occupation is not required for a training outcome.

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| `certification` | Concept | REQUIRED | Specific assessment, award or course outcome. | Safety training |
| `awarding_body` | Body | REQUIRED | Body responsible for the award. | Academy |
| `certificate_number` | Text | OPTIONAL | Reference of this award in the awarding body’s records. Preserve punctuation and leading zeroes. | `CERT-2027-0042` |
| `awarded_on` | Date | REQUIRED | Date the award was granted. | `2027-01-15` |
| `valid_until` | Date | REQUIRED if | Last day of validity if a limit applies. | `2028-01-14` |
| `scope` | List | REQUIRED | One or more distinct terms specifying what was certified. | Equipment testing |
| `related_occupations` | List | OPTIONAL | One or more distinct concepts for classification only. | Technician |

**PIA-D10.** Use the structures in §2.3. Distinguish attendance, successful assessment and permission to perform an act. A training record proves only the stated outcome. Where an existing education credential provides the required evidence, accept it under its own applicable rules rather than relabelling it.

**Award lookup.** `certification.code` identifies the kind of qualification. `certificate_number` identifies one award within the records of `awarding_body.identifier`. Include it only if the awarding body assigned it and can resolve it unambiguously. Omit it otherwise. It is not a person identifier, a wallet credential identifier or a status reference. Do not copy it into an assignment or use it to link credentials.

#### Dates and material limits

**PIA-D11.** Dates use YYYY-MM-DD. Interpret bounds inclusively in the source calendar. The award date or source check SHALL NOT follow issuance. No end date may precede its start or award. An absent expiry does not exempt a verifier from checking credential validity, revocation or the currency of the underlying fact.

A restriction list applies throughout its containing statement. Distinct scopes with different limits require separate certificates. If a necessary limit cannot be expressed faithfully, the issuer SHALL NOT issue a broader assertion.

### 2.6 Disclosure groups

**PIA-D12.** At issuance every restriction container SHALL be present, including when empty. At presentation the verifier SHALL require an authenticated, complete group for each relied-on fact. Neither absence of a group nor a missing member can establish that a restriction does not exist.

| Group | Disclosure rule |
| --- | --- |
| Credential type and common restrictions | Always include the type and the entire restrictions list with every fact, including its codes and labels. Do not selectively hide entries. |
| Subject | Each name component and `birth_date` SHALL be separately disclosable. Do not request `birth_date` for a check that does not require it. |
| Standing | Keep profession, `competent_authority`, jurisdiction, `territorial_scope`, `standing_type`, `practice_status` and `checked_on` together. No nested selective omissions. |
| Entitlements | Permit withholding an unrelated entitlement as a whole only. Each disclosed entry includes its type, code, name, all applicable dates and complete restrictions. |
| Certification | Keep certification, `awarding_body`, `awarded_on`, any applicable `valid_until` and all scope entries together. No nested selective omissions. |
| Certificate number | Keep `certificate_number` separately disclosable. Request it only for a justified lookup and accept it only with the certification group from the same credential. A qualification check does not require the number. |
| Related occupations | Permit withholding the list or individual concepts. Always disclose a selected concept with scheme, code and name together. |

**PIA-D13.** If the verifier needs an exhaustive set, use a profile that authenticates its completeness or confirm it through an authorised source. If that is impossible, return unconfirmed. An undisclosed right cannot be assumed absent. A signed restriction cannot be separated from its right.

The holder may decline to disclose a group. Where a format cannot preserve the required relationships, use a narrower accurate credential or an approved alternative. Section 3 specifies how the encoding preserves these relationships.

### 2.7 Attestation metadata

**PIA-D14.** Bind the following metadata to the issued claims under the selected credential format. The labels describe protected functions outside the business JSON. Select the profile and trust framework through approved configuration, not from an unverified declaration.

| Identifier | Type | Requirement | Definition and constraints | Example |
| --- | --- | --- | --- | --- |
| Type and profile | Identifier | REQUIRED | Distinct authenticated type and profile version for each credential. | Standing profile |
| Issuer | Identifier | REQUIRED | Signing provider, not necessarily the deciding authority. | Issuer 01 |
| Issued at | Instant | REQUIRED | Time the provider created this credential. | `2027-03-01T10:00:00Z` |
| Validity | Interval | REQUIRED | Start and end of technical validity. | Bounded term |
| Holder binding | Proof data | REQUIRED | Device-bound material for verifying holder control. | Device key |
| Status method | Method | REQUIRED | Scheme-approved means of obtaining authenticated status. | Status list |
| Status reference | Locator | REQUIRED | Reference required to check this instance under that method. | List and index |
| Issuer proof | Proof data | REQUIRED | Verifiable integrity and origin of the claims. | Signature |
| Display data | Text | OPTIONAL | Presentation label that cannot change meaning. | Certification |

**PIA-D15.** Status references, proof material and technical identifiers SHALL NOT serve as cross-credential person identifiers. A status check concerns a particular issued credential. It does not by itself establish the current standing of a professional, the holder's identity or permission to act.

## 3 Attestation encoding

### 3.1 Business claims

**PIA-E01.** Each Appendix A object represents the complete business claims before signing. It is not a signed credential. Select the expected type from the verified issuer metadata and request, not solely from a self-declared field. Reject a mismatch between the type and the payload. Apply the corresponding schema to the full claim set at issuance.

| Local type | JSON Schema | Accepted fact |
| --- | --- | --- |
| `professional_standing` | [professional-standing.schema.json](../../schema/wp4/professional-standing.schema.json) | Professional registration or licence |
| `professional_certification` | [professional-certification.schema.json](../../schema/wp4/professional-certification.schema.json) | A defined award or competency |

Use UTF-8 JSON. Detect duplicate names during parsing. Reject duplicate members, unknown properties, invalid dates and implicit type conversions. Use JSON Schema Draft 2020-12 with format checks enabled. Preserve identifiers exactly. The structural test does not authenticate a claim or its issuer.

### 3.2 Disclosure integrity

**PIA-E02.** A complete signed group is the unit of disclosure for a professional fact and all its applicable restrictions. A verifier SHALL distinguish an authenticated empty list from an undisclosed or missing list. Never reconstruct a missing list as empty. A list is not complete if individual elements can be concealed.

Do not apply the issuance schema to a partial presentation. Verify the issuer proof, the disclosure groups and the decision-specific requirements. Reject a malformed complete set. If completeness cannot be proved, do not rely on the disclosure.

### 3.3 Format mapping

**PIA-E03.** For SD-JWT VC, keep the complete decision group together. Nested members and array entries inside it SHALL NOT be separately concealable. For mdoc, use one issuer-signed data element for that group, required by the verifier. Request a narrower, independently signed statement if the complete group would disclose unrelated data.

When present, bind `certificate_number` to the same credential but outside the complete certification group. Use a separate selectively disclosable claim in SD-JWT VC or a separate issuer-signed text element in mdoc. If the profile cannot keep it separate, omit it at issuance.

**PIA-E04.** For offline proximity, the issuer SHALL issue an ISO/IEC 18013-5 mdoc. Use a distinct `docType` and namespace per credential type. In that namespace map `subject.given_name` and `subject.family_name` to separate issuer-signed text elements `given_name` and `family_name`. Map `subject.birth_date` to a separate `birth_date` element of type full-date (YYYY-MM-DD in the examples). Preserve the recorded names exactly.

Keep these elements separate from the professional facts and limits. The deployment profile defines the document types, namespaces and element mappings. Appendix A shows business claims, not encoded mdocs.

## 4 Attestation usage

### 4.1 Actors and responsibilities

| Actor | Responsibility |
| --- | --- |
| Competent authority | Determines registration or licensing standing and the scope of any entitlement. |
| Awarding body | Confirms the particular assessment, training or certification outcome. |
| Issuer | Verifies the source and subject, signs within its mandate and manages the credential lifecycle. |
| Holder and wallet | The holder considers the request. The wallet protects the credential and produces a fresh presentation. |
| Verifier | Determines which professional facts the evidence establishes. |
| Host | Decides separately whether the person may act or use a resource. |

**PIA-U01.** A body performing multiple roles SHALL establish its authority separately for each. The power to award a certificate does not confer authority to issue Standing. A delegate SHALL demonstrate a mandate covering the source, type, scope and period.

### 4.2 Issuance

**PIA-U02.** Before issuing, complete the following checks and resolve discrepancies.

1. Authenticate the person under an approved process, using verified person identification data (PID) or accepted equivalent evidence. Match the person to the exact professional record. Verify each included name and birth date against the identity evidence. Resolve namesakes before issue.
2. Select the permitted credential type. Verify the source, applicable classification, dates, status, scope and restrictions. Check the complete claims against the correct schema and the semantic rules in §§2 and 3.
3. Show the person the claims, their limits and how to request a correction. Establish control of the intended wallet and device key. Issue the protected credential only when source, person, issuer authority and delivery binding have all been confirmed.

### 4.3 Presentation and selective disclosure

**PIA-U03.** The verifier SHALL state its purpose and request only the necessary evidence. The wallet SHALL identify the requester and disclosures to the holder. A holder MAY decline. Apply the disclosure groups in §2.6. Bind the response to this verifier and its fresh request.

| Purpose | Evidence needed |
| --- | --- |
| Registration | Current Standing with the register decision. Do not infer a licence. |
| Regulated activity | Applicable Standing, the required rights, endorsements and restrictions, with current status. |
| Technical competence | The accepted certification, awarding body, dates and complete scope and restrictions. |
| Identified professional | Add sufficient independent identity evidence only when required. |

### 4.4 Verification and outcomes

**PIA-U04.** The verifier SHALL check each required credential independently.

1. Verify the authenticated type, authorised issuer, delegation, proof, holder control, intended verifier, freshness, validity and current status. Reject replay.
2. Resolve classifications and terms using trusted versions. Verify all applicable dates, territory, scope, restrictions and relevance. Check authoritative sources where required.
3. Establish that each relied-on fact belongs to the presenter at the required assurance level. Never combine one right's scope with another's dates or restrictions.

| Outcome | Meaning and response |
| --- | --- |
| Confirmed | The evidence establishes the requested fact only, with the stated limits. |
| Not accepted | The evidence is invalid, conflicts with trusted information or does not establish the requested fact. |
| Unconfirmed | A necessary proof or check is unavailable. Pause the affected decision and offer review. |

**PIA-U05.** Explain the outcome and provide a correction or assisted route without lowering the evidence standard. A successful professional check SHALL NOT constitute host approval.

### 4.5 Combined presentations

**PIA-U06.** The relying party's policy SHALL identify which facts are required and which alternatives suffice. A person MAY hold Standing in several professions and independent certifications. Request only relevant facts. Do not infer current employment, authority in a different jurisdiction or access from their combination.

**PIA-U07.** When relying on several credentials, verify each in the same fresh transaction. Check issuer-to-person binding, the relationship between the subjects and the identity of the presenter separately. A common name, wallet, key or transaction challenge alone is insufficient.

**PIA-U08.** A new verifier MAY compare issuer-signed identity attributes at first contact under §5.3 without a personnel file or an issuer call. A match establishes consistency, not a unique identity. Do not create a persistent person key from those attributes.

### 4.6 Employment, assignments and replacement

**PIA-U09.** Professional evidence MAY stand alone. For ordinary staff duties, the host uses its own verified personnel enrolment, current employment status and applicable permissions. Check the professional credential at enrolment and when a task requires it, not automatically at every visit. Ending employment ends employment-based permissions without necessarily invalidating independent evidence.

**PIA-U10.** For specific work, verify the assignment, revision, applicable limits and local permission separately. Recheck any professional right needed at the time of performance. A task may remain assigned after the underlying right expires, but the person SHALL NOT rely on that assignment to exercise the expired right.

**PIA-U11.** Reuse a credential only under its permitted policy. A change of client alone does not require reissuing professional evidence. A routine technical refresh does not require a replacement assignment. Verify the new presentation, subject, scope and current status; do not transfer a prior verification result.

## 5 Trust anchors and subject matching

### 5.1 Who may issue

**PIA-T01.** The verifier SHALL validate the signature, trust chain or registered public key, and the issuer’s current mandate against independently trusted configuration. A valid signature alone is not authority to make a claim. A claimed URL is never its own trust anchor.

| Type | Required authority |
| --- | --- |
| Standing | A competent authority for the profession, right and jurisdiction, or a registered delegate acting within that mandate. |
| Certification | The named awarding body or an authorised assessor or delegate for the certification scheme and scope. No authority to grant a professional licence follows from this role. |

Reject a known unauthorised issuer. If an authoritative check is required but unavailable, return unconfirmed. Verify the requesting party’s registration and entitlement to receive the requested information before disclosure.

### 5.2 Verifying one person across several proofs

**PIA-T02.** At issuance, match the person to the correct source record under §4.2. At presentation, verify each credential independently. For remote OpenID4VP, check the intended verifier and request nonce on every proof. Neither control of the keys nor a common session establishes that the records concern one person.

### 5.3 Offline proximity verification and subject matching

**PIA-T03.** A first visit can be checked without a prior personnel file or a live issuer query when the verifier has current, trusted records and the applicable policy permits offline checks. For a named identity check, the verifier SHALL:

1. Request the PID and necessary attestations in one fresh proximity session. For each mdoc, verify issuer authority, signature, disclosed data integrity, validity, status and device authentication bound to that session. Apply §6 to cached information.
2. Check the presenter separately, for example by supervised comparison with an authenticated PID portrait when available. Compare the signed names and, where required, the full birth date in each record with the PID.
3. Report matching fields as consistent, not unique proof of identity. Reject a known conflict. If a necessary field or check is unavailable, or identity remains ambiguous, return unconfirmed and offer review. Never infer access from this comparison.

## 6 Validity, status and revocation

### 6.1 What remains current

**PIA-L01.** Each credential type SHALL be revocable. Use an issuer-authorised signed status list and a protected reference for this credential. For mdoc verification, support both attestation status lists and attestation revocation lists. Specify the distribution point, verification keys, refresh interval and maximum acceptable age in the approved profile. Never use a status index to identify or link people.

| Check | Rule |
| --- | --- |
| Credential | Accept only within the signed validity interval. End technical validity no later than the earliest binding expiry of the attested rights or award. |
| Standing | Check professional status and restrictions at the time of the act. A practice category or a dated register extract is not proof that the credential is still valid. |
| Certification | Verify the particular award, scope and limits. A course completion is not a licence. Check again when a task depends on a continuing qualification. |

### 6.2 Freshness and failure

**PIA-L02.** Check the list signature, authorised publisher, reference, publication time and expiry. Reject an invalid proof or a known suspension or revocation. An unavailable or stale result is unconfirmed, not approval. A cached list is usable only within the earlier of its freshness limit and expiry. Apply any stricter requirement for live verification.

**Offline checks.** Distribute trusted issuer information and signed lists to readers in advance. Check their authenticity and freshness against a reliable clock. A valid cache cannot reveal changes since the last update. When a live check is mandatory but unavailable, return unconfirmed.

**Status freshness.** Apply the maximum age defined by the applicable profile. Reject future-dated status evidence. If the publisher specifies a next update, the current status evidence is no longer sufficient at or after that time.

### 6.3 Change notification and replacement

**PIA-L03.** On a material change the authority SHALL notify its issuing delegates. Suspend or revoke affected instances, including unused copies, and correct the source before reissuing. Never invalidate an unrelated profession merely because another one changed. A renewed instance can be presented without rewriting a still-valid assignment. Recheck the person and current scope.

## 7 Security and privacy

### 7.1 Data minimisation

**PIA-P01.** Request only evidence required for the declared decision. Explain the requester, purpose and proposed disclosure. Do not retain `birth_date` just to log a match or combine personal fields into a tracking key. Offer a correction or assisted route without lowering the evidence standard. If the person declines, do not treat that as a failed identity check.

A holder may present one profession without disclosing any others. Do not copy a client, assignment, personnel file or unrestricted employment records into these claims. Where a professional right has limitations, present the right and those limits together.

Do not embed raw identity documents, biometric samples, medical records, criminal records or vetting reports. Use separate, purpose-specific evidence when justified. Do not store a reusable reference to another credential instance.

### 7.2 Records and recovery

**PIA-P02.** Limit retained records to the decision, policy version, check time and necessary reason for review. Avoid raw presentations. Restrict access, approve a retention schedule and delete data no longer needed. On suspected compromise suspend reliance on affected evidence and follow the issuer’s recovery procedure.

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
- [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12/json-schema-validation). Apply the constraints in [professional-standing.schema.json](../../schema/wp4/professional-standing.schema.json) and [professional-certification.schema.json](../../schema/wp4/professional-certification.schema.json) to complete claims. Enable date and URI validation explicitly.
- [EUDI PID Rulebook, §§2.2 and 3](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/blob/main/rulebooks/pid/pid-rulebook.md). Reference for name components and `birth_date`. The need to disclose a birth date depends on the verification purpose.
- [OpenID for Verifiable Presentations 1.0, §14.1.2](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#section-14.1.2). Applies when this protocol is selected. A fresh proof of control alone cannot establish that two records concern the same person.

### 9.2 Architecture and alignment

- [European Digital Identity Wallet attestation rulebook template](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/blob/main/template/attestation-rulebook-template.md). Structure, attribute definitions, encoding, usage, trust and revocation.
- [EUDI Architecture and Reference Framework 3.0, Annex 2](https://eudi.dev/3.0.0/annexes/annex-2/annex-2.02-high-level-requirements-by-topic/), OIA_01–02, ARB_02 and VCR_11–15. Proximity exchange, device authentication, offline mdoc format and status checks.
- [ARF 3.0, §6.6.3.10](https://eudi.dev/3.0.0/main/06-trust-model/#66310-relying-party-instance-verifies-combined-presentation-of-attributes). Treatment of combined presentations. A combined response does not by itself resolve a subject mismatch.

### 9.3 Design and regulatory references

- [DC4EU Professional ID, §2.6](https://github.com/dc4eu/educational-pilot/blob/main/sectorial-eaa-catalogue/chapter-2-non-foundational-identity.md#26-professional-id). Reference for distinguishing the person, professional body and specialties. This rulebook treats Standing and Certification as separate credential types. The [ESCO occupations classification](https://esco.ec.europa.eu/en/classification/occupation) can inform a deployment vocabulary.
- [GDPR, Articles 5 and 25](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/) and [European Digital Identity Framework](https://eur-lex.europa.eu/eli/reg/2024/1183/oj/eng). Review data protection by design and determine the applicable attestation category. No legal classification follows from the document title.

## Appendix A — Illustrative JSON examples

These fictional examples show the complete business claims. They omit the signed envelope, proofs and status data. They cannot be used to obtain access.

### A.1 Registration without practice

Alex is on the register. There is no current practice entitlement. XA is a fictional territory in these examples.

```json
{
  "credential_type": "professional_standing",
  "subject": {
    "given_name": "Alex",
    "family_name": "Morgan"
  },
  "profession": {
    "scheme": "https://architects.example.org/professions/v1",
    "code": "ARCH",
    "name": "Architect"
  },
  "competent_authority": {
    "identifier": "https://architects.example.org",
    "name": "Example Architecture Board"
  },
  "jurisdiction": "XA",
  "territorial_scope": [
    "XA"
  ],
  "standing_type": "registration",
  "practice_status": "not_practising",
  "checked_on": "2027-02-15",
  "entitlements": [],
  "restrictions": []
}
```

### A.2 Practice under supervision

Sam’s licence permits clinical practice only under supervision and within the stated dates. A verifier must check the restriction with the right.

```json
{
  "credential_type": "professional_standing",
  "subject": {
    "given_name": "Sam",
    "family_name": "Rivera"
  },
  "profession": {
    "scheme": "https://health.example.org/professions/v1",
    "code": "PHYSICIAN",
    "name": "Medical doctor"
  },
  "competent_authority": {
    "identifier": "https://health.example.org",
    "name": "Example Health Council"
  },
  "jurisdiction": "XA",
  "territorial_scope": [
    "XA"
  ],
  "standing_type": "licence",
  "practice_status": "practising",
  "checked_on": "2027-02-15",
  "entitlements": [
    {
      "type": "practice_right",
      "code": "clinical-practice",
      "name": "Clinical practice",
      "valid_from": "2027-01-01",
      "valid_until": "2027-12-31",
      "restrictions": [
        {
          "code": "supervision",
          "name": "Practise only under supervision"
        }
      ]
    }
  ],
  "restrictions": []
}
```

### A.3 Two professions: nursing

Robin holds two professional registrations. A request to verify nursing need not reveal the midwifery record in A.4.

```json
{
  "credential_type": "professional_standing",
  "subject": {
    "given_name": "Robin",
    "family_name": "Ellis"
  },
  "profession": {
    "scheme": "https://health.example.org/professions/v1",
    "code": "NURSE",
    "name": "Nurse"
  },
  "competent_authority": {
    "identifier": "https://health.example.org",
    "name": "Example Health Council"
  },
  "jurisdiction": "XA",
  "territorial_scope": [
    "XA"
  ],
  "standing_type": "registration",
  "practice_status": "practising",
  "checked_on": "2027-02-15",
  "entitlements": [
    {
      "type": "practice_right",
      "code": "nursing",
      "name": "Practise nursing",
      "valid_from": "2027-01-01",
      "valid_until": "2027-12-31",
      "restrictions": []
    }
  ],
  "restrictions": []
}
```

### A.4 Two professions: midwifery

This separate record has its own dates and status. Suspending one right does not automatically suspend the other.

```json
{
  "credential_type": "professional_standing",
  "subject": {
    "given_name": "Robin",
    "family_name": "Ellis"
  },
  "profession": {
    "scheme": "https://health.example.org/professions/v1",
    "code": "MIDWIFE",
    "name": "Midwife"
  },
  "competent_authority": {
    "identifier": "https://health.example.org",
    "name": "Example Health Council"
  },
  "jurisdiction": "XA",
  "territorial_scope": [
    "XA"
  ],
  "standing_type": "registration",
  "practice_status": "practising",
  "checked_on": "2027-02-15",
  "entitlements": [
    {
      "type": "practice_right",
      "code": "midwifery",
      "name": "Practise midwifery",
      "valid_from": "2027-02-01",
      "valid_until": "2027-11-30",
      "restrictions": []
    }
  ],
  "restrictions": []
}
```

### A.5 Training completion

Ari has a single recorded name. The award confirms completion only. It does not certify assessed competence or authority to practise.

```json
{
  "credential_type": "professional_certification",
  "subject": {
    "given_name": "Ari"
  },
  "certification": {
    "scheme": "urn:example:safety:v1",
    "code": "LAB-SAFETY",
    "name": "Laboratory safety training"
  },
  "awarding_body": {
    "identifier": "urn:example:academy",
    "name": "Example Academy"
  },
  "awarded_on": "2026-09-16",
  "scope": [
    {
      "code": "training-completed",
      "name": "Completed introductory laboratory safety training"
    }
  ],
  "restrictions": []
}
```

### A.6 Airport example: technician certification

Lina’s certificate covers installation and isolated tests, not live activation. She can use it with another client. See [Professional Assignment, Appendix A.4](professional-assignment-rulebook.md#a4-airport-example-installation-and-testing) for the assignment and the airport’s checks.

**Display.** The academy’s catalogue identifies the qualification by `https://skills.example.org/v1` and `BG-TECH`. For French, the application can display the approved label “Technicien en portiques d’embarquement biométriques”. Without that translation it displays the signed “Biometric boarding gate technician”. The code does not change.

**Certificate lookup.** Unlike A.5, this example includes the optional top-level `certificate_number`. The academy assigned `CERT-2027-0042` to Lina’s award. The airport does not request the number and Lina does not disclose it. Neither her assignment nor the work order contains it.

**First visit.** Lina presents her PID, certification and assignment as three mdocs in one offline session. The reader uses a trusted clock and current cached trust and status data. It verifies each document under §5.3 and compares the signed given name, family name and `birth_date`. The host requires all three fields for this example. An agent separately checks Lina against the authenticated PID portrait available in this scenario.

**Result.** All three records say Lina Moreau, born 18 June 1992. The attributes agree. If the person remains in doubt, the agent pauses the decision for review. The airport needs neither an existing personnel file nor a call to the issuers. The certificate remains reusable.

```json
{
  "credential_type": "professional_certification",
  "subject": {
    "given_name": "Lina",
    "family_name": "Moreau",
    "birth_date": "1992-06-18"
  },
  "certification": {
    "scheme": "https://skills.example.org/v1",
    "code": "BG-TECH",
    "name": "Biometric boarding gate technician"
  },
  "awarding_body": {
    "identifier": "https://assessment-body.example.org",
    "name": "Example Technical Academy"
  },
  "certificate_number": "CERT-2027-0042",
  "awarded_on": "2027-02-18",
  "valid_until": "2028-02-17",
  "scope": [
    {
      "code": "install",
      "name": "Install biometric boarding gates"
    },
    {
      "code": "perform-acceptance-tests",
      "name": "Run isolated acceptance tests"
    }
  ],
  "restrictions": [
    {
      "code": "no-live-activation",
      "name": "Do not activate gates for live use"
    }
  ]
}
```

## Appendix B — Conformance checks

Validate each complete example in Appendix A against its own schema and confirm that the other two schemas reject it. Check code uniqueness separately: `uniqueItems` compares entire objects, so the same code can appear twice with different labels.

These checks assess evidence, not permission to enter or act. Tests with unsigned JSON or simulated results do not establish interoperability with signed credentials. Verify the selected format with signed samples on a wallet and reader.

| Test ID | Input or condition | Expected result |
| --- | --- | --- |
| PIA-01 | A certification asserts a licence or an entitlement. | Reject the claim set. A certificate cannot represent professional standing. |
| PIA-02 | The signer is a recognised assessor but has no mandate for this profession. | Reject the Standing credential even when its structure is valid. |
| PIA-03 | Registration is valid but the person is not practising. | Confirm registration only. Reject the unsupported practice claim. |
| PIA-04 | A right is presented without its restrictions. | Do not accept the right. Require a complete group including any explicit empty lists. |
| PIA-05 | One person holds two Standing credentials; one is revoked. | Reject the revoked credential. Verify the other independently. |
| PIA-06 | A required certificate expires between activities. | Do not accept it for the later activity. An assignment cannot extend an award. |
| PIA-07 | The wallet renews a certificate without changing its professional scope. | Verify the new proof. Do not require a replacement assignment merely because the copy changed. |
| PIA-08 | Two people share a name and birth date. | Unconfirmed if the ambiguity persists. No automatic admission. |
| PIA-09 | Credentials share a nonce but the subjects cannot be matched. | Unconfirmed. A fresh request alone is insufficient. |
| PIA-10 | Status is stale, unavailable or due for refresh. | Unconfirmed until current evidence is available. |
| PIA-11 | A device proof belongs to another session. | Reject the replay. Test with signed mdocs. |
| PIA-12 | A required `birth_date` is absent or conflicts with the PID. | Missing: unconfirmed. Conflict: not accepted. |
| PIA-13 | All signed fields agree at first presentation. | Report consistency, not unique identity. |
| PIA-14 | A certificate has no number, or the holder withholds it. | Verify the qualification without the number. If a separate record lookup needs it, only that lookup remains unconfirmed. |
| PIA-15 | Two awarding bodies use the same number. | Resolve the number only within the authenticated awarding body’s records. Never infer the same award or person. |
| PIA-16 | The application switches languages or has no translation for a known code. | Display the approved translation or the signed label. The signed claims and verification outcome stay unchanged. |
