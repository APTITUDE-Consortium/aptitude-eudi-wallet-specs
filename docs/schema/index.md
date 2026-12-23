# Attestation Schemas

This section contains candidate schema definitions for the APTITUDE pilot. Their review status, scope and constraints are defined by the corresponding rulebook; publication here does not imply approval or production readiness.

The RB05 v0.1 artefacts below accompany the [Biometric Profile Attestation draft rulebook](../rulebook/wp4/RB05_BIOMETRIC_PROFILE_RULEBOOK_v0.1.md). They describe the complete set of namespace values, not a signed mdoc or a selectively disclosed presentation. The examples use synthetic identities and test data only.

| Document | Description |
|----------|-------------|
| [RB05 CDDL](wp4/rb05-biometric-profile.cddl) | Candidate structure for the complete RB05 namespace values. |
| [RB05 JSON Schema](wp4/rb05-biometric-profile.schema.json) | Non-normative JSON review projection of the candidate namespace model. |
| [RB05 synthetic JSON example](wp4/rb05-example-protected-template.json) | Readable example of the namespace values; not a signed credential. |
| [RB05 synthetic CBOR diagnostic example](wp4/rb05-example-semantic.diag) | Textual CBOR representation of the same synthetic namespace values. |
| Facial portrait, JPEG: [JSON](wp4/rb05-example-facial-portrait.json) · [CBOR diagnostic notation](wp4/rb05-example-facial-portrait.diag) | One synthetic image; the signed `image_format` is `image/jpeg`. |
| Facial portrait, JPEG 2000: [JSON](wp4/rb05-example-facial-portrait-jp2.json) · [CBOR diagnostic notation](wp4/rb05-example-facial-portrait-jp2.diag) | Same reference type, one boxed JP2 image (`image/jp2`). Not a raw JPEG 2000 codestream or a complete passport data group. |

## WP4 professional attestations — draft v0.1

These JSON Schemas validate complete business claims before signing. They do not validate a signed credential or a partial disclosure. Appendix A of each rulebook contains the corresponding examples.

| JSON Schema | Rulebook | Examples |
| --- | --- | --- |
| [Professional Standing](wp4/professional-standing.schema.json) | [Professional Identity](../rulebook/wp4/professional-identity-rulebook.md) | A.1–A.4 |
| [Professional Certification](wp4/professional-certification.schema.json) | [Professional Identity](../rulebook/wp4/professional-identity-rulebook.md) | A.5–A.6 |
| [Professional Assignment](wp4/professional-assignment.schema.json) | [Professional Assignment Attestation](../rulebook/wp4/professional-assignment-rulebook.md) | A.1–A.4 |
