# Vendor review reference

## Vendor file fields

A vendor file `vendors/<slug>.py` holds one `Vendor(...)` literal.

| Field | Use in the review |
|-------|-------------------|
| `name` | The vendor name in the table and the memo |
| `criticality` | `high`, `medium`, or `low`. High criticality vendors need a current report |
| `report_url` | Optional. The https page where the vendor offers its report, or `None`. It stays when `attestation` is `None` |
| `attestation` | `VendorAttestation(kind, period_start, period_end, expires_on, evidence)` or `None`. `period_start` and `expires_on` are optional |
| `subprocessor` | Optional `Subprocessor(...)` disclosure for the Trust Center, or `None`. Leave it as authored during the review |
| `dpa` | `EvidenceFileRef("<sha256>")` when signed, or `None` |
| `last_reviewed` | Set to the review date |

A vendor file accepts imports of `date` from `datetime`, `Subprocessor`, `Vendor`, and
`VendorAttestation` from `calethia.vendors`, and `EvidenceFileRef` from `calethia.checklists`.
`attestation.kind` is `soc2_type1`, `soc2_type2`, `iso27001`, or `other`. `period_start` and
`period_end` are the first and last day the report covers, and `period_start` must not be after
`period_end`. `expires_on` is the expiry date that the report or the vendor states, such as the end date of
an ISO 27001 certificate. Omit an optional date that is unknown. `report_url` must not hold a user
name, a password, or a token in its query, such as a signed download link. Edit only `report_url`,
`attestation`, and `last_reviewed`.

## Expiry rule

The expiry date of a report is `expires_on` when the file sets it. Otherwise it is twelve months
after `period_end`. A high-criticality vendor is expired when `attestation` is `None`, or when the
expiry date is before the review date. A vendor is expiring soon when the expiry date is on the
review date or within the 60 days after it. A subservice vendor needs the same current report.

## Memo layout

`vendor-review-<YYYY-MM-DD>.md` holds:

1. The date, the engineer who ran the review, and the number of vendors read.
2. One line for each vendor, in this form:
   `- <slug> (<criticality>): <outcome>; report period end <date or none>; report expiry <date or none>; DPA <signed|none>`
   where the outcome is `new report filed`, `no new report`, `reviewed, report current`, or
   `skipped, file did not parse`.
3. A section `Open items` with one bullet for each complementary user entity control: the vendor,
   the control text, the report page, and an owner when the engineer names one. State
   `No complementary user entity controls were provided` when the list is empty.

Put no credential, secret, or personal data in the memo. Name a person by role or work email
address.
