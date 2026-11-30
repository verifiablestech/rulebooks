# Attestation Rulebook for attestations of type `fr.gouv.ants.vtc_vehicle_badge.1` (VTC vehicle badge)

* Authors:
    * Verifiables, as a proposal to the French administration
* Previous authors: none

| Version | Date | Description |
|---|---|---|
| 0.1 | 2026-11-13 | First draft, together with the T3P driver card |
| 0.2 | 2026-11-17 | Restructured on the ARF attestation rulebook template 1.5 and separated from the T3P driver card; `category`, issuer identification and trust anchor metadata; SD-JWT VC encoding with selective disclosure rules; issuance annex |

**Status:** working draft, not submitted. Every identifier is provisional.

**Feedback:** <https://github.com/verifiablestech/rulebooks/issues>

Shared rules: [Conventions](conventions.md). Companion type: [T3P driver card](t3p-driver-card.md).

## Quick decisions

| Question | Decision |
|---|---|
| Who can receive the attestation? | A VTC operator (company or self-employed driver) registered in the VTC register, for a vehicle it operates |
| Who may issue it? | The administration in charge of the VTC register (PuB-EAA), or an attestation provider from the 2D-DOC of the badge (EAA). Either may have issuance operated by a platform ([Conventions §11](conventions.md#11-issuance)) |
| What source proves the attributes? | The VTC register, or the 2D-DOC printed on the badge (type A3) |
| How is the holder authenticated at issuance? | Register: its own authentication of the operator. From a 2D-DOC: a PID presentation, recorded but not matched, since the badge names no person (Annex A) |
| Device-bound? | SHALL |
| Bound to another attestation? | No |
| Maximum validity | End of the operator's registration, or of the badge if earlier |
| Revocable? | Yes, status list |
| Must a relying party also request a PID? | No. A relying party that must know who operates the vehicle asks the register or the T3P driver card |
| Formats | mdoc first, SD-JWT VC second |
| Presentation | Online and in person |

## 1 Introduction

### 1.1 Document scope and purpose

A chauffeur-driven hire service (VTC) in France needs two things checked: the vehicle is registered as a VTC vehicle (the badge, *macaron*, shown on the windscreen), and the driver holds a professional card for passenger transport (*carte professionnelle T3P*). Ride-hailing platforms check both when they onboard a driver and a vehicle, and the police check both on the road.

The two documents have separate holders over time (a vehicle can change drivers), so each has its own attestation type. A platform asks for both in one presentation. This rulebook covers the badge.

### 1.2 Document structure

Chapter 2 defines the attributes and metadata independently of any format. Chapter 3 specifies the mdoc and SD-JWT VC encodings. Chapter 4 covers usage, chapter 5 trust anchors, chapter 6 revocation and chapter 7 compliance. Annex A sets the issuance rules; Annex B lists open questions.

### 1.3 Key words and terminology

As in the [Conventions](conventions.md): RFC 2119 key words, ARF Annex 1 terms.

## 2 Attestation attributes and metadata

### 2.1 Introduction

The holder of this attestation is the VTC operator, not necessarily the person driving. The attestation identifies the operator by its registration number and the vehicle by its registration plate. The legal category depends on the issuer: `urn:etsi:esi:eaa:eu:pub` when the register's administration issues, `eaa:eu:non-qualified` when an attestation provider issues from the 2D-DOC ([Conventions §6](conventions.md#6-common-metadata)).

### 2.2 Mandatory attributes

| Data identifier | Definition | Data type | 2D-DOC | Example value |
|---|---|---|---|---|
| `badge_number` | Badge number, 7 digits with leading zeros | string | AK | `"0012345"` |
| `vtc_operator_number` | Registration number of the VTC operator in the register (EVTC number), 13 characters | string | AJ | `"EVTC075000000"` |
| `vehicle_registration` | Vehicle registration number, field A of the registration certificate | string | A1 | `"AB-123-CD"` |

### 2.3 Optional attributes

| Data identifier | Definition | Data type | 2D-DOC | Example value |
|---|---|---|---|---|
| `vehicle_make` | Field D.1 of the registration certificate | string | A2 | `"TOYOTA"` |
| `vehicle_model` | Field D.3 of the registration certificate | string | A3 | `"COROLLA"` |

### 2.4 Conditional attributes

None.

### 2.5 Mandatory metadata

`issuing_authority`, `issuing_country`, `issue_date`, `expiry_date` and `category`, as defined in [Conventions §6](conventions.md#6-common-metadata), with:

- `issue_date`: the date the badge was issued;
- `expiry_date`: the end of the operator's registration, or of the badge if earlier.

### 2.6 Optional metadata

None. `cryptographically_bound_to` is not used: the holder may be a company.

### 2.7 Conditional metadata

- `issuing_authority_identifier` and `trust_anchor` ([Conventions §6](conventions.md#6-common-metadata));
- the provenance attributes, present when the attestation is issued from a 2D-DOC ([Conventions §7](conventions.md#7-provenance)).

## 3 Attestation encoding

### 3.1 ISO/IEC 18013-5-compliant encoding

Doctype: `fr.gouv.ants.vtc_vehicle_badge.1`. Encoding rules per [Conventions §2](conventions.md#2-data-types-and-encoding-rules).

| Data identifier | Attribute identifier | Encoding format | Namespace |
|---|---|---|---|
| `badge_number`, `vtc_operator_number`, `vehicle_registration`, `vehicle_make`, `vehicle_model` | same | tstr | `fr.gouv.ants.vtc_vehicle_badge.1` |
| `issuing_authority`, `issuing_country`, `issuing_authority_identifier`, `trust_anchor` | same | tstr | `fr.gouv.ants.vtc_vehicle_badge.1` |
| `issue_date`, `expiry_date` | same | full-date | `fr.gouv.ants.vtc_vehicle_badge.1` |
| `category` | `category` | tstr | `org.etsi.01947201.010101` |
| provenance attributes | as in [Conventions §7](conventions.md#7-provenance) | as there | `fr.gouv.ants.2ddoc_source.1` |

Example, issued by an attestation provider from a 2D-DOC (CBOR diagnostic notation, IssuerSignedItem wrappers omitted):

```cbor-diag
{
  "fr.gouv.ants.vtc_vehicle_badge.1": {
    "badge_number": "0012345",
    "vtc_operator_number": "EVTC075000000",
    "vehicle_registration": "AB-123-CD",
    "vehicle_make": "TOYOTA",
    "issuing_authority": "Example Attestation Provider",
    "issuing_country": "FR",
    "trust_anchor": "https://ants.example/eaa-providers",
    "issue_date": 1004("2026-03-02"),
    "expiry_date": 1004("2031-03-01")
  },
  "org.etsi.01947201.010101": {
    "category": "eaa:eu:non-qualified"
  },
  "fr.gouv.ants.2ddoc_source.1": {
    "signer_name": "EXAMPLE SIGNER",
    "document_type": "A3",
    "ca_id": "FR00",
    "certificate_id": "0001",
    "signature_date": 1004("2026-03-02"),
    "verified_at": 0("2026-11-12T09:41:00Z")
  }
}
```

### 3.2 SD-JWT VC-based encoding

`vct`: `urn:fr:gouv:ants:vtc_vehicle_badge:1`. Rules per [Conventions §13](conventions.md#13-sd-jwt-vc-encoding).

| Data identifier | Claim name | JSON type | Disclosable |
|---|---|---|---|
| `badge_number`, `vtc_operator_number`, `vehicle_registration`, `vehicle_make`, `vehicle_model` | same | string | MUST |
| `issue_date`, `expiry_date` | same | string | MUST |
| `issuing_authority`, `issuing_country`, `issuing_authority_identifier`, `trust_anchor` | same | string | MUST |
| provenance | `2ddoc_source` | object | each member MUST |
| `category` | `category` | string | MUST NOT |

Example claim set before selective disclosure is applied:

```json
{
  "iss": "https://issuer.example",
  "iat": 1794476460,
  "exp": 1930175999,
  "vct": "urn:fr:gouv:ants:vtc_vehicle_badge:1",
  "category": "eaa:eu:non-qualified",
  "badge_number": "0012345",
  "vtc_operator_number": "EVTC075000000",
  "vehicle_registration": "AB-123-CD",
  "vehicle_make": "TOYOTA",
  "issuing_authority": "Example Attestation Provider",
  "issuing_country": "FR",
  "issue_date": "2026-03-02",
  "expiry_date": "2031-03-01",
  "2ddoc_source": {
    "signer_name": "EXAMPLE SIGNER",
    "document_type": "A3",
    "ca_id": "FR00",
    "certificate_id": "0001",
    "signature_date": "2026-03-02",
    "verified_at": "2026-11-12T09:41:00Z"
  },
  "status": { "status_list": { "idx": 9, "uri": "https://issuer.example/status/1" } },
  "cnf": { "jwk": { "kty": "EC", "crv": "P-256", "x": "…", "y": "…" } }
}
```

The `signer_name` in the examples is illustrative; who signs the A3 2D-DOC is open question 1.

### 3.3 W3C Verifiable Credentials Data Model-based encoding

Not supported.

## 4 Attestation usage

| Use case | Relying party | Attributes needed |
|---|---|---|
| Vehicle onboarding | Ride-hailing platform | `badge_number`, `vtc_operator_number`, `vehicle_registration`, `expiry_date` |
| Roadside check | Police, gendarmerie, in person | `badge_number`, `vehicle_registration`, `expiry_date` |

A relying party SHALL check that `vehicle_registration` is the vehicle in front of it or on its records. No PID is required (Quick decisions). The attestation SHALL be device-bound. There is no transactional data.

Relying parties SHALL verify the issuer signature against the trust anchor ([Conventions §9](conventions.md#9-trust-anchors)), the device signature, the status and `expiry_date`.

Sample DCQL query for a platform that onboards a driver and a vehicle in one presentation:

```json
{
  "credentials": [
    {
      "id": "driver_card",
      "format": "mso_mdoc",
      "meta": { "doctype_value": "fr.gouv.ants.t3p_driver_card.1" },
      "claims": [
        { "path": ["fr.gouv.ants.t3p_driver_card.1", "card_number"] },
        { "path": ["fr.gouv.ants.t3p_driver_card.1", "expiry_date"] }
      ]
    },
    {
      "id": "vehicle_badge",
      "format": "mso_mdoc",
      "meta": { "doctype_value": "fr.gouv.ants.vtc_vehicle_badge.1" },
      "claims": [
        { "path": ["fr.gouv.ants.vtc_vehicle_badge.1", "badge_number"] },
        { "path": ["fr.gouv.ants.vtc_vehicle_badge.1", "vtc_operator_number"] },
        { "path": ["fr.gouv.ants.vtc_vehicle_badge.1", "vehicle_registration"] },
        { "path": ["fr.gouv.ants.vtc_vehicle_badge.1", "expiry_date"] }
      ]
    }
  ]
}
```

## 5 Trust anchors

As in [Conventions §9](conventions.md#9-trust-anchors). When the register's administration issues, the attestation is a PuB-EAA and `trust_anchor` points at its qualified certificate. When an attestation provider issues, it is an EAA and `trust_anchor` points at the list of providers admitted for this type.

## 6 Revocation

Revocable through a status list ([Conventions §10](conventions.md#10-validity-and-revocation)). The issuer SHALL revoke the attestation when:

- the operator is struck off the register, or the badge is withdrawn, as soon as the issuer learns of it (see open question 2);
- the vehicle is no longer operated by the operator;
- the holder asks for it;
- the attestation was issued with an error;
- for an attestation issued from a 2D-DOC, the 2D-DOC signing certificate is revoked for compromise.

## 7 Compliance

As in [Conventions §14](conventions.md#14-compliance-with-arf-topic-12). The subject of the attributes (Annex V and VII point c) is the operator, identified by `vtc_operator_number`. No legal review has taken place.

## 8 References

| Reference | Document |
|---|---|
| ARF | EUDI Wallet Architecture and Reference Framework, Annex 2 Topics 7, 10 and 12 |
| ARF template | Attestation rulebook template, version 1.5 |
| 2D-DOC | ANTS, 2D-DOC technical specification, version 3.3.7.1 |
| ETSI TS 119 472-1, -2 | Electronic attestations of attributes, general requirements and profiles |
| ISO/IEC 18013-5 | Mobile driving licence application, including the mdoc data model |
| SD-JWT VC | IETF draft-ietf-oauth-sd-jwt-vc |
| HAIP | OpenID4VC High Assurance Interoperability Profile |
| Token Status List | IETF draft-ietf-oauth-status-list |

## Annex A: Issuance

| Issuer | Source | Holder authentication |
|---|---|---|
| Register's administration | The VTC register | Its own authentication of the operator |
| Attestation provider | The 2D-DOC on the badge, checked as in [Conventions §11](conventions.md#11-issuance) | A PID presentation, recorded by the provider. The badge names no person, so nothing can be matched |

Issued from a 2D-DOC, the attestation proves that a valid badge with these values exists. It does not prove that the holder is the operator. A provider that can query the VTC register SHOULD check that `vtc_operator_number` is registered and that the person presenting the PID is the operator or its legal representative.

## Annex B: Open questions

1. **Signer:** which administration signs the A3 2D-DOC?
2. **Strikes-off:** a badge must stop being presentable as soon as the operator is struck off. Could the register publish strikes-off, so that every issuer revokes the attestations it issued?
3. **Holder check:** could the register offer issuers a check that a given person is the operator or its legal representative, so that an attestation issued from the 2D-DOC proves who holds it?
