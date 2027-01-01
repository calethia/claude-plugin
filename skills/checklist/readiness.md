# Readiness review

The review turns one framework checklist into an ordered plan. Use it for requests such as
"get us ready for SOC 2". The review only reads. Do not write a file, start a run, change
Calethia, or open a pull request until the user asks for that step.

## 1. Read every item

1. Call `list_checklists`. Pick the framework that the user names. If the list does not hold it,
   say so and stop.
2. Call `list_checklist_items` with no `status` filter. Read every page through `next_cursor`.
3. Call `get_checklist_item` for each `open` or `expired` item. The review needs `rule` and
   `attestable`.

Without the MCP tools, use the CLI fallback in section 2 of [SKILL.md](SKILL.md). Read one item
with `calethia checklist show <framework ID> <item ID> --json`.

## 2. Report a stale sync first

Start the review with a stale sync, before the plan. A sync is stale in these cases:

- `sync.last_sync_failed` is true.
- A repository from `list_repositories` has a `sync_state` of `queued` or `running`, or a
  `last_sync_status` of `failed`.

Show the status of the sync. Calethia gives no sync time, so say that no sync time is available.
Never invent a time. Also report each entry of `sync.ignored_item_ids` and `sync.rejected_paths`.
If you cannot call `list_repositories`, say that you did not check the repositories.

## 3. Order the work

Group the `open` and `expired` items by checklist section. Then order them in these phases.
The `rule` kind of an item decides its phase and its closing path.

| Phase | Item | Closing path |
|-------|------|--------------|
| 1. Setup | `integration_connected` | Open `/integrations/<provider>/connect` on the organization URL, or use `calethia:setup`. The URL uses hyphens, such as `google-workspace`. |
| 1. Setup | `repository_connected` | Use `calethia:setup` to connect the policy repository. |
| 1. Setup | `endpoint_devices_reported` | Connect Jamf, Intune, or Google Workspace on its connect page. Then run the policies. |
| 2. Scope | `scope_declared` | Write `checklists/<slug>/scope.py`. The item completes after a repository sync applies the file. |
| 3. Documents | `document_attests` | Write the document in the policy repository, or link or generate it, with the document step of `calethia:write-policy`. Then an organization owner or admin approves it. A dashboard upload records the approval of the uploader. |
| 3. Documents | `document_approved` | Write the document that `document_key` names with `calethia:write-system-description`. Then an organization owner or admin approves it in Documents and resolves each open contradiction. |
| 4. Inventories | `requirement_tested` | Use `calethia:write-policy`. Vendor items need `vendors/<slug>.py` files. People items need `people/<slug>.py` files. |
| 4. Inventories | `requirement_covered` | Use `calethia:write-policy` with the requirement ID from the rule. |
| 5. Recurring activities | `access_certification_completed` | Complete an access review in the Calethia dashboard. |
| 5. Recurring activities | `attestable` true and no rule | See the list below. |
| 6. Auditor | `engagement_active` | An administrator records the audit engagement in the dashboard. |

The auditor engagement item goes last, although its section is the scope section.

For an attestable item, do the activity first:

- `risk-assessment-completed`: use the `run-risk-assessment` skill.
- `incident-response-tabletop-completed`: use the `run-ir-tabletop` skill.
- `vendor-review-completed`: use the `review-vendors` skill.

Name one of these three skills only when the session lists it. Otherwise, the user does the
activity and keeps the result as an approved document.

For every other attestable item, keep the result of the activity as evidence. Use
`calethia evidence upload` only when `calethia evidence upload --help` succeeds. Otherwise, add
the file as a document in Calethia. Then attest the item as section 5 of [SKILL.md](SKILL.md)
describes. Cite `doc:<document key>` in each attestation, also after an upload.

When an item does not apply, the closing path is a `NotApplicable` state with a reason. Ask the
user for the reason. Write the state with `calethia checklist skip` only when the user asks.

## 4. Decisions for the audit firm

List these decisions before the plan. The user confirms them with the audit firm before work
starts. Do not answer them for the user.

- Type I or Type II, and the audit period for Type II.
- Whether the firm requires a penetration test.
- How a small team shows segregation of duties.
- Which subservice organizations the report carves out.
- Whether the firm accepts the Calethia signed export. `calethia evidence export <run>`
  downloads the signed evidence of one run. `calethia:export-controls` writes a CSV of control
  status, which carries no signature.

## 5. Output

Use this order:

1. Sync warnings, if any.
2. Decisions for the audit firm.
3. The phases in order. Under each phase, list the items by section: ID, title, status, and
   closing path. Omit an empty phase.
4. The first item that the user can start now.

End with a question that asks which item to start.
