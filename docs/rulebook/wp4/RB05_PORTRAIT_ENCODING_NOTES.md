# RB05 v0.1 — Portrait encoding notes

This note applies only when RB05 carries a facial portrait. The [rulebook](RB05_BIOMETRIC_PROFILE_RULEBOOK_v0.1.md) also permits a protected facial template; a credential carries one representation, never both.

## What goes on the wire

The issuer signs one `biometric_reference` with `modality: face`, `verification_mode: one_to_one`, `reference_type: facial_portrait`, `image_format` and `payload`. The payload is a CBOR byte string; JSON examples use canonical padded Base64. Neither image encoding is the default.

Both encodings have the same proposed pilot limits: **1–262,144 encoded image bytes** (before Base64), and **1–2,048 pixels** in each dimension. Enforce both limits and validate the actual image with a bounded decoder. Passing these checks does not establish biometric quality or compliance with a general identity-document standard.

| Signed `image_format` | Admitted image |
| --- | --- |
| `image/jpeg` | One complete baseline sequential JPEG frame, 8-bit grayscale or RGB/sRGB output. The only optional metadata is a minimal JFIF header with no thumbnail. |
| `image/jp2` | One boxed JPEG 2000 Part 1 image. The boxes, in order, are the JP2 signature, `ftyp` (JP2 brand and JP2 compatibility only), `jp2h` and one contiguous codestream box (`jp2c`). The header contains only `ihdr` then an enumerated `colr`: grayscale (one component) or sRGB (three). Components are unsigned 8-bit; dimensions, precision and component count must agree with the codestream. |

Reject malformed or truncated files, concatenated images, trailing bytes, comments and additional metadata (including EXIF, XMP, ICC and thumbnails). For JP2, also reject raw J2K codestreams, JPX, extra boxes (including XML and UUID), and COM marker segments in main or tile-part headers. Reversible and irreversible JPEG 2000 transforms were decoded with synthetic test images; acceptance of lossy portraits still depends on approved quality criteria.

## From a trusted source to RB05

Authenticate the source credential and its binding between the traveller and portrait **before** extracting the image. Keep the original encoded image bytes if they meet the selected profile, quality and recipient requirements. If conversion or metadata removal is needed, it must be explicitly permitted at issuance, preserve identity, orientation and usable detail, and pass quality checks. Otherwise stop. The RB05 issuer signs the result; transcoding does not preserve the source signature over those new bytes.

Before disclosure, check the intended reader's authorisation for the portrait and its support for the signed encoding. If either is missing, do not release it. Neither the Wallet nor the reader may silently convert it, relabel it or switch representations as a fallback.

## Synthetic examples

- Baseline JPEG: [JSON](../../schema/wp4/rb05-example-facial-portrait.json) and [CBOR diagnostic notation](../../schema/wp4/rb05-example-facial-portrait.diag).
- Boxed JPEG 2000: [JSON](../../schema/wp4/rb05-example-facial-portrait-jp2.json) and [CBOR diagnostic notation](../../schema/wp4/rb05-example-facial-portrait-jp2.diag).

Both examples use drawings rather than photographs of real people. They exercise encoding and decoding, not facial matching or airport readiness.
