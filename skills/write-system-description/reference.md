# System description reference

## Sections and sources (DC 200)

DC 200 is the AICPA guidance for the description criteria of a system description. Each row gives
the sources that may fill a section of the `system-description` prose.

| Section | Sources |
|---------|---------|
| Services Provided | `documents/**/*.py` and their prose, `list_documents`, the user |
| Principal Service Commitments and System Requirements | Policy files, `list_documents`, the user |
| System Components, Infrastructure | `list_connections`, `get_setup_status`, `vendors/*.py` of cloud providers |
| System Components, Software | `list_connections`, `list_policies`, `vendors/*.py` |
| System Components, People | `people/` when present, the user |
| System Components, Procedures | Policy files, `list_documents` |
| System Components, Data | `data_categories` of each vendor file, the user |
| System Boundaries | `checklists/soc2/scope.py` categories, `list_connections` |
| Subservice Organizations and the Carve-Out Method | `vendors/*.py` |
| Complementary Subservice Organization Controls | Vendor attestation reports, the user |
| Complementary User Entity Controls | Customer-facing documents, the user |
| Incidents | The user. Never infer an incident |
| Significant Changes | The user, the repository history when the user asks for it |

## Declaration

By default, `documents/system_description.py` declares the document, and `body_file` names the
prose. An existing declaration can have another path, another `body_file`, or an inline `body`:
keep its form.

```python
from calethia.documents import PolicyDocument

DOCUMENT = PolicyDocument(
    key="system-description",
    title="System Description",
    owner="Security Team",
    covers=(),
    review_months=12,
    body_file="system-description.md",
)
```

`documents/management_assertion.py` has the same form, with the key `management-assertion`.

## Carve-out method

Under the carve-out method, the description names each subservice organization and the services
that it provides, and excludes the controls of that organization from the system. The description
then states the complementary subservice organization controls (CSOCs) that the subservice
organization must operate for the service commitments to hold. Under the inclusive method, the
description includes the subservice organization's controls. Use the carve-out method unless the
user states the inclusive method.

For each in-scope vendor, list its name and service from `services` of the vendor file. Then
split by the `subservice` field:

1. `subservice = True` under the carve-out method: write that the description excludes its
   controls, and write each CSOC that its SOC 2 report lists.
2. `subservice = True` under the inclusive method (the user states it): write that the
   description includes its controls. Skip the CSOC statement.
3. `subservice = False`: list the vendor and its service only. Write no exclusion statement.

When no report is on file, or the report gives no CSOC, add an open question for each in-scope
vendor in this form: `<vendor name>: which controls must it operate for the commitments to hold,
and does its report list them?`

## Open questions layout

```markdown
## Open questions

- Services Provided: <question>
- <vendor name>: <question>
```

Order the questions as the sections appear. Each question names its section or vendor.
