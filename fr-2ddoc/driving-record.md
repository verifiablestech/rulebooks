# Attestation Rulebook for attestations of type `fr.gouv.ants.driving_record.1` (driving licence record)

* Authors:
    * Verifiables, as a proposal to the French administration
* Previous authors: none

| Version | Date | Description |
|---|---|---|
| 0.1 | 2026-11-13 | First draft |
| 0.2 | 2026-11-17 | Restructured on the ARF attestation rulebook template 1.5; `category`, issuer identification and trust anchor metadata; SD-JWT VC encoding with selective disclosure rules; issuance annex |

**Status:** working draft, not submitted. Every identifier is provisional.

**Feedback:** <https://github.com/verifiablestech/rulebooks/issues>

Shared rules: [Conventions](conventions.md).

## Quick decisions

| Question | Decision |
|---|---|
| Who can receive the attestation? | A person with a file in the national driving licence system (SNPC) |
| Who may issue it? | The Ministry of the Interior through ANTS (PuB-EAA), or an attestation provider from the ANTS 2D-DOC (EAA). Either may have issuance operated by a platform ([Conventions §11](conventions.md#11-issuance)) |
| What source proves the attributes? | SNPC, or the 2D-DOC on a relevé d'information (type AB) |
| How is the holder authenticated at issuance? | ANTS: its own authentication. From a 2D-DOC: a PID presentation whose names and birth date match |
| Device-bound? | SHALL |
| Bound to another attestation? | MAY, to the PID |
| Maximum validity | 3 months after the record |
| Revocable? | Yes, status list |
| Must a relying party also request a PID? | No: the record carries names and birth date. A relying party that must see the person compares them with a PID or the mDL |
| Formats | mdoc first, SD-JWT VC second |
| Presentation | Online and in person |

## 1 Introduction

### 1.1 Document scope and purpose

The driving licence record states, at a given time, the state of a person's licence in the national driving licence system (SNPC): whether it is valid, the remaining points and the categories held. Employers of drivers, ride-hailing and delivery platforms, car rental companies and insurers ask for it, because a licence document alone does not show a suspension or a lost balance of points.

This attestation complements the mobile driving licence (ISO/IEC 18013-5 doctype `org.iso.18013.5.1.mDL`), which proves the licence itself. It does not repeat the driving privileges with their dates; it carries the state of the record at `record_timestamp`.

### 1.2 Document structure

Chapter 2 defines the attributes and metadata independently of any format. Chapter 3 specifies the mdoc and SD-JWT VC encodings. Chapter 4 covers usage, chapter 5 trust anchors, chapter 6 revocation and chapter 7 compliance. Annex A sets the issuance rules; Annex B lists open questions.

### 1.3 Key words and terminology

As in the [Conventions](conventions.md): RFC 2119 key words, ARF Annex 1 terms.

## 2 Attestation attributes and metadata

### 2.1 Introduction

The holder is the person named, so the attestation uses the ISO attributes for names and birth directly. The legal category depends on the issuer: `urn:etsi:esi:eaa:eu:pub` when ANTS issues, `eaa:eu:non-qualified` when an attestation provider issues from the 2D-DOC ([Conventions §6](conventions.md#6-common-metadata)).

The column 2D-DOC gives the data identifier the value comes from when the attestation is issued from a 2D-DOC.

### 2.2 Mandatory attributes

| Data identifier | Definition | Data type | 2D-DOC | Example value |
|---|---|---|---|---|
| `family_name` | As defined in ISO/IEC 18013-5 | string | 6G | `"MARTIN"` |
| `given_name` | As defined in ISO/IEC 18013-5; given names separated by spaces | string | 60 | `"LEA MARIE"` |
| `birth_date` | As defined in ISO/IEC 18013-5 | date | 69 | `1994-03-12` |
| `birth_place` | As defined in ISO/IEC 18013-5 | string | 6A | `"LYON"` |
| `record_type` | `"RII"` full statement, `"RIR"` restricted statement, `"ADC"` secure attestation of driving rights, `"RRP"` statement of points restored, `"APC"` licence attestation | code | E4 | `"RII"` |
| `record_timestamp` | Time of the SNPC data the record reflects | date-time | E8 | `2026-11-12T08:30:00Z` |
| `file_number` | Driver's file number | string | AC | `"0000000000000"` |
| `licence_status` | Licence status code from the ANTS value set of field E5 (for example 50 valid, 47 suspended, 02 administrative cancellation) | code (integer) | E5 | `50` |

### 2.3 Optional attributes

| Data identifier | Definition | Data type | 2D-DOC | Example value |
|---|---|---|---|---|
| `points_balance` | Remaining points; the 2D-DOC field allows 0 to 35, a full licence has 12 | integer | AG | `12` |
| `categories` | Licence categories held, as in ISO/IEC 18013-5 `vehicle_category_code` | list of strings | E6 | `["AM", "B"]` |

### 2.4 Conditional attributes

| Data identifier | Definition | Data type | Condition | 2D-DOC | Example value |
|---|---|---|---|---|---|
| `requester_siren` | SIREN of the company the restricted statement was issued for (employer) | string | SHALL be present when `record_type` is `"RIR"`, absent otherwise | E7 | `"000000000"` |

### 2.5 Mandatory metadata

`issuing_authority`, `issuing_country`, `issue_date`, `expiry_date` and `category`, as defined in [Conventions §6](conventions.md#6-common-metadata), with:

- `issue_date`: the date of the record;
- `expiry_date`: `issue_date` + 3 months. The record reflects a state that changes, so the attestation is short-lived.

### 2.6 Optional metadata

`cryptographically_bound_to` ([Conventions §8](conventions.md#8-holder-binding-arb_27-arb_28-arb_34)).

### 2.7 Conditional metadata

- `issuing_authority_identifier` and `trust_anchor` ([Conventions §6](conventions.md#6-common-metadata));
- the provenance attributes, present when the attestation is issued from a 2D-DOC ([Conventions §7](conventions.md#7-provenance)).

## 3 Attestation encoding

### 3.1 ISO/IEC 18013-5-compliant encoding

Doctype: `fr.gouv.ants.driving_record.1`. Encoding rules per [Conventions §2](conventions.md#2-data-types-and-encoding-rules).

| Data identifier | Attribute identifier | Encoding format | Namespace |
|---|---|---|---|
| `family_name`, `given_name`, `birth_place` | same | tstr | `fr.gouv.ants.driving_record.1` |
| `birth_date` | `birth_date` | full-date | `fr.gouv.ants.driving_record.1` |
| `record_type`, `file_number`, `requester_siren` | same | tstr | `fr.gouv.ants.driving_record.1` |
| `record_timestamp` | `record_timestamp` | tdate | `fr.gouv.ants.driving_record.1` |
| `licence_status` | `licence_status` | uint | `fr.gouv.ants.driving_record.1` |
| `points_balance` | `points_balance` | uint | `fr.gouv.ants.driving_record.1` |
| `categories` | `categories` | array of tstr | `fr.gouv.ants.driving_record.1` |
| `issuing_authority`, `issuing_country`, `issuing_authority_identifier`, `trust_anchor`, `cryptographically_bound_to` | same | tstr | `fr.gouv.ants.driving_record.1` |
| `issue_date`, `expiry_date` | same | full-date | `fr.gouv.ants.driving_record.1` |
| `category` | `category` | tstr | `org.etsi.01947201.010101` |
| provenance attributes | as in [Conventions §7](conventions.md#7-provenance) | as there | `fr.gouv.ants.2ddoc_source.1` |

Example, issued by an attestation provider from a 2D-DOC (CBOR diagnostic notation, IssuerSignedItem wrappers omitted):

```cbor-diag
{
  "fr.gouv.ants.driving_record.1": {
    "family_name": "MARTIN",
    "given_name": "LEA MARIE",
    "birth_date": 1004("1994-03-12"),
    "birth_place": "LYON",
    "record_type": "RII",
    "record_timestamp": 0("2026-11-12T08:30:00Z"),
    "file_number": "0000000000000",
    "licence_status": 50,
    "points_balance": 12,
    "categories": ["AM", "B"],
    "issuing_authority": "Example Attestation Provider",
    "issuing_country": "FR",
    "trust_anchor": "https://ants.example/eaa-providers",
    "issue_date": 1004("2026-11-12"),
    "expiry_date": 1004("2027-02-12")
  },
  "org.etsi.01947201.010101": {
    "category": "eaa:eu:non-qualified"
  },
  "fr.gouv.ants.2ddoc_source.1": {
    "signer_name": "ANTS",
    "document_type": "AB",
    "ca_id": "FR00",
    "certificate_id": "0001",
    "signature_date": 1004("2026-11-12"),
    "verified_at": 0("2026-11-12T09:41:00Z")
  }
}
```

### 3.2 SD-JWT VC-based encoding

`vct`: `urn:fr:gouv:ants:driving_record:1`. Rules per [Conventions §13](conventions.md#13-sd-jwt-vc-encoding).

| Data identifier | Claim name | JSON type | Disclosable |
|---|---|---|---|
| `family_name`, `given_name` | same (IANA) | string | MUST |
| `birth_date` | `birthdate` (IANA) | string | MUST |
| `birth_place`, `record_type`, `file_number`, `requester_siren` | same | string | MUST |
| `record_timestamp` | `record_timestamp` | string | MUST |
| `licence_status`, `points_balance` | same | number | MUST |
| `categories` | `categories` | array, disclosed as a whole | MUST (entries MUST NOT) |
| `issue_date`, `expiry_date` | same | string | MUST |
| `issuing_authority`, `issuing_country`, `issuing_authority_identifier`, `trust_anchor`, `cryptographically_bound_to` | same | string | MUST |
| provenance | `2ddoc_source` | object | each member MUST |
| `category` | `category` | string | MUST NOT |

Example claim set before selective disclosure is applied:

```json
{
  "iss": "https://issuer.example",
  "iat": 1794476460,
  "exp": 1802476799,
  "vct": "urn:fr:gouv:ants:driving_record:1",
  "category": "eaa:eu:non-qualified",
  "family_name": "MARTIN",
  "given_name": "LEA MARIE",
  "birthdate": "1994-03-12",
  "birth_place": "LYON",
  "record_type": "RII",
  "record_timestamp": "2026-11-12T08:30:00Z",
  "file_number": "0000000000000",
  "licence_status": 50,
  "points_balance": 12,
  "categories": ["AM", "B"],
  "issuing_authority": "Example Attestation Provider",
  "issuing_country": "FR",
  "issue_date": "2026-11-12",
  "expiry_date": "2027-02-12",
  "2ddoc_source": {
    "signer_name": "ANTS",
    "document_type": "AB",
    "ca_id": "FR00",
    "certificate_id": "0001",
    "signature_date": "2026-11-12",
    "verified_at": "2026-11-12T09:41:00Z"
  },
  "status": { "status_list": { "idx": 87, "uri": "https://issuer.example/status/1" } },
  "cnf": { "jwk": { "kty": "EC", "crv": "P-256", "x": "…", "y": "…" } }
}
```

### 3.3 W3C Verifiable Credentials Data Model-based encoding

Not supported.

## 4 Attestation usage

| Use case | Relying party | Attributes needed |
|---|---|---|
| Driver onboarding | Ride-hailing or delivery platform | names, `birth_date`, `licence_status`, `points_balance`, `categories`, `record_timestamp` |
| Employment of a driver | Employer | `record_type` (`"RIR"`), `requester_siren`, `licence_status`, `categories` |
| Rental or insurance | Rental company, insurer | names, `birth_date`, `licence_status`, `record_timestamp` |

- **Status value set.** E5 has about thirty codes mixing the licence's origin (French, exchanged, European) and its state. A relying party SHALL interpret `licence_status` with the ANTS value set. Annex B, question 2, proposes a boolean.
- **Restricted statement.** For an `"RIR"`, a relying party other than the company named in `requester_siren` SHOULD NOT rely on the attestation.
- **Freshness.** A relying party SHOULD decide how old a `record_timestamp` it accepts; the 3-month expiry is a ceiling.
- **PID.** Not required: the attestation carries names and birth date. The attestation SHALL be device-bound and MAY be cryptographically bound to the PID ([Conventions §8](conventions.md#8-holder-binding-arb_27-arb_28-arb_34)). There is no transactional data.

Relying parties SHALL verify the issuer signature against the trust anchor ([Conventions §9](conventions.md#9-trust-anchors)), the device signature, the status and `expiry_date`.

Sample DCQL query for driver onboarding:

```json
{
  "credentials": [
    {
      "id": "driving_record",
      "format": "mso_mdoc",
      "meta": { "doctype_value": "fr.gouv.ants.driving_record.1" },
      "claims": [
        { "path": ["fr.gouv.ants.driving_record.1", "family_name"] },
        { "path": ["fr.gouv.ants.driving_record.1", "given_name"] },
        { "path": ["fr.gouv.ants.driving_record.1", "birth_date"] },
        { "path": ["fr.gouv.ants.driving_record.1", "licence_status"] },
        { "path": ["fr.gouv.ants.driving_record.1", "points_balance"] },
        { "path": ["fr.gouv.ants.driving_record.1", "categories"] },
        { "path": ["fr.gouv.ants.driving_record.1", "record_timestamp"] }
      ]
    }
  ]
}
```

## 5 Trust anchors

As in [Conventions §9](conventions.md#9-trust-anchors). When ANTS issues, the attestation is a PuB-EAA and `trust_anchor` points at the ANTS qualified certificate. When an attestation provider issues, it is an EAA and `trust_anchor` points at the list of providers admitted for this type.

## 6 Revocation

Revocable through a status list ([Conventions §10](conventions.md#10-validity-and-revocation)). The issuer SHALL revoke the attestation when:

- the issuer learns that the licence status changed (suspension, cancellation, invalidation for lack of points), where it has access to SNPC;
- the holder asks for it;
- the attestation was issued with an error;
- for an attestation issued from a 2D-DOC, the 2D-DOC signing certificate is revoked for compromise.

An attestation provider issuing from a 2D-DOC has no access to SNPC and cannot learn of a change. This is why the expiry is short and why a relying party checks `record_timestamp`.

## 7 Compliance

As in [Conventions §14](conventions.md#14-compliance-with-arf-topic-12). The legal category follows the issuer (2.1). No legal review has taken place.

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
| ANTS | SNPC | Its own authentication of the driver |
| Attestation provider | The 2D-DOC on the relevé d'information, checked as in [Conventions §11](conventions.md#11-issuance) | A PID presentation; `family_name`, `given_name` and `birth_date` SHALL match the PID, ignoring accents, case and hyphens |

Field `60` separates given names with `/`; an attestation issued from the 2D-DOC replaces each `/` with a space.

## Annex B: Open questions

1. **Relation to the mDL:** a separate type (this proposal) or a French extension namespace in the mDL (`fr.gouv.ants.mdl.1` with `points_balance` and `licence_status`)? The extension avoids a second attestation; the separate type keeps a frequently refreshed record apart from a licence valid for fifteen years.
2. **Computed boolean:** add `driving_allowed`, computed by the issuer from the status, so that relying parties do not interpret the E5 codes themselves?
3. **Points:** is `points_balance` data a relying party should obtain only with a stated purpose, and should wallets warn about it?
