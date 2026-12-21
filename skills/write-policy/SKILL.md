---
name: write-policy
description: Author new Calethia compliance policies with the @policy SDK. Use when turning a compliance requirement into a policy, scaffolding with `calethia new`, choosing a provider context (AWS, GitHub, GitLab, Bitbucket, Okta, Auth0 (calethia.auth0), Cloudflare, Gmail, Google Workspace, Resend, Snowflake, PagerDuty, 1Password (calethia.onepassword), Sentry, Slack, Intune, Rippling, Deel, Gusto, Salesforce (calethia.salesforce), Entra ID, Jamf Pro, Jira, Zoom, Zendesk, Datadog, DigitalOcean (calethia.digitalocean), OpenAI (calethia.openai), Linear (calethia.linear), Ramp (calethia.ramp), Tailscale (calethia.tailscale), GCP), mapping framework controls (SOC2, CIS_AWS, CIS_GCP, CIS_Google, CIS_SSC, ISO27001, NIST_CSF, GDPR, HIPAA, PCI_DSS), declaring tunable parameters, asking a model to read a screenshot or document fact (calethia.ai, ai.ask, AiRequirement), or writing tests for a policy. Applies in any repo with Calethia policies (a policies/ directory or Python files importing calethia).
---
# Writing Calethia Policies
Calethia policies are plain Python functions decorated with `@policy`. They read like
pytest, live in the customer's Git repo, and are validated with `calethia lint`.
Goal: go from a stated compliance requirement to a **lint-clean** `@policy` function.
## Workflow
1. **Scaffold** — `calethia new <provider>.<service>.<name>` (or `calethia init` for a
   brand-new policies repo).
2. **Implement the check** with a registered provider facade when that exact service has one.
3. **Map framework controls** with the type-safe helpers (`SOC2("CC6.1")`, …).
4. **Declare parameters** for anything a customer might tune (thresholds, ages).
5. **Keep one `@policy` per file.** Create one file for each policy.
6. **Lint until clean**: `calethia lint policies/` must report zero errors.
7. **Test** with pytest and `calethia.testing`.
## 1. Scaffolding
New repo:
```bash
calethia init            # creates policies/, README.md, a lint CI workflow
```
New policy (always prefer this over a blank file):
```bash
calethia new aws.s3.bucket_encryption            # -> policies/bucket_encryption.py
calethia new okta.iam.mfa_required --directory checks/
```
The spec must be exactly three dot-separated segments, each lowercase
`[a-z][a-z0-9_]*` — the same shape as the policy ID it generates. Install
`calethia>=0.7.0`. For a service with a registered facade, `calethia new` creates a
zero-argument policy that uses that facade. For a context-only or unknown service, it
creates a labeled compatibility template. `calethia new` refuses to overwrite an existing
file unless you pass `--force`. The generated file is lint-clean and contains a docstring,
a framework placeholder, and a fail-closed path.
## 2. A complete policy
```python
# policies/posts_published.py
from calethia import Result, Severity, fail, pass_, policy, result
from calethia.bloomfire import list_posts

@policy(
    id="bloomfire.knowledge_base.posts_published",  # unique: <provider>.<service>.<name>
    name="Bloomfire Posts Are Published",
    severity=Severity.HIGH,                 # CRITICAL, HIGH, MEDIUM, LOW, INFO
    # No frameworks tag: a published post proves no required part of a known criterion.
)
def check_posts_published() -> Result:
    """Ensure every Bloomfire post is published."""
    for post in list_posts():
        if post.is_published:
            pass_(post.to_resource(), "Post is published")
        else:
            fail(post.to_resource(), "Post is not published")
    return result()
```
Required decorator fields: `id`, `name`, `severity`. The docstring becomes the policy
description. A facade policy references exactly one registered facade, uses the top-level
`pass_`, `fail`, `skip`, `not_evaluated`, or `error` helpers, and returns top-level `result()`.
See [reference.md](reference.md) for decorator, findings, compatibility-context, and result
details.
**One policy per file.** Each policy file declares exactly one `@policy`. The platform syncs
and runs each policy from its file independently, so a file with several policies registers
each policy ID more than once and fails with "Duplicate policy ID". Put each check in its
own file. Helper modules with zero `@policy` functions are fine. Lint rule CAL027,
`calethia run`, and repository sync enforce the rule; [reference.md](reference.md#one-policy-per-file)
has the error text. Each example below is one policy file, named on its first line.

**Policy ID rules** (lint-enforced, CAL002): lowercase letters/digits/underscores, at
least two dot-separated segments, each starting with a letter. By convention use
`<provider>.<service>.<name>`, e.g. `aws.s3.bucket_encryption`,
`github.repo.branch_protection_required`.
## 3. Provider facades and compatibility contexts
Use a registered provider facade as the default. The facade owns provider access,
pagination, retries, caching, and evidence capture. A policy body must reference one real
facade operation. Every model has `.to_resource()` for finding attribution.
Existing one-argument context policies remain supported. Use a context only as a
**compatibility path** when the installed SDK has no registered facade for the exact service,
or when low-level context work is required. Do not invent facade imports or methods. In that
form only, use `ctx.pass_()`, `ctx.fail()`, `ctx.skip()`, `ctx.not_evaluated()`, `ctx.error()`,
and `ctx.result()`. `ctx.not_evaluated()` keeps an enumerated resource in the population
without a verdict; `ctx.skip()` removes it from the population entirely. `calethia new` labels this fallback.
Available provider context packages: `calethia.aws` (iam, s3, ec2, vpc, cloudtrail, kms, secrets, guardduty, rds,
eks, elb, waf, acm, backup, cloudwatch, config, lambda_, sns, securityhub), `calethia.azure`, `calethia.gcp`,
`calethia.github`, `calethia.gitlab`, `calethia.bitbucket`, `calethia.okta`, `calethia.auth0` (see [Auth0](reference.md#auth0-calethiaauth0)), `calethia.cloudflare`, `calethia.gmail`, `calethia.google_workspace`,
`calethia.resend`, `calethia.snowflake`, `calethia.bloomfire`, `calethia.pagerduty`, `calethia.onepassword` (see [1Password](reference.md#1password-calethiaonepassword)), `calethia.sentry` (see [Sentry](reference.md#sentry-calethiasentry)), `calethia.slack`, `calethia.intune`,
`calethia.rippling`, `calethia.deel`, `calethia.gusto`, `calethia.entra`, `calethia.jamf`, `calethia.jira`, `calethia.zoom`,
`calethia.zendesk` (Zendesk section of [reference.md](reference.md)), `calethia.datadog`, `calethia.openai` (see [OpenAI](reference.md#openai-calethiaopenai)), `calethia.linear` (see [Linear](reference.md#linear-calethialinear)), `calethia.ramp` (see [Ramp](reference.md#ramp-calethiaramp)), `calethia.tailscale` (see [Tailscale](reference.md#tailscale-calethiatailscale)), and `calethia.digitalocean` (eleven `list_*` facade reads for one team, platform runs only; see [DigitalOcean](reference.md#digitalocean-calethiadigitalocean)).

Use [`calethia.bitbucket`](reference.md#bitbucket-calethiabitbucket) in platform runs. The reference covers facade reads, errors, and default policies.

OpenAI has a registered facade: import `list_users`, `list_invites`, `list_projects`, `list_project_service_accounts`, `list_project_api_keys`, or `list_admin_api_keys` from `calethia.openai`. The connection holds an OpenAI Admin API key, and local `calethia run` rejects OpenAI policies. An incomplete or stale population raises an error, so the run is ERROR. See [OpenAI](reference.md#openai-calethiaopenai) for the models, the limits, and the five defaults.
Linear has a registered facade: import `get_workspace`, `list_users`, `list_memberships`, or `list_issues` from `calethia.linear`. The connection holds a read-only Linear personal API key, and local `calethia run` rejects Linear policies. An unavailable, incomplete, or stale read raises `LinearUnavailableError`. Never catch it to record a pass. See [Linear](reference.md#linear-calethialinear) for the models, the limits, and the five defaults.
Ramp has a registered facade: import `list_users`, `list_cards`, or `list_funds` from `calethia.ramp`. The connection holds Ramp client credentials, and local `calethia run` rejects Ramp policies. An unavailable, incomplete, or stale read, or an empty users list, raises `RampUnavailableError`. Never catch it to record a pass. See [Ramp](reference.md#ramp-calethiaramp) for the models, the limits, and the four defaults.
Tailscale has a registered facade: import `list_devices`, `list_users`, `get_settings`, or `get_policy_file` from `calethia.tailscale`. The resource types are `ResourceTypes.Tailscale.DEVICE`, `USER`, `SETTINGS`, `POLICY_FILE`, and `POLICY_RULE`. The connection holds a read-only Tailscale OAuth client for one tailnet, and local `calethia run` rejects Tailscale policies. A failed read raises `TailscaleUnavailableError`, a complete read can return an empty list, and an unread field is `None`. Never record a pass for any of these cases. The default policies are `tailscale.devices.key_expiry_enabled`, `tailscale.devices.client_up_to_date`, `tailscale.tailnet.device_approval_required`, `tailscale.tailnet.user_approval_required`, and `tailscale.policy_file.no_allow_all`. See [Tailscale](reference.md#tailscale-calethiatailscale) for the models, the limits, and an example.
Datadog has a registered facade: import `list_users`, `get_user`, `list_roles`, `get_role`, or `get_org_security_settings` from `calethia.datadog`. The resource types are `ResourceTypes.Datadog.USER`,
`ROLE`, and `ORG_SECURITY_SETTINGS`. The platform injects a collector bound to one site and one org, so local `calethia run` rejects Datadog policies. The connection needs an application key scoped to `user_access_read`.
Use `User.email` only as a join key and keep it out of findings. Unavailable reads and unknown settings raise errors. See [Datadog](reference.md#datadog-calethiadatadog) for the five defaults.
PagerDuty has a registered facade: import `list_services`, `list_escalation_policies`, `list_schedules`, `list_oncalls`, `list_users`, or `list_incident_response` from
`calethia.pagerduty`. The context needs `api_key` and `region` (`us` or `eu`) at run time.
All PagerDuty collection fails closed, so a denied or throttled read becomes ERROR. The SDK also ships eight PagerDuty default policies. See [PagerDuty](reference.md#pagerduty-calethiapagerduty) for models, an example, and policy IDs.
Azure has a registered facade for storage, Key Vault, network, RBAC, and Activity Log reads.
Use the Azure section of [reference.md](reference.md) for `AzureContext`, precomputed properties,
and a shipped default policy example. Grant Reader on each subscription in scope.
Azure policies read the management plane only. Choose a service principal secret or workload
federation in the Calethia connection; keep credential construction outside policy code.
```python
# policies/https_only.py
from calethia import Result, Severity, error, fail, pass_, policy, result
from calethia.azure import list_storage_accounts
from calethia.frameworks import ISO27001, SOC2
@policy(
    id="azure.storage.https_only", name="Azure Storage Accounts Require HTTPS",
    severity=Severity.HIGH, frameworks=[SOC2("CC6.7"), ISO27001("A.8.24")],
)
def check() -> Result:
    """Pass only accounts whose HTTPS-only setting is explicitly enabled."""
    for account in list_storage_accounts():
        resource = account.to_resource()
        if "https_only" in account.unknown_fields:
            error(f"Storage account {account.name} is missing the required supportsHttpsTrafficOnly property")
        elif account.is_https_only:
            pass_(resource, "The storage account requires HTTPS for data transfer")
        else:
            fail(resource, "The storage account does not require HTTPS for data transfer")
    return result()
```

Slack has a registered facade: import `workspaces`, `enterprise_id`, `workspace`, `members`, `admins`, `guests`,
`two_factor`, `apps`, `retention`, `auth_policy`, or `audit_events` from `calethia.slack`. On an Enterprise org install, loop
over `workspaces()`, because the one-workspace reads raise `multiple_workspaces`. The Calethia Slack connection supplies the
data, so Slack policies run through the Calethia platform. `calethia run` cannot build a Slack context on a laptop. Some
Slack data depends on the workspace plan or the token. A read on such a dataset raises `DatasetUnavailableError` with a
reason code, such as `feature_not_enabled`. **Unavailable data never passes.** Let the error surface as ERROR, or record it
with `error()`. Never catch it to record a pass or a skip. A model with an incomplete `availability` can prove a failure, but
it cannot prove a pass. The SDK also ships five Slack default policies. Read the Slack section of
[reference.md](reference.md) for the models, the plan-tier rule, and the default policy ids. `calethia.slack` checks a Slack
workspace as a compliance target. It does not send alerts to Slack. Alert delivery is separate platform work (#1297).

Slack example: every active guest is a single-channel guest.
```python
# policies/guests_single_channel.py
from calethia import Result, Severity, error, fail, pass_, policy, result
from calethia.frameworks import ISO27001, SOC2
from calethia.slack import guests


@policy(
    id="slack.iam.guests_single_channel",
    name="Slack Guests Are Single-Channel Guests",
    severity=Severity.MEDIUM,
    frameworks=[SOC2("CC6.3"), ISO27001("A.5.18")],
)
def check_guests_single_channel() -> Result:
    """Ensure no active Slack guest can join more than one channel."""
    listed = guests()  # An unavailable dataset raises DatasetUnavailableError: the run is ERROR.
    failed = False
    for guest in listed:
        if guest.is_ultra_restricted:
            pass_(guest.to_resource(), f"Guest {guest.id} is a single-channel guest")
        else:
            failed = True
            fail(guest.to_resource(), f"Guest {guest.id} is a multi-channel guest")
    incomplete = next((g.availability for g in listed if not g.availability.is_complete), None)
    if incomplete is not None and not failed:
        reason = incomplete.reason or "unknown"
        error(f"Slack dataset guests is partial: {reason}; incomplete data cannot prove compliance")
    return result()
```

Jira has a registered facade: import `list_projects`, `list_permission_schemes`, `list_groups`,
`list_global_permissions`, `list_audit_records`, `audit_window`, `list_workflows`, `list_workflow_schemes`,
`list_project_workflow_schemes`, `get_issue`, `search_issues`, or `get_param` from `calethia.jira`. Jira
policies only read Jira Cloud. For an evidence-only connection, the customer uses a read-only credential: a
service-account token that holds read scopes only. An `api_token` credential gets every permission of its
account, so use a dedicated account. The same connection also opens remediation tickets when ticket
delivery is live, and ticket delivery needs write access. The Calethia platform injects the site-bound
connector, and policies never construct a Jira client or credentials. In a local `calethia run`, the Jira
context has no connector, so each Jira read raises `ProviderConfigurationError`.
A domain that the account cannot read, or that the site plan does not include, raises
`JiraNotEvaluatedError`. Record `not_evaluated()` on `exc.resource`. Never turn the error into a pass or
an empty list. Read the Jira section of [reference.md](reference.md) for the account permissions, models,
the five Jira default policies, and the change-link pattern that combines GitHub or GitLab with Jira.

Intune has a registered facade: import `devices`, `device`, or `compliance_policies`
from `calethia.intune`. Intune checks are read-only. The connection requires Microsoft
Graph application permissions `DeviceManagementManagedDevices.Read.All` and
`DeviceManagementConfiguration.Read.All`, with tenant admin consent. The Calethia platform
injects the tenant-bound connector; policies never construct a Graph client or credentials.
`calethia run` cannot build an Intune context on a laptop. An unavailable collection raises
`IntuneUnavailableError`; record ERROR or let the exception surface. Never turn missing
permissions into a pass, skip, or empty collection. Stale device data cannot prove current
compliance. Read [reference.md](reference.md) for the context, models, and default policies.

Intune example: require encryption and a check-in within 30 days. Missing, future-dated,
and stale check-ins fail even when the last reported encryption posture was healthy.
The policy records ERROR when the collection is unavailable, and rejects an empty fleet.
```python
# policies/encrypted_and_recent.py
from datetime import UTC, datetime, timedelta

from calethia import Result, Severity, error, fail, pass_, policy, result
from calethia.frameworks import ISO27001, SOC2
from calethia.intune import IntuneUnavailableError, devices
from calethia.resource_types import ResourceTypes


@policy(
    id="intune.devices.encrypted_and_recent",
    name="Intune Devices Are Encrypted and Report Recent Posture",
    severity=Severity.HIGH,
    resource_types=[ResourceTypes.Intune.MANAGED_DEVICE],
    frameworks=[SOC2("CC6.1"), ISO27001("A.8.24")],
)
def check_encrypted_and_recent() -> Result:
    """Require current evidence of device encryption."""
    try:
        listed = devices()
    except IntuneUnavailableError as exc:
        error(f"Intune devices unavailable: {exc.failure_code}")
        return result()
    if not listed:
        error("Intune returned no managed devices; encryption cannot be verified")
        return result()
    now = datetime.now(UTC)
    oldest = now - timedelta(days=30)
    for managed in listed:
        resource = managed.to_resource()
        synced = managed.last_sync
        if synced is None or synced.tzinfo is None or not oldest <= synced <= now:
            fail(resource, "Device check-in is missing, future-dated, or stale")
        elif managed.is_encrypted is True:
            pass_(resource, "Recent device posture confirms encryption")
        else:
            fail(resource, "Device encryption is disabled or unknown")
    return result()
```

Rippling has a registered facade: use `list_directory_workers` from `calethia.rippling`
for workers reconciled to the returned user directory. The Calethia platform supplies
the company-bound connector. Policies never construct credentials or a provider client.
`list_workers()` and `get_worker()` fail closed while company-wide workforce coverage
remains unknown. Read the Rippling section of [reference.md](reference.md) before
writing a lifecycle check. That section defines permissions, population scope, unavailable
results, public fields, and the shipped lifecycle examples.

Deel has a registered facade: import `list_people`, `get_person`, or `get_param` from `calethia.deel`.
Deel policies only read the Deel people roster. The customer creates an organization API token with
the read-only `people:read` and `organizations:read` scopes. The platform injects the organization-bound
collector, so a local `calethia run` refuses Deel policies and no policy builds credentials. `list_people()`
raises `DeelUnavailableError` for a failed, partial, or empty roster, and `ProviderEnumerationError`
for a stale or malformed collection. Let the error surface as ERROR. See [reference.md](reference.md).

Gusto has a registered facade: import `list_employees`, `get_employee`, or `get_param` from `calethia.gusto`. The platform injects the company-bound collector (read-only OAuth scopes),
so a local `calethia run` refuses Gusto policies. Let `GustoUnavailableError` and `ProviderEnumerationError` surface as ERROR. See the Gusto section of [reference.md](reference.md).

Salesforce has a registered facade in `calethia.salesforce`. See the [Salesforce reference](reference.md#salesforce-calethiasalesforce).

Entra ID has a registered facade: import `list_users`, `list_groups`, `list_directory_roles`,
`list_role_assignments`, `list_pim_schedules`, `list_conditional_access_policies`,
`list_applications`, `list_service_principals`, `get_authorization_policy`, or
`get_security_defaults` from `calethia.entra`. The Calethia platform injects the tenant-bound
connector, so `calethia run` cannot build an Entra ID context on a laptop. Conditional Access,
MFA registration, and sign-in activity need Entra ID P1 (`entra_p1`). PIM schedules need Entra
ID P2 (`entra_p2`). A read on an uncollected dataset raises `DatasetUnavailableError`. The
dataset is not evaluable: record the error with `error()`, and never record a pass or a skip.
A `None` field value is unknown, and `availability()` states why. Read the Entra ID section of
[reference.md](reference.md) for the license gate of each dataset, the models, an example, and
the default policies.

**If the user asks for a provider or service the SDK does not ship, say so explicitly and
scaffold with the generic `BaseContext` compatibility template instead — never invent a
context module, facade, or method that does not exist.** Check `calethia new` output; unknown
providers get the generic template.

GitHub compatibility example (the SDK has no registered GitHub facade for this service):
```python
# policies/branch_protection_required.py
from calethia import Result, Severity, policy
from calethia.frameworks import SOC2
from calethia.github import repository


@policy(
    id="github.repo.branch_protection_required",
    name="Default Branch Protection Required",
    severity=Severity.HIGH,
    frameworks=[SOC2("CC8.1")],
)
def check_branch_protection(ctx: repository.Context) -> Result:
    """Ensure active repositories protect their default branch."""
    for repo in ctx.list_repositories():
        resource = repo.to_resource()
        if repo.archived:
            ctx.skip(resource, f"Repository {repo.name} is archived")
            continue
        protection = ctx.get_branch_protection(repo.name, repo.default_branch)
        if protection.protected and protection.required_pull_request_reviews:
            ctx.pass_(resource, f"'{repo.default_branch}' is protected")
        else:
            ctx.fail(
                resource,
                f"Default branch '{repo.default_branch}' lacks protection",
                details={"repository": repo.name},
            )
    return ctx.result()
```

Okta compatibility example — note per-resource skips for inapplicable resources:

```python
# policies/mfa_required.py
from calethia import Result, Severity, policy
from calethia.frameworks import ISO27001, SOC2
from calethia.okta import users


@policy(
    id="okta.iam.mfa_required",
    name="Okta Users Have MFA Enrolled",
    severity=Severity.HIGH,
    frameworks=[SOC2("CC6.1"), SOC2("CC6.6"), ISO27001("A.8.5")],
)
def check_mfa(ctx: users.Context) -> Result:
    """Ensure all active Okta users have MFA enrolled."""
    for user in ctx.list_users():
        resource = user.to_resource()
        if not user.is_active:
            ctx.skip(resource, f"User '{user.email}' is not active")
            continue
        if user.mfa_enrolled:
            ctx.pass_(resource, f"User '{user.email}' has MFA enrolled")
        else:
            ctx.fail(resource, f"User '{user.email}' has no MFA enrolled")
    return ctx.result()
```
## 4. Framework mappings
One policy can satisfy controls across multiple frameworks. Helpers validate the control
ID **at import time** — an invalid ID raises `ValueError` immediately, so there is no
silent typo drift:

```python
from calethia.frameworks import (
    CIS_AWS, CIS_GCP, CIS_Google, CIS_SSC, GDPR, HIPAA, ISO27001, NIST_CSF, PCI_DSS, SOC2,
)

frameworks=[
    SOC2("CC6.1"),            # Trust Services Criteria: CC6.1, CC7.2, CC8.1, ...
    CIS_AWS("1.10"),          # CIS AWS Benchmark: 1.4, 1.10, 2.1, ...
    CIS_GCP("1.4"),           # CIS GCP Benchmark
    CIS_Google("1.1"),        # CIS Google Workspace Benchmark
    CIS_SSC("1.1.9"),         # CIS Software Supply Chain Security Guide v1.0
    ISO27001("A.5.15"),       # Annex A: A.5.9, A.5.15, A.8.32, ...
    NIST_CSF("PR.AC-1"),      # NIST CSF: PR.AC-1, PR.AC-4, ...
    GDPR("Art.32"),           # GDPR articles: Art.25, Art.30, Art.32, ...
    HIPAA("164.312(a)(1)"),   # HIPAA safeguards: 164.308(a)(1), 164.312(b), ...
    PCI_DSS("6.2.1"),         # PCI DSS: 6.2.1, 8.3.1, ...
]
```

Those are all ten supported frameworks. Pick controls the check *actually evidences* —
an MFA check maps to access-control/authentication controls, not to change management.
When unsure which control ID is right, list candidates and ask the user rather than guessing.
With the MCP server, the `list_frameworks` and `list_controls` tools show live coverage
gaps. Read [mcp.md](mcp.md). Otherwise use `calethia.frameworks.get_framework_controls("SOC2")`.
A tag is a claim, and the run must prove it. The platform counts each tag as an `equivalent`
claim. Tag a control only when no passing run leaves its criterion unmet. If the evidence proves
only part of the criterion or no part, leave the policy unmapped. Read [Justify a framework mapping](reference.md#justify-a-framework-mapping).
The sample tags above prove only part of their criteria. Read that section before you copy one.
### The CCF tag
The optional `CCF("access-mfa")` helper tags a policy with a Common Control Framework control.
See [reference.md](reference.md#the-ccf-tag) for when to use it.
## 5. Parameters
Declare tunables once on the decorator. Context compatibility policies read them with
`ctx.get_param()` (which returns the declared default unless the customer overrides it —
don't repeat the default at the call site):

```python
# policies/access_key_rotation.py
from calethia import Result, Severity, policy
from calethia.aws import iam
from calethia.parameters import Param


@policy(
    id="aws.iam.access_key_rotation",
    name="Rotate IAM Access Keys",
    severity=Severity.MEDIUM,
    parameters={
        "max_age_days": Param(type=int, default=90, description="Maximum key age"),
    },
)
def check_rotation(ctx: iam.Context) -> Result:
    """Fail keys older than the configured maximum age."""
    max_age_days = ctx.get_param("max_age_days")
    for user in ctx.list_users():
        if user.has_old_access_keys(max_age_days):
            ctx.fail(user.to_resource(), "Active access key exceeds the maximum age")
        else:
            ctx.pass_(user.to_resource(), "Active access keys meet the age limit")
    return ctx.result()
```

`Param` also supports `min_value`, `max_value`, and `choices`. Optionally attach a run
cadence with `schedule=` (`from calethia.scheduling import DAILY, Cron` —
`schedule=DAILY`, `schedule=Cron("0 9 * * 1-5")`).
## 6. Fail closed
`result()` derives the outcome for facade policies. `ctx.result()` derives it for compatibility
context policies. The outcome is **FAIL** if any resource failed; **PASS** only if at
least one resource was evaluated and none failed; **NOT_APPLICABLE** when nothing was
evaluated (no resources, or skips only — a skip-only run is never a misleading PASS);
**ERROR** if the policy raised or called `ctx.error()`.

When provider data is unreadable or ambiguous, record it with the matching top-level finding
helper (or the matching `ctx` helper in a compatibility policy), or let the exception surface
as ERROR. **Never
swallow a collection failure and return empty/default data**: a throttled API call that
becomes "no resources" produces a wrong verdict. `calethia lint` flags this pattern as
CAL011.
## 7. Lint, then test
```bash
calethia lint policies/            # zero errors required; fix warnings too
```

If lint reports findings, the `calethia:fix-policy` skill covers every CAL code. One that
deserves mention here: a **duplicate policy ID** across files is CAL009 — resolve it by
choosing a new, meaningful ID (never silently rename someone else's policy; if the
collision looks intentional, ask the user which policy should keep the ID).

Test with pytest and `calethia.testing` — build the real context, override the fetch
method with mocks, and use the provided assertions:

```python
# tests/test_mfa_required.py
from calethia.aws import iam
from calethia.aws.context import AWSContextConfig
from calethia.testing import assert_policy_fails, assert_policy_passes, create_mock_users
from calethia.types import Severity

from calethia import Result, policy


@policy(id="aws.iam.mfa_required", name="IAM Users Have MFA", severity=Severity.HIGH)
def check_mfa(ctx: iam.Context) -> Result:
    """Require MFA for IAM users with console access."""
    for user in ctx.list_users():
        if user.has_console_access and not user.mfa_enabled:
            ctx.fail(user.to_resource(), "Console user has no MFA")
        else:
            ctx.pass_(user.to_resource(), "User meets the MFA requirement")
    return ctx.result()


def _context() -> iam.Context:
    return iam.Context(AWSContextConfig(
        policy_id="aws.iam.mfa_required", policy_name="IAM Users Have MFA",
        severity=Severity.HIGH, account_id="123456789012",
    ))


def test_fails_without_mfa() -> None:
    ctx = _context()
    ctx.list_users = lambda: create_mock_users(1, with_console=True, with_mfa=False)
    assert_policy_fails(check_mfa(ctx))


def test_passes_with_mfa() -> None:
    ctx = _context()
    ctx.list_users = lambda: create_mock_users(1, with_console=True, with_mfa=True)
    assert_policy_passes(check_mfa(ctx))
```

`PolicyResult` has no `.passed`/`.failed` attributes — use the assertions
(`assert_policy_passes`, `assert_policy_fails`, `assert_policy_error`,
`assert_finding_count`, …) or read `result.status` / `result.resources_evaluated` /
`result.findings`.
## 8. AI questions (`calethia.ai`)
Use `calethia.ai` only for a fact that no facade or context reads, such as a toggle on an
admin page screenshot or a rule in a document text. **The model reads facts; the Python
code decides pass or fail.** Declare `@policy(..., ai=AiRequirement(min_confidence=0.9))`,
define a frozen Pydantic schema with one `X | None` field per fact and no defaults, and call
`ai.ask(target, question, Schema)`. Each observation also carries the reserved fields
`confidence` and `cited_region`. A `None` return means that `ai.ask` recorded a
`needs_review` finding (confidence below `min_confidence`) or an `error` finding, so record
no other finding for that resource. Read [ai.md](ai.md) for the worked toggle example, the review gate, the
`ai:` config section, provider keys, and a unit test with a fake client.
## Anti-patterns
- Don't hardcode credentials — provider credentials come from env vars or `--var` flags
  at run time.
- Don't mutate resources — policies are read-only checks.
- Don't catch-and-ignore provider errors (CAL011) — fail closed.
- Don't invent context modules, methods, or framework control IDs — the SDK validates
  controls at import and lint validates the rest.
- Don't put several `@policy` functions in one file (CAL027). Create one file for each policy.
- Don't skip the `@policy` decorator — undecorated functions are never discovered.
- Don't let a model decide pass or fail, and don't lower `min_confidence` to clear NEEDS_REVIEW.

For the full decorator/context/result reference tables, read
[reference.md](reference.md). For a control that a written document satisfies, read the
document step in [mcp.md](mcp.md).
