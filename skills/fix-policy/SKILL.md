---
name: fix-policy
description: Diagnose and fix failing Calethia policies. Use when `calethia lint` reports CAL001–CAL054 findings, when `calethia run` shows FAIL, ERROR, or NEEDS_REVIEW results (including AI policies that use calethia.ai), when a calethia CI lint step fails, or when the user asks why a compliance policy is failing. Covers static lint fixes, distinguishing real violations (FAIL) from execution problems (ERROR, e.g. missing credentials), and remediation — without ever weakening a check to make a failure disappear.
---

# Fixing Failing Calethia Policies

Two distinct failure surfaces — triage which one you're looking at first:

1. **`calethia lint` findings** — static problems in the policy *source* (bad decorator
   usage, bad ID format, unsafe error handling). Fixed by editing the policy file.
2. **`calethia run` results** — runtime outcomes. **FAIL** means real non-compliant
   resources were found; **ERROR** means the policy could not evaluate (credentials,
   permissions, bugs). These are never the same problem and never get the same fix.

## Hard rules

- **Never weaken a check to make a failure disappear.** No loosening assertions, raising
  thresholds, deleting checks, or converting `fail` to `skip`/`pass`. A failing policy
  that surfaces a real problem is the product working.
- Auto-apply only what lint marks `"fixable": true` (via `calethia lint --fix`). For
  everything else, explain the issue and propose a fix for the user to review.
- For ambiguous cases — "is this public S3 bucket intentional?" — **ask the user** instead
  of guessing. If a FAIL reflects an accepted risk, ask whether to add a documented
  exception (e.g. a scoped, commented skip with a ticket reference); don't silently alter
  the policy logic.
- Treat ERROR as an environment/execution problem, never as a violation — and never
  "fix" an ERROR by swallowing the exception (that's CAL011, see below).

## Accepted risks: draft a waiver

When the honest remediation is risk acceptance rather than a code change, draft a literal
`Waiver` declaration in the policy file, then run `calethia lint` before committing and opening
a pull request. Do not call an authenticated proposal endpoint. The Git repository is the source
of truth.

```python
from calethia.waivers import Waiver

Waiver(
    policy="aws.s3.bucket_encryption",
    resource="arn:aws:s3:::legacy-bucket",
    justification="The documented legacy migration accepts this bounded risk.",
    accepted_by="grc@example.com",
    expires="2026-12-31",
    ticket="GRC-123",
)
```

Use an explicit affected resource, a human-written justification, an approver, and a bounded
expiry. When no compensating control is known, omit `compensating_control`; flag that omission
for the GRC Engineer. Never invent a control. Commit the reviewed declaration and open a pull
request for the acceptance decision.

## Lint: usage and output

```bash
calethia lint policies/                    # human-readable
calethia lint policies/ --format json      # machine-readable (note: lint uses --format)
calethia lint policies/ --fix              # auto-fix import sorting; also runs
                                           # `ruff format` on linted files if installed
calethia lint policies/ --severity error   # errors only
```

Exit code 1 if any **error**-severity finding exists, else 0 (warnings don't fail the
exit code, but fix them anyway — CI templates lint on every push).

JSON shape:

```json
{
  "files_checked": 3,
  "errors": 1,
  "warnings": 2,
  "results": [
    {
      "file": "policies/mfa.py", "line": 12, "col": 1,
      "code": "CAL004", "severity": "error",
      "message": "...", "suggestion": "...", "fixable": false
    }
  ]
}
```

Text format is `path:line:col: CODE severity: message` with optional `Suggestion:` lines.

## The CAL codes

| Code | Severity | Fixable | What it means → how to fix |
|------|----------|---------|-----------------------------|
| CAL001 | error | no | Python syntax error (blocks all other checks) → fix the syntax first, then re-lint; other findings may appear after |
| CAL002 | error | no | Policy `id` doesn't match the required format → lowercase `[a-z][a-z0-9_]*` segments, ≥2 dot-separated, each starting with a letter (`aws.s3.bucket_encryption`) |
| CAL003 | error | no | `@policy` missing a required field → add the missing `id=`, `name=`, or `severity=` |
| CAL004 | error | no | Invalid `severity` value → use a `Severity` member: `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `INFO` |
| CAL005 | error | no | Unknown framework or invalid control ID → check the helper name (SOC2, CIS_AWS, CIS_GCP, CIS_Google, ISO27001, NIST_CSF, GDPR, HIPAA, PCI_DSS) and the control ID against the catalog (`get_framework_controls(name)`); never invent an ID |
| CAL006 | warning | no | Policy function missing return type hint → add `-> Result` |
| CAL007 | warning | no | Context parameter missing type hint → annotate the first param, e.g. `ctx: iam.Context` |
| CAL008 | warning | no | Missing docstring → add one describing what the policy verifies and why |
| CAL009 | warning | no | Duplicate policy ID across files → pick a new meaningful ID for one of them; if it's unclear which policy should keep the ID, ask the user — don't silently rename |
| CAL010 | warning | **yes** | `calethia` imports not sorted → run `calethia lint --fix` (this is the only auto-fixable code) |
| CAL011 | warning | no | Broad `except` swallows a collection failure → see below |
| CAL012 | error | no | Resource catalog declaration is invalid → correct the reported static declaration, import, or literal value in `policies/<provider>/config.py` |
| CAL013 | error | no | `applies_to` names an unknown environment → import and use an environment class declared by that provider catalog |
| CAL014 | warning | no | `applies_to` has no provider catalog → add `policies/<provider>/config.py`, or remove the unsupported environment declaration |
| CAL015 | error | no | Policy function declares more than one required positional parameter, or declares `*args` → keep the signature to either no parameters, or one required context parameter (e.g. `ctx: iam.Context`) plus any number of *defaulted* tunable parameters (e.g. `max_age_days: int = 90`); the runtime only ever calls `func(ctx)` or `func()` |
| CAL016 | error | no | Waiver misses a required field → add literal `policy=`, `justification=`, `accepted_by=`, and `expires=` values |
| CAL017 | error | no | Waiver resource scope is missing or ambiguous → provide exactly one explicit `resource=` or `resources=` declaration |
| CAL018 | error | no | Waiver justification is too short → explain the accepted risk in at least 24 non-whitespace characters |
| CAL019 | error | no | Waiver expiry is invalid, expired, or too far away → use a future ISO date within 366 days |
| CAL020 | error | no | Waiver resource scope uses an empty value or glob → name each affected resource ID explicitly without `*`, `?`, or `[` |
| CAL021 | error or warning | no | Waiver policy ID is not in the linted policy set → correct the ID or lint the waiver with its policy declarations; waiver-only runs report a warning |
| CAL027 | error | no | File declares more than one `@policy` → move each policy to its own file; hosted sync registers every ID once per `@policy`, so a multi-policy file fails with "Duplicate policy ID" |
| CAL028 | error | no | File calls a `calethia.ai` function, but its `@policy` has no `ai=` declaration → add `ai=AiRequirement(...)` from `calethia.ai`; without the declaration the runtime binds no AI client and the call fails with `AiNotConfiguredError` |
| CAL029 | error | no | The `@policy` can reach no `fail()` or `needs_review()` call, so it cannot report a violation → add a real verdict path, see below |
| CAL050 | error | no | Repository sync would refuse the extension package `extensions/<name>/` → correct the file and line that the message names: a required file, a limit, the manifest, the extension name, or a policy |
| CAL051 | error | no | `extensions/<name>/records.py` declares a record type that Calethia cannot read → correct the class or the field at the line |
| CAL052 | error | no | `extensions/<name>/checklist.py` is not valid → correct the declaration at the line |
| CAL053 | error | no | A file under `records/` is not a valid record of a declared type → correct the value or move the file to `records/<extension>/<type>/<name>.py`. Never invent a record value; ask the user for it |
| CAL054 | error | no | `extensions/<name>/pages.py` is not valid, or it names a record type or field that `records.py` does not declare → correct the page at the line |

When a lint run mixes fixable and non-fixable findings: run `--fix` once for the
fixable ones, then address the rest individually and explain each.

### CAL011 — the fail-closed doctrine

CAL011 fires when an exception handler masks a data-collection failure by `pass`ing,
`continue`ing, or returning empty/default data. A throttled or permission-denied API call
that silently becomes "no resources" produces a **wrong compliance verdict** — the policy
reports PASS/NOT_APPLICABLE on data it never saw.

```python
# BAD — CAL011: denied API call becomes "no buckets" becomes a wrong verdict
try:
    buckets = ctx.list_buckets()
except Exception:
    buckets = []

# GOOD — fail closed: record the failure so the run is ERROR, not a false PASS
try:
    buckets = ctx.list_buckets()
except ClientError as exc:
    ctx.error(f"Could not list buckets: {exc}")
    return ctx.result()
```

Also acceptable: re-raise, or record via `ctx.fail()` / `ctx.skip()` per-resource where
that's semantically right. CAL011 does **not** flag narrow excepts that re-raise or
record. Note CAL011 applies to every file lint discovers — any file containing `@policy(`
or importing `calethia`, so calethia-importing collection helpers are covered too, not
just policy files. (A helper module with no calethia import is outside lint's reach.)

### CAL029 — a policy needs a verdict path

CAL029 reports a `@policy` that stays green whatever the state of the system. The policy
can record PASS, SKIP, or ERROR, but no code path calls `fail()` or `needs_review()`.
The message is `Policy '<policy id>' has no fail() or needs_review() path, so it cannot
report a violation`.

The fix is a real verdict path. Find the condition that breaks the control and call
`fail(resource, message)` for it. When only a human can decide, call
`needs_review(resource, reason)`. Lint follows calls into helpers in the same file, in
`calethia.*`, and under the linted directories, so a helper that calls `fail()` counts.
CAL029 has no suppression. Never add a dead `fail()` branch only to clear the finding.
If the control has no observable failure condition, ask the user whether the policy
should exist. A census policy (`kind="census"`) records discovered resources and is
exempt.

## Run failures: FAIL vs ERROR

```bash
calethia run policies/ --output json       # note: run uses --output (lint uses --format)
calethia run policies/ --policy-id aws.iam.mfa_required
calethia run policies/ --preflight         # print required permissions, don't execute
```

Statuses: `PASS`, `FAIL`, `ERROR`, `TIMEOUT`, `NEEDS_REVIEW`, `NOT_APPLICABLE` (nothing
evaluated or skips only), `SKIPPED`. Exit codes: `0` clean, `1` at least one
FAIL/ERROR/TIMEOUT, `2` the run could not start (discovery/import/usage error — fix the
environment or the file, nothing was evaluated), `3` at least one NEEDS_REVIEW and no
FAIL/ERROR/TIMEOUT.

### FAIL — a real violation

The findings identify exactly which resources failed and why. For each FAIL:

1. Name the policy and the failing resources (`resources_failed`, per-finding
   `resource.resource_id` and `message`).
2. Propose remediation on the **resource/provider side** — start from the finding's
   `remediation` text (falls back to the policy's `remediation=`). E.g. "enable MFA for
   these 3 users", not "raise the allowed count to 3".
3. Only touch the policy source if the *check itself* is wrong (e.g. it compares the
   wrong field) — and then explain why the check was buggy, not merely strict. If the
   failure looks intentional/accepted, ask the user before adding any documented
   exception.

### ERROR — the policy couldn't evaluate

Missing credentials, insufficient permissions, unreachable APIs, or a bug in the policy
body (`error_message` / `error_details` carry the type, message, and traceback summary).
Say explicitly: **this is an environment or code problem — the resources were NOT
evaluated and are NOT known to be compliant or non-compliant.**

Checklist:
- Credentials: provider env vars (`AWS_*`, `GITHUB_TOKEN`, `OKTA_API_TOKEN`,
  `CLOUDFLARE_API_TOKEN`, …) or `--var KEY=VALUE` flags set?
- Permissions: run `calethia run --preflight` to list what the policies declare they
  need, and grant those scopes.
- Account targeting: `--account-id` correct?
- If the traceback points into the policy body: fix that bug (type errors, attribute
  typos) — that's a code fix, not a compliance question.

Never convert an ERROR into a PASS by catching the exception and returning an empty
result — that is exactly the CAL011 anti-pattern.

### Jamf Pro unknown data

A Jamf Pro `Computer` field is `None` when Calethia could not read the value, and
`unknown_fields` names those fields. The default policies fail a computer with unknown data
and put the reason in the finding details. A run ERROR in the form
`Jamf Pro configuration profiles could not be read; screen lock fields are unknown: <id> (<reason>)`
means that the API client could not read one or more configuration profiles. Every screen
lock field of the affected computers is then unknown. Give the API role read access to macOS
configuration profiles, or fix the named profile in Jamf Pro. `JamfAuthenticationError` with the reason
`authentication` means that Jamf Pro rejected the API client credentials. The reason
`provider_unavailable` means that Jamf Pro throttled the token request or was unavailable.
A `ProviderEnumerationError` with the reason `authorization` means that the API role lacks
the "Read Computers" privilege. **Unknown data never passes.** Never
treat a `None` field as healthy, and never filter out a computer because its data is
unknown.

### Slack ERROR with a reason code

A Slack policy reports a missing dataset as
`Slack dataset <dataset> is <status>: <reason>`. A default policy adds
`; requires <access>`, and that text names the plan tier or the token scope to grant.
For example, `Slack dataset approved_apps is unavailable: feature_not_enabled` means that
the workspace plan has no admin app API. `missing_scope` on an admin dataset means that
the Slack connection has no admin user token, so add one, on any plan. Fix the access in
the Calethia Slack connection, or accept that the control stays unevaluated on this plan. `two_factor` with
`not_an_admin` is expected on every plan until the Slack connection supports a
workspace-admin token. `incomplete data cannot prove compliance` means a `partial`
dataset, such as `page_cap`. **Unavailable data never passes.** Never catch
`DatasetUnavailableError` to record a pass or a skip. Never lower a threshold to turn the
ERROR into a PASS.

### Entra ID ERROR with a license or permission

An Entra ID default policy reports a dataset that the run did not collect as
`Entra ID dataset <dataset> is <status>: <reason>; requires <access>`. The status
`unavailable_license` with the reason `license` means that the tenant lacks the named
license. Conditional Access, MFA registration, and sign-in activity need Microsoft Entra
ID P1 (`entra_p1`). PIM schedules need Microsoft Entra ID P2 (`entra_p2`). The status
`denied` with the reason `permission` means that Microsoft Graph refused the read. Grant
the named Graph application permissions to the app in the Entra tenant. Buy the license,
grant the permission, or accept that the control stays unevaluated. **Unavailable data
never passes.** Never catch `DatasetUnavailableError` to record a pass or a skip, and never
treat a `None` field value as a pass.

## AI policies: NEEDS_REVIEW and AI errors

A policy that declares `@policy(ai=...)` asks a model to read a fact with `ai.ask` or
`ai.interpret`. The model never decides the verdict, so an AI problem never becomes a
pass. Triage the finding by its message:

- **`confidence below threshold`** (a `needs_review` finding). The model's confidence was
  below `min_confidence`. The details hold `confidence` and `min_confidence`. The
  observation never reached the policy code, so the resource has no verdict. A person
  decides the finding. **Never lower `min_confidence`, remove the `ai=` threshold, or
  record a pass to clear NEEDS_REVIEW** — that is weakening the check. To make later reads
  clearer, improve the input: wait for the right selector before the `Screenshot`, capture
  the page that shows the fact, or make the schema docstring and field `description`
  name the fact and its unit exactly. Ask the user before you change a threshold for any
  other reason.
- **`AI interpretation failed: <reason>`** (an `error` finding; the policy is ERROR).
  `details["reason"]` holds the fixed reason. `not_configured`: the bound client could not
  start a call. `rate_limited`: the provider throttled the call; wait, then re-run. `cap_exceeded`: the
  policy passed a run cap that `details["cap"]` names. For `max_calls` or `max_tokens`, find the
  loop that calls the model, or raise `max_calls` or `max_tokens` in `AiRequirement` when each
  call is needed. For `call_timeout`, re-run later or pick a faster model. `model_error`: the
  provider call failed or the model refused. `schema_invalid`: the model output did not
  fit the schema; simplify the schema and check its field types. `image_missing`: the
  capture has an empty screenshot; fix the capture steps.
- **`AiNotConfiguredError`** (policy ERROR). The policy calls `calethia.ai` without an
  `ai=` declaration (lint reports CAL028), or it ran on the hosted runtime, which does not
  bind a model client in this release. Add `ai=AiRequirement(...)`, and run AI policies
  with `calethia run`.
- **Exit code `2` before any policy runs.** The provider key, the Bedrock region, or the
  extra is missing, or the `ai:` section is invalid. The message names the variable
  (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, or `AWS_REGION`) or the extra
  (`calethia[ai-anthropic]`, …). For `bedrock` outside the US commercial regions, set
  `model` to an inference profile id for the region. Set the key in the environment, never in
  `config/calethia.yaml`. `calethia run --preflight` checks the `ai:` section and the key
  without a model call.
- **`ObservationSchemaError`** (policy ERROR). The schema breaks the observation contract:
  a field has a default, an `Observation` subclass is not frozen, or the schema declares
  `confidence` or `cited_region` without subclassing `calethia.ai.Observation`. The message names the fix.
- **`ValueError` on a second call.** Each resource takes one AI interpretation in a run.
  Read every fact of one resource with one schema.

A policy that records a pass or a fail for a resource after `ai.ask` returned `None` is a
bug: the call already recorded the finding for that resource.

## Workflow

1. `calethia lint <path> --format json` — fix CAL findings first (a policy that doesn't
   lint clean isn't trustworthy at runtime). Re-run until clean.
2. `calethia run <path> --output json` — triage each non-PASS result: FAIL → remediate
   resources (or fix a genuinely buggy check); ERROR → fix environment/code.
3. Re-run and confirm: exit code 0, statuses PASS/NOT_APPLICABLE only. A NEEDS_REVIEW
   result (exit code `3`) waits for a person; report it, and do not edit the policy to
   clear it.
4. If the user wants help interpreting the overall run or coverage posture, hand off to
   `calethia:evaluate-results`.
