---
name: write-framework
description: Author your own Calethia compliance framework as typed Python. Use when turning a bespoke requirement list (an internal security baseline, a customer or regulator control set) into a framework package, scaffolding with `calethia framework new`, importing a CSV with `calethia framework import`, mapping your controls onto the Common Control Framework with `CcfMapping` and `CCF("...")`, or linting a pack with `calethia framework lint`. Applies in any repo that holds Calethia policies (a `frameworks/` directory or Python files importing `calethia`).
---

# Authoring a Calethia framework

A Calethia framework is a small package of typed Python that lives in your own Git
repository. You declare your requirement list and, optionally, a crosswalk that maps each
requirement onto the Common Control Framework (CCF). The platform never runs your module:
it reads the source statically and rebuilds a read-only projection keyed to your commit.

Goal: go from a bespoke requirement list to a **lint-clean** framework pack that the
platform accepts at sync time.

## Workflow

1. **Scaffold or import** a pack under `frameworks/<slug>/`.
2. **Fill in the requirements** as `Control(...)` literals in `framework.py`.
3. **Map onto the CCF** with `CcfMapping(...)` rows in `mapping.py`.
4. **Lint until clean** with `calethia framework lint`.
5. **Commit and open a pull request.** Mutation is a commit, not an API call.

## 1. Scaffold or import

Scaffold a brand-new, lint-clean pack:

```bash
calethia framework new acme_baseline
```

Import a requirement list from a CSV (offline, CSV only; convert xlsx or Sheets to CSV
first):

```bash
calethia framework import requirements.csv --slug acme_baseline
```

`import` writes `framework.py` from the CSV rows. A later re-import with `--force`
overwrites `framework.py` and **preserves** `mapping.py`, so your crosswalk is never
clobbered. Use `--column-map "Src=id,..."` to remap source headers onto
`id`, `title`, `description`, and `category`.

The `slug` is your package identity. It must be a lowercase Python identifier matching
`^[a-z][a-z0-9_]{1,39}$` (2 to 40 characters), and it must equal the package directory
name. A slug that collides (casefolded) with a bundled framework name is rejected, so pick
a name of your own.

## 2. The package format

A pack is two modules.

`framework.py` binds `FRAMEWORK` to one `CustomFramework`:

```python
from calethia.frameworks.authoring import Control, CustomFramework

FRAMEWORK = CustomFramework(
    slug="acme_baseline",
    title="Acme Security Baseline",
    version="2026.1",
    description="Internal control requirements for production systems.",
    controls=[
        Control(
            id="REQ-14",
            title="Encryption at rest",
            description="All data stores must encrypt data at rest.",
        ),
        Control(
            id="REQ-15",
            title="Backup protection",
            description="Backups must be encrypted at rest and restore-tested each quarter.",
        ),
        Control(
            id="REQ-16",
            title="Media disposal",
            description="Destroy data on storage media before disposal.",
        ),
    ],
)
```

`mapping.py` (optional) binds `MAPPING` to a list of `CcfMapping` rows:

```python
from calethia.ccf import CCF
from calethia.frameworks.authoring import CcfMapping

MAPPING = [
    CcfMapping(
        control_id="REQ-14",
        ccf=CCF("crypto-at-rest"),
        strength="equivalent",
    ),
    CcfMapping(
        control_id="REQ-15",
        ccf=CCF("crypto-at-rest"),
        strength="partial",
        rationale="Encryption at rest covers the backup encryption part only. "
        + "The quarterly restore test needs separate evidence.",
    ),
]
```

Fields:

- `CustomFramework(slug, title, version, description, controls=[])`. `version` is your own
  opaque content version. `controls` is a list literal of `Control(...)`.
- `Control(id, title, description, category=None)`. `id` must match `^[!-~]{1,64}$`
  (printable ASCII, no whitespace) and be unique within the framework.
- `CcfMapping(control_id, ccf, strength, provenance="authored", rationale="")`.
  `control_id` names a `Control.id` in the same framework. `strength` is `"equivalent"`
  or `"partial"`. `provenance` defaults to `"authored"`.

A mapping row states a relationship between your requirement and a CCF control. Coverage
needs more than the row: a policy behind the CCF control must run and observe the requirement.
The platform takes the weaker of the row strength and the strength of the policy tag. A control
you never map stays **uncovered**, and that state is correct when no evidence supports a row. A
mapping marked `provenance="suggested"` does **not** count toward coverage; only `authored`
mappings do. Calethia does not generate mappings for you.

### Justify each mapping row

Write the justification before you add a row, and keep it in the `rationale` or the pull
request. Record the versioned source: your framework `version` and the exact requirement ID and
text. Record the evidence scope of the policies behind the CCF control: the provider, the
resource type, the population, the operation, and the threshold.

The example pack shows the three cases:

- REQ-14 maps to `crypto-at-rest` as `equivalent`. The requirement and the CCF control both ask
  for encryption of stored data. The row is correct only while the policies behind the control
  observe every data store in scope.
- REQ-15 maps as `partial`, with a `rationale`. Encryption proves the backup encryption part.
  No encryption check proves a restore test.
- REQ-16 has no row. Encrypted media that is still readable passes an encryption check, so the
  check proves nothing about data destruction. Leave the requirement unmapped.

A row alone grants no coverage. A shared topic or a similar name is not evidence. An
`equivalent` row also does not widen a policy. If the policies behind `crypto-at-rest` observe
only one resource type, such as EBS volumes, write `partial` until policies observe the other
data stores.

## 3. The static-only dialect

The platform reads your module with an AST-only extractor and never executes it, so each
module may contain only imports from `calethia.frameworks.authoring` and `calethia.ccf`,
one module-level assignment to the required binding, and literals or calls to the known
constructors. These constructs are rejected:

- f-strings (`title=f"Requirement {n}"`)
- name references or shared constants (`description=SHARED`)
- list, dict, or set comprehensions
- conditional expressions (`x if c else y`)
- positional arguments, `*args`, `**kwargs`, or a duplicate keyword

Rewrite each with a plain literal and keyword arguments only. One accepted convenience:
`"a" + "b"` concatenation of string **literals** is allowed, so a long description can span
several quoted pieces.

`calethia framework lint` runs the identical extractor the platform runs at sync time, so a
lint-clean pack syncs cleanly:

```bash
calethia framework lint frameworks/acme_baseline --output text
calethia framework lint frameworks/acme_baseline --output json
```

Every failure carries a stable, machine-readable `FrameworkErrorCode`, so `--output json`
is a contract you can build on.

## 4. Bounds

Each bound is a hard, named validation failure, never a silent truncation:

| Bound | Value |
| --- | --- |
| Module size | 1 MiB per module |
| Controls per framework | 1000 |
| CCF mappings per control | 25 |
| Control-id length | 64 characters, printable ASCII, no whitespace |
| Frameworks per repo | no cap |

## 5. Live mappings and documents through the MCP server

The plugin registers the Calethia MCP server. When its tools are available, use them to
suggest the crosswalk. The tools need a key with `frameworks:read`.

- Call the `list_frameworks` tool before you pick a slug. A `custom` framework has an id of
  the form `custom:<slug>`, so a listed id shows a slug that is already in use. After a
  commit syncs, the same tool reports the pack's `sync_status` and `commit_sha`.
- Call the `list_controls` tool, and follow `next_cursor` until it is null. Each item is a
  CCF control. The `id` is the value that `CCF("...")` accepts in a `CcfMapping` row.
- Call the `get_control` tool for a candidate control. Its `requirements` show the platform
  framework requirements that the control already satisfies, with the crosswalk `strength`.
  Compare them with your requirement text before you choose `"equivalent"` or `"partial"`.

Each suggestion from the tools is input for your review. Write it as an `authored` mapping
only when you agree that the control satisfies the requirement, and run
`calethia framework lint` after each change. When the tools are absent, the server is not
configured, or the key lacks `frameworks:read`. Say so, and map from the CCF catalog in the
SDK.

A requirement that a written policy satisfies needs a document, not a policy. Prefer to write the
document in the policy repository with `calethia document new` or `calethia document declare`, as
the document step of `calethia:write-policy` describes. `Covers` accepts only the helpers of the
built-in frameworks, so a declaration cannot name your custom framework. To record the custom
framework on a document, call the `link_document` tool after the pack syncs, with `frameworks` set
to `["custom:<slug>"]` and a Google Drive or Confluence document. Call the `generate_document` tool
for the SOC 2 document set. Both tools change the organization, so ask the user before each call. A
key without `documents:write` cannot call either tool. Tell the user that the key is read-only for
documents, and point to **Settings**, then **API Keys**, to create a key with that scope.

## 6. Commit and open a pull request

There is no create-framework or import endpoint. Your Git repository is the source of
truth: commit the pack, open a pull request, and once the commit syncs the framework
appears in framework selection and its controls appear in the coverage views. The platform
rebuilds a projection keyed to the commit, so the same commit always yields the same
projection. Calethia never receives your requirement list out of band, never sees it
before the commit, and never validates it against an external standard.
