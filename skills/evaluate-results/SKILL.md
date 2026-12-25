---
name: evaluate-results
description: Interpret Calethia compliance results. Use when summarizing live findings and evidence from the Calethia MCP server or `calethia run` output (results table or JSON), explaining `calethia coverage` reports, prioritizing which failures to fix first, reading NEEDS_REVIEW findings and the AI usage of calethia.ai policies, or answering "what's our compliance posture / which framework controls are covered?". Produces prioritized plain-language summaries that keep real violations (FAIL) separate from not-evaluated results (ERROR) and never claim compliance without data.
---

# Evaluating Calethia Results

Translate raw `calethia run` / `calethia coverage` output into a prioritized,
plain-language picture of compliance posture.

## Ground rules

- **Never state or imply a control/resource is compliant without data for it.** Anything
  outside the current results is "not evaluated" — say so explicitly.
- **ERROR is not FAIL.** ERROR means the policy could not evaluate (credentials,
  permissions, bugs) — group these separately as "unknown / not evaluated", never in the
  violations list, and never in the compliant list either.
- **NOT_APPLICABLE is not PASS.** It means nothing was evaluated (no matching resources,
  or every resource was skipped).
- **TIMEOUT is not PASS and not a clean FAIL.** TIMEOUT means the policy was killed for
  exceeding its execution budget (its `@policy(timeout=...)` or the platform ceiling), so it
  produced no verdict. Treat it like ERROR — "not evaluated" — never as compliant. It counts
  as a failing status (exit code `1`); the fix is usually to raise the policy's `timeout=` or
  narrow what it evaluates, so point the user at `calethia:fix-policy`.
- **NEEDS_REVIEW is not PASS and not FAIL.** NEEDS_REVIEW means at least one finding
  waits for a human decision, for example an AI observation below the declared
  confidence threshold. Each such finding carries its `reason` in `details`. Report the
  finding in a separate "needs human review" group with that reason. A policy with any
  FAIL finding stays FAIL, and its NEEDS_REVIEW findings stay visible in `findings`.
  NEEDS_REVIEW is excluded from `resources_evaluated`, so it never counts as compliant.
  A run with NEEDS_REVIEW and no FAIL, ERROR, or TIMEOUT exits with code `3`.
- **EXCEPTED is not PASS.** When `calethia waivers --output json` shows an effective
  waiver for a failed policy resource, report that resource as **Excepted** in a fourth
  bucket. State the waiver's justification and expiry. Do not put it in passed resources
  or unresolved violations. Without waiver data, keep the original FAIL classification.
- An empty run (zero policies discovered) means **zero coverage** — report that plainly;
  never fabricate findings or infer results.

## Live results through the MCP server

The plugin registers the Calethia MCP server. When its tools are available, read the
organization's current findings through the tools before you ask for CLI output. The tools
read the latest completed run of each schedule on the customer's install. Local
`calethia run` output covers only the local policy set and the local credentials.

1. Call the `whoami` tool. Report the organization URL, and check the scopes.
2. Call the `list_findings` tool. Narrow it with `status`, `policy_id`, `framework`,
   `control_id`, or `since`. Start with `status` set to `fail`, then read the other statuses.
   Follow `next_cursor` until it is null, or tell the user that the summary covers the
   pages that you read. Each item has a
   lowercase `status`: `pass`, `fail`, `not_applicable`, `not_evaluated`, or `needs_review`.
3. Call the `get_finding` tool with the `execution_id` of each FAIL that you report. Its
   `observation` holds the recorded failures and the error message. `observation` is null
   when the key lacks `evidence:read`. Say that the detail is unavailable, and do not guess it.
4. For a question about proof, call the `list_evidence` tool with the `run_id` or
   `policy_id`, and the `get_evidence` tool for one item. Report the sha256 digest. The tools
   never return file bytes.

Apply the ground rules above to live findings. A finding with a non-null `waiver` goes in the
Excepted bucket, with the waiver's `expires` date and its declaration at `source_path` line
`source_line`. The tool does not return the justification. Read it from that file in the
repository, or say that it is unavailable. `not_evaluated` is missing
coverage. Name the run (`run_id`) and the `observed_at` time in the headline, because live
findings come from several schedules.

Fall back to CLI output in these cases, and say which source the summary uses:

- The tools are absent. The server is not configured, or it failed at startup. Ask the user
  for `calethia run policies/ --output json` output, or run it, and continue below. Point to
  the plugin README to connect the server.
- A tool is absent for one scope. The server registers a tool only when the key holds its
  scope. Name the missing scope, for example `runs:read` for `list_findings`, and tell the
  user to create a key with that scope under **Settings**, then **API Keys**.
- A tool call returns an error. Report the error text and use CLI output. Never fill the gap
  with an assumed result.

The tools are read-only for this skill. Do not call `start_run` unless the user asks for a
new run.

## Reading `calethia run` output

```bash
calethia run policies/                 # table
calethia run policies/ --output json   # machine-readable (run uses --output)
```

Table columns: `STATUS`, `POLICY ID`, `NAME`, `RESOURCES` (`N eval / M failed`),
`FINDINGS`; rows sort worst-first (ERROR, TIMEOUT, NEEDS_REVIEW, FAIL, PASS, NOT_APPLICABLE,
SKIPPED); footer is `Summary: <count per status> (<total> total)`. Exit codes: `0` clean,
`1` any FAIL/ERROR/TIMEOUT, `2` the run could not start (nothing was evaluated at all),
`3` at least one NEEDS_REVIEW and no FAIL/ERROR/TIMEOUT.

JSON envelope:

```json
{
  "schema_version": "...",
  "evaluation_id": null,
  "account_id": "123456789012",
  "evaluated_at": "2026-07-09T12:00:00+00:00",
  "summary": {"total_policies": 12, "passed": 9, "failed": 2, "errors": 1},
  "results": [
    {
      "policy_id": "aws.iam.mfa_required",
      "policy_name": "IAM Users Have MFA",
      "status": "fail",
      "severity": "high",
      "resources_evaluated": 14,
      "resources_failed": 3,
      "findings": [
        {"resource": {"resource_id": "...", "resource_type": "...",
          "resource_name": "...", "region": "...", "account_id": "..."},
         "status": "fail", "severity": "high", "message": "...",
         "remediation": "...", "details": {}, "evidence": null}
      ],
      "execution_time_ms": 1240,
      "error_message": null,
      "error_details": null,
      "framework_mappings": [{"framework": "SOC2", "control_id": "CC6.1",
        "control_name": "...", "control_description": "..."}]
    }
  ]
}
```

(Statuses are lowercase in JSON, uppercase in the table. `summary` does not count
NOT_APPLICABLE/SKIPPED/NEEDS_REVIEW — derive those from `results` when they matter. A finding's
`severity` falls back to the policy severity when the policy didn't override it
per-finding, so it's always populated in run JSON.)

NOT_EVALUATED is a **finding-level status only** — it never appears as a policy's
overall status. The SDK emits one for each resource a policy enumerated but never
passed, failed or skipped, so an enumeration hole is visible instead of silent. Like
SKIPPED it is excluded from `resources_evaluated`, so it can never read as a pass or
a fail. Treat NOT_EVALUATED findings as **missing coverage, not violations**: report
them separately from FAIL, and never count them as compliant. A result's optional
`enumeration` object carries the accounting (`enumerated`, `asserted`,
`not_evaluated`, and `sampled`/`sample_reasons` when the policy deliberately opted
out via `ctx.sampled(reason=...)`); it is `null` for results produced without a
context.

DISCOVERED is also a **finding-level status only** — it never appears as a
policy's overall status. Census policies (`@policy(kind="census")`) observe that
resources exist rather than assert anything about them, and emit one DISCOVERED
finding per observed resource. Like SKIPPED and NOT_EVALUATED it is excluded
from `resources_evaluated`/`resources_failed`, so a census can never read as a
pass or a fail — and a census result's overall status is NOT_APPLICABLE, which
is correct, not a red flag. Treat DISCOVERED findings as **asset inventory, not
violations and not compliant resources**: never count them in either bucket.
A census result's optional `census` object carries the accounting
(`services_attempted`, `services_incomplete`, `complete`,
`resources_discovered`); it is `null` for non-census policies. When
`complete` is `false`, some services could not be enumerated (see
`services_incomplete` for the per-service reasons) — report the inventory as
**partial**, never as full coverage.

## Summarizing a run

Structure the summary in this order:

1. **Headline** — one sentence: N policies, X violations, Y not evaluated, Z passed.
2. **Violations (FAIL)** — ordered by policy `severity` (critical → high → medium → low →
   info), tie-broken by `resources_failed`. For each: policy name, how many of the
   evaluated resources failed, the concrete failing resources (from findings), and the
   remediation (findings carry `remediation` text).
3. **Not evaluated (ERROR)** — list separately with the reason (`error_message`). Be
   explicit: "these resources were NOT checked — compliance is unknown", and point to
   `calethia:fix-policy` for the credentials/permissions checklist. A run with ERRORs
   cannot be described as "everything else passed" without this caveat.
4. **Passed / not applicable** — brief. NOT_APPLICABLE means "no matching resources
   evaluated" (e.g. skips only), not success.

Example headline for a mixed run:

> 12 policies ran against account 123456789012: **2 violations** (1 high, 1 medium),
> **1 policy errored** (Okta credentials missing — those users are unverified), 9 passed.
> Fix first: `aws.iam.mfa_required` — 3 of 14 IAM users lack MFA.

### Jamf Pro findings with unknown data

A Jamf Pro default policy fails a computer when a required value is unknown. The finding
details name the reason, for example `screen lock settings are unknown`. Report the failed
computer as a violation that needs data, together with the reason. A run ERROR in this form
means that a configuration profile read failed:

```text
Jamf Pro configuration profiles could not be read; screen lock fields are unknown: 7 (HTTP 403)
```

Report the result in the "not evaluated" bucket, together with the profile IDs. When Jamf
Pro returns no computers, the run is NOT_APPLICABLE. **Unknown data never passes**, so never
count a Jamf Pro computer with unknown data as compliant.

### Slack errors that cite a reason code

A Slack policy that cannot see its data reports ERROR with a message in this form:

```text
Slack dataset retention is unavailable: feature_not_enabled; requires an Enterprise Grid plan and an admin user token with the admin.conversations:read scope
```

The message names the dataset, the availability status, and the reason code. A message
from a default policy also names the access to grant after `requires`. Report the result
in the "not evaluated" bucket, together with the reason code and the access to grant.
A reason code such as `feature_not_enabled` or `not_allowed_token_type` means that the
workspace plan does not offer the Slack admin API. `missing_scope` on an admin dataset
means that the Slack connection has no admin user token, on any plan. `unclassified`
means that Slack returned an error code that the connection does not recognize.
`not_an_admin` on `two_factor` is expected on every plan today. A message that ends with
`incomplete data cannot prove compliance` means a `partial` dataset, for example
`page_cap`. **Unavailable data never passes**, so never count a Slack ERROR as compliant,
and never treat a control without a Slack PASS as passed.

### Entra ID errors that name a license or permission

An Entra ID policy that cannot see its data reports ERROR with a message in this form:

```text
Entra ID dataset conditional_access_policies is unavailable_license: license; requires the Microsoft Entra ID P1 license (entra_p1)
```

Report the result in the "not evaluated" bucket, together with the dataset and the
access to grant. `unavailable_license` means that the tenant lacks Microsoft Entra ID P1
(`entra_p1`) or P2 (`entra_p2`). `denied` means that Microsoft Graph refused the read, and
the message names the Graph application permissions to grant. **Unavailable data never
passes**, so never count an Entra ID ERROR as compliant.

## AI policies: needs_review findings and the AI usage line

A policy that declares `@policy(ai=...)` asks a model to read a fact. The model never
decides the verdict. Read three things in its result:

- **`needs_review` findings.** The message is `confidence below threshold`, and the
  details hold `confidence` and `min_confidence`. The model read the input, but its
  confidence was below the policy's threshold, so the observation never reached the policy
  code. Report each one in the "needs human review" group with both numbers and the
  resource: "the portal security page needs review (confidence 0.62, threshold 0.9)".
  Never count it as compliant or as a violation, and never suggest a lower threshold.
- **`AI interpretation failed: <reason>` findings.** These are `error` findings, and
  `details["reason"]` holds a fixed reason such as `rate_limited` or `schema_invalid`. A
  `cap_exceeded` reason also names the run cap in `details["cap"]`.
  Report the policy in the "not evaluated" bucket and point to `calethia:fix-policy`.
- **`ai_interpreted` on a finding.** Each finding of a resource that the model read carries
  the record of the read: `model_id`, `observation`, `confidence`, `cited_region` (the
  screenshot rectangle that shows the fact), the token counts, and the `question` of an `ai.ask` call. When
  you explain an AI verdict, name the model, the observed fact, and the confidence. A local
  `calethia run` result has no signature.

After the results table, a run with AI policies prints an AI usage section:

```text
AI usage:
  portal.security.sso_required: anthropic/claude-sonnet-5-5 calls=1 input_tokens=1840 output_tokens=42
```

The JSON output carries the same data in a top-level `ai_usage` list, one object per policy
with `policy_id`, `provider`, `model`, `calls`, `input_tokens`, `output_tokens`, `estimated`,
and `cap_exceeded`. When the provider reports no count, the runtime estimates it from the
request and output sizes. The text then adds `(estimated)`, and the JSON sets `estimated` to
`true`. `cap_exceeded` names the run cap that stopped the policy (`max_tokens`, `max_calls`,
or `call_timeout`), or is `null`. The text adds `cap_exceeded=<cap>` for a hit cap. The
usage line reports cost and the model that answered. It is not a verdict and not evidence
of compliance. Mention it when the user asks about cost or which model read the evidence.

## Reading `calethia coverage`

Coverage is static: it maps the `frameworks=[...]` declarations in the local policy set
to each framework's control catalog. It answers "which controls do my policies *address*",
not "which controls pass" — keep that distinction explicit in summaries.

```bash
calethia coverage policies/                          # summary table, all frameworks
calethia coverage policies/ --framework SOC2         # per-control detail
calethia coverage policies/ --all-frameworks         # explicit all-framework summary
calethia coverage policies/ --output json            # coverage uses --output
calethia coverage policies/ --fail-under 80          # exit 1 if ANY framework in scope < 80%
```

Framework names: `SOC2`, `CIS_AWS`, `CIS_GCP`, `CIS_Google`, `ISO27001`, `NIST_CSF`,
`GDPR`, `HIPAA`, `PCI_DSS`. Detail view lists `Covered (n):` and `Uncovered (n):`
controls with the mapping policy IDs; JSON is
`{"frameworks": [{"framework", "total_controls", "covered_controls", "coverage_pct",
"controls": [{"control_id", "name", "covered", "policy_ids"}]}]}`.

A framework with zero mapped policies is **0% covered — state that plainly**, don't omit
it. `--fail-under` is strict-any: one framework below the threshold fails the whole run.

## Closing coverage gaps

For each uncovered control the user cares about, suggest the concrete next step — a
`calethia new` invocation plus the framework mapping — and hand off to
`calethia:write-policy` for authoring:

> SOC2 CC6.6 (external access authentication) is uncovered. Scaffold:
> `calethia new okta.iam.mfa_required`, then map it with
> `frameworks=[SOC2("CC6.6")]`.

Match the provider/service to what the control actually governs; if no shipped SDK
context fits the control, say so rather than inventing one (the write-policy skill lists
available providers).

### Narrative controls need a document, not a policy

Not every uncovered control is closed by a policy. SOC 2 has **narrative controls** —
ones satisfied by a written policy document rather than by a technical check. For those,
the answer is a document, not a `calethia new` scaffold. The SDK ships the core SOC 2
policy document templates in `calethia.documents`. The user can write a document in the policy
repository from a template or an existing file. The organization can also generate that set, or link a policy it already keeps in Google Drive or Confluence and map it to the
frameworks it covers. With the MCP server, call the `list_documents` tool to see the
documents the organization already has, and hand off to `calethia:write-policy` for the
document step.

`calethia coverage` reports only what your local policies tag, because it is static
analysis of the `frameworks=[...]` declarations in your policy files. A control covered
by a narrative document still shows as uncovered there. Say so, rather than telling the
user to scaffold a policy that should not exist. A document-covered control reports as
**manual coverage**, never as a passing technical check.

## Edge cases

| Situation | Correct behavior |
|-----------|------------------|
| No policies discovered (`total_policies: 0` or exit 2) | Report zero coverage / nothing evaluated; suggest `calethia init` + `calethia new`; do not infer any posture |
| Some policies ERROR, rest pass | Two distinct buckets: "evaluated and compliant" vs "not evaluated due to error" — never merge them |
| Coverage asked for a framework with no mapped policies | "0% of N controls covered", plus the top controls to start with |
| Asked "are we SOC2 compliant?" | Coverage ≠ compliance: report covered/uncovered controls and current run results for covered ones; controls without policies or with ERRORed runs are unknown |
| Historical trends ("better than last month?") | Out of scope — compare only what's in the provided outputs; suggest keeping JSON outputs if the user wants trends |
| An uncovered control is a narrative/written-policy control, not a technical one | The answer is a policy document, not `calethia new`. Say so; do not scaffold a check that cannot express the control |
