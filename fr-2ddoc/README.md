# French 2D-DOC documents as mobile attestations

**Status:** working draft 0.2 (17 November 2026), proposal to the French administration, not submitted
**Formats:** mdoc (ISO/IEC 18013-5, ISO/IEC 23220) first, SD-JWT VC mapping second

> Every `fr.gouv.*` identifier in these documents is provisional. Naming, ownership and publication are decisions for the French administration.

## Why

2D-DOC (the ANTS specification for a signed barcode printed on a document) already gives France a signed, machine-readable version of documents people are asked for every day: tax notices, proofs of address, driving licence statements. Relying parties scan a code, check a signature and read structured fields.

The same data can be issued as attestations in a wallet (the EUDI wallet, France Identité, or another conforming wallet). The holder then discloses only the fields a relying party asks for, the attestation is bound to the holder's device, and the relying party receives it without a camera, a PDF or OCR. These rulebooks propose a data model for that move, one per family of 2D-DOC types, starting with the types relying parties read most.

## Rulebooks

| Rulebook | Doctype | 2D-DOC types covered |
|---|---|---|
| [Income tax notice](income-tax-notice.md) | `fr.gouv.ants.income_tax_notice.1` | 04, 18, 24, 27, 28 |
| [Driving licence record](driving-record.md) | `fr.gouv.ants.driving_record.1` | AB |
| [VTC vehicle badge](vtc-vehicle-badge.md) | `fr.gouv.ants.vtc_vehicle_badge.1` | A3 |
| [T3P driver card](t3p-driver-card.md) | `fr.gouv.ants.t3p_driver_card.1` | A5 |
| [Proof of address](proof-of-address.md) | `fr.gouv.ants.proof_of_address.1` | 00, 01 |

Candidates for a second batch: payslip (06), favourable decision on a work authorisation application (15), mobility inclusion card (A2), driving test pass certificate (AD).

Each rulebook follows the [ARF attestation rulebook template](https://github.com/eu-digital-identity-wallet/eudi-doc-attestation-rulebooks-catalog/blob/main/template/attestation-rulebook-template.md) (version 1.5): attributes defined independently of the format, then the mdoc and SD-JWT VC encodings, usage, trust anchors, revocation and compliance, with an issuance annex.

[Conventions](conventions.md) shared by all the rulebooks: identifiers, data types, names, postal addresses, amounts, common metadata (`category`, issuer identification, trust anchor), provenance (the 2D-DOC an attestation was issued from), holder binding, trust anchors, revocation, issuance and the compliance table against ARF Topic 12.

## Issuance model

The State defines the attestation types. The issuer of an attestation, named in `issuing_authority` and identified by the certificate that signs it, is either:

- the organisation that signs the 2D-DOC (DGFiP, ANTS, an energy supplier), issuing under its own name, or
- an attestation provider that verifies the 2D-DOC the holder presents (signature, certificate in the ANTS trust list, document type and required fields) and issues an attestation carrying its fields.

In both cases the issuance can be operated by an issuance platform on the issuer's behalf, with signing keys held for the issuer ([Conventions §11](conventions.md#11-issuance)). An organisation that signs 2D-DOC today does not have to run wallet issuance (OpenID4VCI, MSO signing, status lists) itself to issue these attestations.

The data model is the same whoever the issuer, so a relying party asks for one doctype. When the attestation was issued from a 2D-DOC, a provenance namespace names the document and its signer ([Conventions §7](conventions.md#7-provenance)).
