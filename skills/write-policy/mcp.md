# Live mappings and documents through the MCP server

The plugin registers the Calethia MCP server. When the server is connected, its tools read
the organization's frameworks, controls, and documents on the customer's install. A key with
`documents:write` can also link or generate narrative policy documents. Policy authoring stays
local: write the `@policy` file in the repository, lint it, and commit it. No MCP tool creates
or changes a policy.

Check the server first. Call the `whoami` tool, and read `scopes`. When the tools are absent,
the server is not configured or failed at startup. Use the SDK catalogs and tell the user that
the plugin README explains how to connect the server.

## Mapping suggestions

Use the live data to suggest the controls that a new policy should evidence. The SDK helpers
still decide what is valid.

1. Call the `list_frameworks` tool. Prefer the frameworks with `selected` set to true, because
   the organization tracks them. A `custom` framework has an id of the form `custom:<slug>`.
2. Call the `list_controls` tool, and follow `next_cursor` until it is null. Each item is a
   Common Controls Framework (CCF) control with its `coverage`. A control with null `coverage`
   is a gap that a new policy can close. So is a control whose `coverage.status` is
   `uncovered`, `failing`, `partial`, or `no_data`. A `covered` control needs no new mapping.
   A `coverage.coverage_basis` of `attested` means that approved documents cover the manual
   aspects, and no policy maps to the control.
3. Call the `get_control` tool for a candidate CCF control. Its `requirements` list the
   framework requirements that the control satisfies, for example SOC 2 `CC6.1`, with the
   crosswalk `strength`.
4. Suggest the mapping as SDK helpers, for example `frameworks=[SOC2("CC6.1"), CCF("access-mfa")]`.
   The CCF control id from the tools is the id that `CCF(...)` accepts. Choose only the
   controls that the check actually evidences.
5. Run `calethia lint policies/`. The SDK validates every control id at import time. When the
   live data names a control that the installed SDK rejects, keep the SDK result and tell the
   user to update the `calethia` package.

A requirement of a `custom` framework has no built-in helper. Tag the policy with the CCF
control that the framework pack maps to that requirement. The `list_requirements` tool lists
those CCF control ids for one framework. See `calethia:write-framework`.

The tools need the `frameworks:read` scope. When `list_controls` is absent, the key lacks that
scope. Say so, and fall back to `calethia.frameworks.get_framework_controls("SOC2")`.

## The document step

A narrative control is satisfied by a written policy document. Do not scaffold a `@policy`
for it. Close it with a document:

1. Call the `list_documents` tool to see the documents that the organization already has.
   The `get_document` tool returns one document by its `document_key`.
2. If the customer keeps the policy in Google Drive or Confluence, call the `link_document`
   tool with `url`, `source_kind` (`google_drive` or `confluence`), `title`, and the
   `frameworks` IDs that the document covers. If the user supplies a `document_key`, include it.
   Otherwise, Calethia derives the key from the title. The returned `id` is the stored key.
   The organization needs a connection for that source that can read the URL.
3. If the customer has no such document, call the `generate_document` tool. The tool takes no
   arguments, generates the Calethia-authored SOC 2 document set, and can take a minute. The
   organization must have selected SOC 2.

Both tools change the organization. Ask the user before each call, and name the document or
the document set. Report the `audit_action` field of the result, which names the audit log
entry that the API recorded. A `conflict` error means that the link key is in use, that
the organization has not selected SOC 2, or that a document is no longer Calethia's to author. An `unprocessable` error means that the
connection cannot read the URL. Report the API's message, and do not retry with changed
values that the user did not give.

### A read-only key

The server registers `link_document` and `generate_document` only for a key with the
`documents:write` scope. When `list_documents` is present and the write tools are absent, the
key is read-only for documents. Tell the user that you can read the documents but cannot link
or generate one with this key. Point the user to **Settings**, then **API Keys**, on the
organization URL, to create a key with `documents:write`. The user can also link or generate
the document in the Calethia web app. When `list_documents` is also absent, the key lacks
`documents:read`, and the same page adds that scope.

The SDK templates in `calethia.documents` remain an importable library for template
authors. See [reference.md](reference.md#narrative-policy-documents-calethiadocuments).
