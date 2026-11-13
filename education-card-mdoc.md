# Education Status Card: Attestation Rulebook (mdoc)

**Status:** working draft, not submitted
**Version:** 0.1 (October 2026)
**Target:** new work item proposal to ISO/IEC JTC 1/SC 17 (ISO/IEC 23220 family), with an EUDI profile (ARF attestation rulebook format)

> The `org.iso.23220.edu.*` identifiers are provisional: final naming is up to SC 17.

---

## 1. Purpose and scope

This rulebook defines a global mobile attestation proving that a person holds an **active status at an educational institution** (student, teacher, staff). It targets three uses:

1. **Proof of status** for reduced fares and discounts (transport, culture, retail).
2. **On-campus identification** (library, catering, exams), in person.
3. **International mobility**: recognition of the status outside the issuing country.

Guiding principle: **a minimal global core, optional extensions**. The core only contains what makes sense in every country. Anything specific to an issuer (international student card schemes, European Student Card), a region (EU) or a country (scholarships, local transport) is carried by extension namespaces.

**Out of scope:** diplomas and transcripts (covered by ELM / EBSI / Open Badges), low-level physical access control (proprietary campus NFC badges).

---

## 2. Doctype and namespaces

| Item | Value |
|---|---|
| Doctype | `org.iso.23220.edu.1.card` |
| Core namespace | `org.iso.23220.edu.1` |
| Extension namespaces | see §5 |

A conforming mdoc **shall** contain the core namespace and **may** contain any number of extension namespaces.

### 2.1 Reuse of existing definitions

Person identity elements (family name, given name, birth date, portrait, `age_over_NN`) reuse **verbatim** the definitions of ISO/IEC 18013-5 and ISO/IEC TS 23220-2 (identifiers, CBOR types, encoding rules). Only elements specific to educational status are defined here.

---

## 3. Issuance model

Two distinct roles, often conflated in today's cards:

- **Institution** (`institution_*`): the organisation attesting the status (university, school).
- **Issuer** (`issuing_authority`): the entity signing the mdoc. This may be the institution itself, a mandated issuer (international card scheme, national operator, campus card provider) or a public authority.

This separation lets the same core cover both a card issued directly by a university and a card issued by a third party on the institution's behalf.

---

## 4. Core namespace `org.iso.23220.edu.1`

Presence: **M** = mandatory, **O** = optional.

### 4.1 Person

| Identifier | CBOR type | Presence | Definition |
|---|---|---|---|
| `family_name` | tstr | M | Family name (as defined in 18013-5) |
| `given_name` | tstr | M | Given name(s) (as defined in 18013-5) |
| `portrait` | bstr | M | Holder's portrait, JPEG or JPEG2000 (as defined in 18013-5) |
| `birth_date` | full-date | O | Date of birth |
| `age_over_NN` | bool | O | Age attestations (as defined in 18013-5); at least `age_over_18` recommended |

### 4.2 Status

| Identifier | CBOR type | Presence | Definition |
|---|---|---|---|
| `holder_category` | tstr | M | Holder category. Values: `"student"`, `"teacher"`, `"staff"` |
| `status_valid_from` | full-date | M | Start of status validity (e.g. start of academic year) |
| `status_valid_until` | full-date | M | End of status validity, independent of the MSO's cryptographic validity |
| `isced_level` | uint | O | Level of study per UNESCO ISCED 2011 (0 to 8) |
| `study_mode` | tstr | O | `"full_time"` or `"part_time"` |
| `programme_name` | tstr | O | Name of the study programme |
| `holder_institution_id` | tstr | O | Student or staff number at the institution |

### 4.3 Institution

| Identifier | CBOR type | Presence | Definition |
|---|---|---|---|
| `institution_name` | tstr | M | Official name of the institution |
| `institution_identifier` | map | M | Institution identifier, see §4.5 |
| `institution_country` | tstr | M | Country of the institution, ISO 3166-1 alpha-2 |

### 4.4 Document

| Identifier | CBOR type | Presence | Definition |
|---|---|---|---|
| `issuing_authority` | tstr | M | Name of the issuer signing the mdoc |
| `issuing_country` | tstr | M | Country of the issuer, ISO 3166-1 alpha-2 |
| `issue_date` | full-date | M | Date of issuance |
| `expiry_date` | full-date | M | Document expiry date |
| `document_number` | tstr | O | Card number assigned by the issuer |

### 4.5 `institution_identifier` structure

```cddl
institution_identifier = {
  "scheme": tstr,   ; identifier registry
  "value": tstr     ; identifier within that registry
}
```

`scheme` values defined by this rulebook:

| Value | Registry | Coverage |
|---|---|---|
| `"ror"` | Research Organization Registry | Global |
| `"schac"` | SCHAC home organization (domain) | Global (eduGAIN federations) |
| `"erasmus"` | Erasmus code | EU / Erasmus+ programme |
| `"national"` | National registry, prefixed with country code (e.g. `"FR:UAI:0751717J"`) | National |
| `"issuer"` | Identifier assigned by the issuer, prefixed with the issuer's reverse domain name | Issuer-specific |

The list of schemes is open: additional values may be defined by extension rulebooks. Relying parties should rely primarily on `institution_name` and `institution_country`, and use `institution_identifier` for matching where the scheme is known to them.

---

## 5. Extensions

### 5.1 Rules

1. An extension namespace uses a **reverse domain name** controlled by its owner, suffixed with a version (e.g. `org.example.cardscheme.1`).
2. An extension **shall not** redefine a core element or alter its semantics.
3. A verifier **shall** ignore namespaces it does not recognise, without rejecting the document.
4. Each extension owner publishes its own rulebook (identifiers, types, presence). Namespace uniqueness is ensured by the reverse domain name; no central registration is required.
5. Sensitive elements (scholarship status, disability, etc.) **shall** be flagged as such in the extension rulebook and never requested by default.

### 5.2 Candidate extensions (examples)

**`org.example.cardscheme.1`**: International card scheme (illustration)

| Identifier | Type | Presence | Definition |
|---|---|---|---|
| `scheme_card_number` | tstr | M | Card number within the scheme |
| `scheme_card_type` | tstr | M | Card product within the scheme (e.g. student, teacher, youth) |
| `scheme_valid_until` | full-date | O | End of scheme licence if distinct from status |

**`eu.europa.ec.esc.1`**: European Student Card

| Identifier | Type | Presence | Definition |
|---|---|---|---|
| `escn` | tstr | M | European Student Card Number |
| `esi` | tstr | M | European Student Identifier |

**National extension (illustration)**: local entitlements

| Identifier | Type | Presence | Definition |
|---|---|---|---|
| `transport_entitlement` | tstr | O | Entitlement to a local transport fare |
| `catering_entitlement` | bool | O | Access to university catering |

---

## 6. Security, trust and revocation

- **Signature:** MSO per ISO/IEC 18013-5, issuer certificate chained to an issuer certificate authority.
- **Trust:** the trust framework under which relying parties accept issuer certificates is out of scope of this document and is determined by the applicable deployment (e.g. EAA trusted lists under eIDAS 2.0 in the EU). The relationship between an issuer and the institutions on whose behalf it issues is likewise governed by that framework.
- **Revocation:** student status changes during the year (dropout, exclusion). Issuers **should** combine short-lived MSOs with a status list (ISO/IEC 18013-5 2nd edition / IETF Token Status List).
- **Holder binding:** device binding mandatory (DeviceKey); portrait available for visual inspection.

---

## 7. Presentation

- **In person:** ISO/IEC 18013-5 (NFC / QR + BLE).
- **Online:** ISO/IEC 18013-7 and OpenID4VP via the W3C Digital Credentials API.

### 7.1 Sample DCQL query: "adult student, no identity disclosed"

```json
{
  "credentials": [
    {
      "id": "edu_card",
      "format": "mso_mdoc",
      "meta": { "doctype_value": "org.iso.23220.edu.1.card" },
      "claims": [
        { "path": ["org.iso.23220.edu.1", "holder_category"] },
        { "path": ["org.iso.23220.edu.1", "status_valid_until"] },
        { "path": ["org.iso.23220.edu.1", "age_over_18"] }
      ]
    }
  ]
}
```

This use case (online discount) discloses neither name, institution nor date of birth.

---

## 8. SD-JWT VC mapping (EUDI profile)

For publication in the EUDI attestation rulebooks catalogue, the same model is expressed as SD-JWT VC:

- `vct`: to be defined (e.g. `urn:iso:23220:edu:1:card`)
- Claims: same identifiers as the core; `institution_identifier` as a JSON object; dates in ISO 8601; `portrait` as a base64 data URL.
- Extensions: top-level JSON objects named after their namespace.

---

## 9. Example (CBOR diagnostic notation, simplified)

```cbor-diag
{
  "org.iso.23220.edu.1": {
    "family_name": "Martin",
    "given_name": "Léa",
    "portrait": h'FFD8...',
    "age_over_18": true,
    "holder_category": "student",
    "status_valid_from": 1004("2026-09-01"),
    "status_valid_until": 1004("2027-08-31"),
    "isced_level": 7,
    "institution_name": "Université Exemple",
    "institution_identifier": { "scheme": "ror", "value": "0xxxxxx00" },
    "institution_country": "FR",
    "issuing_authority": "Example Card Scheme",
    "issuing_country": "FR",
    "issue_date": 1004("2026-09-01"),
    "expiry_date": 1004("2027-09-30")
  },
  "org.example.cardscheme.1": {
    "scheme_card_number": "EX-0000-0000-0000",
    "scheme_card_type": "student"
  }
}
```

---

## 10. Open questions

1. **Naming and placement:** new part of ISO/IEC 23220 or standalone document? Final doctype?
2. **Category scope:** include a "youth" category (youth travel and youth cards) in the core, or leave it to extensions?
