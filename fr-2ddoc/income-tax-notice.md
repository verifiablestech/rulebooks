# Attestation Rulebook for attestations of type `fr.gouv.ants.income_tax_notice.1` (income tax notice)

* Authors:
    * Verifiables, as a proposal to the French administration
* Previous authors: none

| Version | Date | Description |
|---|---|---|
| 0.1 | 2026-11-13 | First draft |
| 0.2 | 2026-11-17 | Restructured on the ARF attestation rulebook template 1.5; `category`, issuer identification and trust anchor metadata; SD-JWT VC encoding with selective disclosure rules; issuance annex |
| 0.3 | 2026-11-30 | Income thresholds `reference_tax_income_over_NN`, on the model of `age_over_NN` (2.8) |

**Status:** working draft, not submitted. Every identifier is provisional.

**Feedback:** <https://github.com/verifiablestech/rulebooks/issues>

Shared rules: [Conventions](conventions.md).

## Quick decisions

| Question | Decision |
|---|---|
| Who can receive the attestation? | A person named as a taxpayer on an income tax notice |
| Who may issue it? | DGFiP from its records (PuB-EAA), or an attestation provider from the DGFiP 2D-DOC (EAA). Either may have issuance operated by a platform ([Conventions §11](conventions.md#11-issuance)) |
| What source proves the attributes? | DGFiP records, or the 2D-DOC printed on the notice (types 04, 18, 24, 27, 28) |
| How is the holder authenticated at issuance? | DGFiP: its own authentication. From a 2D-DOC: a PID presentation whose name matches a taxpayer on the notice |
| Device-bound? | SHALL |
| Bound to another attestation? | MAY, to the PID |
| Maximum validity | Until 31 December of `income_year` + 2 |
| Revocable? | Yes, status list |
| Must a relying party also request a PID? | Yes when the holder must be a taxpayer named on the notice (rental, credit). No for a check that does not concern the person |
| Formats | mdoc first, SD-JWT VC second |
| Presentation | Online and in person |

## 1 Introduction

### 1.1 Document scope and purpose

The income tax notice is the document French relying parties ask for most to assess income: landlords and letting agents, lenders, social housing bodies, public services that grant reduced rates. Relying parties mostly need the reference tax income, the number of shares and the year, and rarely the tax numbers.

The five 2D-DOC types are versions of two documents: the notice issued after assessment (avis d'impôt) and the statement issued at filing (avis de situation déclarative). One attestation type covers both, told apart by `notice_kind`, so a relying party writes one query.

### 1.2 Document structure

Chapter 2 defines the attributes and metadata independently of any format. Chapter 3 specifies the mdoc and SD-JWT VC encodings. Chapter 4 covers usage, chapter 5 trust anchors, chapter 6 revocation and chapter 7 compliance. Annex A sets the issuance rules and the mapping from the 2D-DOC types; Annex B lists open questions.

### 1.3 Key words and terminology

As in the [Conventions](conventions.md): RFC 2119 key words, ARF Annex 1 terms.

## 2 Attestation attributes and metadata

### 2.1 Introduction

All attributes are those printed on the notice, except the income thresholds of 2.8, which the issuer computes from the amount. Amounts are integers in euro cents ([Conventions §3](conventions.md#3-amounts)). Taxpayers are `person_name` structures ([Conventions §4](conventions.md#4-names)) with an optional tax number. The legal category depends on the issuer: `urn:etsi:esi:eaa:eu:pub` when DGFiP issues, `eaa:eu:non-qualified` when an attestation provider issues from the 2D-DOC ([Conventions §6](conventions.md#6-common-metadata)).

The column 2D-DOC gives the data identifier the value comes from when the attestation is issued from a 2D-DOC.

### 2.2 Mandatory attributes

| Data identifier | Definition | Data type | 2D-DOC | Example value |
|---|---|---|---|---|
| `notice_kind` | `"assessment"` (avis d'impôt) or `"filing_statement"` (avis de situation déclarative) | string | document type | `"assessment"` |
| `notice_reference` | Notice reference, 13 characters | string | 44 | `"2600A12345678"` |
| `income_year` | Year of the income the tax relates to | year | 45 | `2025` |
| `taxpayers` | One or two persons filing jointly, in the order of the notice; each a `taxpayer` (below) | array | 46 to 49 | see 3.1 |
| `number_of_shares` | Household shares (quotient familial), a multiple of 0.25 | decimal | 43 | `2.5` |

```cddl
taxpayer = {
  person_name,                ; Conventions §4
  ? "tax_number": tstr        ; numéro fiscal, 13 digits
}
```

### 2.3 Optional attributes

| Data identifier | Definition | Data type | 2D-DOC | Example value |
|---|---|---|---|---|
| `reference_tax_income` | Revenu fiscal de référence | amount | 41 | `4856700` |
| `net_income_tax` | Net income tax (impôt sur le revenu net) | amount | 4V | `312400` |
| `amount_due` | Remaining amount to pay, negative for a refund | amount | 4W | `-12000` |
| `withholding_tax` | Tax withheld at source | amount | 4X | `298000` |
| `home_address` | Home address on the notice | `postal_address` | 4Y, 6S to 6Y | see 3.1 |

`tax_number` inside `taxpayers` is optional too. It identifies the person at the tax administration: relying parties SHOULD NOT request it unless a legal text requires it.

### 2.4 Conditional attributes

| Data identifier | Definition | Data type | Condition | 2D-DOC | Example value |
|---|---|---|---|---|---|
| `collection_date` | Date the tax was put into collection | date | SHALL be present when `notice_kind` is `"assessment"`, absent otherwise | 4A | `2026-07-31` |
| `filing_date` | Date of the return | date | SHALL be present when `notice_kind` is `"filing_statement"`, absent otherwise | 4B | `2026-05-20` |

### 2.5 Mandatory metadata

`issuing_authority`, `issuing_country`, `issue_date`, `expiry_date` and `category`, as defined in [Conventions §6](conventions.md#6-common-metadata), with:

- `issue_date`: the date of the notice;
- `expiry_date`: 31 December of `income_year` + 2, the year after the next notice is issued.

### 2.6 Optional metadata

`cryptographically_bound_to` ([Conventions §8](conventions.md#8-holder-binding-arb_27-arb_28-arb_34)).

### 2.7 Conditional metadata

- `issuing_authority_identifier` and `trust_anchor` ([Conventions §6](conventions.md#6-common-metadata));
- the provenance attributes, present when the attestation is issued from a 2D-DOC ([Conventions §7](conventions.md#7-provenance)).

### 2.8 Income thresholds

Most relying parties that read a notice only need to know whether the household income clears a threshold. On the model of `age_over_NN` (ISO/IEC 18013-5 §7.2.5), the issuer computes booleans so that such a relying party never receives the amount.

| Data identifier | Definition | Data type | 2D-DOC | Example value |
|---|---|---|---|---|
| `reference_tax_income_over_NN` | `true` when `reference_tax_income` is strictly greater than NN euros, `false` otherwise | bool | computed from 41 | `true` |

NN takes every value of the following grid, in euros, and only these values:

`10000`, `15000`, `20000`, `25000`, `30000`, `35000`, `40000`, `50000`, `60000`, `75000`, `100000`, `150000`

The issuer SHALL include all twelve elements whenever it includes `reference_tax_income`, so that a relying party knows in advance which thresholds exist and the set of elements present reveals nothing.

"Strictly greater" matches the two ways relying parties use a threshold: a ceiling written "shall not exceed X" holds exactly when `reference_tax_income_over_X` is `false`; a minimum "at least X" differs from "more than X" by one euro.

How the grid was chosen:

- **Rental, the main use.** Landlords and rent guarantee insurers ask for a net monthly income of about three times the rent, a market practice with no legal basis. For salaried income this is a reference tax income of roughly 33 times the monthly rent (RFR is net taxable income after the 10 % allowance). Steps of 5 000 € between 15 000 € and 40 000 € cover rents from about 450 € to 1 200 € a month, the bulk of the private rental market; wider steps above follow the smaller number of applications.
- **Alignment with DGFiP statistics.** The bounds 10 000, 20 000, 30 000, 50 000 and 100 000 are the bounds of the reference tax income bands DGFiP publishes (IRCOM), so a relying party or a regulator can read the share of households on either side of a threshold.
- **No step below 10 000 €.** No private relying party we know of sets a minimum that low.

A relying party whose own threshold falls between two values picks the next value up (stricter) or down (more lenient); this is the cost of a fixed grid, the same as for age.

The grid is not built for public means-tested schemes. Their ceilings depend on the household category, the zone and the scheme, and are revalued every 1 January, after the notice they apply to was issued: in 2026 the social housing (PLUS) ceiling outside Île-de-France is 23 403 € for one person and 31 254 € for two, the MaPrimeRénov' "modest" ceiling 22 259 € for one person, the CSG reduced-rate ceiling 17 057 € for one share. These bodies are entitled to the amount and keep requesting `reference_tax_income`.

Requirements on the relying party and the wallet:

- a relying party SHALL request at most one `reference_tax_income_over_NN` per presentation, and SHALL NOT request one together with `reference_tax_income`; two thresholds give the holder's band, several give the amount;
- the threshold a relying party requests SHALL be the one in its registration certificate (WRPRC), so that it cannot narrow the amount by asking a different threshold each time;
- a wallet SHOULD warn the holder, or refuse, when a request asks for more than one threshold or for a threshold together with the amount.

The threshold concerns the whole tax household: on a joint notice it is the income of both taxpayers.

## 3 Attestation encoding

### 3.1 ISO/IEC 18013-5-compliant encoding

Doctype: `fr.gouv.ants.income_tax_notice.1`. Encoding rules per [Conventions §2](conventions.md#2-data-types-and-encoding-rules).

| Data identifier | Attribute identifier | Encoding format | Namespace |
|---|---|---|---|
| `notice_kind` | `notice_kind` | tstr | `fr.gouv.ants.income_tax_notice.1` |
| `notice_reference` | `notice_reference` | tstr | `fr.gouv.ants.income_tax_notice.1` |
| `income_year` | `income_year` | uint | `fr.gouv.ants.income_tax_notice.1` |
| `taxpayers` | `taxpayers` | array of `taxpayer` | `fr.gouv.ants.income_tax_notice.1` |
| `number_of_shares` | `number_of_shares` | float | `fr.gouv.ants.income_tax_notice.1` |
| `reference_tax_income` | `reference_tax_income` | int | `fr.gouv.ants.income_tax_notice.1` |
| `net_income_tax` | `net_income_tax` | int | `fr.gouv.ants.income_tax_notice.1` |
| `amount_due` | `amount_due` | int | `fr.gouv.ants.income_tax_notice.1` |
| `withholding_tax` | `withholding_tax` | int | `fr.gouv.ants.income_tax_notice.1` |
| `reference_tax_income_over_NN` | `reference_tax_income_over_NN`, NN in decimal without separator (`reference_tax_income_over_30000`) | bool | `fr.gouv.ants.income_tax_notice.1` |
| `home_address` | `home_address` | `postal_address` | `fr.gouv.ants.income_tax_notice.1` |
| `collection_date` | `collection_date` | full-date | `fr.gouv.ants.income_tax_notice.1` |
| `filing_date` | `filing_date` | full-date | `fr.gouv.ants.income_tax_notice.1` |
| `issuing_authority`, `issuing_country`, `issuing_authority_identifier`, `trust_anchor`, `cryptographically_bound_to` | same | tstr | `fr.gouv.ants.income_tax_notice.1` |
| `issue_date`, `expiry_date` | same | full-date | `fr.gouv.ants.income_tax_notice.1` |
| `category` | `category` | tstr | `org.etsi.01947201.010101` |
| provenance attributes | as in [Conventions §7](conventions.md#7-provenance) | as there | `fr.gouv.ants.2ddoc_source.1` |

Example, issued by an attestation provider from a type 28 2D-DOC (CBOR diagnostic notation, IssuerSignedItem wrappers omitted):

```cbor-diag
{
  "fr.gouv.ants.income_tax_notice.1": {
    "notice_kind": "assessment",
    "notice_reference": "2600A12345678",
    "income_year": 2025,
    "collection_date": 1004("2026-07-31"),
    "taxpayers": [
      { "full_name": "MARTIN LEA" },
      { "full_name": "MARTIN HUGO" }
    ],
    "number_of_shares": 2.5,
    "reference_tax_income": 4856700,
    "net_income_tax": 312400,
    "amount_due": -12000,
    "reference_tax_income_over_10000": true,
    "reference_tax_income_over_15000": true,
    "reference_tax_income_over_20000": true,
    "reference_tax_income_over_25000": true,
    "reference_tax_income_over_30000": true,
    "reference_tax_income_over_35000": true,
    "reference_tax_income_over_40000": true,
    "reference_tax_income_over_50000": false,
    "reference_tax_income_over_60000": false,
    "reference_tax_income_over_75000": false,
    "reference_tax_income_over_100000": false,
    "reference_tax_income_over_150000": false,
    "issuing_authority": "Example Attestation Provider",
    "issuing_country": "FR",
    "trust_anchor": "https://ants.example/eaa-providers",
    "issue_date": 1004("2026-07-24"),
    "expiry_date": 1004("2027-12-31")
  },
  "org.etsi.01947201.010101": {
    "category": "eaa:eu:non-qualified"
  },
  "fr.gouv.ants.2ddoc_source.1": {
    "signer_name": "DGFIP",
    "document_type": "28",
    "ca_id": "FR00",
    "certificate_id": "0001",
    "signature_date": 1004("2026-07-24"),
    "verified_at": 0("2026-11-12T09:41:00Z")
  }
}
```

### 3.2 SD-JWT VC-based encoding

`vct`: `urn:fr:gouv:ants:income_tax_notice:1`. Rules per [Conventions §13](conventions.md#13-sd-jwt-vc-encoding).

| Data identifier | Claim name | JSON type | Disclosable |
|---|---|---|---|
| `notice_kind`, `notice_reference` | same | string | MUST |
| `income_year` | `income_year` | number | MUST |
| `taxpayers` | `taxpayers` | array of objects, disclosed as a whole | MUST (entries and members MUST NOT) |
| `number_of_shares` | `number_of_shares` | number | MUST |
| `reference_tax_income`, `net_income_tax`, `amount_due`, `withholding_tax` | same | number | MUST |
| `reference_tax_income_over_NN` | same | boolean | MUST, each one separately |
| `home_address` | `home_address` | object | MUST (members MUST NOT) |
| `collection_date`, `filing_date`, `issue_date`, `expiry_date` | same | string | MUST |
| `issuing_authority`, `issuing_country`, `issuing_authority_identifier`, `trust_anchor`, `cryptographically_bound_to` | same | string | MUST |
| provenance | `2ddoc_source` | object | each member MUST |
| `category` | `category` | string | MUST NOT |

Example claim set before selective disclosure is applied:

```json
{
  "iss": "https://issuer.example",
  "iat": 1794476460,
  "exp": 1830297599,
  "vct": "urn:fr:gouv:ants:income_tax_notice:1",
  "category": "eaa:eu:non-qualified",
  "notice_kind": "assessment",
  "notice_reference": "2600A12345678",
  "income_year": 2025,
  "collection_date": "2026-07-31",
  "taxpayers": [{ "full_name": "MARTIN LEA" }, { "full_name": "MARTIN HUGO" }],
  "number_of_shares": 2.5,
  "reference_tax_income": 4856700,
  "reference_tax_income_over_40000": true,
  "reference_tax_income_over_50000": false,
  "issuing_authority": "Example Attestation Provider",
  "issuing_country": "FR",
  "issue_date": "2026-07-24",
  "expiry_date": "2027-12-31",
  "2ddoc_source": {
    "signer_name": "DGFIP",
    "document_type": "28",
    "ca_id": "FR00",
    "certificate_id": "0001",
    "signature_date": "2026-07-24",
    "verified_at": "2026-11-12T09:41:00Z"
  },
  "status": { "status_list": { "idx": 412, "uri": "https://issuer.example/status/1" } },
  "cnf": { "jwk": { "kty": "EC", "crv": "P-256", "x": "…", "y": "…" } }
}
```

The example shows two of the twelve thresholds; the attestation carries all of them.

### 3.3 W3C Verifiable Credentials Data Model-based encoding

Not supported.

## 4 Attestation usage

| Use case | Relying party | Attributes needed | PID |
|---|---|---|---|
| Rental application | Landlord, letting agent | `income_year`, one `reference_tax_income_over_NN`, `taxpayers` | Yes, to check the applicant is a taxpayer named |
| Credit application | Lender, broker | `income_year`, `reference_tax_income`, `number_of_shares`, `taxpayers`, plus `net_income_tax` when the lender's policy asks; the debt ratio needs the amount | Yes |
| Means-tested rate | Public service, social housing body | `income_year`, `reference_tax_income`, `number_of_shares` | Depends on the scheme |

Relying parties SHALL verify the issuer signature against the trust anchor ([Conventions §9](conventions.md#9-trust-anchors)), the device signature, the status and `expiry_date`. A relying party that accepts only notices from the latest year checks `income_year`.

The attestation SHALL be device-bound and MAY be cryptographically bound to the PID ([Conventions §8](conventions.md#8-holder-binding-arb_27-arb_28-arb_34)). There is no transactional data.

Sample DCQL query for a rental application with a rent of 1 000 € a month: three times the rent is about 33 000 € of reference tax income, rounded up to the 35 000 € threshold. It leaves out the amounts, the number of shares, the tax numbers and the home address:

```json
{
  "credentials": [
    {
      "id": "pid",
      "format": "mso_mdoc",
      "meta": { "doctype_value": "eu.europa.ec.eudi.pid.1" },
      "claims": [
        { "path": ["eu.europa.ec.eudi.pid.1", "family_name"] },
        { "path": ["eu.europa.ec.eudi.pid.1", "given_name"] }
      ]
    },
    {
      "id": "tax_notice",
      "format": "mso_mdoc",
      "meta": { "doctype_value": "fr.gouv.ants.income_tax_notice.1" },
      "claims": [
        { "path": ["fr.gouv.ants.income_tax_notice.1", "income_year"] },
        { "path": ["fr.gouv.ants.income_tax_notice.1", "reference_tax_income_over_35000"] },
        { "path": ["fr.gouv.ants.income_tax_notice.1", "taxpayers"] }
      ]
    }
  ]
}
```

## 5 Trust anchors

As in [Conventions §9](conventions.md#9-trust-anchors). When DGFiP issues, the attestation is a PuB-EAA and `trust_anchor` points at the DGFiP qualified certificate. When an attestation provider issues, it is an EAA and `trust_anchor` points at the list of providers admitted for this type.

## 6 Revocation

Revocable through a status list ([Conventions §10](conventions.md#10-validity-and-revocation)). The issuer SHALL revoke the attestation when:

- DGFiP issues a corrected notice (avis rectificatif) for the same year and household, as soon as the issuer learns of it;
- the holder asks for it;
- the attestation was issued with an error;
- for an attestation issued from a 2D-DOC, the 2D-DOC signing certificate is revoked for compromise.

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

### A.1 Sources and holder authentication

| Issuer | Source | Holder authentication |
|---|---|---|
| DGFiP | Its records | Its own authentication of the taxpayer |
| Attestation provider | The 2D-DOC on the notice, checked as in [Conventions §11](conventions.md#11-issuance) | A PID presentation; the PID names SHALL match `taxpayers[0]` or `taxpayers[1]` |

Fields 46 and 48 combine the family name and the given names in one string. The provider matches the PID's family name and given names against that string, ignoring accents, case, hyphens and order of given names, and SHALL refuse issuance when neither taxpayer matches.

### A.2 Mapping from the 2D-DOC types

| Element | 04 | 28 | 18 | 24 | 27 |
|---|---|---|---|---|---|
| `notice_kind` | assessment | assessment | filing_statement | filing_statement | filing_statement |
| `taxpayers[0].tax_number` | present | optional | optional | optional | present |
| `collection_date` | present | present | absent | absent | absent |
| `filing_date` | absent | absent | present | present | present |
| `net_income_tax`, `amount_due`, `withholding_tax` | absent | optional | absent | present | `net_income_tax` present, others optional |
| `home_address` | absent | optional | absent | absent | optional |

An attestation issued from the 2D-DOC puts fields 46 and 48 in `full_name`. DGFiP issuing from its records sets `family_name` and `given_name` ([Conventions §4](conventions.md#4-names)).

The issuer computes the twelve `reference_tax_income_over_NN` from `reference_tax_income` (field 41 for a 2D-DOC) at issuance. A corrected notice changes the amount, so the revocation rule of chapter 6 covers the thresholds too.

## Annex B: Open questions

1. **Owner of the type:** ANTS (owner of the 2D-DOC scheme) or DGFiP (`fr.gouv.dgfip.income_tax_notice.1`)?
2. **Income thresholds (2.8):**
    - Is the grid right? It should be checked against the IRCOM distribution of reference tax income, so that no threshold isolates a small group, and against what letting agents actually ask.
    - Should a second grid on income per share (`reference_tax_income / number_of_shares`) serve local reduced rates (canteens, nurseries, conservatoires) that some municipalities compute that way?
    - Should the grid be revised over time? Fixed values lose meaning with inflation; a new attestation type version would be needed for each revision.
3. **Expiry:** one rule for both kinds, or a shorter one for the filing statement, which the assessment supersedes?
