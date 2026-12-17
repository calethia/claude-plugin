# PBC response reference

## Response columns

Write these columns, in this order, with one response row for each request row.

| Column | Value |
|--------|-------|
| `row` | The row number of the request in the input sheet, header row excluded. |
| `request_id` | The request ID cell, or empty when the list has no ID column. |
| `request` | The request text, copied from the input. |
| `status` | `answered`, `partial`, `no evidence found`, or `error`. |
| `answer` | One plain-language answer. Name the records and state what they show. |
| `controls` | The framework and control IDs, such as `SOC2 CC6.1`, separated by `; `. |
| `evidence` | Evidence IDs, run numbers, document keys, and checklist item IDs, separated by `; `. |
| `links` | The links from the link rules below, separated by `; `. |

Use `partial` when the records answer only part of the request, and say which part is open.
For `no evidence found`, write the answer as `no evidence found. Closest control: <framework>
<control ID>, <title>. <reason>.` Use `error` when a tool call failed or returned a partial
result. Name the failed tool in the answer.

## Matching steps

1. Read the request. Note a named framework, a control ID (such as `CC6.1`), a system, a
   period, and the kind of item: a policy document, a configuration, a list or population, or a
   statement.
2. Call the `list_frameworks` tool. Use the framework that the request or the user names.
   When the list names none, ask the user once for the framework of the audit.
3. Call the `list_requirements` tool for the framework. Match the control ID, or match the
   request text to the requirement `title`. Each requirement gives its `ccf_control_ids`.
   Call the `get_control` tool for a CCF control to read its `requirements` and `coverage`.
   The `list_controls` tool lists every CCF control with its coverage.
4. Call the `list_findings` tool with `query.framework` and `query.control_id`. Set
   `control_id` to the framework requirement ID, such as `CC6.1`, not a CCF control ID. Report the
   count of each `status`. Report each `fail` and `needs_review` finding, and each active
   `waiver`.
5. For signed evidence of a finding, call the `get_evidence` tool with `path.evidence_id` set to
   the finding's `execution_id`. The evidence `external_id` equals the execution ID. Record the
   evidence ID, `event_timestamp`, and `signature.status`. When `body` is null, the record has
   no signed body. Say so.
6. Call the `list_documents` tool. Match a document whose `controls` list names the framework and
   control, or whose `title` matches the request. Report `approval.state`: `approved_current` (the
   current version is approved), `not_approved` (no approval exists), `pending_effective` (the
   current version is approved, but not yet effective), or `approval_stale` (the approved content
   does not match the current version).
7. With `checklists:read`, call the `list_checklists` tool, then the `list_checklist_items` tool
   for the framework with no `status` filter. Call the `get_checklist_item` tool for an item
   whose `requirements` or title match. Report the `status`, the `basis`, the attester, the
   `attested_on` and `valid_until` dates, and the `evidence` references. Report an `expired`
   item as expired.
8. For a population or sample request, call the `list_runs` tool and choose the completed runs in
   the requested period. Call the `list_executions` tool with `path.run_id` set to the run
   `external_id`, and the `list_evidence` tool with `query.run_id`. Cite the run by its
   `org_run_number` and its dates. Give the count of executions and evidence records. The answer
   states that the population is the set of signed evidence records and that the auditor selects
   the sample from it.
9. When no record matches after steps 2 to 8, use the requirement or control with the closest
   title as the closest control, and write the `no evidence found` answer.

## Link rules

Build each link from the `install_url` of the `whoami` tool. Never guess a path or an ID.

| Record | Link |
|--------|------|
| Signed evidence with a `body` | `<install_url>` followed by the `body.download_url` API path from the `get_evidence` tool, such as `/external/v2/evidence/<evidence ID>/body`. Say in the answer that a request to the link needs an API key with `evidence:read`. |
| Linked document with a `source_url` | The `source_url`. |
| Other document | `<install_url>/dashboard/documents`. Name the document title and key in the answer. |
| Checklist item | `<install_url>/dashboard/checklists/<framework ID>`, with the framework ID URL-encoded. |
| Control | `<install_url>/dashboard/controls`. Name the framework and control ID in the answer. |
| Run or execution | No link. Cite the run number and dates as text. |

Never write a download URL that has a `download_url_expires_at` value, such as an evidence
artifact URL. Such a URL stops working.

## Formula rule

A spreadsheet can run a cell that starts with `=`, `+`, `-`, or `@` as a formula. Before you
write a cell, check its first character. If the cell starts with `=`, `+`, `-`, `@`, a tab, or a
carriage return, put a single quote (`'`) before the value. Apply the rule to every column,
including the copied request text.
