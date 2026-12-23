# Attestation Rulebook for attestations of type Accommodation Voucher

- Author(s):
  - Nikos Triantafyllou, University of the Aegean, UAegean i4m Lab
  - Petros Kavassalis, University of the Aegean, UAegean i4m Lab

| Version | Date       | Description                                                                                                  |
| ------- | ---------- | ------------------------------------------------------------------------------------------------------------ |
| 0.1     | 23-07-2026 | Initial draft based on the SEDIT-X Hospitality working paper and the APTITUDE Attestation Rulebook template. |
| 0.2     | 24-07-2026 | Aligned data model and `vct` with the APTITUDE issuer configuration (`booking_reference_credential`).        |
| 0.3     | 26-08-2026 | Aligned display name, nested claim set and check-in composition with the issuer schema for Accommodation Voucher (`booking_reference_credential`), PID and optional European Disability Card. |
| 0.4     | 02-11-2026 | Allowed one entity to fill every role, optional `supplierReference` and guest name, a qualified EAA where the issuer is a QTSP, and the Digital Room Key as a separate mdoc. |
| 0.5     | 16-11-2026 | Set the Verifiable Credential Type to `urn:eu:aptitude:booking:reference:1`, in line with the other APTITUDE rulebooks. The issuer-configuration identifier remains `booking_reference_credential`. |
| 0.6     | 16-12-2026 | Aligned `category` with ETSI TS 119 472-1, showed holder binding as a `cnf.jwk`, required association with the primary guest, and set the European Disability Card `vct` to `urn:eudi:EuropeanDisabilityCard:it:1`. |
| 0.7     | 18-12-2026 | Named `reservationReference` as the PMS lookup key, with optional `externalReferences` and `property.idScheme`. Constrained status, room and rate values, and required Token Status List freshness and voucher consumption. |

**Feedback:**

- To be defined by the APTITUDE WP4 / SEDIT-X governance process.

> **Draft status**
>
> This Rulebook is an implementation-oriented draft. The attribute model below SHALL
> include the APTITUDE issuer configuration for `booking_reference_credential`
> (Wallet display name: **Accommodation Voucher**). Claims marked optional in
> §2.3 MAY be omitted, and the optional claims defined there MAY be added.

## 1 Introduction

### 1.1 Document scope and purpose

This Rulebook defines the **Accommodation Voucher**, a hotel-booking attestation
issued to a traveller's EUDI Wallet after a reservation has been successfully
created or confirmed.

The issuer-configuration identifier and scope remain `booking_reference_credential`.

The Verifiable Credential Type (`vct`) is:

```text
urn:eu:aptitude:booking:reference:1
```

The Wallet display name is **Accommodation Voucher**.

The credential enables a hotel, Property Management System (PMS), booking platform,
travel agent or authorised intermediary to:

- retrieve the correct reservation;
- confirm that the credential applies to the target property and stay period;
- bind the presented reservation to verified guest identity where required;
- support self-service or staff-assisted check-in;
- support reservation-state progression;
- reduce manual entry of booking details; and
- return a structured booking-validation result.

These parties MAY be a single organisation. An issuer that itself operates
booking and check-in conforms to this Rulebook.

The credential is not a PID and SHALL NOT duplicate the traveller's full identity.
A minimal guest name MAY be included so that the voucher can be matched to the
reservation. Identity attributes needed for legal hotel registration SHALL be
requested separately from PID (`urn:eu.europa.ec.eudi:pid:1`) according to the
applicable jurisdiction and hotel policy.

Where the guest optionally requests accessibility-related assistance (for example
an easier-access room or assistance with the room), the European Disability Card
(`urn:eudi:EuropeanDisabilityCard:it:1`) MAY be presented in the same check-in transaction.
That presentation is optional and is defined in the European Disability Card
Rulebook.

The credential is also distinct from:

- a payment confirmation or eReceipt;
- the **Digital Room Key** (`eu.europa.ec.eudi.aptitude.room_key.1`), an ISO/IEC 18013-5 mdoc
  presented over NFC or BLE and verified offline at the door, as defined in
  the Digital Room Key Rulebook;
- a proof-of-stay credential; and
- the authoritative reservation record held by the hotel, DMC, booking platform or PMS.

### 1.2 Architectural role

The credential acts primarily as a trusted **reservation lookup and binding artefact**.

The authoritative reservation state remains in the booking or hotel infrastructure.
`reservationStatus` in the credential is the issuer-known status at issuance and
SHALL be one of the tokens below. Where reservation details may change after
issuance, the verifier SHALL retrieve current operational state from the
authorised booking or PMS system rather than treating the voucher as the live
reservation record.

The `reservationStatus` tokens are:

```text
reserved
confirmed
pre_check_in_available
checked_in
room_assigned
checked_out
cancelled
no_show
```

### 1.3 Document structure

- Chapter 2 defines attributes and metadata.
- Chapter 3 defines the SD-JWT VC encoding.
- Chapter 4 defines issuance, presentation and verification.
- Chapter 5 defines trust anchors.
- Chapter 6 defines validity, status and revocation.
- Chapter 7 defines compliance and privacy requirements.
- Chapter 8 lists references.

### 1.4 Key words

The capitalised words **SHALL**, **SHOULD** and **MAY** are used as specified in
[RFC 2119].

### 1.5 Terminology

- **Reservation reference** means the identifier the verifier passes to the
system that holds the reservation (`reservationReference`). Where a travel
agency or other intermediary issues the voucher and the hotel PMS indexes the
agency booking reference, that agency reference is the reservation reference.
The issuer's own file number is a different value.
- **External reference** means another identifier for the same reservation,
named by a scheme (`externalReferences`). It is not a substitute for the
reservation reference unless the PMS indexes that scheme.
- **Supplier reference** means a reference associated with the reservation
(`supplierReference`). It MAY be assigned by a supplier, DMC, booking platform
or the issuer. It MAY be omitted when the issuer has no such reference.
- **Voucher reference** means the issuer-assigned voucher identifier
(`voucherReference`). The verifier records consumption of this value.
- **Property identifier** means the identifier the verifier compares with the
target hotel (`property.id`), in the scheme named by `property.idScheme`.
- **PMS** means the hotel's Property Management System.
- **Primary guest** means the traveller to whom the credential was issued and whose
wallet presentation is used for booking retrieval or check-in.
- **Digital Room Key** means the mdoc whose `docType` is
`eu.europa.ec.eudi.aptitude.room_key.1`, defined in the Digital Room Key Rulebook.
- **PID** means Person Identification Data of type `urn:eu.europa.ec.eudi:pid:1`.

## 2 Attestation attributes and metadata

### 2.1 Legal category

For the SEDIT-X pilot, the credential is a **non-qualified EAA**. An SD-JWT VC
that is a non-qualified EAA SHALL NOT include the `category` claim
(ETSI TS 119 472-1, clause 5.2.2.1).

A deployment MAY issue the credential as a qualified EAA when the issuer is a
qualified trust service provider and the attestation meets the requirements
for a qualified electronic attestation of attributes. That credential SHALL
include the `category` claim with this value:

```text
urn:etsi:esi:eaa:eu:qualified
```

### 2.2 Design principles

1. The credential SHALL identify the reservation without reproducing the complete
  booking record.
2. The booking or PMS back end SHALL remain authoritative for mutable state.
3. Full civil identity SHALL remain in PID. The voucher MAY contain a minimal
  guest name for reservation matching.
4. The verifier SHALL request only the fields needed for reservation retrieval and
  the applicable hotel-registration process.
5. Payment data SHALL remain separate.
6. Presentation SHALL require User consent.
7. Raw PID attributes SHOULD be retained only for the short operational period needed
  for verification and delivery to the authorised hotel system.
8. Accessibility assistance SHALL be requested from the European Disability Card
  where the guest opts in, not from this voucher.
9. A manual or staff-assisted lookup process SHALL remain available.

### 2.3 Credential attributes

The credential attribute set SHALL include the APTITUDE issuer configuration for
`booking_reference_credential`. Claims marked optional below MAY be omitted,
and the optional claims defined in this section MAY be issued in addition to
that configuration. Nested objects SHALL be preserved as issued.

| **Data Identifier**      | **Definition**                                                                                          | **Data type** | **Example value**            |
| ------------------------ | ------------------------------------------------------------------------------------------------------- | ------------- | ---------------------------- |
| `id`                     | Unique identifier of this voucher instance.                                                             | string        | `8f2c1e4a-6b9d-4c21-9a0e-2d7f5b8c1a90` |
| `reservationReference`   | Identifier the verifier uses to retrieve the reservation. See the reference rules below.                | string        | `OTA-M5K2P-7FQ9AB`           |
| `supplierReference`      | Optional. Reference associated with the reservation at a supplier, DMC, booking platform or the issuer. MAY be omitted. | string        | `SUP-2026-00001`             |
| `externalReferences`     | Optional. Further identifiers for the same reservation, each as `scheme` and `value`. MAY be omitted.   | object[]      | `avra:reservation-id` / `1812785` |
| `property.id`            | Identifier of the target property in the scheme given by `property.idScheme`.                           | string        | `9213`                       |
| `property.idScheme`      | Optional. Scheme of `property.id`. MAY be omitted when the identifier is the issuer's own.              | string        | `avra:hotel-id`              |
| `property.name`          | Human-readable property name for Wallet display and verifier confirmation.                              | string        | `Example Hotel Athens`       |
| `stay.checkInDate`       | Arrival or check-in date.                                                                               | date          | `2026-06-12`                 |
| `stay.checkOutDate`      | Departure or check-out date.                                                                            | date          | `2026-06-15`                 |
| `room.type`              | Booked room type. An OpenTravel or HTNG room-type code when the issuer has one; otherwise a product description. | string        | `Standard Double`            |
| `ratePlanCode`           | Rate-plan code. An OpenTravel or HTNG rate-plan code when the issuer has one.                           | string        | `BAR`                        |
| `reservationStatus`      | Issuer-known reservation status at issuance. One of the tokens in §1.2. Live state remains in the booking or PMS system. | string        | `confirmed`                  |
| `voucherReference`       | Issuer-assigned voucher identifier. The verifier records consumption of this value. See §6.4.           | string        | `VCH-2026-00042`             |
| `guest.givenName`        | Optional. Given name of the primary guest as recorded on the reservation. MAY be omitted.                | string        | `Hanna`                      |
| `guest.familyName`       | Optional. Family name of the primary guest as recorded on the reservation. MAY be omitted.              | string        | `Matkalainen`                |

The credential SHALL NOT include PAN, IBAN, payment tokens, cryptograms or other
sensitive payment-instrument data.

The credential SHALL NOT include PID attributes other than the minimal guest name
needed for reservation matching. That name MAY be omitted.

`supplierReference`, `guest.givenName`, `guest.familyName`,
`externalReferences` and `property.idScheme` MAY be absent.

`reservationReference` SHALL be the identifier the verifier passes to the
system that holds the reservation. Where the issuer is a travel agency or
other intermediary and the hotel PMS indexes the agency booking reference,
that reference SHALL be `reservationReference`. The issuer's own file number
SHALL NOT be used as `reservationReference` when the PMS does not index it.
In the AVRA–HotelNet pilot the agency reference is the `Reference` submitted
with the reservation and returned as `reference`, and that value is issued to
the Wallet. Check-in retrieves the stay with an OpenTravel `OTA_ReadRQ` whose
`ReservationID` has `Type="18"` and `ID_Context` set to this reference. The
AVRA file number (`reservationID`) MAY be carried in `externalReferences`
with scheme `avra:reservation-id`. The PMS confirmation number, returned as
OpenTravel UniqueID type 14, MAY be carried with scheme `opentravel:uit:14`
when the issuer knows it. Where one organisation is both the issuer and the
system of record, `reservationReference` is that organisation's reservation
identifier and `externalReferences` MAY be omitted.

Each `externalReferences` entry SHALL contain `scheme` and `value`. The
verifier SHALL retrieve the reservation with `reservationReference`. It SHALL
use an external reference only when the PMS is known to index that scheme.

`property.id` SHALL be the identifier the verifier compares with the target
property. `property.idScheme` names the scheme of that identifier. In the AVRA
pilot the identifier is the AVRA HotelID and the scheme is `avra:hotel-id`.
A GIATA identifier uses the scheme `giata`. When `property.idScheme` is
absent, `property.id` is the issuer's own identifier and is unique only within
that issuer; the verifier SHALL match it among that issuer's properties. A
PMS hotel code SHALL be placed in `property.id` only when `property.idScheme`
names that PMS scheme.

`reservationStatus` SHALL be one of the tokens in §1.2. An issuer status of
`Confirmed` SHALL be issued as `confirmed`.

`room.type` and `ratePlanCode` SHOULD be codes the property PMS can match.
Where the issuer holds an OpenTravel Room Type Code or Rate Plan Code, or the
corresponding HTNG code, it SHOULD issue that code. An issuer that holds only
a product description MAY put that description in `room.type`.

### 2.4 Mandatory metadata

| **Data Identifier**      | **Definition**                                                                        | **Data type**           | **Example value**                                    |
| ------------------------ | ------------------------------------------------------------------------------------- | ----------------------- | ---------------------------------------------------- |
| `issuer`                 | Identifier of the credential issuer, such as a DMC, hotel or authorised issuer.       | string or URI           | `https://issuer.avratours.example`                   |
| `credential_type`        | Encoding-independent credential type identifier. SHALL equal the `vct`.               | string                  | `urn:eu:aptitude:booking:reference:1`                |
| `issued_at`              | Credential issuance timestamp.                                                        | date-time               | `2026-06-12T11:30:00Z`                               |
| `status_reference`       | Token Status List reference (`status.status_list`). See §6.3.                        | object                  | `status_list.idx` 4821                               |
| `trust_anchor_reference` | Location of issuer trust information.                                                 | URI                     | `https://trust.aptitude.example/hospitality-issuers` |

### 2.5 Optional metadata

| **Data Identifier**      | **Definition**                                                                        | **Data type** | **Example value**                                          |
| ------------------------ | ------------------------------------------------------------------------------------- | ------------- | ---------------------------------------------------------- |
| `expires_at`             | Credential expiry. Recommended to align with stay window plus a limited grace period. | date-time     | `2026-06-16T12:00:00+03:00`                                |
| `valid_from`             | Beginning of credential validity.                                                     | date-time     | `2026-06-12T11:30:00Z`                                     |
| `credential_name`        | Wallet display name. SHALL be `Accommodation Voucher`.                                | string        | `Accommodation Voucher`                                    |
| `credential_description` | Human-readable description.                                                           | string        | `Stay at Example Hotel Athens, 12–15 June 2026`            |
| `issuer_name`            | Human-readable issuer name.                                                           | string        | `AVRA Tours`                                               |
| `issuer_logo_uri`        | URI of issuer logo.                                                                   | URI           | `https://issuer.example/logo.png`                          |
| `privacy_notice`         | URI of privacy information.                                                           | URI           | `https://issuer.example/privacy`                           |
| `issuer_policy`          | URI of issuance and verification policy.                                              | URI           | `https://issuer.example/policy`                            |
| `display_locale`         | Preferred display language.                                                           | string        | `en`                                                       |

`category` is included only when the credential is issued as a qualified EAA,
as specified in §2.1. Its value SHALL then be `urn:etsi:esi:eaa:eu:qualified`.

## 3 Attestation encoding

### 3.1 ISO/IEC 18013-5-compliant encoding

This version does not define an mdoc representation. The Accommodation Voucher
SHALL be issued as the SD-JWT VC in §3.2.

The Digital Room Key is a separate credential. Its mdoc encoding is defined in
the Digital Room Key Rulebook and is not a profile of this voucher.

A future profile MAY define an mdoc encoding of this voucher for on-premises
proximity check-in, provided the same semantic model, status checks and
selective-disclosure rules are preserved.

### 3.2 SD-JWT VC-based encoding

The Accommodation Voucher SHALL be issued as `dc+sd-jwt`.

#### 3.2.1 Verifiable Credential Type

The `vct` value SHALL be:

```text
urn:eu:aptitude:booking:reference:1
```

The APTITUDE issuer-configuration identifier and scope remain
`booking_reference_credential`. The Wallet display name for this type is
**Accommodation Voucher**.

#### 3.2.2 Registered JWT claims

| **Data Identifier** | **Claim** | **Format** | **Disclosable** |
| ------------------- | --------- | ---------- | --------------- |
| `issuer`            | `iss`     | string     | MUST NOT        |
| `issued_at`         | `iat`     | integer    | MUST NOT        |
| `valid_from`        | `nbf`     | integer    | MUST NOT        |
| `expires_at`        | `exp`     | integer    | MUST NOT        |
| `credential_type`   | `vct`     | string     | MUST NOT        |
| `holder_binding`    | `cnf`     | object     | MUST NOT        |
| `status_reference`  | `status`  | object     | MUST NOT        |

#### 3.2.3 Private claims

| **Data Identifier**      | **Claim**                | **Format** | **Disclosable** |
| ------------------------ | ------------------------ | ---------- | --------------- |
| `category`               | `category`               | string     | MUST NOT        |
| `id`                     | `id`                     | string     | MUST NOT        |
| `reservationReference`   | `reservationReference`   | string     | MUST            |
| `supplierReference`      | `supplierReference`      | string     | MUST            |
| `externalReferences`     | `externalReferences`     | object[]   | MUST            |
| `externalReferences.scheme` | `scheme`              | string     | MUST            |
| `externalReferences.value`  | `value`               | string     | MUST            |
| `property`               | `property`               | object     | MUST NOT        |
| `property.id`            | `id`                     | string     | MUST            |
| `property.idScheme`      | `idScheme`               | string     | MUST            |
| `property.name`          | `name`                   | string     | MUST            |
| `stay`                   | `stay`                   | object     | MUST NOT        |
| `stay.checkInDate`       | `checkInDate`            | string     | MUST            |
| `stay.checkOutDate`      | `checkOutDate`           | string     | MUST            |
| `room`                   | `room`                   | object     | MUST NOT        |
| `room.type`              | `type`                   | string     | MUST            |
| `ratePlanCode`           | `ratePlanCode`           | string     | MUST            |
| `reservationStatus`      | `reservationStatus`      | string     | MUST            |
| `voucherReference`       | `voucherReference`       | string     | MUST            |
| `guest`                  | `guest`                  | object     | MUST NOT        |
| `guest.givenName`        | `givenName`              | string     | MUST            |
| `guest.familyName`       | `familyName`             | string     | MUST            |
| `trust_anchor_reference` | `trust_anchor_reference` | string     | MUST NOT        |

In this table, **Disclosable** states whether the issuer must make the claim
selectively disclosable when the claim is issued (ARF Annex 2 Topic 12,
ARB_30). It does not by itself require the claim to be present.
`supplierReference`, `guest.givenName`, `guest.familyName`,
`externalReferences` and `property.idScheme` MAY be absent, as specified in
§2.3. When they are issued, the MUST rows apply. An `externalReferences`
entry that is issued SHALL be disclosable down to `scheme` and `value`.
`category` SHALL be absent for a non-qualified EAA and SHALL be present for a
qualified EAA, as specified in §2.1. When it is present, the MUST NOT row applies.

Nested objects SHALL be selectively disclosable at the smallest practical semantic
unit. A verifier SHALL be able to request `reservationReference` and `property.id`
without receiving the full guest name where that name is not required.

#### 3.2.4 Illustrative claim set

```json
{
  "iss": "https://issuer.avratours.example",
  "iat": 1781263800,
  "nbf": 1781263800,
  "exp": 1781607600,
  "vct": "urn:eu:aptitude:booking:reference:1",
  "cnf": {
    "jwk": {
      "kty": "EC",
      "crv": "P-256",
      "x": "example-wallet-key-x",
      "y": "example-wallet-key-y"
    }
  },
  "status": {
    "status_list": {
      "idx": 4821,
      "uri": "https://status.booking.example/atl/2026-06/12"
    }
  },
  "id": "8f2c1e4a-6b9d-4c21-9a0e-2d7f5b8c1a90",
  "reservationReference": "OTA-M5K2P-7FQ9AB",
  "supplierReference": "SUP-2026-00001",
  "externalReferences": [
    {
      "scheme": "avra:reservation-id",
      "value": "1812785"
    }
  ],
  "property": {
    "id": "9213",
    "idScheme": "avra:hotel-id",
    "name": "Example Hotel Athens"
  },
  "stay": {
    "checkInDate": "2026-06-12",
    "checkOutDate": "2026-06-15"
  },
  "room": {
    "type": "Standard Double"
  },
  "ratePlanCode": "BAR",
  "reservationStatus": "confirmed",
  "voucherReference": "VCH-2026-00042",
  "guest": {
    "givenName": "Hanna",
    "familyName": "Matkalainen"
  },
  "trust_anchor_reference": "https://trust.aptitude.example/hospitality-issuers"
}
```

This example is a non-qualified EAA and therefore omits `category`. A qualified
issuance SHALL include `"category": "urn:etsi:esi:eaa:eu:qualified"`.

### 3.3 W3C Verifiable Credentials Data Model-based encoding

This version does not define a W3C VCDM representation.

## 4 Attestation usage

### 4.1 Issuance trigger

The Accommodation Voucher SHALL be issued only after:

1. the reservation has been successfully created or confirmed;
2. a reservation reference has been returned;
3. the target property and stay dates are known;
4. the issuer is authorised to issue for the reservation;
5. any required guest-to-booking binding has been established; and
6. the User has consented to receive the credential.

The source-defined flow is:

1. the reservation is created through the existing booking, DMC or hotel process;
2. the Booking Platform creates an issuance session for the Accommodation Voucher
  (`vct` `urn:eu:aptitude:booking:reference:1`);
3. the Intermediary Service creates a credential offer;
4. the Wallet receives and displays the offer as **Accommodation Voucher**;
5. the User accepts it;
6. the Wallet completes OpenID4VCI issuance; and
7. the credential is stored in the Wallet.

The same entity MAY perform each of these steps. A deployment in which one
organisation is the booking system, the issuer and the check-in operator
conforms to this flow.

### 4.2 Holder binding

The credential **SHOULD be device-bound**.

The issuer SHALL associate it with the primary guest using:

- verified identity data collected during booking;
- a holder-binding key; or
- a PID binding where required.

The credential SHALL NOT contain full PID data merely to support binding.

### 4.3 Hotel check-in presentation

Hotel check-in is a composed presentation. The verifier SHALL treat the following
credentials as distinct request objects.

#### 4.3.1 Accommodation Voucher

The verifier SHOULD request:

- `reservationReference`;
- `property.id`;
- `stay.checkInDate`;
- `stay.checkOutDate`; and
- optionally `property.name`, `property.idScheme`, `reservationStatus`,
  `room.type`, `voucherReference`, `externalReferences` and `guest` names
  where useful for confirmation or display.

#### 4.3.2 PID

PID claims SHALL be requested separately from this voucher, using
`vct` `urn:eu.europa.ec.eudi:pid:1` (`dc+sd-jwt`), and only according to hotel,
jurisdictional and pilot requirements.

The issued PID claim set used in the hospitality pilot includes:

- `given_name`, `family_name`;
- `birthdate`;
- `place_of_birth` (`country`, `region`, `locality`);
- `nationalities`;
- `picture`;
- `address` (`formatted`, `country`, `region`, `locality`, `postal_code`,
  `street_address`, `house_number`);
- `personal_administrative_number`;
- `birth_family_name`, `birth_given_name`;
- `sex`;
- `email`, `phone_number`;
- `issuing_authority`, `issuing_country`, `issuing_jurisdiction`;
- `date_of_issuance`, `date_of_expiry`;
- `document_number`;
- `trust_anchor`; and
- `attestation_legal_category` (`PID`).

A hotel check-in verifier SHOULD request only the subset required for reservation
matching and legal guest registration, typically:

- `family_name` and `given_name`;
- `birthdate`, where jurisdiction-dependent;
- `nationalities`, where jurisdiction-dependent;
- `address`, only where hotel-registration law requires it;
- `document_number`, only where legally required; and
- `picture`, only where staff visual confirmation is part of the check-in process.

The verifier SHALL NOT routinely request `email`, `phone_number`,
`personal_administrative_number`, birth names, `sex` or other PID claims that are
not required for the current registration process.

`guest.givenName` / `guest.familyName` from the voucher SHOULD be compared with
PID `given_name` / `family_name` where guest-to-booking binding is required.

#### 4.3.3 Optional European Disability Card

After or together with voucher and PID verification, the guest MAY present a
European Disability Card (`vct` `urn:eudi:EuropeanDisabilityCard:it:1`) to
request assistance with the room, an easier-access room, or related hospitality
accommodations.

That presentation is optional. The hotel SHALL NOT treat absence of the card as
absence of an accessibility need. The requested EDC claims and verifier
obligations are defined in the European Disability Card Rulebook.

### 4.4 Verification obligations

The hotel, PMS or Intermediary Service SHALL do the following. The same
entity MAY hold more than one of these roles.

1. verify credential signature and integrity;
2. verify issuer trust and authority;
3. verify credential validity and status;
4. verify holder binding where required;
5. confirm `property.id` matches the target property in `property.idScheme`,
  or among the issuer's own properties when `idScheme` is absent;
6. confirm the stay dates are relevant to the check-in request;
7. retrieve the reservation using `reservationReference`, and use an
  `externalReferences` entry only when the PMS indexes that scheme;
8. compare required PID attributes with the booking or registration record;
9. verify the current reservation state from the booking or PMS system;
10. process an optional European Disability Card presentation where offered;
11. return a structured result;
12. retain only the minimum operational information; and
13. when check-in proceeds, record consumption of `voucherReference` for
  `property.id`, as specified in §6.4.

Example:

```json
{
  "credential_valid": true,
  "booking_found": true,
  "hotel_match": true,
  "stay_window_valid": true,
  "guest_binding_valid": true,
  "booking_status": "confirmed",
  "check_in_allowed": true,
  "accessibility_assistance_requested": false,
  "decision": "proceed",
  "correlation_id": "hci_01JZ..."
}
```

### 4.5 Reservation-state progression

The credential MAY include `reservationStatus` as known at issuance.

The verifier SHALL retrieve current state from the authorised booking or PMS
system. A mismatch between `reservationStatus` and live PMS state SHALL be
resolved in favour of the PMS.

The credential SHOULD NOT be reissued for every PMS state change unless required by
the chosen implementation model.

Successful check-in MAY trigger issuance of a **Digital Room Key**
(`eu.europa.ec.eudi.aptitude.room_key.1`) as defined in the Digital Room Key Rulebook.

### 4.6 PMS integration

Where PMS integration exists, the verified reservation reference and PID attributes MAY be
used to:

- retrieve the reservation;
- update the guest registration record;
- record successful identity verification;
- complete check-in;
- assign a room;
- record an optional accessibility-assistance request;
- trigger Digital Room Key issuance; and
- support check-out.

Where PMS integration does not exist, the verified result MAY be displayed to hotel
staff for manual processing.

### 4.7 Data minimisation and retention

The party that receives the presentation SHOULD NOT act as a long-term store
of traveller identity, including where that party is also the issuer.

Raw PID attributes SHOULD be retained only for the short period required to:

- validate the presentation;
- deliver the result;
- support controlled retries;
- handle troubleshooting; and
- satisfy an agreed audit requirement.

European Disability Card attributes, where presented, are special-category data and
SHALL follow the retention rules in the European Disability Card Rulebook.

The verifier SHOULD retain only:

- reservation reference or pseudonymous transaction reference;
- property identifier;
- verification timestamp;
- check-in outcome; and
- minimum legal-registration data where applicable.

### 4.8 Failure and fallback

The verifier SHALL return `denied`, `not_found` or `manual_review` where:

- signature, trust, validity or status verification fails;
- the booking cannot be found;
- the property does not match;
- the booking is cancelled or expired;
- `voucherReference` is already consumed for a different property;
- the stay dates are not relevant;
- guest binding cannot be established;
- current reservation state cannot be retrieved where required; or
- applicable legal-registration claims are unavailable.

A staff-assisted reservation lookup SHALL remain possible.

Absence or failure of an optional European Disability Card presentation SHALL NOT
by itself deny check-in.

## 5 Trust anchors

The credential may be issued by:

- a hotel;
- a hotel group;
- a booking platform;
- a travel agent or tour operator;
- a Destination Management Company;
- a reservation back-office service; or
- an Attestation Provider acting for one of these entities.

The verifier SHALL determine:

1. the issuer's identity;
2. the issuer's authority over the reservation;
3. the hotel or booking-system scope covered by that authority;
4. the accepted credential type (`urn:eu:aptitude:booking:reference:1`);
5. applicable signing certificates or trust anchors; and
6. whether the issuer remains authorised.

For the APTITUDE pilot, trust SHOULD be obtained through the WP2 trust framework.

## 6 Revocation and status

### 6.1 Validity

The credential expiry SHOULD align with:

- the stay window; and
- a limited post-departure grace period.

It SHOULD NOT remain valid indefinitely.

### 6.2 Revocation triggers

The credential SHALL be revocable or status-checkable when:

- the reservation is cancelled;
- the booking is refunded or voided;
- the booking is transferred where transfer is permitted;
- stay dates or property change materially;
- a replacement credential is issued;
- fraud or erroneous issuance is detected;
- the Wallet or credential is compromised; or
- the issuer is no longer authorised.

Cancellation and consumption are different reasons.

- `cancelled` means the reservation was withdrawn, including cancellation,
  refund or void. The issuer SHALL set the credential status to `INVALID`.
- `stay_consumed` means the voucher has been used for the stay, or the stay
  was a no-show. It does not mean the booking was cancelled. The issuer SHALL
  record this reason so a verifier can tell the two apart. After a no-show the
  issuer SHALL set the credential status to `INVALID`.

### 6.3 Mutable state versus revocation

Live reservation-state checks in the booking or PMS system do not eliminate the need
for credential status checking.

The verifier SHOULD check both:

1. credential validity and status; and
2. current reservation state.

Credential status SHALL be published as an IETF Token Status List
([draft-ietf-oauth-status-list-21](https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/21/)),
using the Digital Credential profile in [RFC-04] §10.1.2. The `status` claim
SHALL contain `status_list` with `idx` and `uri`.

After a cancellation or other trigger that sets the status to `INVALID`, the
issuer SHALL publish a Status List that shows that status within 15 minutes.
The Status List Token `ttl` SHOULD be at most 900 seconds. A verifier SHALL
NOT treat a cancelled voucher as valid on the basis of a Status List whose
`ttl` has elapsed.

### 6.4 Voucher consumption

Device binding does not stop the same voucher being presented at a second
property, or reused after a no-show.

The verifier that accepts the voucher for a stay SHALL record consumption of
`voucherReference` for `property.id`. The record SHALL be idempotent: repeating
it for the same voucher and the same property leaves the existing record
unchanged and SHALL NOT be treated as a second stay.

A presentation SHALL be denied when `voucherReference` is already consumed for
a different `property.id`, or when the redemption result is `cancelled`.

The issuer SHOULD expose an idempotent redemption operation so that a property
which did not record the consumption can still see it. A verifier calls it
with `voucherReference` and `property.id`. The same call, repeated after
success, returns the original result and does not record a second consumption.
When a reason applies, the result identifies it as `cancelled` or
`stay_consumed`. A verifier that did not itself record the consumption SHALL
use this operation when the issuer provides it.

## 7 Compliance

This Rulebook is designed to align with:

- Regulation (EU) 2024/1183;
- the EUDI Wallet Architecture and Reference Framework;
- ARF Annex 2 Topic 12;
- OpenID4VCI;
- OpenID4VP;
- SD-JWT VC and HAIP;
- GDPR data-minimisation and storage-limitation principles;
- the SEDIT-X Hospitality working paper; and
- the APTITUDE issuer configuration for `booking_reference_credential`.

The Rulebook enforces:

1. the issuer-config claim set (`id`, `reservationReference`, `property`,
  `stay`, `room`, `ratePlanCode`, `reservationStatus`, `voucherReference`),
  with `supplierReference`, `externalReferences`, `property.idScheme` and
  `guest` optional as specified in §2.3;
2. `vct` `urn:eu:aptitude:booking:reference:1` and Wallet display name **Accommodation Voucher**;
3. separation of the voucher from PID
  (`urn:eu.europa.ec.eudi:pid:1`);
4. optional, separate European Disability Card presentation for hospitality
  assistance;
5. separate handling of legal hotel-registration data;
6. authoritative PMS or booking-system state;
7. user consent;
8. status and revocation;
9. minimal intermediary retention; and
10. staff-assisted fallback.

Open matters include:

- final issuer governance model;
- guest-to-PID binding mechanism;
- group-booking and delegation rules;
- whether an mdoc representation is required;
- country-specific hotel-registration profiles; and
- Digital Room Key issuance after check-in.

## 8 References

| **Item Reference**                     | **Standard name/details**                                                                                  |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| [European Digital Identity Regulation] | Regulation (EU) 2024/1183                                                                                  |
| [APTITUDE issuer-config]               | NXD-Foundation / nxd-wallet-conformance-backend, `data/issuer-config.json`, `booking_reference_credential` |
| [SEDIT-X Hospitality Working Paper]    | SEDIT-X Frictionless Hotel Check-in and Guest Verification Using the EUDI Wallet                           |
| [APTITUDE D4.1]                        | APTITUDE D4.1: UC Specifications and Scenarios, final version                                              |
| [ARF]                                  | European Digital Identity Wallet Architecture and Reference Framework                                      |
| [OpenID4VCI]                           | OpenID for Verifiable Credential Issuance                                                                  |
| [OpenID4VP]                            | OpenID for Verifiable Presentations                                                                        |
| [HAIP]                                 | OpenID4VC High Assurance Interoperability Profile                                                          |
| [SD-JWT VC]                            | SD-JWT-based Verifiable Credentials                                                                        |
| [RFC 2119]                             | Key words for use in RFCs to Indicate Requirement Levels                                                   |
| [Topic 7]                              | ARF Annex 2, Topic 7 — Attestation revocation and revocation checking                                      |
| [RFC-04]                               | APTITUDE RFC-04 Revocation — Digital Credential Token Status List profile, §10.1.2                         |
| [Token Status List]                    | IETF Token Status List, draft-ietf-oauth-status-list-21                                                    |
| [OpenTravel]                           | OpenTravel Alliance OTA_ReadRQ and code lists, including Unique ID Type, Room Type and Rate Plan           |
| [HTNG]                                 | Hotel Technology Next Generation code lists for reservation status, room type and rate plan                |
| [Topic 10]                             | ARF Annex 2, Topic 10 — Issuing a PID or attestation to a Wallet Unit                                      |
| [Topic 12]                             | ARF Annex 2, Topic 12 — Attestation Rulebooks                                                              |
| [ETSI TS 119 472-1]                    | Electronic Attestation of Attributes; building blocks and general requirements                             |
| [PID Implementing Regulation]          | Commission Implementing Regulation (EU) 2024/2977 — PID                                                    |
| [European Disability Card Rulebook]    | APTITUDE WP4 Rulebook for the European Disability Card (`vct` `urn:eudi:EuropeanDisabilityCard:it:1`)      |
| [Digital Room Key Rulebook]            | APTITUDE WP4 Rulebook for `eu.europa.ec.eudi.aptitude.room_key.1`                                          |
