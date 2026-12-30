# Live mappings and documents through the MCP server

The plugin registers the Calethia MCP server. When the server is connected, its tools read
the organization's frameworks, controls, and documents on the customer's install. A key with
`documents:write` can also link or generate narrative policy documents. Authoring stays local:
write the `@policy` file or the policy document in the repository, lint it, and commit it. No MCP
tool creates or changes a policy.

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
for it. Close it with a document.

Call the `list_documents` tool first, and follow `next_cursor` until it is null. Each item gives
the document key as `id`, the `source`, and the `controls` that the document covers. The
`get_document` tool returns the metadata of one document by its key. If a listed document already
covers the control, tell the user and do not add a second one. To move that document to the
repository, declare it with the same key. When the tool is absent, ask the user which documents
and keys the organization already has. Then choose a route:

1. Write the document in the policy repository. Prefer this route.
2. Link a document that the customer wants to keep in Google Drive or Confluence.
3. Generate the SOC 2 document set.

### Write the document in the repository

The document is a Python declaration in `documents/<name>.py`, with its prose in a Markdown or PDF
file under `documents/`. The commands work on local files, and the document reaches Calethia
through Git, so this route needs no `documents:write` scope. The organization needs a connected
policy repository. Without one, use `calethia:setup`. Run each command at the repository root.

1. Check the CLI with `calethia document declare --help` and `calethia document new --help`. When
   a command fails, or the help of `new` lists no `--organization` option, the CLI is too old.
   Give the upgrade command for the user's installer, such as
   `uv tool install --upgrade "calethia[mcp]"`, and check again.
2. Choose the document key. If `list_documents` shows the key with a `source` other than
   `repository`, ask the user before you declare it. Without the tool, ask the user whether
   Calethia already holds a document with the key, and ask before you declare one that it holds,
   unless the user says that its source is `repository`. The repository takes that document over at
   the next sync: the declaration replaces its title, review cadence, frameworks, and mappings,
   Calethia stops reading the earlier source, and the document cannot move back. If the `source`
   is `repository` and this repository does not declare the key, another repository can own it.
   A sync refuses such a key, so choose another one.
3. Create the declaration. For a new document, start from a template:

   ```bash
   calethia document new access-control-policy --organization "<organization name>" --owner "<owner>"
   ```

   The command writes `documents/access_control_policy.py` and
   `documents/access-control-policy.md`. `calethia document new --help` lists the templates, and
   `--key` sets another document key. For a `.md` or `.pdf` file that exists, `declare` takes the
   key from the file name without its extension. Ask the user, move the file under `documents/`,
   name it after the key from step 2, and declare it. To keep another file name, repeat step 2 for
   that name first, because it becomes the key:

   ```bash
   calethia document declare documents/access-control.md --owner "<owner>" --review-months 12
   ```

   When no template fits, write the prose to `documents/<key>.md`, with the key from step 2, and
   declare that file. Never overwrite a file under `documents/`, with a move or with new prose. If
   the destination exists, ask the user whether to keep that file or to choose another key. Ask the
   user for the organization name and the owner. Never invent them.
4. Edit the prose and the declaration with the user. A declaration looks like this:

   ```python
   # documents/access_control.py
   from calethia.documents import Covers, PolicyDocument
   from calethia.frameworks import SOC2

   DOCUMENT = PolicyDocument(
       key="access-control",
       title="Access Control Policy",
       owner="Security Team",
       covers=(
           Covers(SOC2("CC6.1"), "least-privilege"),
           Covers(SOC2("CC6.3"), "identity-access-mgmt"),
       ),
       review_months=12,
       body_file="access-control.md",
   )
   ```

   - List in `covers` only the control aspects that the prose covers. `declare` writes an empty
     `covers`, so add each aspect yourself. A template lists its own aspects, so remove an aspect
     when you remove its text. Keep `covers=()` when the prose covers no aspect.
   - Write no title, owner, status, or date header in the prose. Calethia writes the title, the
     owner, and the review cadence from the declaration. The status and the date come from the
     approval.
   - Write each value as a literal. Calethia parses the file and never runs it.
   - Write only statements that match how the organization works. The prose of a template also
     names the owner and the review cadence, so change both places together.
5. Run `calethia lint` and fix each finding. `CAL046` lists the valid aspect keys of a control.
   `calethia document render <document key>` prints the text of a Markdown document as Calethia
   stores it.
6. Show the user the changed files, and offer one branch and one pull request. Ask before each
   commit, push, and pull request.

After the merge, the next repository sync imports the document. Then an organization owner or
admin approves it in **Documents** on the organization URL. A merged pull request is not an
approval. A later change to the text needs a new approval.

### Link or generate a document

- If the customer wants to keep the policy in Google Drive or Confluence, call the `link_document`
  tool with `url`, `source_kind` (`google_drive` or `confluence`), `title`, and the
  `frameworks` IDs that the document covers. If the user supplies a `document_key`, include it.
  Otherwise, Calethia derives the key from the title. The returned `id` is the stored key.
  The organization needs a connection for that source that can read the URL.
- If the user wants the complete SOC 2 set without files in the repository, call the
  `generate_document` tool. The tool takes no arguments, generates the Calethia-authored SOC 2
  document set, and can take a minute. The organization must have selected SOC 2.

Both tools change the organization. Ask the user before each call, and name the document or
the document set. Report the `audit_action` field of the result, which names the audit log
entry that the API recorded. A `conflict` error means that the link key is in use, that
the organization has not selected SOC 2, or that a document is no longer Calethia's to author. An `unprocessable` error means that the
connection cannot read the URL. Report the API's message, and do not retry with changed
values that the user did not give.

### A read-only key

The server registers `link_document` and `generate_document` only for a key with the
`documents:write` scope. When `list_documents` is present and the write tools are absent, the
key is read-only for documents. The repository route still works. Tell the user that you can read
the documents but cannot link or generate one with this key. For these two tools, point the
user to **Settings**, then **API Keys**, on the organization URL, to create a key with
`documents:write`. The user can also link or generate the document in the Calethia web app. When `list_documents` is also absent, the key lacks
`documents:read`, and the same page adds that scope.

The SDK templates in `calethia.documents` remain an importable library for template
authors. See [reference.md](reference.md#narrative-policy-documents-calethiadocuments).
