# Attestation Rulebook for attestations of type `fr.gouv.ants.t3p_driver_card.1` (T3P driver card)

* Authors:
    * Verifiables, as a proposal to the French administration
* Previous authors: none

| Version | Date | Description |
|---|---|---|
| 0.1 | 2026-11-13 | First draft, together with the VTC vehicle badge |
| 0.2 | 2026-11-17 | Restructured on the ARF attestation rulebook template 1.5 and separated from the VTC vehicle badge; `category`, issuer identification and trust anchor metadata; SD-JWT VC encoding with selective disclosure rules; issuance annex |

**Status:** working draft, not submitted. Every identifier is provisional.

**Feedback:** <https://github.com/verifiablestech/rulebooks/issues>

Shared rules: [Conventions](conventions.md). Companion type: [VTC vehicle badge](vtc-vehicle-badge.md).

## Quick decisions

| Question | Decision |
|---|---|
| Who can receive the attestation? | A holder of a professional card for passenger transport (VTC, taxi or two-wheel taxi) |
| Who may issue it? | The authority that issues the card (PuB-EAA), or an attestation provider from the 2D-DOC of the card (EAA). Either may have issuance operated by a platform ([Conventions §11](conventions.md#11-issuance)) |
| What source proves the attributes? | The card authority's records, or the 2D-DOC printed on the card (type A5) |
| How is the holder authenticated at issuance? | Card authority: its own authentication. From a 2D-DOC: a PID presentation, recorded but not matched, since the A5 2D-DOC names no person (Annex A) |
| Device-bound? | SHALL |
| Bound to another attestation? | MAY, to the PID, when the issuer holds the names |
| Maximum validity | End of validity of the card |
| Revocable? | Yes, status list |
| Must a relying party also request a PID? | Yes when the attestation carries no portrait and the relying party must know who drives |
| Formats | mdoc first, SD-JWT VC second |
| Presentation | Online and in person |

## 1 Introduction

### 1.1 Document scope and purpose

A driver carrying passengers for hire in France needs a professional card (*carte professionnelle T3P*: VTC, taxi or two-wheel taxi). Ride-hailing platforms check it when they onboard a driver, and the police check it on the road, together with the [VTC vehicle badge](vtc-vehicle-badge.md) for the vehicle.

### 1.2 Document structure

Chapter 2 defines the attributes and metadata independently of any format. Chapter 3 specifies the mdoc and SD-JWT VC encodings. Chapter 4 covers usage, chapter 5 trust anchors, chapter 6 revocation and chapter 7 compliance. Annex A sets the issuance rules; Annex B lists open questions.

### 1.3 Key words and terminology

As in the [Conventions](conventions.md): RFC 2119 key words, ARF Annex 1 terms.

## 2 Attestation attributes and metadata

### 2.1 Introduction

The 2D-DOC of the card carries only the card number. An attestation issued from it tells a relying party that a valid card with this number exists, not who holds it. The card authority holds the holder's names and photo and SHOULD include them, which makes the attestation a professional card the police can check in person by comparing the portrait with the driver. The attributes that the 2D-DOC does not carry are therefore conditional on the issuer holding them.

The legal category depends on the issuer: `urn:etsi:esi:eaa:eu:pub` when the card authority issues, `eaa:eu:non-qualified` when an attestation provider issues from the 2D-DOC ([Conventions §6](conventions.md#6-common-metadata)).

### 2.2 Mandatory attributes

| Data identifier | Definition | Data type | 2D-DOC | Example value |
|---|---|---|---|---|
| `card_number` | Card number, 11 characters | string | AL | `"00000000000"` |

### 2.3 Optional attributes

None.

### 2.4 Conditional attributes

| Data identifier | Definition | Data type | Condition | Example value |
|---|---|---|---|---|
| `profession` | `"vtc"`, `"taxi"` or `"vmdtr"` (two-wheel taxi) | code | SHALL be present when the issuer holds it | `"vtc"` |
| `family_name` | As defined in ISO/IEC 18013-5 | string | SHALL be present when the issuer holds it | `"MARTIN"` |
| `given_name` | As defined in ISO/IEC 18013-5 | string | SHALL be present when the issuer holds it | `"LEA"` |
| `birth_date` | As defined in ISO/IEC 18013-5 | date | SHOULD be present when the issuer holds it | `1994-03-12` |
| `portrait` | As defined in ISO/IEC 18013-5, the photo of the card | binary (JPEG) | SHOULD be present when the issuer holds it | |

None of these is in the A5 2D-DOC today (open question 1).

### 2.5 Mandatory metadata

`issuing_authority`, `issuing_country`, `issue_date`, `expiry_date` and `category`, as defined in [Conventions §6](conventions.md#6-common-metadata), with:

- `issue_date`: the date of the card;
- `expiry_date`: the end of validity of the card.

### 2.6 Optional metadata

`cryptographically_bound_to` ([Conventions §8](conventions.md#8-holder-binding-arb_27-arb_28-arb_34)), only when the attestation carries the holder's names.

### 2.7 Conditional metadata

- `issuing_authority_identifier` and `trust_anchor` ([Conventions §6](conventions.md#6-common-metadata));
- the provenance attributes, present when the attestation is issued from a 2D-DOC ([Conventions §7](conventions.md#7-provenance)).

## 3 Attestation encoding

### 3.1 ISO/IEC 18013-5-compliant encoding

Doctype: `fr.gouv.ants.t3p_driver_card.1`. Encoding rules per [Conventions §2](conventions.md#2-data-types-and-encoding-rules).

| Data identifier | Attribute identifier | Encoding format | Namespace |
|---|---|---|---|
| `card_number`, `profession`, `family_name`, `given_name` | same | tstr | `fr.gouv.ants.t3p_driver_card.1` |
| `birth_date` | `birth_date` | full-date | `fr.gouv.ants.t3p_driver_card.1` |
| `portrait` | `portrait` | bstr | `fr.gouv.ants.t3p_driver_card.1` |
| `issuing_authority`, `issuing_country`, `issuing_authority_identifier`, `trust_anchor`, `cryptographically_bound_to` | same | tstr | `fr.gouv.ants.t3p_driver_card.1` |
| `issue_date`, `expiry_date` | same | full-date | `fr.gouv.ants.t3p_driver_card.1` |
| `category` | `category` | tstr | `org.etsi.01947201.010101` |
| provenance attributes | as in [Conventions §7](conventions.md#7-provenance) | as there | `fr.gouv.ants.2ddoc_source.1` |

Example, issued by the card authority from its records (CBOR diagnostic notation, IssuerSignedItem wrappers omitted):

```cbor-diag
{
  "fr.gouv.ants.t3p_driver_card.1": {
    "card_number": "00000000000",
    "profession": "vtc",
    "family_name": "MARTIN",
    "given_name": "LEA",
    "birth_date": 1004("1994-03-12"),
    "portrait": h'FFD8FFE0...',
    "issuing_authority": "Example Card Authority",
    "issuing_country": "FR",
    "issuing_authority_identifier": "FR:SIREN:000000000",
    "trust_anchor": "https://card-authority.example/qc.cer",
    "issue_date": 1004("2025-06-02"),
    "expiry_date": 1004("2030-06-01")
  },
  "org.etsi.01947201.010101": {
    "category": "urn:etsi:esi:eaa:eu:pub"
  }
}
```

### 3.2 SD-JWT VC-based encoding

`vct`: `urn:fr:gouv:ants:t3p_driver_card:1`. Rules per [Conventions §13](conventions.md#13-sd-jwt-vc-encoding).

| Data identifier | Claim name | JSON type | Disclosable |
|---|---|---|---|
| `card_number`, `profession` | same | string | MUST |
| `family_name`, `given_name` | same (IANA) | string | MUST |
| `birth_date` | `birthdate` (IANA) | string | MUST |
| `portrait` | `portrait` | string, base64url of the JPEG | MUST |
| `issue_date`, `expiry_date` | same | string | MUST |
| `issuing_authority`, `issuing_country`, `issuing_authority_identifier`, `trust_anchor`, `cryptographically_bound_to` | same | string | MUST |
| provenance | `2ddoc_source` | object | each member MUST |
| `category` | `category` | string | MUST NOT |

Example claim set before selective disclosure is applied:

```json
{
  "iss": "https://card-authority.example",
  "iat": 1794476460,
  "exp": 1906588799,
  "vct": "urn:fr:gouv:ants:t3p_driver_card:1",
  "category": "urn:etsi:esi:eaa:eu:pub",
  "card_number": "00000000000",
  "profession": "vtc",
  "family_name": "MARTIN",
  "given_name": "LEA",
  "birthdate": "1994-03-12",
  "portrait": "_9j_4AAQ…",
  "issuing_authority": "Example Card Authority",
  "issuing_country": "FR",
  "issuing_authority_identifier": "FR:SIREN:000000000",
  "trust_anchor": "https://card-authority.example/qc.cer",
  "issue_date": "2025-06-02",
  "expiry_date": "2030-06-01",
  "status": { "status_list": { "idx": 31, "uri": "https://card-authority.example/status/1" } },
  "cnf": { "jwk": { "kty": "EC", "crv": "P-256", "x": "…", "y": "…" } }
}
```

### 3.3 W3C Verifiable Credentials Data Model-based encoding

Not supported.

## 4 Attestation usage

| Use case | Relying party | Attributes needed | PID |
|---|---|---|---|
| Driver onboarding | Ride-hailing platform | `card_number`, `profession`, `expiry_date`, names when present | Yes, unless the attestation carries names bound to the PID |
| Roadside check | Police, gendarmerie, in person | `card_number`, `portrait`, `expiry_date` | No when `portrait` is present |

A relying party that needs to know who drives SHALL either use the `portrait`, or request a PID in the same presentation and compare names, or rely on `cryptographically_bound_to` ([Conventions §8](conventions.md#8-holder-binding-arb_27-arb_28-arb_34)). An attestation issued from the A5 2D-DOC alone carries no names: a relying party can then check only that the card exists and is valid. The attestation SHALL be device-bound. There is no transactional data.

Relying parties SHALL verify the issuer signature against the trust anchor ([Conventions §9](conventions.md#9-trust-anchors)), the device signature, the status and `expiry_date`.

The DCQL query for onboarding a driver and a vehicle together is in the [VTC vehicle badge](vtc-vehicle-badge.md#4-attestation-usage) rulebook.

## 5 Trust anchors

As in [Conventions §9](conventions.md#9-trust-anchors). When the card authority issues, the attestation is a PuB-EAA and `trust_anchor` points at its qualified certificate. When an attestation provider issues, it is an EAA and `trust_anchor` points at the list of providers admitted for this type.

## 6 Revocation

Revocable through a status list ([Conventions §10](conventions.md#10-validity-and-revocation)). The issuer SHALL revoke the attestation when:

- the card is withdrawn or suspended, as soon as the issuer learns of it;
- the holder asks for it;
- the attestation was issued with an error;
- for an attestation issued from a 2D-DOC, the 2D-DOC signing certificate is revoked for compromise.

## 7 Compliance

As in [Conventions §14](conventions.md#14-compliance-with-arf-topic-12). The subject of the attributes (Annex V and VII point c) is the card holder, identified by the names and portrait when present and otherwise only by `card_number`. No legal review has taken place.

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
| Card authority | Its records | Its own authentication of the card holder |
| Attestation provider | The 2D-DOC on the card, checked as in [Conventions §11](conventions.md#11-issuance) | A PID presentation, recorded by the provider. The A5 2D-DOC names no person, so nothing can be matched |

Issued from the A5 2D-DOC as it stands, the attestation proves that a valid card with this number exists. It does not prove who holds it, and SHALL NOT carry names taken from the PID as if they came from the card.

## Annex B: Open questions

1. **Holder in the 2D-DOC:** we propose that the A5 2D-DOC also carry the holder's family name, given names and birth date (data identifiers 62, 60 and 69 already exist), so that an attestation issued from it can be matched with a PID at issuance. It is the one change to a 2D-DOC type these rulebooks ask for.
2. **Signer:** which administration signs the A5 2D-DOC?
3. **Link with the badge:** should the card carry the operator's EVTC number when the driver is self-employed, so that a relying party can match the card and the badge without asking for a third document?
