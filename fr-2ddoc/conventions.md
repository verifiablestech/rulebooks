# Conventions for the French 2D-DOC attestation rulebooks

**Version:** 0.2, working draft (17 November 2026)

These conventions apply to every rulebook in this folder. Each rulebook follows the [ARF attestation rulebook template](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/blob/main/template/attestation-rulebook-template.md) (version 1.5, July 2026) and refers here for the rules they share. Field numbers (`46`, `6W`) are 2D-DOC data identifiers from the ANTS technical specification (version 3.3.7.1, perimeter `01`).

The key words SHALL, SHOULD and MAY are used as in RFC 2119. Terms are those of Annex 1 of the ARF.

## 1. Identifiers

- **Attestation type and namespace.** mdoc doctype `fr.gouv.ants.<document>.1`, with a namespace of the same name. SD-JWT VC type `urn:fr:gouv:ants:<document>:1`. ANTS owns the 2D-DOC scheme and its list of document types, so these rulebooks propose that it also owns the attestation types. A per-ministry naming (`fr.gouv.dgfip.*`) is the alternative; see each rulebook's open questions. All identifiers are provisional.
- **Data identifiers** are lower-case English with underscores, as in ISO/IEC 18013-5. In chapter 2 of each rulebook the data identifier equals the mdoc attribute identifier.
- **Reuse (ARB_07).** Person and document attributes reuse the identifiers and definitions of ISO/IEC 18013-5 and ISO/IEC TS 23220-2 where one exists: `family_name`, `given_name`, `birth_date`, `birth_place`, `issue_date`, `expiry_date`, `issuing_authority`, `issuing_country`.
- **Versioning.** A change to the meaning or type of an attribute creates a new attestation type (`.2`). Adding an optional attribute does not.

## 2. Data types and encoding rules

| Data type (chapter 2) | 2D-DOC encoding | mdoc (CBOR) | SD-JWT VC (JSON) |
|---|---|---|---|
| date | `JJMMAAAA`, or days since 2000-01-01 in hexadecimal | `full-date`, tag 1004 | string `YYYY-MM-DD` |
| date-time | `JJMMAAAAHHmm`, Europe/Paris | `tdate`, tag 0, converted to UTC with offset `Z` | string, RFC 3339, offset `Z` |
| year | `AAAA` | `uint` | number |
| integer | digits | `uint` or `int` | number |
| amount | decimal with a comma | `int` in euro cents (§3) | number in euro cents |
| string | text | `tstr` | string |
| country | ISO 3166-1 alpha-2 | `tstr` | string |
| code | enumerated code (`E4`, `E5`) | `tstr` or `uint`, as the rulebook states; the label is not carried | string or number |
| list | separated by spaces or `/` | array | array |
| boolean | `0`/`1` or a flag | `bool` | boolean |

mdoc encoding follows the rules of the ARF template: `tstr` in UTF-8, no fractions of seconds, no local offset, and the three canonical CBOR rules of RFC 8949 §4.2 (shortest integers, shortest lengths, definite lengths).

## 3. Amounts

A monetary amount is a signed integer in euro cents. `1 234,56` becomes `123456`, and a whole-euro amount such as a reference tax income of `23 456` becomes `2345600`. The currency is always EUR in these rulebooks, so it is not carried. A relying party compares integers and never parses a decimal separator.

## 4. Names

2D-DOC carries names in unaccented capitals, and some types put the family name and the given names in a single field (`10`, `46`). The rulebooks use one structure:

```cddl
person_name = {
  ? "family_name": tstr,
  ? "given_name": tstr,       ; given names separated by spaces
  ? "full_name": tstr,        ; as printed, when the parts cannot be told apart
  ? "title": tstr             ; civility or title, as printed
}
```

- An attestation issued from a 2D-DOC SHALL copy the values as they are, in unaccented capitals. Separate fields go to `family_name` and `given_name`; a single combined field goes to `full_name` and is never split by guesswork.
- An issuer that holds the source records MAY use the civil-status spelling instead (accented characters allowed) and then sets `family_name` and `given_name`.

Where the holder is the person named, a rulebook uses the ISO attributes `family_name` and `given_name` directly instead of this structure.

## 5. Postal addresses

2D-DOC follows the French postal address standard (NF Z10-011, six lines). The rulebooks keep its lines:

```cddl
postal_address = {
  ? "line2": tstr,            ; recipient complement (flat, floor)
  ? "line3": tstr,            ; delivery point complement (building, residence)
  ? "line4": tstr,            ; number and street
  ? "line5": tstr,            ; special delivery or hamlet
  ? "postal_code": tstr,      ; kept as text: leading zeros, CEDEX codes
  ? "locality": tstr,
  "country": tstr,            ; ISO 3166-1 alpha-2
  ? "formatted": tstr         ; all lines separated by "/", when the standard cannot be followed
}
```

An address SHALL carry either `formatted` or at least `line4`, `postal_code` and `locality`. Line 1 (the recipient) is never part of the address; it is a `person_name`.

## 6. Common metadata

Every rulebook lists these in its sections 2.5 and 2.7.

| Data identifier | Definition | Data type | Presence | Example value |
|---|---|---|---|---|
| `issuing_authority` | Name of the issuer, the entity whose certificate signs the attestation | string | M | `"Direction générale des Finances publiques"` |
| `issuing_country` | Country of the issuer | country | M | `"FR"` |
| `issue_date` | Date of the underlying document, see §10 | date | M | `2026-07-24` |
| `expiry_date` | End of validity, set by each rulebook | date | M | `2027-12-31` |
| `category` | Legal category of the attestation, as defined in ETSI TS 119 472-1 | string | M | `"urn:etsi:esi:eaa:eu:pub"` |
| `issuing_authority_identifier` | Registration number of the issuer, prefixed with the country and the register | string | C: SHALL when `category` is PuB-EAA or QEAA, MAY otherwise | `"FR:SIREN:000000000"` |
| `trust_anchor` | URL at which a machine-readable version of the trust anchor for verifying the attestation can be found: the issuer's qualified certificate for a PuB-EAA, the trusted list entry for a QEAA, the list of admitted issuers for an EAA (§9) | string | C: SHALL when `category` is PuB-EAA or QEAA, SHOULD otherwise | `"https://example.gouv.fr/tl/pub-eaa.xml"` |
| `cryptographically_bound_to` | Attestation type the attestation is cryptographically bound to (ARB_28), see §8 | string | O | `"eu.europa.ec.eudi.pid.1"` |

`category` takes one of three values:

| Issuer | Category | Value |
|---|---|---|
| A public body responsible for an authentic source, or a body designated to issue on its behalf | PuB-EAA | `"urn:etsi:esi:eaa:eu:pub"` |
| A qualified trust service provider | QEAA | `"urn:etsi:esi:eaa:eu:qualified"` |
| Any other attestation provider | EAA | `"eaa:eu:non-qualified"` |

In mdoc, `category` is the attribute `category` of the namespace `org.etsi.01947201.010101` (ETSI TS 119 472-2, clause 6.2.2.1). The other common metadata belong to the rulebook's own namespace.

## 7. Provenance

An attestation issued from a 2D-DOC SHALL carry the namespace `fr.gouv.ants.2ddoc_source.1` (mdoc) or the object `2ddoc_source` (SD-JWT VC), whoever the issuer. An attestation issued from the issuer's own records, without a 2D-DOC, SHALL omit it. Each rulebook lists it as conditional metadata.

| Data identifier | Definition | Data type | Presence | Example value |
|---|---|---|---|---|
| `signer_name` | Organisation the 2D-DOC signing certificate was issued to | string | M | `"DGFIP"` |
| `document_type` | 2D-DOC document type code | string | M | `"28"` |
| `ca_id` | Certification authority of the 2D-DOC signature, from the header | string | M | `"FR04"` |
| `certificate_id` | Certificate identifier in the header | string | M | `"0001"` |
| `signature_date` | Signature creation date in the header | date | M | `2026-07-24` |
| `emission_date` | Document emission date in the header, when known | date | O | `2026-07-24` |
| `document_id` | 2D-DOC unique document identifier (field `01`), when present | string | O | `"A1B2C3D4"` |
| `verified_at` | Time the issuer verified the 2D-DOC signature and the certificate status | date-time | M | `2026-11-12T09:41:00Z` |

The attestation then states that a 2D-DOC with these characteristics, signed by a certificate in the ANTS trust list, was valid at `verified_at` and carried these values. It states nothing about the facts beyond what the 2D-DOC states. A relying party may request `signer_name`, `document_type` and `signature_date` to apply its own policy, for example a freshness rule or a list of signers it accepts.

## 8. Holder binding (ARB_27, ARB_28, ARB_34)

- **Device binding.** Every attestation type in this folder SHALL be device-bound: DeviceKey in the MSO, `cnf` in the SD-JWT VC.
- **PID.** 2D-DOC types carry no portrait. Unless a rulebook adds one, a relying party that needs to know that the holder is the person named SHALL request a PID in the same presentation (a DCQL `credential_sets` query) and compare names and birth date. Each rulebook says whether its use cases need it.
- **Cryptographic binding to the PID.** An issuer that verified a PID presentation at issuance (§11) MAY bind the attestation to that PID and then sets `cryptographically_bound_to` to `"eu.europa.ec.eudi.pid.1"` (mdoc) or `"urn:eudi:pid:1"` (SD-JWT VC). A relying party can then check that both attestations come from the same Wallet Unit instead of comparing names.

## 9. Trust anchors

How a relying party obtains the trust anchor depends on the category.

- **PuB-EAA.** The issuer's certificate chains to a qualified certificate of the public body, published in the list of PuB-EAA providers (LoTE) that the Member State notifies. `trust_anchor` points at that certificate.
- **QEAA.** The issuer's certificate chains to the qualified trust service provider's trust anchor in the national trusted list. `trust_anchor` points at the trusted list entry.
- **EAA.** These rulebooks propose that the owner of the attestation types (ANTS, see §1) publishes, at a stable URL, a signed list of the attestation providers it admits for each type, with their trust anchors. `trust_anchor` points at that list. A relying party SHALL check that the issuer is listed for the attestation type before accepting the attestation.

The registration certificate of the issuer SHALL list the attestation types it issues. A relying party never needs the ANTS 2D-DOC trust list: the issuer checked the 2D-DOC, and the provenance (§7) records that check.

## 10. Validity and revocation

- **Dates.** `issue_date` is the date of the underlying document, never the date the attestation was issued, because relying parties judge freshness on it (a proof of address of less than three months). An old document SHALL NOT produce a fresh-looking attestation. Each rulebook sets `expiry_date`. The validity of the MSO or SD-JWT VC SHALL NOT extend beyond `expiry_date`.
- **Revocation.** Attestations are revocable. Issuers SHALL use a status list: the status mechanism of ISO/IEC 18013-5 (second edition) for mdoc and the IETF Token Status List for SD-JWT VC, until the Commission's technical specification for Attestation Status Lists applies. Each issuer publishes its status lists under the domain named in its issuer metadata; the full URL is in each attestation. Each rulebook lists the events that trigger revocation.
- **Short-lived alternative.** An issuer MAY instead issue attestations valid 24 hours or less, re-issued on demand, and then publishes no status list.

## 11. Issuance

- **Protocol.** OpenID4VCI 1.0, with a key proof bound to the Wallet Unit and, for PuB-EAA and QEAA, a wallet unit attestation (ARF Topic 10).
- **Operation.** An issuer MAY have its issuance operated by an issuance platform: OpenID4VCI endpoints, MSO signing with keys held for the issuer, status lists. The platform does not appear in the attestation; `issuing_authority`, the signing certificate and the registration certificate are the issuer's.
- **From a 2D-DOC.** An issuer that issues from a 2D-DOC presented by the holder SHALL, before issuing:
  1. decode the 2D-DOC and verify its signature;
  2. check that the signing certificate is in the ANTS trust list for the document's perimeter and type, and that it was not revoked at the signature date;
  3. check that the document type is one the rulebook covers and that every field the rulebook marks as mandatory is present;
  4. authenticate the holder as the rulebook's Annex A requires;
  5. record the provenance (§7).
- **Holder authentication.** A 2D-DOC can be copied: holding a picture of one proves nothing about who the holder is. Where the document names a person, an issuer issuing from it SHALL obtain a PID presentation at issuance and SHALL check that the names (and the birth date, where the document carries it) match. Where the document names no person, the rulebook says what the attestation proves.

## 12. Presentation

- **Online:** OpenID4VP 1.0 with DCQL, directly or through the W3C Digital Credentials API, and ISO/IEC 18013-7.
- **In person:** ISO/IEC 18013-5 (NFC or QR engagement, then BLE). This is why mdoc is the first format (ARB_02).
- **Transactional data:** not applicable to these attestation types.

## 13. SD-JWT VC encoding

- `vct` per §1. Attestations SHALL follow the SD-JWT VC profile of HAIP (ARB_01b).
- Claim names are the data identifiers of chapter 2, as Private Names specific to each attestation type (ARB_06b), with these exceptions: `family_name` and `given_name` are the IANA-registered claims, and `birth_date` becomes the IANA claim `birthdate`.
- CDDL maps become JSON objects; types per §2. The provenance of §7 becomes the top-level object `2ddoc_source`; `category` is a top-level claim.
- **Selective disclosure (ARB_30).** Selective disclosure follows the granularity of mdoc data elements, so that a relying party gets the same data in both formats:
  - every top-level claim that is an mdoc data element MUST be selectively disclosable, and so MUST each member of `2ddoc_source`;
  - the members of an object or the entries of an array that is a single mdoc data element (`person_name`, `postal_address`, arrays of persons) MUST NOT be selectively disclosable on their own: the claim is disclosed as a whole;
  - `iss`, `iat`, `exp`, `vct`, `cnf`, `status` and `category` MUST NOT be selectively disclosable.
- A Type Metadata document SHOULD be published at the `vct` resolution URL with the selective disclosure metadata of each claim (ARB_31).

## 14. Compliance with ARF Topic 12

| Requirement | How the rulebooks meet it |
|---|---|
| ARB_02, proximity | mdoc is the first format (§12) |
| ARB_01b, ARB_03, SD-JWT VC | Second format, HAIP profile (§13) |
| ARB_05, unique type | Doctype and `vct` under `fr.gouv.ants` (§1) |
| ARB_06, ARB_09, encoding-independent definitions with presence | Chapter 2 of each rulebook |
| ARB_06a, ARB_10, namespaces | One domestic namespace per type, plus the provenance namespace (§7) and the ETSI namespace for `category` (§6) |
| ARB_06b, claim names | §13 |
| ARB_07, reuse | ISO/IEC 18013-5 and 23220-2 attributes, IANA claims (§1, §13) |
| ARB_11, ARB_12, legal category | `category` (§6) |
| ARB_13 to ARB_15, issuer identification (Annex V and VII, point b) | `issuing_authority`, `issuing_country`, `issuing_authority_identifier` (§6) |
| ARB_16, ARB_17, subject of the attributes (point c) | Section 2.2 of each rulebook |
| ARB_18, ARB_19, validity (point e) | `issue_date`, `expiry_date` and the MSO or SD-JWT VC validity (§10) |
| ARB_20, ARB_21, ARB_26, trust anchor location | `trust_anchor` (§6), mechanisms in §9 |
| ARB_27, PID | §8 and chapter 4 of each rulebook |
| ARB_28, ARB_34, binding | §8 |
| ARB_30, ARB_31, selective disclosure | §13 |
| Revocation (Topic 7) | §10 |

Annex V and VII point f (a unique identity code for the attestation) is not carried as an attribute in this version, because a stable identifier visible to every relying party would let them link presentations. It is an open question for the owner of the types.
