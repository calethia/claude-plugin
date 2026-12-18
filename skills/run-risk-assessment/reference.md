# Risk assessment reference

## Register columns

`risk-register-<YYYY-MM-DD>.csv` has one header row and these columns, in this order:

| Column | Content |
|--------|---------|
| `id` | `R-001`, `R-002`, and so on |
| `category` | `standard`, `fraud` (CC3.3), or `change` (CC3.4) |
| `asset` | The system, data set, or process at risk |
| `threat` | What can go wrong, in one sentence |
| `likelihood` | `low`, `medium`, or `high`, or the scale of the risk assessment policy |
| `impact` | `low`, `medium`, or `high`, or the scale of the risk assessment policy |
| `treatment` | `mitigate`, `accept`, `transfer`, or `avoid`, with the control or action |
| `owner` | The person who owns the treatment |
| `source` | What the row came from: a connection, a vendor, a document, or `engineer` |

Use the scale of the risk assessment policy when the policy defines one. Score no row with a
number. Quantitative risk scoring is out of scope.

## Required rows

- At least one row with `category` set to `fraud`. It covers CC3.3.
- One row with `category` set to `change` for each change since the last assessment. It covers
  CC3.4. With no earlier assessment, write no `change` row, and say in the summary:
  "No earlier assessment exists, so no changes since the last assessment are recorded."

## Proposing rows

- Propose one row for each connected system that holds customer data or grants access.
- Propose one row for each vendor that processes customer data.
- Propose rows from the gaps that the risk assessment policy names.
- Label each proposed row with its `source`. The engineer confirms or changes every row.

## File rules

- A spreadsheet reads a cell that starts with `=`, `+`, `-`, or `@` as a formula. Prefix such a
  cell with a single quote character.
- Do not put a credential, a secret, or personal data in a cell. Name a person by role or by
  work email address.
- The summary `risk-assessment-<YYYY-MM-DD>.md` holds: the date, the scope, the inputs that were
  read, the row counts by `category` and `treatment`, the fraud rows, the change rows or the
  statement for no earlier assessment, the open risks that carry the treatment `accept`, and the
  name of the engineer who confirmed the rows.
- Keep the two files outside the policy repository. The attestation cites them by SHA-256.
