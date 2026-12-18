# Vendor review reference

## Vendor file fields

A vendor file `vendors/<slug>.py` holds one `Vendor(...)` literal. The review reads and edits
these fields:

| Field | Use in the review |
|-------|-------------------|
| `name` | The vendor name in the table and the memo |
| `criticality` | `high`, `medium`, or `low`. High criticality vendors need a current report |
| `attestation` | `VendorAttestation(kind, period_end, evidence)` or `None` |
| `dpa` | `EvidenceFileRef("<sha256>")` when signed, or `None` |
| `last_reviewed` | Set to the review date |

A vendor file accepts only these imports: `from datetime import date`, `from calethia.vendors import Vendor, VendorAttestation`, and `from calethia.checklists import EvidenceFileRef`. `attestation.kind` is `soc2_type1`, `soc2_type2`, `iso27001`, or `other`. `period_end` is the last
day the report covers. Edit no other field.

## Expiry rule

A high-criticality vendor is expired when `attestation` is `None`, or when `period_end` is more
than twelve months before the review date. A vendor is expiring soon when `period_end` falls
within 60 days of the twelve-month limit. A subservice vendor needs the same current report.

## Memo layout

`vendor-review-<YYYY-MM-DD>.md` holds:

1. The date, the engineer who ran the review, and the number of vendors read.
2. One line for each vendor, in this form:
   `- <slug> (<criticality>): <outcome>; report period end <date or none>; DPA <signed|none>`
   where the outcome is `new report filed`, `no new report`, `reviewed, report current`, or
   `skipped, file did not parse`.
3. A section `Open items` with one bullet for each complementary user entity control: the vendor,
   the control text, the report page, and an owner when the engineer names one. State
   `No complementary user entity controls were provided` when the list is empty.

Put no credential, secret, or personal data in the memo. Name a person by role or work email
address.
