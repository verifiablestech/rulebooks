# Attestation Rulebook for attestations of type `fr.gouv.ants.proof_of_address.1` (proof of address)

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
| Who can receive the attestation? | A person named on a proof of address or a bill as the beneficiary of the service, or as a co-beneficiary |
| Who may issue it? | The organisation that signs the 2D-DOC (energy, water or telecom supplier, insurer, landlord), or an attestation provider from the 2D-DOC of any signer in the ANTS trust list. Either may have issuance operated by a platform ([Conventions §11](conventions.md#11-issuance)) |
| What source proves the attributes? | The supplier's records, or the 2D-DOC printed on the document (types 00 and 01) |
| How is the holder authenticated at issuance? | Supplier: its own customer authentication. From a 2D-DOC: a PID presentation whose names match a person named on the document |
| Device-bound? | SHALL |
| Bound to another attestation? | MAY, to the PID |
| Maximum validity | 3 months after the date of the document |
| Revocable? | Yes, status list |
| Must a relying party also request a PID? | Yes: the document carries no birth date, so the relying party matches the names against a PID |
| Formats | mdoc first, SD-JWT VC second |
| Presentation | Online and in person |

## 1 Introduction

### 1.1 Document scope and purpose

A proof of address dated less than three months is required to open a bank or gaming account (anti-money-laundering checks), for a residence permit or a vehicle registration, and by many landlords. In France it is usually a utility bill, and 2D-DOC types 00 and 01 make some of them verifiable.

An invoice (type 01) is used here as a proof of address only. Its invoice-specific fields (amount, invoice recipient when distinct, co-recipients) are deliberately not carried: a relying party that needs an amount needs another type, and mixing them here would make every proof of address disclose consumption data.

### 1.2 Document structure

Chapter 2 defines the attributes and metadata independently of any format. Chapter 3 specifies the mdoc and SD-JWT VC encodings. Chapter 4 covers usage, chapter 5 trust anchors, chapter 6 revocation and chapter 7 compliance. Annex A sets the issuance rules; Annex B lists open questions.

### 1.3 Key words and terminology

As in the [Conventions](conventions.md): RFC 2119 key words, ARF Annex 1 terms.

## 2 Attestation attributes and metadata

### 2.1 Introduction

Persons are `person_name` structures and the address a `postal_address` ([Conventions §4 and §5](conventions.md#4-names)). The issuers of this type are private organisations, so the legal category is `eaa:eu:non-qualified` ([Conventions §6](conventions.md#6-common-metadata)), unless a qualified trust service provider issues it as a QEAA.

The column 2D-DOC gives the data identifier the value comes from when the attestation is issued from a 2D-DOC.

### 2.2 Mandatory attributes

| Data identifier | Definition | Data type | 2D-DOC | Example value |
|---|---|---|---|---|
| `resident` | The person the service is provided to at the address (bénéficiaire de la prestation) | `person_name` | 10, or 11 to 13 | see 3.1 |
| `address` | The address where the service is provided | `postal_address` | 20 to 26 | see 3.1 |

### 2.3 Optional attributes

| Data identifier | Definition | Data type | 2D-DOC | Example value |
|---|---|---|---|---|
| `other_residents` | Co-beneficiaries named on the document | array of `person_name` | 1I to 1L | `[{ "full_name": "MARTIN HUGO" }]` |
| `other_residents_present` | True when the document says there are co-beneficiaries it does not name | boolean | 1G | `true` |
| `customer_number` | Customer number at the supplier | string | 19 | `"0123456789"` |
| `contract_start_date` | Date the contract took effect, which shows how long the person has lived there | date | 1C | `2023-09-01` |

### 2.4 Conditional attributes

None.

### 2.5 Mandatory metadata

`issuing_authority`, `issuing_country`, `issue_date`, `expiry_date` and `category`, as defined in [Conventions §6](conventions.md#6-common-metadata), with:

- `issuing_authority`: the issuer. When it is not the supplier, the supplier that signed the document is `signer_name` in the provenance;
- `issue_date`: the date of the document (bill or statement), the date relying parties apply their three-month rule to;
- `expiry_date`: `issue_date` + 3 months.

### 2.6 Optional metadata

`cryptographically_bound_to` ([Conventions §8](conventions.md#8-holder-binding-arb_27-arb_28-arb_34)).

### 2.7 Conditional metadata

- `issuing_authority_identifier` and `trust_anchor` ([Conventions §6](conventions.md#6-common-metadata));
- the provenance attributes, present when the attestation is issued from a 2D-DOC ([Conventions §7](conventions.md#7-provenance)).

## 3 Attestation encoding

### 3.1 ISO/IEC 18013-5-compliant encoding

Doctype: `fr.gouv.ants.proof_of_address.1`. Encoding rules per [Conventions §2](conventions.md#2-data-types-and-encoding-rules).

| Data identifier | Attribute identifier | Encoding format | Namespace |
|---|---|---|---|
| `resident` | `resident` | `person_name` | `fr.gouv.ants.proof_of_address.1` |
| `address` | `address` | `postal_address` | `fr.gouv.ants.proof_of_address.1` |
| `other_residents` | `other_residents` | array of `person_name` | `fr.gouv.ants.proof_of_address.1` |
| `other_residents_present` | `other_residents_present` | bool | `fr.gouv.ants.proof_of_address.1` |
| `customer_number` | `customer_number` | tstr | `fr.gouv.ants.proof_of_address.1` |
| `contract_start_date` | `contract_start_date` | full-date | `fr.gouv.ants.proof_of_address.1` |
| `issuing_authority`, `issuing_country`, `issuing_authority_identifier`, `trust_anchor`, `cryptographically_bound_to` | same | tstr | `fr.gouv.ants.proof_of_address.1` |
| `issue_date`, `expiry_date` | same | full-date | `fr.gouv.ants.proof_of_address.1` |
| `category` | `category` | tstr | `org.etsi.01947201.010101` |
| provenance attributes | as in [Conventions §7](conventions.md#7-provenance) | as there | `fr.gouv.ants.2ddoc_source.1` |

Example, issued by an attestation provider from a type 01 2D-DOC (CBOR diagnostic notation, IssuerSignedItem wrappers omitted):

```cbor-diag
{
  "fr.gouv.ants.proof_of_address.1": {
    "resident": { "title": "MME", "family_name": "MARTIN", "given_name": "LEA" },
    "address": {
      "line3": "RESIDENCE LES TILLEULS",
      "line4": "12 RUE DES LILAS",
      "postal_code": "69003",
      "locality": "LYON",
      "country": "FR"
    },
    "contract_start_date": 1004("2023-09-01"),
    "issuing_authority": "Example Attestation Provider",
    "issuing_country": "FR",
    "trust_anchor": "https://ants.example/eaa-providers",
    "issue_date": 1004("2026-10-15"),
    "expiry_date": 1004("2027-01-15")
  },
  "org.etsi.01947201.010101": {
    "category": "eaa:eu:non-qualified"
  },
  "fr.gouv.ants.2ddoc_source.1": {
    "signer_name": "EXEMPLE ENERGIE",
    "document_type": "01",
    "ca_id": "FR00",
    "certificate_id": "0001",
    "signature_date": 1004("2026-10-15"),
    "verified_at": 0("2026-11-12T09:41:00Z")
  }
}
```

### 3.2 SD-JWT VC-based encoding

`vct`: `urn:fr:gouv:ants:proof_of_address:1`. Rules per [Conventions §13](conventions.md#13-sd-jwt-vc-encoding).

| Data identifier | Claim name | JSON type | Disclosable |
|---|---|---|---|
| `resident` | `resident` | object | MUST (members MUST NOT) |
| `address` | `address` | object | MUST (members MUST NOT) |
| `other_residents` | `other_residents` | array of objects, disclosed as a whole | MUST (entries and members MUST NOT) |
| `other_residents_present` | `other_residents_present` | boolean | MUST |
| `customer_number`, `contract_start_date`, `issue_date`, `expiry_date` | same | string | MUST |
| `issuing_authority`, `issuing_country`, `issuing_authority_identifier`, `trust_anchor`, `cryptographically_bound_to` | same | string | MUST |
| provenance | `2ddoc_source` | object | each member MUST |
| `category` | `category` | string | MUST NOT |

Example claim set before selective disclosure is applied:

```json
{
  "iss": "https://issuer.example",
  "iat": 1794476460,
  "exp": 1800057599,
  "vct": "urn:fr:gouv:ants:proof_of_address:1",
  "category": "eaa:eu:non-qualified",
  "resident": { "title": "MME", "family_name": "MARTIN", "given_name": "LEA" },
  "address": {
    "line3": "RESIDENCE LES TILLEULS",
    "line4": "12 RUE DES LILAS",
    "postal_code": "69003",
    "locality": "LYON",
    "country": "FR"
  },
  "contract_start_date": "2023-09-01",
  "issuing_authority": "Example Attestation Provider",
  "issuing_country": "FR",
  "issue_date": "2026-10-15",
  "expiry_date": "2027-01-15",
  "2ddoc_source": {
    "signer_name": "EXEMPLE ENERGIE",
    "document_type": "01",
    "ca_id": "FR00",
    "certificate_id": "0001",
    "signature_date": "2026-10-15",
    "verified_at": "2026-11-12T09:41:00Z"
  },
  "status": { "status_list": { "idx": 2048, "uri": "https://issuer.example/status/1" } },
  "cnf": { "jwk": { "kty": "EC", "crv": "P-256", "x": "…", "y": "…" } }
}
```

### 3.3 W3C Verifiable Credentials Data Model-based encoding

Not supported.

## 4 Attestation usage

| Use case | Relying party | Attributes needed |
|---|---|---|
| Account opening (anti-money-laundering) | Bank, payment institution, gaming operator | `resident`, `address`, `issue_date`, and `signer_name` to apply its list of accepted signers |
| Administrative procedure | Prefecture, vehicle registration | `resident`, `address`, `issue_date` |
| Rental application | Landlord, letting agent | `resident`, `address`, `issue_date` |

- **Freshness.** A relying party applies its three-month rule to `issue_date`, which is the date of the document ([Conventions §10](conventions.md#10-validity-and-revocation)).
- **PID.** The document carries no birth date. A relying party SHALL request a PID in the same presentation and match `resident` (or one of `other_residents`) against it, unless the attestation is cryptographically bound to the PID ([Conventions §8](conventions.md#8-holder-binding-arb_27-arb_28-arb_34)).
- The attestation SHALL be device-bound. There is no transactional data.

Relying parties SHALL verify the issuer signature against the trust anchor ([Conventions §9](conventions.md#9-trust-anchors)), the device signature, the status and `expiry_date`.

Sample DCQL query for an account opening:

```json
{
  "credentials": [
    {
      "id": "pid",
      "format": "mso_mdoc",
      "meta": { "doctype_value": "eu.europa.ec.eudi.pid.1" },
      "claims": [
        { "path": ["eu.europa.ec.eudi.pid.1", "family_name"] },
        { "path": ["eu.europa.ec.eudi.pid.1", "given_name"] },
        { "path": ["eu.europa.ec.eudi.pid.1", "birth_date"] }
      ]
    },
    {
      "id": "address",
      "format": "mso_mdoc",
      "meta": { "doctype_value": "fr.gouv.ants.proof_of_address.1" },
      "claims": [
        { "path": ["fr.gouv.ants.proof_of_address.1", "resident"] },
        { "path": ["fr.gouv.ants.proof_of_address.1", "address"] },
        { "path": ["fr.gouv.ants.proof_of_address.1", "issue_date"] },
        { "path": ["fr.gouv.ants.2ddoc_source.1", "signer_name"] }
      ]
    }
  ]
}
```

## 5 Trust anchors

As in [Conventions §9](conventions.md#9-trust-anchors). Issuers of this type are EAA providers, so `trust_anchor` points at the list of providers admitted for this type. A supplier issuing under its own name is admitted on that list like any other provider.

## 6 Revocation

Revocable through a status list ([Conventions §10](conventions.md#10-validity-and-revocation)). The attestation states the content of a dated document, so a later move or the end of the contract does not make it wrong and does not call for revocation. The issuer SHALL revoke the attestation when:

- the holder asks for it;
- the attestation was issued with an error;
- for an attestation issued from a 2D-DOC, the 2D-DOC signing certificate is revoked for compromise.

## 7 Compliance

As in [Conventions §14](conventions.md#14-compliance-with-arf-topic-12). The subject of the attributes (Annex V point c) is `resident`. No legal review has taken place.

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
| Supplier | Its records | Its own authentication of the customer, plus a PID presentation when it binds the attestation to the PID |
| Attestation provider | The 2D-DOC on the document, checked as in [Conventions §11](conventions.md#11-issuance) | A PID presentation; the PID names SHALL match `resident` or one of `other_residents`, ignoring accents, case, hyphens and order of given names |

A provider SHALL refuse issuance when the PID matches nobody named on the document. When `resident` is a single combined field (`10`), it goes to `full_name` ([Conventions §4](conventions.md#4-names)) and the provider matches the PID names against it.

## Annex B: Open questions

1. **Signers:** which 2D-DOC signers count as a valid source of a proof of address, and who keeps the list? The ANTS approval of 2D-DOC signers is the simplest answer.
2. **Other 2D-DOC types:** should types 02 (telephone bill) and the housing types join this rulebook in a later version?
3. **Tax notice as a proof of address:** the [income tax notice](income-tax-notice.md) carries a home address. Should a relying party be allowed to accept it under the same rule? That would be a policy statement rather than a data model.
