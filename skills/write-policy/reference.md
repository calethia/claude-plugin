# Calethia SDK Quick Reference

Companion reference for the `calethia:write-policy` skill.

## One policy per file

A policy file declares exactly one `@policy`. The platform syncs and runs each policy from its
file independently. A file that declares several policies registers each policy ID more than
once, and those policies fail with "Duplicate policy ID". Helper modules with zero `@policy`
functions are fine.

Lint rule CAL027, `calethia run`, and repository sync enforce the rule. The SDK reports this error:

```text
policies/aws/sns.py declares 2 @policy functions (aws.sns.topic_encryption, aws.sns.subscription_confirmed); a policy file must declare exactly one @policy. Move each policy to its own file.
```

Repository sync rejects such a file. Its policies do not sync, and the repository's sync status
names the file and the rule. To fix the error, create one file for each policy, for example
`policies/aws/sns_topic_encryption.py` and `policies/aws/sns_subscription_confirmed.py`.

## A verdict path in every policy

A policy must reach `fail()` or `needs_review()` on some path, directly or through a helper.
A policy that can reach neither call cannot report a violation. Lint rule CAL029 reports this
error:

```text
Policy 'aws.sns.topic_encryption' has no fail() or needs_review() path, so it cannot report a violation
```

Repository sync runs the same check and does not sync such a file. Sync follows helpers only
inside the synced `policies/` directory, and a helper that sync cannot find gives no rejection.
The repository's sync status names the file and the reason. Census policies are exempt.

## The CCF tag

The optional `CCF()` helper tags a policy with a Common Control Framework control
instead of enumerating every framework it satisfies:

```python
from calethia.ccf import CCF

frameworks=[CCF("access-mfa")]   # counts toward every framework this control satisfies
```

CCF is a spine, not a tenth framework: one CCF tag counts toward every framework its
crosswalk entry satisfies, and it is never selectable or reportable on its own. Prefer
`CCF("...")` when the check enforces a general technical control (MFA, encryption at
rest, log retention); prefer a framework helper when you need a hand-verified mapping to
one specific control, or when no CCF control matches. Both may appear on one policy.

`CCF("...")` validates at import time and raises `ValueError` on an unknown id, exactly
like the nine helpers, and `calethia lint` rule CAL005 validates CCF control ids. Note
that `calethia coverage` counts only directly tagged framework controls, so a CCF-only
policy reports zero there while the platform still derives its coverage.

## Justify a framework mapping

A framework tag is a claim that the policy run proves a criterion. The helper validates only
the control ID. It cannot check that the run observes the criterion. The released SDK tag
declares no strength, and the platform counts each tag as an `equivalent` claim. Write a short
justification for each tag before you add it. Keep it in the policy docstring or the pull
request for your reviewers. The platform does not read the docstring or the pull request.

### What to record

Record the versioned source and the evidence scope for each tag:

| Field | Content |
| --- | --- |
| Source | The framework edition or custom framework revision, such as SOC 2 (2017) or NIST CSF v1.1. |
| Criterion | The exact criterion ID and its text from that edition. |
| Provider | The provider that the run reads, such as AWS or Okta. |
| Resource | The resource type that the run evaluates, such as an EBS volume. |
| Population | The resources in scope, and how the run lists all of them. |
| Operation | The read and the condition that the policy evaluates. |
| Threshold | The value that passes, and the requirement that sets it. |
| Strength | `equivalent` or `partial`. For `partial`, name the part that the run proves. |

Then write a counterexample: a state where the policy passes and the criterion stays unmet.
If such a state exists, the run proves `partial` at most. A tag would record an `equivalent`
claim, so remove the tag. The NIST CSF PR.DS-1 example below shows the partial case.

### Equivalent: CIS AWS Foundations v2.0.0 1.4

Criterion 1.4 reads "Ensure no 'root' user account access key exists". The run reads the IAM
account summary of the AWS account. The population is the one root user of the account. The
threshold is `AccountAccessKeysPresent == 0`. A passing account has no root access key, so no
passing state leaves the criterion unmet. The tag is `equivalent`.

A missing value is unknown. The policy records ERROR for it and never reads it as zero.

```python
# policies/root_user_no_access_key.py
from calethia import Result, Severity, error, fail, pass_, policy, result
from calethia.aws import iam
from calethia.frameworks import CIS_AWS


@policy(
    id="aws.iam.root_user_no_access_key",
    name="Root User Has No Access Key",
    severity=Severity.CRITICAL,
    frameworks=[CIS_AWS("1.4")],
)
def check_root_user_no_access_key() -> Result:
    """Ensure the AWS root user has no access key.

    Mapping: CIS AWS Foundations v2.0.0 1.4, equivalent. The IAM account summary
    reports the root access key count for the whole account.
    """
    summary = iam.get_account_summary()
    if "AccountAccessKeysPresent" not in summary:
        error("The IAM account summary has no AccountAccessKeysPresent value")
        return result()
    resource = iam.account_resource()
    if summary["AccountAccessKeysPresent"] == 0:
        pass_(resource, "The root user has no access key")
    else:
        fail(resource, "The root user has an access key")
    return result()
```

### Partial: NIST CSF v1.1 PR.DS-1

Criterion PR.DS-1 reads "Data-at-rest is protected." The run lists every region of the AWS
account and every EBS volume in each region. A volume passes when it is encrypted. An
unencrypted RDS instance or S3 object also holds data at rest, and the policy still passes.
The run proves only the EBS volume part of the criterion, so the evidence is `partial`.

The policy carries no framework tag. A `NIST_CSF("PR.DS-1")` tag declares no strength, and the
platform would record an `equivalent` PR.DS-1 claim from a check of EBS volumes. Without the
tag, this run records no framework claim and no custom framework claim. Its findings remain in
the run results.

```python
# policies/ebs_volumes_encrypted.py
from calethia import Result, Severity, fail, pass_, policy, result
from calethia.aws import ec2


@policy(
    id="aws.ec2.ebs_volumes_encrypted",
    name="EBS Volumes Are Encrypted",
    severity=Severity.HIGH,
    # No frameworks tag: a NIST_CSF("PR.DS-1") tag would record an equivalent claim.
)
def check_ebs_volumes_encrypted() -> Result:
    """Ensure every EBS volume in every region is encrypted.

    Mapping: NIST CSF v1.1 PR.DS-1, partial, so no tag. The run proves encryption at
    rest for EBS volumes only. It does not observe other data stores.
    """
    for region in ec2.get_regions():
        for volume in ec2.describe_volumes(region=region):
            if volume.encrypted:
                pass_(volume.to_resource(), f"Volume {volume.volume_id} is encrypted")
            else:
                fail(volume.to_resource(), f"Volume {volume.volume_id} is not encrypted")
    return result()
```

### Unsupported: published posts and SOC 2 (2017) CC1.4

Criterion CC1.4 reads "The entity demonstrates a commitment to attract, develop, and retain
competent individuals in alignment with objectives." A policy that checks that every Bloomfire
post is published observes the status of knowledge base posts. A company can publish every post
and still hire, train, and retain no competent staff. The run proves no required part of CC1.4,
so the policy carries no tag. A policy without a tag is correct. It adds no coverage and makes
no false claim.

### A relationship alone grants no coverage

A shared topic, a `CCF("...")` tag, or a crosswalk row states that two controls are related. It
does not show that a run observed anything. Coverage needs a policy whose run observes a required
part of the criterion. A CCF tag counts toward each framework that its crosswalk entry
satisfies. Check each of those criteria against the run before you add the CCF tag. If the run
proves only part of a criterion, leave the CCF tag off.

### Sample tags in the write-policy skill

The examples in the skill carry tags. No sample tag declares a strength, so the platform counts
each tag as an `equivalent` claim. Each run observes one provider and one condition, and leaves
the rest of the criterion unproven:

| Example | Tags | What the run observes | What stays unproven |
| --- | --- | --- | --- |
| Azure HTTPS | SOC2 `CC6.7`, ISO27001 `A.8.24` | The HTTPS-only setting of each Azure storage account | Other Azure services and other providers, the minimum TLS version, key management |
| Slack guests | SOC2 `CC6.3`, ISO27001 `A.5.18` | Whether each active Slack guest is a single-channel guest | Member and admin access, access reviews, removal of access, other systems |
| Intune devices | SOC2 `CC6.1`, ISO27001 `A.8.24` | Encryption and a check-in within 30 days for each Intune managed device | Devices outside Intune, data stores, key management |
| GitHub branch protection | SOC2 `CC8.1` | Protection with required reviews on the default branch of each active repository | Other branches, change authorization and testing, infrastructure and configuration changes |
| Okta MFA | SOC2 `CC6.1`, `CC6.6`, ISO27001 `A.8.5` | MFA enrollment of each active Okta user | MFA enforcement in sign-on policies, other identity systems, network boundary controls |

When your record must not claim the full criterion, remove the tag from your copy of the
example. The other examples in this reference also carry framework tags. Review each tag in the
same way before you copy an example. Remove a tag that the run cannot support.

## `@policy` decorator parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | `str` | Yes | Unique policy ID (`<provider>.<service>.<name>`) |
| `name` | `str` | Yes | Human-readable name |
| `severity` | `Severity` | Yes | `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `INFO` |
| `frameworks` | `list[FrameworkControl]` | No | Framework control mappings |
| `remediation` | `str` | No | Default remediation attached to failing findings |
| `description` | `str` | No | Long-form description (defaults to the docstring) |
| `rationale` | `str` | No | Why the control matters |
| `references` | `list[str]` | No | Documentation links |
| `services` | `list[str]` | No | Provider services (inferred from the ID if omitted) |
| `permissions` | `list[str]` | No | Provider permissions/scopes the check needs |
| `parameters` | `dict[str, Param]` | No | Tunables; context compatibility policies read them with `ctx.get_param()` |
| `schedule` | `Schedule \| Cron` | No | Run cadence (e.g. `DAILY`) |
| `schedule_enabled` | `bool` | No | Whether the schedule is on by default (`True`) |
| `ai` | `AiRequirement` | No | Keyword-only. Declares model use for `calethia.ai` calls; see [AI questions](#ai-questions-calethiaai) |

`aws_services=` / `aws_permissions=` are **deprecated** aliases of
`services=` / `permissions=` — don't use them in new policies.

## Severity levels

| Level | Meaning |
|-------|---------|
| `Severity.CRITICAL` | Breach imminent — immediate action |
| `Severity.HIGH` | Significant risk — address within 24 hours |
| `Severity.MEDIUM` | Moderate risk — address within 7 days |
| `Severity.LOW` | Minor risk — next sprint |
| `Severity.INFO` | Informational — no direct risk |

## Facade findings helpers

Install `calethia>=0.7.0` for facade-first authoring. A facade policy has no context
parameter, references one registered facade operation, and uses top-level helpers:

| Helper | Description |
|--------|-------------|
| `pass_(resource, message, details=None, severity=None)` | Record a compliant resource |
| `fail(resource, message, details=None, remediation=None, severity=None)` | Record a non-compliant resource |
| `skip(resource, message)` | Skip a non-applicable resource (excluded from the population) |
| `not_evaluated(resource, message, details=None)` | Enumerated but no verdict — keeps the resource in the population |
| `needs_review(resource, reason, details=None)` | Neither pass nor fail until a person decides |
| `error(message)` | Record an evaluation error |
| `result()` | Return the aggregated `PolicyResult` |

Provider facades own provider access. Do not construct clients or credentials in a policy.

## Compatibility context methods

Use these methods only in an explicitly labeled compatibility policy when the exact service has
no registered facade or low-level context work is required.

| Method | Description |
|--------|-------------|
| `ctx.pass_(resource, message, details=None, severity=None)` | Record a compliant resource |
| `ctx.fail(resource, message, details=None, remediation=None, severity=None)` | Record a non-compliant resource (severity override is per-finding) |
| `ctx.skip(resource, message)` | Skip a non-applicable resource (excluded from evaluated counts and from the population) |
| `ctx.not_evaluated(resource, message, details=None)` | Enumerated but no verdict — stays in the population, excluded from evaluated counts |
| `ctx.needs_review(resource, reason, details=None)` | Neither pass nor fail until a person decides; the policy is NEEDS_REVIEW when it has no FAIL |
| `ctx.error(message)` | Record an evaluation error — the run becomes ERROR |
| `ctx.get_param(name)` | Read a declared parameter (declared default when unset) |
| `ctx.make_resource(...)` | Build a `Resource` by hand when no model exists |
| `ctx.result()` | Return the aggregated `PolicyResult` |

`Resource` fields (from `model.to_resource()`): `resource_type` (e.g. `AWS::IAM::User`),
`resource_id` (ARN or unique ID), `resource_name`, `region`, `account_id`.

## `PolicyResult` fields

| Field | Type | Description |
|-------|------|-------------|
| `status` | `PolicyStatus` | `PASS`, `FAIL`, `ERROR`, `NOT_APPLICABLE`, `SKIPPED`, `NEEDS_REVIEW`, `TIMEOUT` |
| `resources_evaluated` | `int` | Evaluated resources (**excludes skips and not_evaluated**) |
| `resources_failed` | `int` | Failing resources |
| `findings` | `list[Finding]` | Every finding (pass/fail/skip/not_evaluated), each with its own `status` |
| `error_message` / `error_details` | `str \| None` / `dict \| None` | Set when `status == ERROR` |

There is no `.passed` / `.failed` / `.skipped` / `.violations` attribute.

## Frameworks: helpers and control ID formats

All nine helpers are functions returning a validated `FrameworkControl`; an unknown
control ID raises `ValueError` at import time.

| Helper | Import | Example control IDs |
|--------|--------|---------------------|
| `SOC2` | `from calethia.frameworks import SOC2` | `CC6.1`, `CC6.6`, `CC7.2`, `CC8.1` |
| `CIS_AWS` | `from calethia.frameworks import CIS_AWS` | `1.4`, `1.10`, `2.1` |
| `CIS_GCP` | `from calethia.frameworks import CIS_GCP` | `1.4`, `1.5`, `1.6` |
| `CIS_Google` | `from calethia.frameworks import CIS_Google` | `1.1`, `1.2`, `1.3` |
| `ISO27001` | `from calethia.frameworks import ISO27001` | `A.5.9`, `A.5.15`, `A.8.32` |
| `NIST_CSF` | `from calethia.frameworks import NIST_CSF` | `PR.AC-1`, `PR.AC-4` |
| `GDPR` | `from calethia.frameworks import GDPR` | `Art.25`, `Art.30`, `Art.32` |
| `HIPAA` | `from calethia.frameworks import HIPAA` | `164.308(a)(1)`, `164.312(a)(1)`, `164.312(b)` |
| `PCI_DSS` | `from calethia.frameworks import PCI_DSS` | `6.2.1`, `8.3.1` |

Enumerate a full catalog programmatically:

```python
from calethia.frameworks import get_framework_controls
controls = get_framework_controls("SOC2")   # dict[str, FrameworkControl]
```

Framework names accepted by `calethia coverage --framework`:
`SOC2`, `CIS_AWS`, `CIS_GCP`, `CIS_Google`, `ISO27001`, `NIST_CSF`, `GDPR`, `HIPAA`,
`PCI_DSS`.

## Penpot browser demo

Use the existing `calethia.browser.BrowserContext` compatibility form and `calethia.ai` for `penpot.browser.webgl_disabled`.
Read the [Penpot browser guide](https://docs.calethia.ai/integrations/penpot) and the companion [AI guidance](ai.md#penpot-browser-functionality-demonstration).
The native PAT form is separate from the organization's encrypted `browser:penpot_demo` password connection.
The native collector and native examples are outside the current scope; do not infer public native policy support from admission UI.
This WebGL rule demonstrates AI functionality and has no security-framework mapping.

## Provider context packages

| Package | Services |
|---------|----------|
| `calethia.aws` | `iam`, `s3`, `ec2`, `vpc`, `cloudtrail`, `kms`, `secrets`, `guardduty`, `rds`, `eks`, `elb`, `waf`, `acm`, `backup`, `cloudwatch`, `config`, `lambda_`, `sns`, `securityhub` |
| `calethia.azure` | `storage`, `keyvault`, `network`, `rbac`, `monitor` (see [Azure](#azure-calethiaazure)) |
| `calethia.gcp` | GCP services (same context pattern) |
| `calethia.github` | e.g. `repository` |
| `calethia.gitlab` | e.g. `project` |
| `calethia.bitbucket` | Bitbucket Cloud workspace, repositories, permissions, branch rules, deploy keys, and reviewers (see [Bitbucket](#bitbucket-calethiabitbucket)) |
| `calethia.okta` | e.g. `users` |
| `calethia.cloudflare` | e.g. `dns` |
| `calethia.gmail` | e.g. `email_security` |
| `calethia.google_workspace` | e.g. `iam`. Device policies need the optional `cloud-identity.devices.readonly` scope and endpoint verification on each computer |
| `calethia.resend` | e.g. `domains` |
| `calethia.snowflake` | e.g. `account` |
| `calethia.bloomfire` | knowledge-base checks |
| `calethia.pagerduty` | `services`, `escalation_policies`, `schedules`, `oncalls`, `users`, `incidents` (see [PagerDuty](#pagerduty-calethiapagerduty)) |
| `calethia.onepassword` | `list_users`, `list_sign_in_attempts`, `list_mfa_events` (see [1Password](#1password-calethiaonepassword)) |
| `calethia.sentry` | Organization settings, members and invitations, and project settings (see [Sentry](#sentry-calethiasentry)) |
| `calethia.intune` | Managed devices and compliance policies (see [Intune](#intune-calethiaintune)) |
| `calethia.slack` | Workspace, members, apps, retention, authentication policy, and audit log reads (see [Slack](#slack-calethiaslack)) |
| `calethia.jira` | Jira Cloud projects, permissions, groups, audit, workflows, and issues (see [Jira](#jira-calethiajira)) |
| `calethia.deel` | Deel people roster for workforce lifecycle checks (see [Deel](#deel-calethiadeel)) |
| `calethia.gusto` | Gusto employee roster for workforce lifecycle checks (see [Gusto](#gusto-calethiagusto)) |
| `calethia.salesforce` | Salesforce users, permission assignments, MFA methods, Health Check risks, and Setup Audit Trail events (see [Salesforce](#salesforce-calethiasalesforce)) |
| `calethia.entra` | Entra ID `users`, `groups`, `roles`, `conditional_access`, and `applications`, plus the tenant `authorization_policy` and `security_defaults` (see [Entra ID](#entra-id-calethiaentra)) |
| `calethia.jamf` | Jamf Pro computer inventory for macOS endpoint checks (see [Jamf Pro](#jamf-pro-calethiajamf)) |
| `calethia.zoom` | Zoom account users, roles, login security, and meeting defaults (see [Zoom](#zoom-calethiazoom)) |
| `calethia.zendesk` | Zendesk team members, custom roles, account security settings, and audit records (see [Zendesk](#zendesk-calethiazendesk)) |
| `calethia.auth0` | Auth0 tenant configuration, database password settings, and log stream metadata (see [Auth0](#auth0-calethiaauth0)) |
| `calethia.datadog` | Datadog org users, roles with permissions, and SAML security settings (see [Datadog](#datadog-calethiadatadog)) |
| `calethia.digitalocean` | DigitalOcean team Droplets, backup policies, firewalls, VPCs, load balancers, SSH keys, databases, Kubernetes clusters, projects, and tags (see [DigitalOcean](#digitalocean-calethiadigitalocean)) |
| `calethia.openai` | OpenAI organization users, invites, projects, project service accounts, project API keys, and Admin API keys (see [OpenAI](#openai-calethiaopenai)) |
| `calethia.linear` | Linear workspace settings, users, team memberships, and issues (see [Linear](#linear-calethialinear)) |
| `calethia.ramp` | Ramp users, physical and virtual cards, and funds (see [Ramp](#ramp-calethiaramp)) |
| `calethia.tailscale` | Tailscale devices, users, tailnet settings, and policy file rules for one tailnet (see [Tailscale](#tailscale-calethiatailscale)) |

Confirm a module exists before importing it in generated code:
`python -c "from calethia.<provider> import <service>"`. If it doesn't exist, tell the
user the SDK doesn't ship that context yet and use the generic `BaseContext` template.

## Zoom (`calethia.zoom`)

### Connection and reads

Configure a customer-owned Server-to-Server OAuth app for the Zoom account in Calethia.
Supply its account ID, client ID, and client secret through connection setup.
Grant `user:read:list_users:admin`, `role:read:list_roles:admin`,
`role:read:list_members:admin`, and `account:read:settings:admin` for the corresponding reads.
Account settings require a paid Zoom plan. A free plan produces `paid_plan_required` for settings reads.
The trusted backend binds the collector and account. Policies never acquire credentials or exchange tokens.
Local `calethia run` rejects Zoom policies because that backend binding is required.

Import operations and model types directly from `calethia.zoom`.

| Operation | Returns | Resource type |
|---|---|---|
| `list_users()` | `list[User]` | `Zoom::Directory::User` |
| `get_user(user_id)` | `User` or `None` | `Zoom::Directory::User` |
| `pending_user_count()` | `int` | none |
| `list_roles()` | `list[Role]` | `Zoom::Directory::Role` |
| `get_role(role_id)` | `Role` or `None` | `Zoom::Directory::Role` |
| `list_role_members()` | `list[RoleMember]` | `Zoom::Directory::RoleMember` |
| `get_account_security()` | `AccountSecuritySettings` | `Zoom::Account::SecuritySettings` |
| `get_meeting_security_defaults()` | `MeetingSecurityDefaults` | `Zoom::Account::MeetingSecurityDefaults` |
| `get_param(name, default)` | policy parameter | none |

### Models and fields

Every model exposes `provider`, `contract_version`, and `account_id`.
All models expose `to_resource()` and `details()`. `Role.members()` returns its memberships.

| Model | Additional fields and properties |
|---|---|
| `User` | `user_id`, `email`, `email_ambiguous`, `status`, `role_id`, `user_type`, `last_login_time`, `user_created_at` |
| `Role` | `role_id`, `name`, `role_type`, `member_count`, `member_ids` |
| `RoleMember` | `role_id`, `user_id` |
| `AccountSecuritySettings` | `collection_complete`, `unknown_fields`, `two_factor_scope`, `two_factor_group_ids`, `two_factor_role_ids`, `sign_in_minimum_length`, `sign_in_requires_special_character`, `consecutive_characters_length`, `sign_in_weak_detection`, `sso_enabled`, `sso_required_for_domains`, `sso_domains`, `sso_bypass_user_count` |
| `MeetingSecurityDefaults` | `collection_complete`, `unknown_fields`, `auto_security`, `waiting_room`, `meeting_passcode_required` |

`UserStatus` contains `ACTIVE` and `INACTIVE`. Pending users contribute only to `pending_user_count()`.
`UserType` contains `BASIC`, `LICENSED`, `UNASSIGNED_WITHOUT_MEETINGS_BASIC`, and `NONE`.
`TwoFactorScope` contains `ALL`, `GROUP`, `ROLE`, and `NONE`.
A never-signed-in user has `last_login_time=None`.
Use normalized `email` only as a join key after checking `email_ambiguous`.
Email stays out of resources, evidence, dumps, and details. Keep email and other personal data out of findings.
Role names also stay out of details and signed evidence.

Resource IDs use the account ID and provider IDs:
`zoom/<account_id>/User/<user_id>`, `zoom/<account_id>/Role/<role_id>`,
`zoom/<account_id>/Role/<role_id>/Member/<user_id>`,
`zoom/<account_id>/AccountSecuritySettings`, and `zoom/<account_id>/MeetingSecurityDefaults`.
Use `ResourceTypes.Zoom.USER`, `ResourceTypes.Zoom.ROLE`, `ResourceTypes.Zoom.ROLE_MEMBER`,
`ResourceTypes.Zoom.ACCOUNT_SECURITY_SETTINGS`, and `ResourceTypes.Zoom.MEETING_SECURITY_DEFAULTS`.

### Unavailable data and worked example

Population reads raise `ZoomUnavailableError` instead of returning an authoritative empty list.
The context marks incomplete populations so a policy cannot pass.
Its `reason` uses a `ZoomUnavailableReason` code, including `missing_scope`, `reconnect_required`,
`paid_plan_required`, `rate_limited`, `egress_blocked`, `stale_collection`, and `empty_population`.
A missing connector raises `ProviderConfigurationError` with `connector_missing`.
Do not catch these errors and report compliance.

Settings getters can return an incomplete object. Require `collection_complete is True` and
`unknown_fields == ()` before making an authoritative settings verdict.
Reading an unknown property raises `ZoomUnavailableError` with `field_unknown`.
A known `None` means Zoom supplied no value; it does not prove compliance.
The example records an error for incomplete settings and requires account-wide two-factor sign-in:

```python
# policies/reference_two_factor.py
from calethia import Result, Severity, error, fail, pass_, policy, result
from calethia.frameworks import SOC2
from calethia.resource_types import ResourceTypes
from calethia.zoom import TwoFactorScope, get_account_security


@policy(
    id="zoom.account_security.reference_two_factor",
    name="Zoom requires two-factor sign-in for every user",
    severity=Severity.HIGH,
    resource_types=[ResourceTypes.Zoom.ACCOUNT_SECURITY_SETTINGS],
    frameworks=[SOC2("CC6.1")],
)
def check_two_factor() -> Result:
    """Require complete settings and two-factor sign-in for every Zoom user."""
    settings = get_account_security()
    if settings.collection_complete is not True or settings.unknown_fields:
        error("Zoom account security settings are incomplete")
        return result()
    if settings.two_factor_scope is TwoFactorScope.ALL:
        pass_(settings.to_resource(), "Two-factor sign-in applies to every user")
    else:
        fail(settings.to_resource(), "Two-factor sign-in does not apply to every user")
    return result()
```

### Shipped policy examples

These examples ship under `sdk/examples/`. Each uses severity `HIGH`.

| Example path | Policy ID | Framework controls | Behavior |
|---|---|---|---|
| `sdk/examples/zoom_account_2fa_required.py` | `zoom.account_security.two_factor_required` | SOC2 CC6.1; CCF access-mfa | Requires two-factor scope ALL |
| `sdk/examples/zoom_sso_enforced_for_domains.py` | `zoom.account_security.sso_enforced_for_domains` | SOC2 CC6.1 | Requires SSO and domain enforcement within the bypass limit |
| `sdk/examples/zoom_password_policy_strength.py` | `zoom.account_security.password_policy_strength` | SOC2 CC6.1 | Requires minimum sign-in length and a special character |
| `sdk/examples/zoom_privileged_role_membership_limited.py` | `zoom.iam.privileged_roles_limited` | SOC2 CC6.3 | Limits distinct active users across configured role IDs |
| `sdk/examples/zoom_meetings_secured_by_default.py` | `zoom.meetings.security_defaults` | SOC2 CC6.6 | Requires auto security and a waiting room or passcode |
| `sdk/examples/zoom_okta_access_removal.py` | `zoom.iam.okta_access_removed` | SOC2 CC6.3; CCF access-deprovisioning | Fails active Zoom access matched to deprovisioned Okta users |

| Policy ID | Parameter | Default | Constraint |
|---|---|---|---|
| `zoom.account_security.sso_enforced_for_domains` | `max_sso_bypass_users` | `1` | Integer at least zero |
| `zoom.account_security.password_policy_strength` | `min_password_length` | `12` | Integer at least one |
| `zoom.iam.privileged_roles_limited` | `privileged_role_ids` | `[]` | List of nonblank role IDs |
| `zoom.iam.privileged_roles_limited` | `max_privileged_users` | `5` | Integer at least zero |

The other examples have no parameters. Empty privileged role IDs produce `not_evaluated`.
Missing or ambiguous identity joins cannot establish successful access removal.
The access-removal example also requires the Okta directory, including deprovisioned users.
See `sdk/docs/zoom.md` for the full account contract and evidence rules.

## Zendesk (`calethia.zendesk`)

### Connection and permissions

A Zendesk Support account connects through Calethia's Zendesk global OAuth client.
The connection identifies the account by its subdomain, for example `acme` for `acme.zendesk.com`.
The grant uses the OAuth 2.0 authorization-code flow and requests exactly three read scopes:
`users:read`, `security:read`, and `auditlogs:read`.
Calethia rejects a grant with a broader, write, or impersonation scope.
A Zendesk response that reports a missing scope gives `invalid_scope`.
A Zendesk administrator must authorize the app. The collector checks the authorizer's role
before each collection, and a non-administrator grant gives `not_admin`.
Calethia stores the delegated access and refresh tokens in the organization's encrypted
credential store. Policies never receive tokens or call Zendesk.
Zendesk invalidates the previous token pair on each refresh.
A grant that Calethia rejects before the run marks the connection reconnect required and stops the run.
A 401 response during collection gives `reauthorization_required`.
The trusted backend binds the collector and the subdomain.
Local `calethia run` rejects Zendesk policies, because Zendesk is a connector-injection provider.
Run Zendesk policies through the Calethia platform.

Audit records and custom roles need a Zendesk Enterprise plan.
The SDK reports a known missing entitlement as `plan_not_entitled` for `list_audit_logs()` and `list_custom_roles()`.
The platform does not supply a plan assertion today.
On a plan without Enterprise, these two reads give `access_denied`.
A plan gate and a denial never pass.

The provider reads team members, custom roles, account security settings, and audit records.
It never reads end users, tickets, Help Center, Chat, Talk, or Sell data.
It never writes to Zendesk.
Remediation ticketing is outside the provider.
Zendesk policies do not create, update, comment on, or read Zendesk tickets.

### Reads and resource types

Import operations and model types directly from `calethia.zendesk`.
Each read returns a complete, fresh population or raises an error.

| Operation | Returns | Resource type |
|---|---|---|
| `list_team_members()` | `list[ZendeskTeamMember]` | `ResourceTypes.Zendesk.DIRECTORY_TEAM_MEMBER` |
| `list_custom_roles()` | `list[ZendeskCustomRole]` | `ResourceTypes.Zendesk.ACCOUNT_CUSTOM_ROLE` |
| `get_security_settings()` | `ZendeskSecuritySettings` | `ResourceTypes.Zendesk.ACCOUNT_SECURITY_SETTINGS` |
| `list_audit_logs()` | `list[ZendeskAuditLog]` | `ResourceTypes.Zendesk.AUDIT_EVENT` |
| `get_param(name, default)` | policy parameter | none |

`list_team_members()` returns agents and administrators only. `list_audit_logs()` returns
the records from the collector's fixed 90-day window.

### Models and fields

The four resource models expose `provider`, `contract_version`, `account_id`, and `unknown_fields`.
`account_id` is the Zendesk subdomain. Each resource model exposes `to_resource()` and `details()`.
`details()` returns the allowlisted fields only.

| Model | Additional fields |
|---|---|
| `ZendeskTeamMember` | `user_id`, `role`, `role_type`, `custom_role_id`, `restricted_agent`, `two_factor_auth_enabled`, `suspended`, `active`, `last_login_at` |
| `ZendeskCustomRole` | `custom_role_id`, `name`, `role_type`, `team_member_count`, `manage_roles` |
| `ZendeskSecuritySettings` | `authentication_agent`, `agent_session_timeout`, `maximum_session_duration`, `maximum_session_duration_enabled`, `ip`, `assumable`, `assumption_duration`, `two_factor_last_update` |
| `ZendeskAuditLog` | `event_id`, `action`, `actor_id`, `source_type`, `source_id`, `created_at` |
| `ZendeskAgentAuthentication` | `two_factor_enforce`, `enforce_sso`, `zendesk_login`, `remote_login`, `google_login`, `office_365_login`, `security_policy_id`, `security_policy_name`, `password`, `unknown_fields` |
| `ZendeskPasswordPolicy` | `password_history_length`, `password_length`, `password_complexity`, `password_in_mixed_case`, `failed_attempts_allowed`, `max_sequence`, `disallow_local_part_from_email`, `password_duration`, `unknown_fields` |

`ZendeskSecuritySettings.authentication_agent` holds a `ZendeskAgentAuthentication`.
The `password_policy` property returns its `ZendeskPasswordPolicy`, or `None`.
`ip` holds `ip_restriction_enabled` and `enable_agent_ip_restrictions`.
`TeamMemberRole` contains `AGENT` and `ADMIN`. `ManageRoles` contains `NONE` and `ALL_EXCEPT_SELF`.
`AssumptionDuration` contains `OFF`, `DAY`, `WEEK`, `MONTH`, `YEAR`, and `ALWAYS`.
A field value of `None` means Zendesk supplied no value. It does not prove compliance.
The models hold no personal names, email addresses, or IP addresses.
`name` and `security_policy_name` are account configuration labels. Keep personal data out of findings.

Resource IDs use the subdomain and the provider IDs:
`zendesk/<subdomain>/TeamMember/<user_id>`, `zendesk/<subdomain>/CustomRole/<custom_role_id>`,
`zendesk/<subdomain>/AccountSecuritySettings`, and `zendesk/<subdomain>/AuditEvent/<event_id>`.

### Unavailable data and worked example

All Zendesk collection fails closed. A read never returns an authoritative empty population
for a missing scope, a missing administrator role, a missing page, or a provider failure.
The context marks the population incomplete, so dependent policies cannot pass.
The collector honors `Retry-After` on 429 and 5xx responses with bounded retries.
A read that still fails is not a complete collection.
A missing connector raises `ProviderConfigurationError` with reason `connector_missing`.
Other failures raise `ZendeskUnavailableError`, a `ProviderEnumerationError`.
Its `reason` holds one `ZendeskUnavailableReason` value:
`connector_missing`, `provider_unreachable`, `provider_unavailable`, `provider_data`,
`account_mismatch`, `unsupported_contract_version`, `stale_collection`, `incomplete_collection`,
`field_unknown`, `invalid_binding`, `not_approved`, `not_admin`, `reauthorization_required`,
`access_denied`, `invalid_scope`, `plan_not_entitled`, `rate_limited`, `provider_error`, or
`pagination_limit`.

Catch both errors only to record `error()` with the reason. Never record a pass or a skip for them.

The example limits failed sign-in attempts for team members.
It records `not_evaluated` and `error()` when the lockout value is unknown:

```python
# policies/zendesk_password_lockout.py
from calethia import Result, Severity, error, fail, not_evaluated, pass_, policy, result
from calethia.errors import ProviderConfigurationError, ProviderEnumerationError
from calethia.frameworks import ISO27001, SOC2
from calethia.resource_types import ResourceTypes
from calethia.zendesk import get_security_settings

MAX_FAILED_ATTEMPTS = 10


@policy(
    id="zendesk.auth.reference_password_lockout",
    name="Zendesk locks team members out after repeated failed sign-ins",
    severity=Severity.MEDIUM,
    resource_types=[ResourceTypes.Zendesk.ACCOUNT_SECURITY_SETTINGS],
    frameworks=[SOC2("CC6.1"), ISO27001("A.8.5")],
)
def check_password_lockout() -> Result:
    """Require a known lockout limit of at most MAX_FAILED_ATTEMPTS."""
    try:
        settings = get_security_settings()
    except (ProviderConfigurationError, ProviderEnumerationError) as exc:
        error(f"Zendesk security settings are unavailable: {exc.reason}")
        return result()
    resource = settings.to_resource()
    password = settings.password_policy
    allowed = password.failed_attempts_allowed if password is not None else None
    if allowed is None:
        not_evaluated(resource, "Zendesk failed sign-in limit is unknown", {"reason_code": "lockout_unknown"})
        error("Zendesk failed sign-in limit is unknown")
        return result()
    details: dict[str, object] = {"failed_attempts_allowed": allowed}
    if allowed <= MAX_FAILED_ATTEMPTS:
        pass_(resource, f"Zendesk locks sign-in after {allowed} failed attempts", details)
    else:
        fail(resource, f"Zendesk allows {allowed} failed sign-in attempts", details)
    return result()
```

### Default policies

The SDK ships six Zendesk default policies under `sdk/examples/`.
Each one fails closed on unavailable, partial, stale, or ambiguous data.
Findings carry reason codes and provider IDs, never names or email addresses.

| Policy ID | Example path | Rule |
|---|---|---|
| `zendesk.auth.agent_2fa_enforced` | `sdk/examples/zendesk_agent_2fa_enforced.py` | Requires two-factor authentication for all team members |
| `zendesk.auth.agent_sso_enforced` | `sdk/examples/zendesk_agent_sso_enforced.py` | Requires enforced SSO with an SSO method and Zendesk password sign-in off |
| `zendesk.auth.agent_session_timeout` | `sdk/examples/zendesk_agent_session_timeout.py` | Limits the session timeout; `max_session_timeout_minutes`, default 60 |
| `zendesk.access.admin_count_limit` | `sdk/examples/zendesk_admin_count_limit.py` | Limits active administrators; `max_admins`, default 5 |
| `zendesk.access.inactive_team_members` | `sdk/examples/zendesk_inactive_team_members.py` | Fails active team members without a recent sign-in; `max_inactive_days`, default 90 |
| `zendesk.logging.audit_records_present` | `sdk/examples/zendesk_audit_records_present.py` | Requires an audit record in the lookback window; `lookback_days`, default 30 (Enterprise plan; otherwise ERROR) |

Remediation ticketing for these findings is outside the Zendesk provider.

## Auth0 (`calethia.auth0`)

### Connection and population limits

An Auth0 connection binds one canonical lowercase `*.auth0.com` tenant domain.
The customer supplies the domain, client ID, and client secret for a machine-to-machine application.
Authorize that application for the Auth0 Management API with these read scopes:
`read:tenant_settings`, `read:guardian_factors`, `read:mfa_policies`, `read:attack_protection`,
`read:connections`, `read:connections_options`, and `read:log_streams`.
Do not grant `create:`, `update:`, or `delete:` scopes, or `read:client_keys`, `read:users`, or `read:logs`.

The platform stores customer credentials in its encrypted per-organization Credential store.
The connector exchanges them for an access token and never persists that token.
These customer credentials do not enter Secret Manager.
Policies never construct credentials, request tokens, or call Auth0 directly.
The trusted runtime injects the collector through `Auth0ContextConfig` and `Auth0Context`.
Local `calethia run` cannot collect Auth0 data; run these policies through the Calethia platform.

Tenant members and dashboard administrators are outside the provider.
The Management API does not expose that population; this provider does not use the Beta Auth0 Teams API.
The end-user population is also excluded: no user profiles, MFA enrollments, sessions, or tenant log events.
Log streams expose export configuration metadata, not the events from `GET /api/v2/logs`.
Tenant MFA settings cannot establish end-user enrollment coverage.

### Public reads and resource types

Import all five facade functions directly from `calethia.auth0`.
Import `ResourceTypes` from `calethia.resource_types`.
Every returned model has `.to_resource()` for finding attribution.

| Operation | Returns | Resource type |
|---|---|---|
| `get_tenant_settings()` | `TenantSettings` | `ResourceTypes.Auth0.TENANT_CONFIGURATION` |
| `get_mfa_configuration()` | `list[MfaFactor \| MfaPolicies]`; factors followed by one policy record | `ResourceTypes.Auth0.TENANT_CONFIGURATION` |
| `get_attack_protection()` | `list[AttackProtection]`; brute-force, breached-password, then suspicious-IP configuration | `ResourceTypes.Auth0.TENANT_CONFIGURATION` |
| `list_database_connections()` | `list[DatabaseConnection]` | `ResourceTypes.Auth0.DATABASE_CONNECTION` |
| `list_log_streams()` | `list[LogStream]` | `ResourceTypes.Auth0.LOG_STREAM` |

The resource type strings are `Auth0::Tenant::Configuration`,
`Auth0::Connections::DatabaseConnection`, and `Auth0::Logging::LogStream`.
Resources use `region="global"` and the canonical tenant domain as `account_id`.
Resource IDs bind the domain, population, and escaped identifier.
Keep the SDK resource identity; do not construct an identity from an unvalidated domain.

### Public models and fields

Import these models and `Auth0UnavailableError` directly from `calethia.auth0`.
Every returned resource model carries `provenance: Provenance`.
Provenance records the canonical `domain`, original `fetched_at`, `api_version="v2"`, and `contract_version="1.0.0"`.

| Model | Fields |
|---|---|
| `TenantSettings` | `session_lifetime` and `idle_session_lifetime` in hours, `session_cookie_mode` (`persistent` or `non-persistent`), `flags: TenantFlags`, `unknown_fields`, `provenance` |
| `TenantFlags` | `allow_legacy_delegation_grant_types`, `allow_legacy_ro_grant_types`, `allow_legacy_tokeninfo_endpoint`, `disable_clickjack_protection_headers`, `enable_dynamic_client_registration`, `enforce_client_authentication_on_passwordless_start` |
| `MfaFactor` | `name`, `enabled`, `provenance`; tenant configuration only |
| `MfaPolicies` | `policies` (tuple of policy names), `provenance`; an empty tuple is a complete observed value |
| `AttackProtection` | `population`, `enabled`, `shields`, `mode`, `max_attempts`, `method`, `stage`, `allowlist_count`, `unknown_fields`, `provenance` |
| `AttackStage` | `name`, `shields`, `max_attempts`; names are `pre-user-registration`, `pre-change-password`, `pre-login`, or `pre-custom-token-exchange` |
| `DatabaseConnection` | `id`, `name`, `strategy="auth0"`, `password_policy: PasswordPolicy \| None`, `password_policy_ambiguous`, `unknown_fields`, `provenance` |
| `PasswordPolicy` | `password_policy`, `min_length`, `history_enabled`, `history_size`, `no_personal_info`, `dictionary_enabled` |
| `LogStream` | `id`, `name`, `type`, `status` (`active`, `paused`, or `suspended`), `provenance`; no sink credentials, filters, or PII configuration |
| `Provenance` | `domain`, `fetched_at`, `api_version`, `contract_version` |

`AttackProtection.population` is `brute_force_protection`, `breached_password_detection`, or `suspicious_ip_throttling`.
`allowlist_count` is an entry count; addresses never enter the model.
Optional settings can be `None`. Treat `None` as unknown, never as a secure default.
The facade rejects nonempty `unknown_fields` before returning settings, protection, or database records.
It also rejects a missing or ambiguous database password policy.
Individual optional password fields can still be `None`; check each field that your policy needs.

### Unavailable states

A failed read raises `Auth0UnavailableError`, which extends the public `ProviderEnumerationError`.
The error has `state="unavailable"`, `resource` (the population), and a bounded `reason`.
Reasons include `reconnect_required`, `missing_permission`, `missing_page`, `pagination_limit`,
`rate_limited`, `provider_unavailable`, `egress_blocked`, `malformed_response`,
`ambiguous_password_policy`, `invalid_binding`, `stale`, and the fallback `unavailable`.
A missing collector raises `ProviderConfigurationError` with `reason="missing_connector"`.
Both base errors are available from `calethia.errors`.
Facade calls require an active Auth0 binding in a policy run.

Incomplete pages, collection errors, malformed data, and a tenant mismatch cannot prove compliance.
Data older than 24 hours, a future timestamp, or a timestamp without a timezone is unavailable.
The combined MFA read requires both populations; the attack-protection read requires all three configurations.
Let read errors surface as ERROR, or record `error()` with a fixed diagnostic.
Never catch them to return PASS, SKIP, or an empty list.

Only a verified complete database or log-stream population can return an empty list.
The default password policy skips a verified empty database population with an explicit reason.
The default active-export policy fails a verified empty log-stream population.
An empty MFA policy tuple is observable configuration and fails the default MFA requirement.

### Default policies and worked example

The SDK ships these policies in `calethia.policies.auth0`:

| Policy ID | Pass condition and parameters |
|---|---|
| `auth0.tenant.mfa_required` | `all-applications` and at least one enabled strong factor: `otp`, `push-notification`, `webauthn-roaming`, `webauthn-platform`, or `duo`. `allow_adaptive_mfa`, default `False`, accepts `confidence-score` for Enterprise tenants with Adaptive MFA enabled. |
| `auth0.attack_protection.brute_force_blocking` | Enabled, `shields` contains `block`, and `max_attempts` is at most `max_attempts`, default 10. |
| `auth0.attack_protection.breached_password_blocking` | Enabled and login `shields` contains `block`. |
| `auth0.connections.password_policy_strength` | Every database connection has `password_policy` of `good` or `excellent` and length at least `min_length`, default 12. |
| `auth0.tenant.idle_session_bounded` | Known idle lifetime at most `max_idle_hours`, default 24 hours. |
| `auth0.log_streams.active_export` | At least one log stream has `status="active"`; a verified empty list fails. |

The following public-API example shows the shipped idle-session policy at its default 24-hour threshold.
Save the example as its own policy file. Do not import the pack's private support helpers.
Use the shipped policy to configure `max_idle_hours` without editing policy code.

```python
# policies/idle_session_bounded.py
from calethia import Result, Severity, error, fail, pass_, policy, result
from calethia.auth0 import get_tenant_settings
from calethia.frameworks import ISO27001, SOC2
from calethia.resource_types import ResourceTypes


@policy(
    id="auth0.tenant.idle_session_bounded",
    name="Auth0 Bounds Idle Session Lifetime",
    severity=Severity.HIGH,
    resource_types=[ResourceTypes.Auth0.TENANT_CONFIGURATION],
    frameworks=[SOC2("CC6.1"), ISO27001("A.8.5")],

)
def check() -> Result:
    """Require an observed idle session lifetime within the configured limit."""
    settings = get_tenant_settings()
    if settings.idle_session_lifetime is None:
        error("Auth0 tenant idle session lifetime is unknown")
        return result()
    resource = settings.to_resource()
    if settings.idle_session_lifetime <= 24:
        pass_(resource, "Tenant idle session lifetime is within 24 hours")
    else:
        fail(resource, "Tenant idle session lifetime exceeds 24 hours")
    return result()
```

## Bitbucket (`calethia.bitbucket`)

### Connection

Use a `DIRECT` connection with a customer-issued Atlassian API token for Bitbucket Cloud.
Calethia sends the token as a Bearer token. Grant all four scopes.

- `read:workspace:bitbucket`
- `read:repository:bitbucket`
- `admin:repository:bitbucket`
- `read:pullrequest:bitbucket`

The connecting account must be a workspace administrator and an administrator of each repository that Calethia collects.
Calethia stores the API token and workspace slug only in the encrypted per-organization `Credential` store.
The connection uses no platform secret. Policy code receives no credentials.

Bitbucket policies run on the platform. The platform binds a trusted collector to one workspace connection.
Local `calethia run` cannot build a Bitbucket context because it cannot supply that collector.
The SDK exports `BitbucketContext`, `BitbucketContextConfig`, and `BitbucketConnector` for context setup.
It also exports `API_VERSION` and `CONTRACT_VERSION`. Policy code uses the facade below.

### Facade reads

Import the functions and models directly from `calethia.bitbucket` and `ResourceTypes` from `calethia`.
Each function returns its listed success type or `BitbucketUnavailable` for an unavailable read.
Pass repository UUIDs from `list_repositories()`.
With no UUID, `list_repository_permissions()` reads permissions across repositories in scope.
With `require_admin=True`, `list_repositories()` rejects recorded HTTP 403 denials for branching models, branch restrictions, and deploy keys.
Read default reviewers separately with `get_default_reviewers()` to check access to that data.
With the same option, `list_workspace_permissions()` requires workspace scope and also rejects recorded HTTP 403 denials for repository permissions.

| Function | Success type |
|---|---|
| `get_workspace()` | `Workspace` |
| `list_repositories(*, require_admin=False)` | `tuple[Repository, ...]` |
| `get_branch_restrictions(repository_uuid)` | `tuple[BranchRestriction, ...]` |
| `get_main_branch_protection(repository_uuid, *, declare_ambiguity=True)` | `MainBranchProtection` |
| `list_deploy_keys(repository_uuid)` | `tuple[DeployKey, ...]` |
| `list_workspace_permissions(*, require_admin=False)` | `tuple[WorkspaceMember, ...]` |
| `list_repository_permissions(repository_uuid=None)` | `tuple[RepositoryPermission, ...]` |
| `get_default_reviewers(repository_uuid)` | `DefaultReviewerSet` |

### Models and resource types

Call `to_resource()` on a model with a resource type to attach a finding to that resource.

| Model | Resource type | Fields |
|---|---|---|
| `Workspace` | `ResourceTypes.Bitbucket.WORKSPACE` | `workspace_uuid` |
| `WorkspaceMember` | `ResourceTypes.Bitbucket.WORKSPACE_MEMBER` | `workspace_uuid`, `account_uuid`, `permission` |
| `Repository` | `ResourceTypes.Bitbucket.REPOSITORY` | `workspace_uuid`, `uuid`, `full_name`, `is_private`, `fork_policy`, `main_branch`, `project_key`, `updated_on` |
| `RepositoryPermission` | `ResourceTypes.Bitbucket.REPOSITORY_PERMISSION` | `workspace_uuid`, `repository_uuid`, `account_uuid`, `permission` |
| `BranchRestriction` | `ResourceTypes.Bitbucket.BRANCH_RESTRICTION` | `workspace_uuid`, `repository_uuid`, `id`, `kind`, `branch_match_kind`, `branch_type`, `pattern`, `value`, `exempt_users`, `exempt_groups` |
| `MainBranchProtection` | `ResourceTypes.Bitbucket.MAIN_BRANCH_PROTECTION` | `workspace_uuid`, `repository_uuid`, `main_branch`, `state`, `matching_restrictions` |
| `DeployKey` | `ResourceTypes.Bitbucket.DEPLOY_KEY` | `workspace_uuid`, `repository_uuid`, `id`, `added_on`, `last_used` |
| `DefaultReviewerSet` | `ResourceTypes.Bitbucket.DEFAULT_REVIEWER_SET` | `workspace_uuid`, `repository_uuid`, `reviewers` |
| `DefaultReviewer` | None | `account_uuid`, `reviewer_type` |
| `BitbucketUnavailable` | None | `reason` |

`WorkspaceMember.permission` is `owner`, `collaborator`, or `member`.
`RepositoryPermission.permission` is `admin`, `write`, `read`, or `none`.
`Repository.fork_policy` is `allow_forks`, `no_public_forks`, or `no_forks`.
`DefaultReviewerSet.reviewers` is a tuple of `DefaultReviewer` records of type `project` or `repository`.
Unknown exemption counts on a `BranchRestriction` are `None`.
Deploy key timestamps can be `None`.

### Default branch protection

Use `get_branch_restrictions()` for the raw repository rules. Use `get_main_branch_protection()` for evaluated default branch matches.
The `BranchMatchKind` values describe how Bitbucket selects branches.

- `glob` matches the default branch name with case-sensitive matching. Only `*` is a wildcard.
  A missing pattern or a pattern containing `?` or `[` is ambiguous.
- `branching_model` uses resolved development and production targets or the configured feature, bugfix, release, and hotfix prefixes.
  Inconsistent targets or overlapping prefixes that include the selected type make a match ambiguous.
- `unrecognized` is ambiguous. A missing default branch or an unknown branching model selector also makes a match ambiguous.

`MainBranchProtection.matching_restrictions` contains only definite matches.
Its `ProtectionState` describes the available evidence.

- `repository_rules_observed` means at least one repository rule applies. An auto-merge rule alone does not establish protection.
- `no_matching_repository_rules` means the collection has no matching protection rule from the repository.
- `ambiguous` covers unresolved matches, a matching rule of unknown kind, a missing default branch, or possible project rules.
  The collector treats a project or missing project information as possible inheritance.

With `declare_ambiguity=True` (the default), an ambiguous state marks the population incomplete. A policy that records `pass_()` can still report `PASS`.
Inspect `state` and call `error()` when ambiguity leaves the policy requirement unproven.
Use `declare_ambiguity=False` only when a definite matching rule can independently prove the policy requirement.
The shipped branch policies use that option and report an error when ambiguity leaves the requirement unproven.

### Unavailable reads

Handle `BitbucketUnavailable(reason)` before you evaluate the returned population. Call `error()` and return `result()`.
An unavailable read marks the affected population incomplete. Partial or ambiguous evidence alone cannot support a passing result.
Scope or configuration mistakes can raise errors separately from a collection result.

A collection response of HTTP 401 invalidates the snapshot with `reconnect_required`.
HTTP 403 records `access_denied` for the affected read.
HTTP 429 records `rate_limited`. HTTP 5xx records `provider_unavailable`.
The collector allows bounded retries for HTTP 429 and 5xx responses.
The collector retains a recorded failure even if a retry reads a page.
The SDK does not return partial populations as successful reads.
An incomplete population with no recorded failure code returns `incomplete_population`.

| `UnavailableReason` value | Meaning |
|---|---|
| `invalid_binding` | The snapshot does not belong to the bound organization and connection, or the collector lacks a valid binding. |
| `reconnect_required` | The token expired or Bitbucket rejected it. |
| `access_denied` | Bitbucket denied a read. |
| `workspace_mismatch` | The collected workspace does not match the connection. |
| `invalid_response` | The response or collection data failed validation. |
| `invalid_next_link` | A pagination link is invalid or repeated. |
| `rate_limited` | Bitbucket rate limited collection. |
| `provider_unavailable` | Bitbucket or the collector could not complete a request. |
| `request_budget_exhausted` | The collector used its request budget. |
| `incomplete_population` | The collection is incomplete and has no more specific failure code. |
| `stale_collection` | The collection data cannot support a current read. |
| `unsupported_contract` | The snapshot has an unsupported provider, version, or scope. |
| `repository_unavailable` | The snapshot lacks the requested repository or its governance data. |
| `workspace_scope_required` | The workspace admin check cannot run in an environment-scoped policy. |

### Default policies

| Policy ID | Severity | Rule | Parameters and defaults |
|---|---|---|---|
| `bitbucket.branch.no_delete` | HIGH | Require a matching restriction that blocks deletion of the default branch. | None |
| `bitbucket.branch.no_force_push` | HIGH | Require a matching restriction that blocks force pushes to the default branch. | None |
| `bitbucket.branch.require_approvals` | HIGH | Require a matching rule with the configured minimum approvals before a merge. The policy treats values below 1 as 1. | `min_approvals=1` |
| `bitbucket.branch.require_passing_builds` | HIGH | Require a matching rule with at least one passing build before a merge. | None |
| `bitbucket.repo.deploy_keys_in_use` | MEDIUM | Require each deploy key to have a recorded use within the allowed interval. | `max_days_unused=90` |
| `bitbucket.repo.no_public_forks` | HIGH | Require private repositories to block public forks. | None |
| `bitbucket.repo.private_visibility` | HIGH | Require each repository to be private. | None |
| `bitbucket.workspace.owner_count_limited` | MEDIUM | Require at least one workspace owner and limit the owner count to the configured maximum. | `max_owners=3` |

### Example

Check repository visibility only after the SDK verifies the inventory and checks for repository admin access denials.

```python
from calethia import ResourceTypes, Result, Severity, error, fail, pass_, policy, result
from calethia.bitbucket import BitbucketUnavailable, get_workspace, list_repositories
from calethia.frameworks import ISO27001, SOC2


@policy(
    id="custom.bitbucket.private_repositories",
    name="Require Private Bitbucket Repositories",
    severity=Severity.HIGH,
    resource_types=[ResourceTypes.Bitbucket.REPOSITORY],
    frameworks=[SOC2("CC6.1"), ISO27001("A.8.4")],
)
def check_private_repositories() -> Result:
    repositories = list_repositories(require_admin=True)
    if isinstance(repositories, BitbucketUnavailable):
        error(f"Bitbucket population is unavailable ({repositories.reason.value})")
        return result()

    if not repositories:
        workspace = get_workspace()
        if isinstance(workspace, BitbucketUnavailable):
            error(f"Bitbucket population is unavailable ({workspace.reason.value})")
        else:
            pass_(workspace.to_resource(), "Verified repository population is empty", {"complete": True})
        return result()

    for repository in repositories:
        if repository.is_private:
            pass_(repository.to_resource(), "Repository is private")
        else:
            fail(repository.to_resource(), "Repository is public")
    return result()
```

## Datadog (`calethia.datadog`)

### Connection, keys, and site

A Datadog connection binds one Datadog organization on one site.
The customer supplies one organization API key, one application key, and the site.
The site is one of seven commercial sites:
`datadoghq.com`, `us3.datadoghq.com`, `us5.datadoghq.com`, `datadoghq.eu`,
`ap1.datadoghq.com`, `ap2.datadoghq.com`, and `uk1.datadoghq.com`.
Calethia does not support the US1-FED and US2-FED government sites.

Create the application key for a Datadog service account, so the key does not depend on one person.
Give the service account a custom role that holds the `user_access_read` permission.
Scope the application key to `user_access_read`.
The connection check rejects a key without that permission with `missing_permission:user_access_read`.
The check warns with `application_key_owner_not_service_account` when a human user owns the key.
Calethia stores both keys in the organization's encrypted credential store.
No Calethia platform secret exists for Datadog. Policies never receive a key or call Datadog.

The site fixes the API host as `https://api.<site>`.
The connection stores the site, the org ID, and the org public ID.
Each collection first checks that the keys still resolve to the stored org.
Keys that Datadog rejects give `reconnect_required`, and keys for another org give `org_mismatch`.
Both failures stop the run. Reconnect with valid keys for the stored org.
To bind another site or org, disconnect and connect again.
The trusted backend builds a `DatadogContext` from `DatadogContextConfig`.
The connection supplies `datadog_site`, `datadog_org_id`, and `datadog_org_public_id`.
The config `account_id` must equal `datadog_org_id`.
Local `calethia run` rejects Datadog policies, because Datadog is a connector-injection provider.
Run Datadog policies through the Calethia platform.

The provider reads the users, the roles with their permissions, and the SAML settings of the org.
It never reads Audit Trail events, monitors, dashboards, the API key and application key inventory, or log retention settings.
It never writes to Datadog. It does not create keys, disable users, edit roles, or change monitors.

### Reads and resource types

Import operations and model types directly from `calethia.datadog`.

| Operation | Returns | Resource type |
|---|---|---|
| `list_users()` | `list[User]` | `ResourceTypes.Datadog.USER` |
| `get_user(user_id)` | `User \| None` | `ResourceTypes.Datadog.USER` |
| `list_roles()` | `list[Role]` | `ResourceTypes.Datadog.ROLE` |
| `get_role(role_id)` | `Role \| None` | `ResourceTypes.Datadog.ROLE` |
| `get_org_security_settings()` | `OrgSecuritySettings` | `ResourceTypes.Datadog.ORG_SECURITY_SETTINGS` |
| `get_param(name, default)` | policy parameter | none |

`list_users()` returns users in every status. `get_user()` and `get_role()` read the whole population first.
A population read returns a fresh, complete, non-empty population, or it raises.

### Models and fields

Every model has `provider`, `contract_version`, and `org_id`, the Datadog org ID.
Each model has `to_resource()` and `details()`. `details()` returns the allowlisted fields only.

| Model | Additional fields |
|---|---|
| `User` | `user_id`, `email`, `status`, `disabled`, `verified`, `mfa_enabled`, `service_account`, `last_login_time`, `created_at`, `modified_at`, `role_ids` |
| `Role` | `role_id`, `name`, `user_count`, `permission_names` |
| `OrgSecuritySettings` | `collection_complete`, `unknown_fields` |

`UserStatus` contains `ACTIVE`, `PENDING`, and `DISABLED`.
`User.is_active` is true only for an `active` user who is not disabled.
`last_login_time` is `None` for a user who never signed in.
`Role.has_permission(name)` checks one permission name, for example `org_management`.
`Role.name` is a display label. Identify a role by `role_id`.

**The email is a join key only.** `User.email` holds the trimmed, lowercase Datadog email.
Use it only to match a Datadog user to an identity-provider user, for example an Okta user.
The model leaves the email out of `repr`, `model_dump()`, `details()`, resources, evidence, and catalog attributes.
Never put the email in a finding message or in finding details.
The user name, handle, title, and icon never reach the SDK.

`OrgSecuritySettings` exposes four read-only properties:
`saml_enabled`, `saml_strict_mode_enabled`, `saml_autocreate_users_domains_enabled`, and `saml_idp_initiated_login_enabled`.
`unknown_fields` lists each property that Calethia could not read.
Reading that property raises `DatadogUnavailableError` with the reason `field_unknown`.
That read does not mark the population incomplete, so a policy that catches it must record `error()`.
`collection_complete` is false when the backend could not read the whole settings object.
A policy that needs authoritative settings requires `collection_complete` and catches `field_unknown`.

Resource IDs use the org ID and the provider IDs:
`datadog/<org_id>/User/<user_id>`, `datadog/<org_id>/Role/<role_id>`, and `datadog/<org_id>/OrgSecuritySettings`.

### Unavailable data and worked example

All Datadog collection fails closed.
A read never returns an empty population for a missing permission, a missing page, or a provider failure.
The context marks the population incomplete before it raises, so dependent policies cannot pass.
The collector retries a 429 response and a transient 5xx response with bounded backoff.
A read that still fails is not a complete collection.
A collection older than 24 hours gives `stale_collection`.
The collector discards provider fields outside the allowlist.
Those fields never reach a model or evidence.
A missing connector raises `ProviderConfigurationError` with reason `connector_missing`.
Other failures raise `DatadogUnavailableError`, a `ProviderEnumerationError`.
Its `reason` holds one `DatadogUnavailableReason` value:
`invalid_binding`, `reconnect_required`, `org_mismatch`, `egress_blocked`, `missing_permission`,
`settings_not_returned`, `population_count_mismatch`, `rate_limited`, `provider_unavailable`,
`provider_response`, `pagination_limit`, `incomplete_collection`, `empty_population`,
`stale_collection`, `provider_data`, `provider_unreachable`, `unsupported_contract_version`, or `field_unknown`.

Catch both errors only to record `error()` with the reason. Never record a pass or a skip for them.

The example requires that a SAML sign-in creates no Datadog user.
It records `not_evaluated` and `error()` when the setting is unknown:

```python
# policies/datadog_saml_autocreate_off.py
from calethia import Result, Severity, error, fail, not_evaluated, pass_, policy, result
from calethia.datadog import DatadogUnavailableError, get_org_security_settings
from calethia.errors import ProviderConfigurationError, ProviderEnumerationError
from calethia.frameworks import ISO27001, SOC2
from calethia.resource_types import ResourceTypes


@policy(
    id="datadog.org.reference_saml_autocreate_off",
    name="Datadog SAML sign-in does not create users",
    severity=Severity.MEDIUM,
    resource_types=[ResourceTypes.Datadog.ORG_SECURITY_SETTINGS],
    frameworks=[SOC2("CC6.2"), ISO27001("A.5.16")],
)
def check_saml_autocreate_off() -> Result:
    """Require a known, complete setting that SAML sign-in does not create Datadog users."""
    try:
        settings = get_org_security_settings()
    except (ProviderConfigurationError, ProviderEnumerationError) as exc:
        error(f"Datadog org security settings are unavailable: {exc.reason}")
        return result()
    resource = settings.to_resource()
    try:
        autocreate = settings.saml_autocreate_users_domains_enabled
    except DatadogUnavailableError:
        not_evaluated(resource, "Datadog SAML user creation is unknown", {"reason_code": "field_unknown"})
        error("Datadog SAML user creation is unknown")
        return result()
    if not settings.collection_complete:
        not_evaluated(resource, "Datadog org security settings are incomplete", {"reason_code": "settings_incomplete"})
        error("Datadog org security settings are incomplete")
        return result()
    details: dict[str, object] = {"saml_autocreate_users_domains_enabled": autocreate}
    if autocreate:
        fail(resource, "Datadog SAML sign-in creates users from allowed domains", details)
    else:
        pass_(resource, "Datadog SAML sign-in does not create users", details)
    return result()
```

### Default policies

The SDK ships five Datadog default policies in `calethia.policies.datadog`.
Each one fails closed on unavailable, incomplete, empty, stale, or ambiguous data.
Findings carry user IDs, role IDs, statuses, timestamps, and reason codes. They never carry an email or a name.

| Policy ID | Module path | Rule |
|---|---|---|
| `datadog.users.mfa_enabled` | `sdk/calethia/policies/datadog/users/mfa_enabled.py` | Every active human user has MFA enabled, unless SAML strict mode delegates MFA to the identity provider |
| `datadog.users.inactive_accounts_disabled` | `sdk/calethia/policies/datadog/users/inactive_accounts_disabled.py` | Every active human user signed in recently, or was created recently when the user never signed in; `max_inactive_days`, default 90 |
| `datadog.users.okta_deprovisioned_users_disabled` | `sdk/calethia/policies/datadog/users/okta_deprovisioned_users_disabled.py` | Every Datadog user whose email matches one deprovisioned or suspended Okta user is disabled |
| `datadog.roles.org_management_assignment_limited` | `sdk/calethia/policies/datadog/roles/org_management_assignment_limited.py` | Limits the active users who hold `org_management`; `max_org_management_users`, default 5 |
| `datadog.org.saml_strict_mode_enabled` | `sdk/calethia/policies/datadog/org/saml_strict_mode_enabled.py` | SAML and SAML strict mode are both on |

An active human user is an `active` user who is not disabled and is not a service account.
The MFA and inactivity policies exclude pending users, disabled users, and service accounts.
The org management policy counts active service accounts too.
The Okta policy judges only the Datadog users that match a removed Okta user.
An active human user without an email cannot join to Okta, so the Okta policy records an error.
Each user-population policy records its excluded users as a reasoned sampling opt-out.
The excluded users then do not appear as unevaluated.
An org with no active human user gives `NOT_APPLICABLE` for the MFA and inactivity policies.

**The SAML policy depends on the org settings read path.**
Calethia reads the SAML settings from `GET /api/v1/org/{public_id}`. Datadog documents no permission for that endpoint.
The settings are known only when the response to the scoped key carries a `settings` object.
A response without `settings` gives `settings_not_returned`. An HTTP 403 response gives `missing_permission`.
In both cases `datadog.org.saml_strict_mode_enabled` records an error.
The MFA policy also records an error and evaluates no user, because it cannot decide MFA delegation.
The users and roles reads keep their own status.

## DigitalOcean (`calethia.digitalocean`)

### Connection and data limits

A DigitalOcean connection binds one team. The customer creates a personal access token
(prefix `dop_v1_`) with Custom Scopes in the DigitalOcean control panel.
Grant only these read scopes: `account:read`, `droplet:read`, `regions:read`, `sizes:read`,
`actions:read`, `image:read`, `snapshot:read`, `firewall:read`, `vpc:read`, `load_balancer:read`,
`ssh_key:read`, `database:read`, `kubernetes:read`, `project:read`, and `tag:read`.
Do not grant any other scope, such as a `create`, `update`, or `delete` scope, or a scope that
reveals credentials, such as `database:view_credentials` or `kubernetes:access_cluster`.
The connection records the team UUID from `GET /v2/account`.
The first read in each policy run confirms that the token still belongs to that team.

The platform stores the token in its encrypted per-organization Credential store, never in Secret Manager.
Calethia operates no DigitalOcean OAuth app.
Policies never construct credentials or call the DigitalOcean API directly.
The trusted runtime injects `DigitalOceanContext` for the bound team.
Local `calethia run` rejects DigitalOcean policies; run them through the Calethia platform.

The provider reads configuration only. These populations and fields are outside it:

- Team members and member two-factor status. The public v2 API documents no endpoint for them.
- Spaces buckets, Spaces access keys, and S3-compatible requests.
- A database encryption field. The API has none. DigitalOcean documents encryption at rest and in
  transit for every managed database engine as a provider responsibility. Cite that attestation
  in a narrative control, not a cluster field.
- Credential material: database users, connection strings, kubeconfig files, Kubernetes endpoints,
  load balancer certificates, and SSH public key material. `SshKey` holds the fingerprint only.

The collector discards each response field outside its allowlist.
That field never reaches a model, evidence, or a log line.

### Reads and resource types

Import all eleven facade functions directly from `calethia.digitalocean`.
Import `ResourceTypes` from `calethia.resource_types`; each type below is an attribute of `ResourceTypes.DigitalOcean`.
Every returned model has `.to_resource()` for finding attribution.

| Operation | Returns | Resource type |
|---|---|---|
| `list_droplets()` | `list[Droplet]` | `DROPLET` |
| `list_backup_policies()` | `list[DropletBackupPolicy]` | `DROPLET_BACKUP_POLICY` |
| `list_firewalls()` | `list[Firewall]` | `FIREWALL` |
| `list_vpcs()` | `list[Vpc]` | `VPC` |
| `list_load_balancers()` | `list[LoadBalancer]` | `LOAD_BALANCER` |
| `list_ssh_keys()` | `list[SshKey]` | `SSH_KEY` |
| `list_database_clusters()` | `list[DatabaseCluster]` | `DATABASE_CLUSTER` |
| `list_database_trusted_sources()` | `list[DatabaseTrustedSource]` | `DATABASE_TRUSTED_SOURCE` |
| `list_kubernetes_clusters()` | `list[KubernetesCluster]` | `KUBERNETES_CLUSTER` |
| `list_projects()` | `list[Project]` | `PROJECT` |
| `list_tags()` | `list[Tag]` | `TAG` |

Resource IDs use the form `do:<kind>:<id>`, for example `do:droplet:<id>` and `do:tag:<name>`.
A backup policy is `do:droplet:<id>:backup_policy`.
A trusted source is `do:database:<cluster>:trusted_source:<uuid>`.
Keep the SDK resource identity; do not construct one yourself.

`list_database_trusted_sources()` returns the firewall rules of every listed cluster.
Join a source to its cluster through `DatabaseTrustedSource.cluster_uuid` and `DatabaseCluster.id`.
Join a backup policy to its Droplet through `DropletBackupPolicy.droplet_id` and `Droplet.id`.
Calethia has not yet confirmed the scope that `GET /v2/droplets/backups/policies` requires.
When the token cannot read that endpoint, `list_backup_policies()` raises with `missing_scope`.

### Models and fields

Import these models directly from `calethia.digitalocean`.
Every top-level model carries `provenance: DigitalOceanProvenance`.

| Model | Fields |
|---|---|
| `Droplet` | `id`, `name`, `status`, `created_at`, `region`, `tags`, `vpc_uuid`, `features`, `locked`, `provenance`; the `backups_enabled` property is `True` when `features` holds `backups` |
| `DropletBackupPolicy` | `droplet_id`, `backup_enabled`, `backup_policy`, `next_backup_window`, `provenance` |
| `BackupPlan` | `plan`, `retention_period_days` |
| `BackupWindow` | `start`, `end` |
| `Firewall` | `id`, `name`, `status`, `inbound_rules`, `outbound_rules`, `droplet_ids`, `tags`, `created_at`, `pending_changes`, `provenance` |
| `FirewallRule` | `protocol`, `ports`, `selector`; `allows_port(port)` treats `"0"` and an unreadable value as every port |
| `FirewallSelector` | `addresses`, `droplet_ids`, `load_balancer_uids`, `kubernetes_ids`, `tags`; the `open_to_any_address` property covers all of IPv4 or IPv6 |
| `PendingChange` | `droplet_id`, `removing`, `status` |
| `Vpc` | `id`, `name`, `region`, `ip_range`, `default`, `created_at`, `urn`, `provenance` |
| `LoadBalancer` | `id`, `name`, `status`, `region`, `forwarding_rules`, `redirect_http_to_https`, `firewall`, `vpc_uuid`, `network`, `type`, `tls_cipher_policy`, `created_at`, `provenance` |
| `ForwardingRule` | `entry_protocol`, `target_protocol`, `tls_passthrough` |
| `LoadBalancerFirewall` | `allow`, `deny` |
| `SshKey` | `id`, `fingerprint`, `name`, `provenance` |
| `DatabaseCluster` | `id`, `name`, `engine`, `version`, `status`, `region`, `tags`, `private_network_uuid`, `maintenance_window`, `provenance` |
| `DatabaseMaintenanceWindow` | `day`, `hour`, `pending` |
| `DatabaseTrustedSource` | `uuid`, `cluster_uuid`, `type`, `value`, `created_at`, `provenance` |
| `KubernetesCluster` | `id`, `name`, `region`, `version`, `auto_upgrade`, `surge_upgrade`, `ha`, `vpc_uuid`, `tags`, `maintenance_policy`, `status`, `control_plane_firewall`, `registry_enabled`, `created_at`, `provenance` |
| `KubernetesMaintenancePolicy` | `start_time`, `duration`, `day` |
| `ControlPlaneFirewall` | `enabled`, `allowed_addresses` |
| `Project` | `id`, `name`, `environment`, `is_default`, `created_at`, `provenance` |
| `Tag` | `name`, `resources`, `provenance` |
| `TagResourceCounts` | `count`, `droplets`, `images`, `volumes`, `volume_snapshots`, `databases` |
| `DigitalOceanProvenance` | `team_uuid`, `contract_version`, `endpoint`, `fetched_at`; `is_stale()` is `True` for a read older than 24 hours or more than 5 minutes in the future |

`Project.environment` is a `ProjectEnvironment` (`Development`, `Staging`, or `Production`), or `None` when the project sets no environment.
Only the project record supplies an environment; the SDK never derives one for another resource.
Tag names keep the provider's case, and no model lowercases a tag.
A cluster with no trusted source accepts connections from any source.
Optional values can be `None`. Treat `None` as unknown, never as a secure default.

### Unavailable data

A failed read raises `DigitalOceanUnavailableError`, which extends the public `ProviderEnumerationError`.
The error has `resource` (the population) and a fixed `reason`: `invalid_binding`, `reconnect_required`,
`team_mismatch`, `unsupported_account_context`, `egress_blocked`, `missing_scope`, `unknown_fields`,
`population_count_mismatch`, `rate_limited`, `provider_unavailable`, or `provider_response`.
A population over the page cap raises `PaginationLimitError`. Both base errors are available from `calethia.errors`.
No provider text reaches an error message.

A revoked or expired token gives `reconnect_required`. A missing scope gives `missing_scope` for that population only.
The SDK retries a 429, 500, 502, 503, or 504 response a bounded number of times.
A 429 waits for `Retry-After` or `ratelimit-reset`, at most 60 seconds per retry.
A failed page or a record count that differs from `meta.total` marks the population incomplete.
An incomplete population raises; it never returns a partial list.
Only a verified complete population returns an empty list.

Let read errors surface as ERROR, or record `error()` with a fixed message.
Never catch them to return PASS, SKIP, or an empty list.
The facade does not reject old data. Check `provenance.is_stale()` and record `error()` for a stale read.

### Default policies and a tag-scoped example

The SDK ships five DigitalOcean default policies under `sdk/examples/`.
Each one records ERROR for an unavailable, partial, or stale collection.
An ambiguous value records a NOT_EVALUATED finding and an error, unless an explicit failure on the same resource takes precedence.
"Any address" means full coverage of the IPv4 or IPv6 space, such as `0.0.0.0/0` or `::/0`.

| Policy ID | Module path | Rule |
|---|---|---|
| `digitalocean.firewall.no_public_admin_ports` | `sdk/examples/digitalocean_firewall_no_public_admin_ports.py` | No firewall lets any address reach TCP port 22 or 3389, including through split rules |
| `digitalocean.database.trusted_sources_restricted` | `sdk/examples/digitalocean_database_trusted_sources_restricted.py` | Every database cluster has a trusted source, and no IP source admits any address |
| `digitalocean.droplet.backups_enabled` | `sdk/examples/digitalocean_droplet_backups_enabled.py` | Every active Droplet has one backup policy with `backup_enabled`; inactive Droplets are skipped |
| `digitalocean.kubernetes.auto_upgrade_enabled` | `sdk/examples/digitalocean_kubernetes_auto_upgrade_enabled.py` | Every cluster sets `auto_upgrade` and a valid maintenance window |
| `digitalocean.load_balancer.https_enforced` | `sdk/examples/digitalocean_load_balancer_https_enforced.py` | Every external load balancer with an HTTP entry rule redirects HTTP to HTTPS; internal ones are skipped |

The following example scopes a policy to one DigitalOcean tag.
The policy skips each cluster without the tag, so a team with no tagged cluster gives `NOT_APPLICABLE`.
The platform counts `NOT_APPLICABLE` with the passed results, so confirm that the scope tag exists in the team.
The tag match is exact: `production` does not match `Production`.
A tag that differs from the scope tag only in case is ambiguous, so the example records NOT_EVALUATED and an error.
Save the example as its own policy file.

```python
# policies/production_kubernetes_ha.py
from calethia import Result, Severity, error, fail, not_evaluated, pass_, policy, result, skip
from calethia.digitalocean import list_kubernetes_clusters
from calethia.frameworks import ISO27001, SOC2
from calethia.resource_types import ResourceTypes

# DigitalOcean keeps the tag case. Match the exact tag name that the team uses.
SCOPE_TAG = "production"


@policy(
    id="custom.digitalocean.kubernetes.production_ha",
    name="Production DigitalOcean Kubernetes Clusters Run a High-Availability Control Plane",
    severity=Severity.HIGH,
    resource_types=[ResourceTypes.DigitalOcean.KUBERNETES_CLUSTER],
    frameworks=[SOC2("A1.2"), ISO27001("A.8.14")],
)
def check() -> Result:
    """Require a high-availability control plane on each cluster with the production tag."""
    clusters = list_kubernetes_clusters()
    if any(cluster.provenance.is_stale() for cluster in clusters):
        error("DigitalOcean Kubernetes collection is stale")
        return result()
    for cluster in clusters:
        resource = cluster.to_resource()
        if SCOPE_TAG not in cluster.tags:
            if any(tag.casefold() == SCOPE_TAG.casefold() for tag in cluster.tags):
                message = f"Cluster tag differs from {SCOPE_TAG} only in case"
                not_evaluated(resource, message)
                error(message)
            else:
                skip(resource, f"Cluster has no {SCOPE_TAG} tag")
        elif cluster.ha:
            pass_(resource, "Production cluster runs a high-availability control plane")
        else:
            fail(resource, "Production cluster has no high-availability control plane")
    return result()
```

A read error in `list_kubernetes_clusters()` surfaces as ERROR, so the example cannot pass on missing data.

## OpenAI (`calethia.openai`)

### Connection and execution limits

An OpenAI connection binds one OpenAI organization.
The customer supplies an OpenAI Admin API key in the Calethia connection setup.
Calethia validates the key with `GET /v1/organization` and binds the organization ID that OpenAI returns.
Calethia rejects a key that belongs to a different organization.
Calethia stores the key in the encrypted per-organization credential store.
Policies never receive the key, and they never call OpenAI.
A run uses the connection only when the organization has exactly one active OpenAI connection.

The trusted backend injects a collector bound to the organization ID.
Local `calethia run` rejects OpenAI policies, because OpenAI is a connector-injection provider.
Run OpenAI policies through the Calethia platform.

The provider only reads. It never writes to OpenAI.
The collector reads six datasets: users, invites, projects, project service accounts,
project API keys, and Admin API keys.
The project list includes archived projects. The project API key list includes retained revoked keys.
The collector reads the service accounts and the keys of each project only after a complete project list.
The models hold no key values, names, or email addresses.
A dataset response that repeats the Admin API key makes that dataset incomplete.

The collector follows the `has_more` and `after` pagination of each list.
It requests 100 records on each page. The Admin API key list uses the OpenAI default page size.
One budget of 1,000 pages covers every dataset and every project in a run.
A page body above 1 MiB is invalid.
The collector retries only a 429 response.
In one run, it makes at most 4 retries and waits at most 30 seconds in total.
It retries one request at most 3 times.
A population that reaches the page budget is incomplete.
A collection older than 24 hours, or with a collection time in the future, is stale.

### Reads and resource types

Import the six facade functions and the models directly from `calethia.openai`.
Import `ResourceTypes` from `calethia.resource_types`.
Each read returns a complete, fresh population or raises an error.

| Operation | Returns | Resource type |
|---|---|---|
| `list_users()` | `list[OrganizationUser]` | `ResourceTypes.OpenAI.USER` |
| `list_invites()` | `list[Invite]` | `ResourceTypes.OpenAI.INVITE` |
| `list_projects()` | `list[Project]` | `ResourceTypes.OpenAI.PROJECT` |
| `list_project_service_accounts()` | `list[ProjectServiceAccount]` | `ResourceTypes.OpenAI.SERVICE_ACCOUNT` |
| `list_project_api_keys()` | `list[ProjectApiKey]` | `ResourceTypes.OpenAI.API_KEY` |
| `list_admin_api_keys()` | `list[AdminApiKey]` | `ResourceTypes.OpenAI.ADMIN_API_KEY` |

The resource type strings are `OpenAI::Organization::User`, `OpenAI::Organization::Invite`,
`OpenAI::Organization::Project`, `OpenAI::Project::ServiceAccount`, `OpenAI::Project::ApiKey`,
and `OpenAI::Organization::AdminApiKey`.

### Models and fields

Every model exposes `organization_id` and `id`, and `.to_resource()` for finding attribution.
Each timestamp is an integer of Unix seconds.

| Model | Additional fields |
|---|---|
| `OrganizationUser` | `role`, `is_service_account`, `is_scim_managed`, `api_key_last_used_at`, `added_at` |
| `Invite` | `role`, `status`, `created_at`, `expires_at`, `accepted_at`, `projects` |
| `Project` | `status`, `created_at`, `archived_at` |
| `ProjectServiceAccount` | `project_id`, `role`, `created_at` |
| `ProjectApiKey` | `project_id`, `created_at`, `last_used_at`, `expires_at`, `deleted_at`, `status`, `owner_project_access`, `owner` |
| `AdminApiKey` | `created_at`, `last_used_at`, `expires_at`, `owner` |

`Invite.projects` holds the project memberships that the invite grants. Each item has `id` and `role`.
`owner` holds the `type`, `id`, and `role` of the principal that owns the key.
Text fields hold the OpenAI value as a string. The SDK does not restrict them to an enum.
A field value of `None` means OpenAI supplied no value. It does not prove compliance.

Resource IDs use the organization ID and the OpenAI IDs:
`openai/<organization_id>/User/<id>`, `openai/<organization_id>/Invite/<id>`,
`openai/<organization_id>/Project/<id>`,
`openai/<organization_id>/Project/<project_id>/ServiceAccount/<id>`,
`openai/<organization_id>/Project/<project_id>/ApiKey/<id>`, and
`openai/<organization_id>/AdminApiKey/<id>`.

### Unavailable data

A read never returns an authoritative empty list for missing data.
A missing collector raises `ProviderConfigurationError` with reason `connector_missing`.
Other failures raise `ProviderEnumerationError` with one of these reasons:
`provider_unavailable`, `invalid_collection`, `org_mismatch`, `unsupported_contract_version`,
`stale_collection`, or `incomplete_population`.
Both errors are available from `calethia.errors`.
A denied, rate-limited, or page-limited dataset reaches the policy as `incomplete_population`.
The context records the incomplete population and an error before it raises.
Let the error surface as ERROR. Never catch it to record a pass, a skip, or an empty list.

### Default policies

The SDK ships five OpenAI policies in `calethia.policies.openai.policies`.
A value outside the documented OpenAI contract gives `NEEDS_REVIEW` and never `PASS`.
A parameter outside its range makes the run `ERROR`.

| Policy ID | Function | Rule |
|---|---|---|
| `openai.api_keys.rotated_within_window` | `check_api_keys_rotated_within_window` | Fails an `active` project API key older than the limit; skips an `inactive` key; `max_key_age_days`, default 90, range 1 to 3650 |
| `openai.api_keys.used_within_window` | `check_api_keys_used_within_window` | Fails an `active` project API key without a use, or a creation, within the limit; skips an `inactive` key; `max_unused_days`, default 90, range 1 to 3650 |
| `openai.admin_keys.expiry_set` | `check_admin_keys_expiry_set` | Fails an Admin API key without `expires_at`; a key with `expires_at` passes |
| `openai.users.owner_count_limited` | `check_users_owner_count_limited` | Fails every owner when the `owner` count exceeds the limit; skips a `reader`; a user without a role or with another role is `NEEDS_REVIEW` and blocks a pass; a list with no owner and no such user is `ERROR`; `max_owners`, default 3, range 1 to 1000 |
| `openai.invites.no_stale_pending` | `check_invites_no_stale_pending` | Fails a `pending` invite older than the limit; skips an `accepted` or `expired` invite; `max_pending_days`, default 30, range 1 to 365 |

A timestamp more than 5 minutes in the future gives `NEEDS_REVIEW` in the key and invite policies.

### Example

The example requires an expiry on each active project API key.
The run observes the expiry of project API keys only, so the example has no framework tag.

```python
# policies/openai_project_keys_expiry_set.py
from calethia import Result, Severity, fail, needs_review, pass_, policy, result, skip
from calethia.openai import list_project_api_keys
from calethia.resource_types import ResourceTypes


@policy(
    id="openai.api_keys.reference_expiry_set",
    name="OpenAI Project API Keys Have an Expiry",
    severity=Severity.MEDIUM,
    resource_types=[ResourceTypes.OpenAI.API_KEY],
    # No frameworks tag: key expiry proves only part of SOC 2 CC6.1.
)
def check_project_keys_expiry_set() -> Result:
    """Require an expiry time on each active OpenAI project API key.

    Mapping: SOC 2 (2017) CC6.1, partial, so no tag. The run observes the expiry
    of project API keys only. It does not observe other credentials.
    """
    for key in list_project_api_keys():
        resource = key.to_resource()
        if key.status == "inactive":
            skip(resource, f"Key {key.id} is inactive, so it cannot authenticate")
        elif key.status != "active":
            needs_review(resource, f"Key {key.id} has an unrecognized status")
        elif key.expires_at is None:
            fail(resource, f"Key {key.id} has no expiry")
        else:
            pass_(resource, f"Key {key.id} expires at Unix time {key.expires_at}")
    return result()
```

An unavailable `project_api_keys` population raises in `list_project_api_keys()`, so the run is ERROR.

## Linear (`calethia.linear`)

### Connection and execution limits

A Linear connection binds one Linear workspace.
The customer creates a personal API key with the Read permission only, then enters it in the Calethia connection setup.
The customer can limit the key to selected teams.
Calethia verifies the key with one query and binds the workspace ID that Linear returns.
A reconnect rejects a key for a different workspace.
Calethia stores the key encrypted for the organization.
A run uses the connection only when exactly one Linear connection is not disabled, and that connection is active.

Policies never receive the key, and they never call Linear.
Local `calethia run` rejects Linear policies with `provider 'linear' is not supported by \`calethia run\``.
Run Linear policies through the Calethia platform.

The collector sends only queries. It never writes to Linear.
It does not request issue titles, descriptions, comments, or attachments.
It reads the workspace first, then users, team memberships, and issues.

| Limit | Value |
|---|---|
| Page size for users and for team memberships | 250 |
| Page size for issues | 100 |
| Labels for each issue | 25. An issue with more labels makes the issue population incomplete |
| Page requests in one run, retries included | 400 |
| Collection time in one run | 300 seconds |
| Timeout for one request | 15 seconds |
| Response body | 1 MiB |
| Retries in one run | 3, for rate limits with a `Retry-After` wait only |
| Total retry wait in one run | 30 seconds |

A population that reaches a limit is incomplete or unavailable. It never passes.

### Reads and resource types

Import the four facade functions, the models, and `LinearUnavailableError` from `calethia.linear`.
Import `ResourceTypes` from `calethia.resource_types`.

| Operation | Returns | Resource type |
|---|---|---|
| `get_workspace()` | `LinearWorkspace` | `ResourceTypes.Linear.WORKSPACE` |
| `list_users()` | `list[LinearUser]` | `ResourceTypes.Linear.USER` |
| `list_memberships()` | `list[LinearTeamMembership]` | `ResourceTypes.Linear.TEAM_MEMBERSHIP` |
| `list_issues()` | `list[LinearIssue]` | `ResourceTypes.Linear.ISSUE` |

The scope of every record is `teams_visible_to_key_owner`.
Memberships and issues cover only the teams that the key can access.
A finding about these records does not prove anything about other teams.
`list_users()` includes disabled users. `list_issues()` can return an empty list from a complete read.

### Models and fields

Every model has `workspace_id`, `scope`, `collected_at`, `contract_version`, and `.to_resource()`.

| Model | Additional fields |
|---|---|
| `LinearWorkspace` | `id`, `url_key`, `saml_enabled`, `scim_enabled` |
| `LinearUser` | `id`, `email`, `active`, `admin`, `owner`, `guest`, `app`, `last_seen`, `teams` |
| `LinearTeamMembership` | `user_id`, `team_id`, `team_key` |
| `LinearIssue` | `id`, `identifier`, `team`, `priority`, `state_type`, `assignee_id`, `label_names`, `created_at`, `due_date`, `completed_at`, `sla_breaches_at` |

Each item of `LinearUser.teams`, and `LinearIssue.team`, is a `LinearTeam` with `id` and `key`.
`last_seen`, `assignee_id`, `due_date`, `completed_at`, and `sla_breaches_at` can be `None`.
`None` does not prove compliance.
Use `LinearUser.email` only as a join key, and keep it out of findings.
The evidence of a run and the model `repr` omit the email.

Resource IDs use the workspace ID and the Linear IDs:
`linear/<workspace_id>/workspace`, `linear/<workspace_id>/user/<id>`,
`linear/<workspace_id>/team_membership/<user_id>/<team_id>`, and `linear/<workspace_id>/issue/<id>`.

### Unavailable data

A read returns a population that is complete and at most 24 hours old, or it raises `LinearUnavailableError`.
That error is a `ProviderEnumerationError`. A collection time in the future is also stale.
Its `reason` holds one `LinearUnavailableReason` value:

| Reason | Cause |
|---|---|
| `connector_missing` | The run has no Linear collector |
| `provider_unreachable` | The collector failed |
| `provider_data` | The collection is invalid, or it holds duplicate records or teams |
| `unsupported_contract_version` | The collection version is unknown |
| `binding_mismatch` | The data belongs to a different workspace |
| `reconnect_required` | Linear rejected the key |
| `unavailable_population` | The collector did not read the population, for example after a failed workspace read or a workspace mismatch during collection |
| `incomplete_population` | A page read failed, or a limit stopped the read |
| `empty_population` | The workspace or user population is empty |
| `stale_population` | The collection is too old |

A failed membership read also makes `list_users()` incomplete.
The context records the incomplete population before it raises.
Let the error surface as ERROR, or record it with `error()`. Never catch it to record a pass, a skip, or an empty list.

### Default policies

The SDK ships five Linear policies in `calethia.policies.linear.policies`.
Each framework tag has `strength="partial"`.
A parameter outside its range makes the run ERROR.

| Policy ID | Tag | Rule |
|---|---|---|
| `linear.workspace.sso_enabled` | SOC 2 CC6.1 | Fails a workspace without SAML. A pass does not prove that SAML is the only login method |
| `linear.users.active_recently` | SOC 2 CC6.2 | Fails an active user not seen within `max_inactive_days` (default 90, range 1 to 3650); skips disabled and app users; a missing or future `last_seen` is `NEEDS_REVIEW` |
| `linear.users.admin_count_limited` | SOC 2 CC6.3 | Fails every active admin or owner when their count exceeds `max_admins` (default 5, range 1 to 1000); app users do not count; a list with no active admin is ERROR |
| `linear.users.okta_identity_active` | SOC 2 CC6.2 | Matches each active, non-app user to Okta by email; fails no match or an inactive Okta user; a missing email, several matches, or an unknown status is `NEEDS_REVIEW`; needs an Okta connection |
| `linear.issues.security_issues_within_due_date` | SOC 2 CC7.4 | Judges issues with the `label` label (default `security`, 1 to 80 characters, case ignored) against the SLA breach time, or else the due date; fails a late or overdue issue; a canceled issue, an issue without a target date, or no labeled issue is `NEEDS_REVIEW` |

### Example

```python
# policies/linear_guests_not_admins.py
from calethia import Result, Severity, fail, pass_, policy, result, skip
from calethia.linear import list_users
from calethia.resource_types import ResourceTypes


@policy(
    id="linear.users.reference_guests_not_admins",
    name="Linear Guests Are Not Workspace Admins",
    severity=Severity.MEDIUM,
    resource_types=[ResourceTypes.Linear.USER],
    # No frameworks tag: this rule proves only a small part of SOC 2 CC6.3.
)
def check_guests_not_admins() -> Result:
    """Fail an active Linear guest that holds the admin or owner flag."""
    for user in list_users():
        resource = user.to_resource()
        if not user.active or not user.guest:
            skip(resource, f"User {user.id} is not an active guest")
        elif user.admin or user.owner:
            fail(resource, f"Guest user {user.id} is a workspace admin")
        else:
            pass_(resource, f"Guest user {user.id} has no admin role")
    return result()
```

An unavailable users population raises in `list_users()`, so the run is ERROR.

## Ramp (`calethia.ramp`)

### Connection and execution limits

A Ramp connection binds one Ramp business.
The customer enters the client ID and client secret of a Ramp developer app on the Calethia dashboard.
The app needs the `business:read`, `users:read`, `departments:read`, `cards:read`, and `funds:read` scopes.
Calethia stores both values in the encrypted per-organization credential store.
Policies never receive them, and they never call Ramp.
A run uses the connection only when the organization has exactly one enabled Ramp connection, and that connection is active.

The trusted backend injects a collector bound to the business ID.
Local `calethia run` rejects Ramp policies. Run Ramp policies through the Calethia platform.

The provider only reads. It never writes to Ramp.
The users list excludes suspended users.
The physical card list excludes cards that are not activated. The virtual card list excludes terminated cards.
The models hold no card digits, addresses, phone numbers, or balances.

The collector requests 100 records on each page and reads at most 200 pages of each list.
A page body above 2 MiB is invalid.
The collector retries only a 429 response. In one run, it makes at most 3 retries and waits at most 120 seconds in total.
It does not wait when Ramp asks for more than 60 seconds.
A run stops sending requests after 600 seconds.
A collection older than 24 hours, or with a collection time in the future, is stale.

### Reads and resource types

Import the three facade functions and the models directly from `calethia.ramp`.
Import `ResourceTypes` from `calethia.resource_types`.
Each read returns a complete, fresh population or raises an error.

| Operation | Returns | Resource type |
|---|---|---|
| `list_users()` | `list[RampUser]` | `ResourceTypes.Ramp.USER` |
| `list_cards()` | `list[RampCard]` | `ResourceTypes.Ramp.CARD` |
| `list_funds()` | `list[RampFund]` | `ResourceTypes.Ramp.FUND` |

### Models and fields

Every model exposes `business_id`, `id`, `collected_at`, `contract_version`, and `.to_resource()` for finding attribution.

| Model | Additional fields |
|---|---|
| `RampUser` | `email`, `role`, `status`, `department_id`, `manager_id`, `is_manager`, `scheduled_deactivation_date` |
| `RampCard` | `kind`, `display_name`, `physical_state`, `suspended`, `terminated`, `fund_id`, `created_at`, `user_id`, `user_listed`, `user_role`, `user_status`, `user_manager_id` |
| `RampFund` | `display_name`, `state`, `is_shareable`, `created_at`, `members`, `cards` |

`role`, `status`, `kind`, `physical_state`, and `state` are enums: `RampUserRole`, `RampUserStatus`,
`RampCardKind`, `RampPhysicalCardState`, and `RampFundState`.
An enum value of `unavailable` means that Ramp supplied a value the contract does not know.
A `None` value for `suspended` or `terminated` means that Ramp did not state it. Neither proves compliance.
`RampFund.members` items are `RampFundMember` (`user_id`, `suspended_at`).
`RampFund.cards` items are `RampFundCard` (`card_id`, `user_id`).
Use `email` only as a join key and keep it out of findings.

### Unavailable data

A read never returns an authoritative empty list for missing data.
A failed read raises `RampUnavailableError`, which `calethia.ramp` exports.
Its `reason` is a `RampUnavailableReason` value:
`connector_missing`, `provider_unreachable`, `provider_data`, `unsupported_contract_version`,
`binding_mismatch`, `reconnect_required`, `access_denied`, `incomplete_population`,
`unavailable_population`, `empty_population`, or `stale_population`.
An empty users list is `empty_population`, because a Ramp business always has a user.
The card and fund reads need the users read, so a users failure also fails them.
The context records the incomplete population before it raises.
Let the error surface as ERROR. Never catch it to record a pass, a skip, or an empty list.

### Default policies

The SDK ships four Ramp policies in `calethia.policies.ramp.policies`.

| Policy ID | Function | Rule |
|---|---|---|
| `ramp.cards.no_active_cards_for_inactive_users` | `check_cards_no_active_cards_for_inactive_users` | Fails an open card of an inactive or suspended user; an open card without a holder in the users list is `NOT_EVALUATED` |
| `ramp.users.admin_count_within_limit` | `check_users_admin_count_within_limit` | Fails every active admin and owner when the count exceeds the limit; `max_admins`, default 5, range 1 to 1000 |
| `ramp.users.active_users_have_manager` | `check_users_active_users_have_manager` | Fails an active user without a manager; skips an owner without a manager |
| `ramp.coverage.active_users_active_in_okta` | `check_coverage_active_users_active_in_okta` | Fails an active user whose email matches no Okta user or one inactive Okta user; a missing email or two matches are `NOT_EVALUATED`; needs an Okta connection too |

### Example

The example fails each active Ramp guest user.
Like the default policies, it treats `USER_ACTIVE` and `USER_ONBOARDING` users as active.
A guest role proves no part of a known criterion, so the example has no framework tag.

```python
# policies/ramp_no_active_guests.py
from calethia import Result, Severity, fail, needs_review, pass_, policy, result, skip
from calethia.ramp import RampUserRole, RampUserStatus, list_users
from calethia.resource_types import ResourceTypes


@policy(
    id="ramp.users.reference_no_active_guests",
    name="Ramp Has No Active Guest Users",
    severity=Severity.MEDIUM,
    resource_types=[ResourceTypes.Ramp.USER],
    # No frameworks tag: a guest role proves no required part of a known criterion.
)
def check_no_active_guests() -> Result:
    """Require that no active Ramp user has the guest role."""
    for user in list_users():
        resource = user.to_resource()
        if user.status is RampUserStatus.UNAVAILABLE or user.role is RampUserRole.UNAVAILABLE:
            needs_review(resource, f"User {user.id} has an unknown role or status")
        elif user.status not in (RampUserStatus.USER_ACTIVE, RampUserStatus.USER_ONBOARDING):
            skip(resource, f"User {user.id} is not active")
        elif user.role is RampUserRole.GUEST_USER:
            fail(resource, f"User {user.id} is an active guest")
        else:
            pass_(resource, f"User {user.id} is not a guest")
    return result()
```

An unavailable users population raises in `list_users()`, so the run is ERROR.

## Tailscale (`calethia.tailscale`)

### Connection and execution limits

A Tailscale connection binds one tailnet, named by its tailnet ID, such as `T1234CNTRL` or a legacy ID such as `example.com`.
The customer creates an OAuth client in the Tailscale admin console.
The client needs the `devices:core:read`, `devices:posture_attributes:read`, `users:read`, `policy_file:read`, and `feature_settings:read` scopes.
The token request names all five scopes, so a client without one of them cannot connect.
The customer enters the tailnet ID, the client ID, and the client secret on the Calethia dashboard.
Calethia stores the three values in the encrypted per-organization credential store.
Access tokens stay in memory. Policies never receive the client secret or a token, and they never call Tailscale.
A run uses the connection only when the organization has exactly one Tailscale connection that is not disabled, and that connection is active.

The trusted backend injects a collector bound to the tailnet ID.
Local `calethia run` rejects Tailscale policies. Run Tailscale policies through the Calethia platform.

The provider only reads. It never writes to the tailnet.
The collector sends one GET request for each population. Tailscale does not page these reads.
A response body above 4 MiB makes the population unavailable.
The collector retries only a 429 response. In one run, it makes at most 3 retries and waits at most 30 seconds in total.
A collection that is one hour old or older, or that has a collection time in the future, is stale.

The users read includes shared users. It holds no login names and no display names.
The devices read includes external devices that other tailnets share into the tailnet.
The policy file read keeps only the `acls`, `grants`, and `ssh` sections. It drops every other section.
Rule selectors can hold login names and IP addresses. Keep them out of finding messages.

### Reads and resource types

Import the four facade functions, the models, and `TailscaleUnavailableError` from `calethia.tailscale`.
Import `ResourceTypes` from `calethia.resource_types`.
Each read returns a complete, fresh population or raises an error.

| Operation | Returns | Resource type |
|---|---|---|
| `list_devices()` | `list[TailscaleDevice]` | `ResourceTypes.Tailscale.DEVICE` |
| `list_users()` | `list[TailscaleUser]` | `ResourceTypes.Tailscale.USER` |
| `get_settings()` | `TailscaleSettings` | `ResourceTypes.Tailscale.SETTINGS` |
| `get_policy_file()` | `TailscalePolicyFile` | `ResourceTypes.Tailscale.POLICY_FILE` |

Each rule of the policy file has the resource type `ResourceTypes.Tailscale.POLICY_RULE`.
A policy that records findings on rules declares both policy file types.

### Models and fields

Every model has `tailnet_id`, `collected_at`, `contract_version`, and `.to_resource()`.

| Model | Additional fields |
|---|---|
| `TailscaleDevice` | `id`, `name`, `os`, `client_version`, `update_available`, `key_expiry_disabled`, `expires`, `authorized`, `is_external`, `tags`, `last_seen`, `connected_to_control` |
| `TailscaleUser` | `id`, `role`, `status`, `type` |
| `TailscaleSettings` | `devices_approval_on`, `users_approval_on`, `devices_key_duration_days` |
| `TailscalePolicyFile` | `etag`, `acls`, `grants`, `ssh` |
| `TailscaleAclRule` | `section`, `index`, `src`, `dst`, `src_posture`, `action`, `proto` |
| `TailscaleGrantRule` | `section`, `index`, `src`, `dst`, `src_posture`, `ip`, `app`, `via` |
| `TailscaleSshRule` | `section`, `index`, `src`, `dst`, `src_posture`, `action`, `users`, `check_period`, `accept_env` |

A field value of `None` means that Tailscale did not state the value. `None` never proves compliance.
Two `None` values have a known meaning in the Tailscale API.
`last_seen` is `None` while `connected_to_control` is true.
Tailscale omits `tags` for an untagged device, so `tags` is `None` for an untagged device.
A policy file section of `None` is unknown. An empty tuple is a known, empty section.
`section` is a `TailscalePolicySection` value: `acls`, `grants`, or `ssh`.
`index` is the position of the rule in its section, so a reorder of the rules changes the rule IDs.
`TailscaleUser.role`, `status`, and `type` hold the text values of the Tailscale API.
The roles are `owner`, `member`, `admin`, `it-admin`, `network-admin`, `billing-admin`, and `auditor`.
The statuses are `active`, `idle`, `suspended`, `needs-approval`, and `over-billing-limit`.
The types are `member` and `shared`.

Resource IDs start with the tailnet ID:
`tailscale/<tailnet_id>/device/<id>`, `tailscale/<tailnet_id>/user/<id>`, `tailscale/<tailnet_id>/settings`,
`tailscale/<tailnet_id>/policy_file`, and `tailscale/<tailnet_id>/policy_file/<section>/<index>`.

### Unavailable data

A failed read raises `TailscaleUnavailableError`. That error is a `ProviderEnumerationError`.
Each population fails on its own, so a failed users read does not fail the devices read.
The context records the incomplete population before it raises.
Its `reason` holds one `TailscaleUnavailableReason` value:

| Reason | Cause |
|---|---|
| `connector_missing` | The run has no Tailscale collector |
| `provider_unreachable` | The collector failed |
| `provider_data` | The collection is invalid, or it holds duplicate records |
| `unsupported_contract_version` | The collection version is unknown |
| `binding_mismatch` | The data belongs to a different tailnet |
| `reconnect_required` | Tailscale rejected the OAuth client |
| `access_denied` | Tailscale denied the read, for example because the client lacks a scope |
| `unavailable_population` | The collector did not read the full population, for example after a rate limit or an oversize response |
| `stale_population` | The collection is too old |

A complete read can return an empty list. The facade does not raise for an empty list.
Your policy decides what an empty population means. Write that rule explicitly, and never record a pass for it.
Let the error surface as ERROR, or record it with `error()`. Never catch it to record a pass, a skip, or an empty list.

### Default policies

The SDK ships five Tailscale default policies as starter policies.
`calethia init --starter` writes them when the starter profile selects SOC 2 or ISO 27001 and the `tailscale` provider.
Each framework tag is a partial mapping.
Each policy records ERROR for an unavailable read.
An unknown value records a `NOT_EVALUATED` finding, and the run never passes it. A known failure keeps the run at FAIL.

| Policy ID | SOC 2 | ISO 27001 | Rule |
|---|---|---|---|
| `tailscale.devices.key_expiry_enabled` | `CC6.1` | `A.8.5` | Fails an untagged device with key expiry disabled; skips tagged and external devices |
| `tailscale.devices.client_up_to_date` | `CC7.1` | `A.8.8` | Fails a device with a Tailscale client update available; skips external devices |
| `tailscale.tailnet.device_approval_required` | `CC6.2` | `A.5.18` | Fails the tailnet when device approval is off |
| `tailscale.tailnet.user_approval_required` | `CC6.2` | `A.5.18` | Fails the tailnet when user approval is off |
| `tailscale.policy_file.no_allow_all` | `CC6.6` | `A.8.22` | Fails each `acls` rule from `*` to `*:*`, and each `grants` rule from `*` to `*` with `*` in `ip`; leaves the `ssh` section unread |

### Example

The example limits the users who can change the tailnet.
It counts the users with the `owner`, `admin`, `it-admin`, or `network-admin` role and an `active` or `idle` status.
It handles each case separately:

- An unavailable users read records ERROR.
- An empty users list records ERROR, because a tailnet always has an owner.
- An unknown role, or an unknown status on an admin role, records `NOT_EVALUATED`. Unknown means that Tailscale did not state the value, or that the example does not know it. The example also records an error, unless the known admins already exceed the limit.

An admin count proves only a part of SOC 2 CC6.3, so the example has no framework tag.

```python
# policies/tailscale_admin_count_limited.py
from calethia import Result, Severity, error, fail, not_evaluated, pass_, policy, result, skip
from calethia.resource_types import ResourceTypes
from calethia.tailscale import TailscaleUnavailableError, TailscaleUser, list_users

MAX_ADMINS = 3
ADMIN_ROLES = frozenset({"owner", "admin", "it-admin", "network-admin"})
OTHER_ROLES = frozenset({"member", "billing-admin", "auditor"})
ACCESS_STATUSES = frozenset({"active", "idle"})
NO_ACCESS_STATUSES = frozenset({"suspended", "needs-approval", "over-billing-limit"})


@policy(
    id="tailscale.users.reference_admin_count_limited",
    name="Tailscale Admin Count Is Limited",
    severity=Severity.MEDIUM,
    resource_types=[ResourceTypes.Tailscale.USER],
    # No frameworks tag: an admin count proves only a part of SOC 2 CC6.3.
)
def check_admin_count_limited() -> Result:
    """Fail every tailnet admin when more than MAX_ADMINS users can change the tailnet."""
    try:
        users = list_users()
    except TailscaleUnavailableError as exc:
        error(f"Tailscale users are unavailable ({exc.reason})")
        return result()
    if not users:
        error("Tailscale listed no users, but a tailnet always has an owner")
        return result()

    admins: list[TailscaleUser] = []
    unknown = 0
    for user in users:
        resource = user.to_resource()
        if user.role in OTHER_ROLES:
            skip(resource, f"User {user.id} has no admin role")
        elif user.role not in ADMIN_ROLES or user.status not in ACCESS_STATUSES | NO_ACCESS_STATUSES:
            unknown += 1
            not_evaluated(resource, f"User {user.id} has an unknown role or status")
        elif user.status in NO_ACCESS_STATUSES:
            skip(resource, f"Admin {user.id} cannot access the tailnet")
        else:
            admins.append(user)

    for admin in admins:
        if len(admins) > MAX_ADMINS:
            fail(admin.to_resource(), f"Admin {admin.id} is one of {len(admins)} admins; the limit is {MAX_ADMINS}")
        else:
            pass_(admin.to_resource(), f"Admin {admin.id} is within the limit of {MAX_ADMINS} admins")
    # An unknown user can only raise the count, so it cannot change a FAIL.
    if unknown and len(admins) <= MAX_ADMINS:
        error(f"The role or status of {unknown} Tailscale user(s) is unknown")
    return result()
```

## Azure (`calethia.azure`)

Azure policies read Azure Resource Manager (ARM) configuration. Grant the built-in Reader role
on each subscription in scope. An equivalent custom role must permit the required ARM reads,
including subscription discovery. These checks use the management plane only. They do not read
blob contents, Key Vault secret values, or other data-plane resources.

Choose service principal secret or workload federation when you configure the Calethia Azure
connection. The trusted runtime acquires credentials and binds the provider. Policy code never
constructs credentials, exchanges tokens, or creates an Azure client. Workload federation belongs
to connection setup; do not substitute a federation token for a certificate client assertion.

### Context and services

`calethia.azure.AzureContext` supplies all the reads below. `calethia.azure.AzureContextConfig`
sets the subscription scope. Its `subscription_ids` field selects explicit subscriptions; an empty
tuple discovers every enabled subscription visible to the principal. The context properties
`tenant_id` and `configured_subscription_ids` expose the configured scope. Each service module
contains typed models, rather than a separate service Context class.

| Service module | Facade operation | Returned model |
|---|---|---|
| `calethia.azure.storage` | `list_storage_accounts()` | `StorageAccount` |
| `calethia.azure.keyvault` | `list_key_vaults()` | `KeyVault` |
| `calethia.azure.network` | `list_network_security_groups()` | `NetworkSecurityGroup` |
| `calethia.azure.rbac` | `list_role_assignments()` | `RoleAssignment` |
| `calethia.azure.rbac` | `list_subscription_role_assignments()` | `SubscriptionRoleAssignments` |
| `calethia.azure.monitor` | `list_activity_log_settings()` | `ActivityLogSettings` |

Import facade operations from `calethia.azure`. Each operation also exists on `AzureContext`.
Reads enumerate all subscriptions in scope. Subscription role assignment results include inherited
and descendant assignments returned by ARM; inspect each assignment scope before counting owners.

### Models and precomputed properties

The tables list public model fields, properties, and methods. ARM omission makes a field unknown.
Check `unknown_fields` for required evidence and record ERROR when a required field is absent.
A conservative precomputed property cannot prove compliance when its required evidence is unknown.
Collection and authentication failures must surface as ERROR. Never convert failures to empty lists.

| Model | Fields | Properties | Methods |
|---|---|---|---|
| `StorageAccount` | `id`, `name`, `subscription_id`, `resource_group`, `location`, `kind`, `sku_name`, `https_only`, `allow_blob_public_access`, `minimum_tls_version_setting`, `public_network_access`, `encryption_key_source`, `unknown_fields`, `private_endpoint_connection_count` | `is_https_only`, `allows_public_blob_access`, `minimum_tls_version` | `meets_minimum_tls()`, `to_resource()` |
| `KeyVault` | `id`, `name`, `subscription_id`, `resource_group`, `location`, `enable_soft_delete`, `soft_delete_retention_days`, `enable_purge_protection`, `enable_rbac_authorization`, `public_network_access`, `unknown_fields` | `soft_delete_enabled`, `purge_protection_enabled`, `rbac_authorization_enabled` | `to_resource()` |
| `NetworkSecurityRule` | `name`, `direction`, `access`, `protocol`, `priority`, `source_address_prefixes`, `destination_port_ranges`, `has_application_security_group_source` | `is_inbound`, `is_allow`, `matches_internet_source`, `has_known_scope` | `covers_port()`, `allows_internet_inbound_on()` |
| `NetworkSecurityGroup` | `id`, `name`, `subscription_id`, `resource_group`, `location`, `security_rules`, `unknown_fields` | — | `allows_internet_inbound_on()`, `to_resource()` |
| `RoleAssignment` | `id`, `name`, `subscription_id`, `scope`, `role_definition_id`, `principal_id`, `principal_type`, `unknown_fields` | `role_definition_guid`, `is_owner_assignment` | `to_resource()` |
| `SubscriptionRoleAssignments` | `subscription_id`, `role_assignments` | `resource_id` | `to_resource()` |
| `DiagnosticSetting` | `id`, `name`, `subscription_id`, `storage_account_id`, `workspace_id`, `event_hub_authorization_rule_id`, `marketplace_partner_id`, `enabled_log_categories`, `unknown_fields` | `has_destination`, `exports_activity_log` | — |
| `ActivityLogSettings` | `subscription_id`, `diagnostic_settings` | `exports_activity_log`, `resource_id` | `to_resource()` |

For storage accounts, `is_https_only` requires an explicit true setting.
`allows_public_blob_access` treats unknown access as allowed. `minimum_tls_version` uses the
ARM default TLS1_0 when the setting is absent. `meets_minimum_tls()` defaults to TLS1_2 and
rejects unknown version names.

For vaults, `soft_delete_enabled`, `purge_protection_enabled`, and `rbac_authorization_enabled`
require explicit true settings. Network rule properties treat unknown direction, access, or source
as permissive. Use the group method `allows_internet_inbound_on()` to apply rule priority;
the rule method evaluates only that rule. A missing custom rule list counts as permissive.

For assignments, `role_definition_guid` normalizes the role GUID. `is_owner_assignment` treats an unknown
role as an owner. For diagnostic settings, `has_destination` requires a configured destination;
`exports_activity_log` also requires an enabled log category. The subscription aggregate passes
that property when any setting exports logs. `resource_id` identifies aggregate evidence.

### Worked example: shipped HTTPS policy

This example uses the behavior and framework mappings of the shipped default policy
`azure.storage.https_only` in `calethia.policies.azure.storage.https_only`.
Keep the shipped ID when copying that policy; choose a distinct ID for an additional custom check.

```python
# policies/https_only.py
from calethia import Result, Severity, error, fail, pass_, policy, result
from calethia.azure import list_storage_accounts
from calethia.frameworks import ISO27001, SOC2
from calethia.resource_types import ResourceTypes

_REQUIRED_PERMISSION = "Microsoft.Storage/storageAccounts/read"


@policy(
    id="azure.storage.https_only",
    name="Azure Storage Accounts Require HTTPS",
    description=(
        "Checks that each Azure Storage account explicitly requires HTTPS for data transfer. "
        "Requires Azure Reader or an equivalent role with Microsoft.Storage/storageAccounts/read."
    ),
    severity=Severity.HIGH,
    resource_types=[ResourceTypes.Azure.STORAGE_ACCOUNT],
    frameworks=[SOC2("CC6.7"), ISO27001("A.8.24")],
    services=["Microsoft.Storage"],
    permissions=[_REQUIRED_PERMISSION, "Microsoft.Resources/subscriptions/read"],
    remediation=(
        "Require secure transfer on the affected storage account. In the Azure portal, open the account's "
        "Configuration page and set Secure transfer required to Enabled. The account owner can also set "
        "the ARM property `supportsHttpsTrafficOnly` to `true`."
    ),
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

## PagerDuty (`calethia.pagerduty`)

PagerDuty has a registered facade. Write zero-argument facade policies that import the
operation from `calethia.pagerduty`. Each service module defines one record model and one
read operation:

| Service module | Facade operation | Returns | Useful fields |
|----------------|------------------|---------|---------------|
| `calethia.pagerduty.services` | `list_services()` | `list[Service]` | `id`, `name`, `status`, `escalation_policy_id`, `team_ids`, `acknowledgement_timeout_seconds`, `auto_resolve_timeout_seconds` |
| `calethia.pagerduty.escalation_policies` | `list_escalation_policies()` | `list[EscalationPolicy]` | `id`, `name`, `loop_count`, `rules` (`EscalationRule`: `id`, `delay_minutes`, `targets`), `service_ids`, `team_ids` |
| `calethia.pagerduty.schedules` | `list_schedules(coverage_days=30)` | `list[Schedule]` | `id`, `name`, `time_zone`, `layers`, `coverage_percentage`, `coverage_since`, `coverage_until`, `team_ids` |
| `calethia.pagerduty.oncalls` | `list_oncalls()` | `list[Oncall]` | `user_id`, `escalation_policy_id`, `escalation_level`, `schedule_id`, `start`, `end` |
| `calethia.pagerduty.users` | `list_users()` | `list[User]` | `id`, `name`, `email`, `role`, `team_ids` |
| `calethia.pagerduty.incidents` | `list_incident_response(lookback_days=90, window_days=7)` | `list[IncidentResponse]` | `incident_id`, `service_id`, `urgency`, `triggered_at`, `first_acknowledged_at`, `resolved_at`, `seconds_to_acknowledge`, `seconds_to_resolve` |

Every model has `.to_resource()`. An `EscalationTarget` has `type` and `id`. A
`coverage_percentage` of `None` means PagerDuty rendered no final schedule for the window.

**Context type.** A context-form policy or a record draft annotates its parameter with
`calethia.pagerduty.Context`, which has every read operation in the table as a method.
`PagerdutyContext` is its base class and has no read operations.

**Context configuration.** The PagerDuty context needs two values: `api_key` (a REST API
v2 key) and `region` (`us` or `eu`, default `us`). The region selects the fixed API host.
Pass them at run time with `--var api_key=<key> --var region=eu`, or set
`PAGERDUTY_API_KEY` and `PAGERDUTY_REGION`. Never put the key in a policy file.

**All collection fails closed.** Every operation raises on a denied, throttled, or
malformed response (`ProviderEnumerationError`, `RateLimitError`) or on a list above the
page cap (`PaginationLimitError`). No operation returns an empty list for a failure, so
the policy returns `ERROR`. Do not catch these errors to produce a verdict. An empty list
means the account really has no records of that kind, and the result is `NOT_APPLICABLE`.

Example policy: every escalation policy pages someone at its first level.

```python
# policies/first_level_has_target.py
from calethia import Result, Severity, fail, pass_, policy, result
from calethia.frameworks import ISO27001, SOC2
from calethia.pagerduty import list_escalation_policies


@policy(
    id="pagerduty.escalation_policies.first_level_has_target",
    name="PagerDuty Escalation Policies Page Someone First",
    severity=Severity.HIGH,
    frameworks=[SOC2("CC7.3"), ISO27001("A.5.24")],
)
def check_first_level_has_target() -> Result:
    """Ensure every escalation policy has a target at its first level."""
    for escalation_policy in list_escalation_policies():
        resource = escalation_policy.to_resource()
        if escalation_policy.rules and escalation_policy.rules[0].targets:
            pass_(resource, f"Escalation policy {escalation_policy.name} pages a first responder")
        else:
            fail(
                resource,
                f"Escalation policy {escalation_policy.name} has no first-level target",
                details={"rule_count": len(escalation_policy.rules)},
            )
    return result()
```

**Default policies.** The SDK ships eight PagerDuty defaults in
`calethia.policies.pagerduty`, each tagged with SOC 2 and ISO 27001 controls. Check this
list before you write a new policy, and do not reuse one of these ids:

| Policy ID | Rule |
|-----------|------|
| `pagerduty.services.escalation_policy_required` | Every service references an escalation policy |
| `pagerduty.escalation_policies.multi_level_escalation` | Every escalation policy has enough levels, and every level has a target (`min_levels`, default 2) |
| `pagerduty.escalation_policies.no_long_escalation_delay` | No rule waits longer than the limit (`max_delay_minutes`, default 30) |
| `pagerduty.schedules.oncall_coverage` | Someone is on call at level 1, and every schedule has full forward coverage (`coverage_days`, default 30) |
| `pagerduty.incidents.time_to_acknowledge` | Enough incidents are acknowledged within the limit (`max_acknowledge_minutes`, default 15) |
| `pagerduty.incidents.time_to_resolve` | Enough resolved incidents are resolved within the limit (`max_resolve_minutes`, default 1440) |
| `pagerduty.users.admin_roles_limited` | The owner and admin count stays within the limit (`max_admins`, default 5) |
| `pagerduty.users.responders_have_contact_or_team` | Every responder belongs to at least one team |

## Sentry (`calethia.sentry`)

Write zero-argument policies. Import `get_organization`, `list_members`, and
`list_projects` directly from `calethia.sentry`. Sentry policies require a platform
collector for one Sentry organization and region. Local `calethia run` cannot supply
that collector.

### Connection

In Sentry, go to Settings > Developer Settings > Internal Integrations. Create an
internal integration for your organization. Grant `org:read`, `member:read`, and
`project:read`. Set all other permissions to No Access. Use the integration token
to connect Sentry in Calethia. Calethia stores this customer-role credential only in
the encrypted per-org `Credential` store. Keep the token out of policy code.

Select the region that hosts your Sentry organization. Calethia supports these Sentry
Cloud regions. Self-hosted Sentry is unsupported.

| Region | API base URL |
|--------|--------------|
| US (`us`) | `https://us.sentry.io` |
| DE (`de`) | `https://de.sentry.io` |

### Populations and fields

| Facade operation | Returns | Allowlisted fields |
|------------------|---------|--------------------|
| `get_organization()` | `SentryOrganization` | `id`, `slug`, `status.id`, `require_2fa`, `has_auth_provider`, `data_scrubber`, `data_scrubber_defaults`, `scrub_ip_addresses`, `allow_shared_issues`, `enhanced_privacy`, `open_membership`, `default_role`, `links.region_url` |
| `list_members()` | `list[SentryMember]` | `id`, `org_role`, `pending`, `expired`, `invite_status`, `date_created`, `classification`, `user.id`, `user.has_2fa`, `user.is_active`, `user.last_login`, `flags.sso_linked`, `flags.sso_invalid`, `flags.idp_provisioned` |
| `list_projects()` | `list[SentryProject]` | `id`, `slug`, `status`, `data_scrubber`, `data_scrubber_defaults`, `scrub_ip_addresses` |

All three models also expose `provider`, `region`, and `organization_id`. Use
`.to_resource()` when you record a finding. Check for `None` before reading `user`
on an invitation. Use `SentryMemberKind` to distinguish active memberships from pending
and expired invitations. The SDK classifies memberships from `pending`, `expired`, and
the presence of `user`. The `user.is_active` field describes the user account. An
ambiguous record makes the member population unavailable.

The collector excludes member and invitee names, emails, usernames, and avatars. It
also excludes the audit log, issues, events, stack traces, and raw API responses. The
`allow_shared_issues` setting describes whether public sharing is allowed.

### SSO and two-factor authentication

`require_2fa` is the Sentry organization setting. `user.has_2fa` records enrollment in
Sentry. `has_auth_provider` indicates that the organization has configured an identity
provider. The member enrollment default accepts Sentry enrollment or a valid SSO link.
For a valid link, `has_auth_provider` and `flags.sso_linked` must be true and
`flags.sso_invalid` must be false. `flags.idp_provisioned` indicates that the identity
provider provisioned the member. A valid SSO link shows that the member can use SSO.
Verify MFA enforcement at the identity provider when the organization has an auth
provider and `require_2fa` is false. The organization default records `NOT_EVALUATED`
in that case.

### Unavailable data

Sentry collection fails closed. A revoked token, a missing scope, or incomplete
pagination makes the affected data unavailable. Policies that depend on that data
cannot pass. Let `SentryUnavailableError` surface as `ERROR`. An empty facade list
from a successful read means there are zero records in the policy's scope. An
unscoped read can verify that the population is empty across the organization.

The live connector currently marks organization settings unavailable while
verification of internal integration token access is pending. Policies that read
organization settings require a verified organization population.

### Example policies

Check that the organization restricts team self-join. When `open_membership` is
true, existing organization members can join any team on their own.

```python
# policies/sentry_team_join_restricted.py
from dataclasses import replace

from calethia import ResourceTypes, Result, Severity, fail, pass_, policy, result
from calethia.sentry import get_organization


@policy(
    id="sentry.organization.team_join_restricted",
    name="Sentry Organization Restricts Team Self-Join",
    severity=Severity.MEDIUM,
    resource_types=[ResourceTypes.Sentry.ORGANIZATION],
)
def check() -> Result:
    organization = get_organization()
    resource = replace(organization.to_resource(), resource_name=organization.id)
    if organization.open_membership:
        fail(resource, "Organization members can join any team on their own")
    else:
        pass_(resource, "The organization restricts team self-join")
    return result()
```

Check Sentry two-factor enrollment for active owners. Use this policy when your
requirement calls for enrollment in Sentry.

```python
# policies/sentry_owners_enrolled.py
from calethia import ResourceTypes, Result, Severity, fail, pass_, policy, result
from calethia.sentry import SentryMemberKind, list_members


@policy(
    id="sentry.members.owners_enrolled_in_sentry_2fa",
    name="Sentry Owners Enroll in Sentry Two-Factor Authentication",
    severity=Severity.HIGH,
    resource_types=[ResourceTypes.Sentry.MEMBER],
)
def check() -> Result:
    for member in list_members():
        if member.classification is not SentryMemberKind.ACTIVE or member.org_role != "owner":
            continue
        if member.user is not None and member.user.has_2fa:
            pass_(member.to_resource(), "The owner enrolled in Sentry two-factor authentication")
        else:
            fail(member.to_resource(), "The owner needs to enroll in Sentry two-factor authentication")
    return result()
```

Check the IP address scrubbing setting on each project.

```python
# policies/sentry_project_ip_scrubbing.py
from dataclasses import replace

from calethia import ResourceTypes, Result, Severity, fail, pass_, policy, result
from calethia.sentry import list_projects


@policy(
    id="sentry.projects.ip_scrubbing_enabled",
    name="Sentry Projects Enable IP Address Scrubbing",
    severity=Severity.HIGH,
    resource_types=[ResourceTypes.Sentry.PROJECT],
)
def check() -> Result:
    for project in list_projects():
        resource = replace(project.to_resource(), resource_name=project.id)
        if project.scrub_ip_addresses:
            pass_(resource, "The project scrubs IP addresses")
        else:
            fail(resource, "Enable IP address scrubbing on the project")
    return result()
```

### Default policies

The bundled Sentry policies use CCF and SOC 2 controls. Check the policy IDs before you
write a new policy. Only the owner count policy takes a parameter.

| Policy ID | Rule | Parameters |
|-----------|------|------------|
| `sentry.organization.two_factor_required` | Require Sentry 2FA. If an identity provider is configured and the setting is off, verify MFA at the identity provider. | None |
| `sentry.members.two_factor_enrolled` | Check active members for Sentry 2FA enrollment or a valid SSO link. Count pending and expired invitations separately. | None |
| `sentry.members.owner_count_limited` | Require at least one active owner and enforce the organization-wide limit. | `max_owners` (integer, default 3, minimum 1) |
| `sentry.organization.data_scrubbing_enforced` | Require data scrubbing, default scrubbers, and IP address scrubbing. Accept all three at the organization level or all three on each project. | None |
| `sentry.organization.shared_issues_disabled` | Disable public issue sharing. | None |

## Slack (`calethia.slack`)

Slack has a registered facade. Write zero-argument facade policies that import the
operation from `calethia.slack`. The Calethia Slack connection collects its workspaces
once and injects the data, so no Slack token enters a policy file. Run Slack policies
through the Calethia platform. `calethia run` cannot build a Slack context on a laptop and
stops with a context build error.

| Facade operation | Returns | Dataset | Useful fields |
|------------------|---------|---------|---------------|
| `workspaces()` | `list[ConnectedWorkspace]` | `workspaces` | `team_id`, `resource_id`, `account_id`; the reads `info()`, `members()`, `admins()`, `guests()`, and `two_factor()` of that workspace |
| `workspace()` | `Workspace` | `workspace` | `team_id`, `name`, `domain`, `email_domain`, `enterprise_id`, `enterprise_name` |
| `members()` | `list[Member]` | `members` | `id`, `name`, `deleted`, `is_bot`, `is_admin`, `is_owner`, `is_primary_owner`, `is_restricted`, `is_ultra_restricted` |
| `admins()` | `list[Member]` | `admins` | Active human admins, owners, and primary owners, with the `Member` fields |
| `guests()` | `list[Member]` | `guests` | Active single-channel and multi-channel guests, with the `Member` fields |
| `two_factor()` | `list[MemberTwoFactor]` | `two_factor` | `member_id`, `enrolled` |
| `apps()` | `list[App]` | `approved_apps`, `restricted_apps` | `app_id`, `name`, `approval`, `is_app_directory_approved`, `is_internal`, `scopes` (`AppScope`: `name`, `is_sensitive`, `token_type`), `date_updated`, `resolved_by_actor_id`, `resolved_by_actor_type` |
| `retention()` | `list[ChannelRetention]` | `retention` | `channel_id`, `read`, `is_policy_enabled`, `duration_days` |
| `auth_policy()` | `list[AuthPolicyEntity]` | `auth_policy` | `entity_id`, `entity_type`, `date_added` |
| `audit_events()` | `list[AuditEvent]` | `audit_logs` | `id`, `date_create`, `action`, `actor_type`, `actor_user_id`, `entity_type`, `entity_id`, `location_type` |

A connection has one workspace, or one workspace for each workspace that an Enterprise
org install granted. `workspaces()` returns every workspace in listing order. A
`ConnectedWorkspace` reads the `Workspace`, `Member`, and `MemberTwoFactor` models of that
workspace, and each of its reads raises on its own. A workspace resource id names the
workspace team ID, for example `slack/<team_id>/members/<user_id>`, so one Enterprise
Grid user has one resource in each workspace. The reads `workspace()`, `members()`,
`admins()`, `guests()`, and `two_factor()` serve a one-workspace connection. On a
connection with more than one workspace, each raises `DatasetUnavailableError` with
status `unavailable` and reason `multiple_workspaces`. Loop over `workspaces()` to cover
every workspace. `apps()`, `retention()`, `auth_policy()`, and `audit_events()` stay
org-level reads. `enterprise_id()` returns the Enterprise Grid organization ID of the
connection, or `None` outside Enterprise Grid.

Every model has `.to_resource()` and an `availability` field. Helper properties:
`Workspace.is_enterprise_grid`, `Member.is_guest`, `Member.is_privileged`, and
`App.sensitive_scopes`. A guest with `is_ultra_restricted` set is a single-channel guest.
`members()` includes deleted members and bots. `apps()` returns the approved apps, then
the restricted apps. A `ChannelRetention` with `read` set to False is a channel whose
retention read failed, so its `is_policy_enabled` and `duration_days` are `None`.

**The plan-tier rule: unavailable data never passes.** Each model carries a
`DatasetAvailability` record with `dataset`, `status`, and `reason`. Its `is_complete`
property is True only for the `available` status.

- A dataset that the workspace plan or the token does not provide raises
  `DatasetUnavailableError`. The error carries `dataset`, `status` (`unavailable`,
  `not_exposed_by_api`, or `error`), and `reason`, the reason code. Examples:
  `feature_not_enabled` (the plan lacks the admin API), `not_allowed_token_type`,
  `missing_scope`, `not_an_admin`, or a failure kind such as `authentication`.
- A `partial` dataset returns models whose availability is not complete, for example
  with the reason `page_cap` or `some_items_failed`. Partial data can prove a failure,
  but it cannot prove a pass. Record the proven failures. When no failure exists, call
  `error()` and cite the dataset and the reason.
- A `partial` dataset with no models raises `DatasetUnavailableError` with status
  `partial`. An empty list comes back only for a complete dataset, so an empty list
  really means no records.

Handle `DatasetUnavailableError` in one of two ways. Let it surface, and the run is
`ERROR` with the dataset, the status, and the reason code. Or catch it and call
`error()` with a message that names the access to grant. Never catch it to record a pass,
a skip, or an empty result. `calethia lint` flags a swallowed collection failure as
CAL011.

Access that each dataset needs:

| Dataset | Plan | Token and scope |
|---------|------|-----------------|
| `workspaces` | Any | A bot token. A workspace install lists its own workspace; an Enterprise org install lists the granted workspaces through `auth.teams.list` |
| `workspace` | Any | A bot token with `team:read` |
| `members`, `admins`, `guests` | Any | A bot token with `users:read` |
| `two_factor` | Any | A workspace-admin user token. The Slack connection does not support one yet, so this dataset is `unavailable` with `not_an_admin` on every plan |
| `approved_apps`, `restricted_apps` | Enterprise Grid | An admin user token with `admin.apps:read` |
| `retention` | Enterprise Grid | An admin user token with `admin.conversations:read` |
| `auth_policy` | Enterprise Grid | An admin user token with `admin.users:read` |
| `audit_logs` | Enterprise Grid | An admin user token with `auditlogs:read` |

Reason codes for the Enterprise Grid datasets:

- `missing_scope`: the Slack connection has no admin user token. This code can appear
  on every plan, including Enterprise Grid. Add an admin user token to the connection.
- `feature_not_enabled` or `not_allowed_token_type`: the plan is Free, Pro, or Business+,
  so Slack does not offer the admin API.
- `unclassified`: Slack returned an error code that the connection does not recognize.

Example policy: every approved app requests no sensitive scope. The app lists need
Enterprise Grid, so the policy names that access in its error.

```python
# policies/no_sensitive_scopes.py
from calethia import Result, Severity, error, fail, pass_, policy, result, skip
from calethia.frameworks import ISO27001, SOC2
from calethia.slack import DatasetUnavailableError, apps


@policy(
    id="slack.apps.no_sensitive_scopes",
    name="Approved Slack Apps Request No Sensitive Scopes",
    severity=Severity.HIGH,
    frameworks=[SOC2("CC9.2"), ISO27001("A.5.19")],
)
def check_no_sensitive_scopes() -> Result:
    """Ensure no approved Slack app requests a sensitive scope."""
    try:
        listed = apps()
    except DatasetUnavailableError as exc:
        error(
            f"Slack dataset {exc.dataset} is {exc.status}: {exc.reason}; "
            "requires Enterprise Grid and an admin user token with admin.apps:read"
        )
        return result()

    failed = False
    for app in listed:
        resource = app.to_resource()
        if app.approval != "approved":
            skip(resource, f"App {app.app_id} is restricted")
        elif app.sensitive_scopes:
            failed = True
            fail(
                resource,
                f"App {app.app_id} requests sensitive scopes",
                details={"scopes": list(app.sensitive_scopes)},
            )
        else:
            pass_(resource, f"App {app.app_id} requests no sensitive scope")
    incomplete = next((app.availability for app in listed if not app.availability.is_complete), None)
    if incomplete is not None and not failed:
        error(
            f"Slack dataset {incomplete.dataset} is partial: {incomplete.reason or 'unknown'}; "
            "incomplete data cannot prove compliance"
        )
    return result()
```

**Default policies.** The SDK ships five Slack defaults in `calethia.policies.slack`.
Check this list before you write a new policy, and do not reuse one of these ids. A
default that lacks its access reports `ERROR` with the reason code, never `PASS`. Read
that `ERROR` as an unevaluated control, not as a pass and not as a violation.

| Policy ID | Frameworks | Needs | Rule |
|-----------|------------|-------|------|
| `slack.iam.two_factor_enrolled` | `SOC2("CC6.1")`, `SOC2("CC6.6")`, `ISO27001("A.8.5")` | A bot token with `users:read` and a workspace-admin user token. Until the Slack connection supports that token, every run is `ERROR` with `not_an_admin` | Every active human member has two-factor authentication enrolled |
| `slack.iam.admin_count_limited` | `SOC2("CC6.3")`, `ISO27001("A.8.2")` | Any plan; a bot token with `users:read` | The owner and admin count stays within the limit (`max_admins`, default 5) |
| `slack.iam.guest_accounts_limited` | `SOC2("CC6.2")`, `ISO27001("A.5.18")` | Any plan; a bot token with `users:read` and `team:read` | The active guest count stays within the limit (`max_guests`, default 10) |
| `slack.apps.approval_required` | `SOC2("CC9.2")`, `ISO27001("A.5.19")` | Enterprise Grid; an admin user token with `admin.apps:read`, and a bot token with `team:read` | The organization records app approval decisions |
| `slack.data.retention_configured` | `SOC2("C1.2")`, `ISO27001("A.8.10")` | Enterprise Grid; an admin user token with `admin.conversations:read` | Every channel has a custom retention policy within the limit (`max_retention_days`, default 365) |

## Jira (`calethia.jira`)

### Credential and account permissions

Jira policies only read Jira Cloud. The customer connects one site with one of two
credential modes. Mode `api_token` uses the site label, an account email, and an API
token. Mode `service_account` uses the site label, the site cloud ID, and a scoped
service-account token. Calethia stores the token in the encrypted per-organization
Credential store. Policies never read the token.

For an evidence-only connection, use a read-only credential: a `service_account` token
that holds read scopes only. An `api_token` credential gets every permission of its
account and cannot be limited to reads, so use a dedicated account. The same connection
also opens remediation tickets when ticket delivery is live. Ticket delivery needs write
access, so a read-only token cannot open tickets.

The account needs Browse projects on each project that a policy reads. Some
configuration reads, such as the audit read, need the Administer Jira global permission.
A read-scoped token of such an account can read the configuration and cannot change it.
When the account lacks a permission, the affected domain gives `not_evaluated` and the
other domains still work. The Calethia platform injects the site-bound connector into
`JiraContext`. In a local `calethia run`, the Jira context has no connector, so each Jira
read raises `ProviderConfigurationError`.

### Context and reads

Use the zero-argument facade functions below. Each function reads the `JiraContext` of
the active policy run. The context reads each domain once per run and reuses the
record. `JiraContext` exposes the same methods for compatibility use.

| Facade and context method | Return type | Domain |
|---------------------------|-------------|--------|
| `list_projects()` | `list[Project]` | `projects` |
| `list_permission_schemes()` | `list[PermissionScheme]` | `permission_schemes` |
| `list_groups()` | `list[Group]` | `groups` |
| `list_global_permissions()` | `list[GlobalPermission]` | `groups` |
| `list_audit_records()` | `list[AuditRecord]` | `audit` |
| `audit_window()` | `AuditWindow` | `audit` |
| `list_workflows()` | `list[Workflow]` | `workflows` |
| `list_workflow_schemes()` | `list[WorkflowScheme]` | `workflows` |
| `list_project_workflow_schemes()` | `list[ProjectWorkflowScheme]` | `workflows` |
| `get_issue(key)` | `Issue \| IssueNotFound` | `issue` and `projects` |
| `search_issues(jql)` | `IssueSearchResult` | `issues` |

`get_param(name, default)` reads a declared policy parameter. The default is optional.

Build each `search_issues` query with the `jql_and`, `jql_equals`, `jql_field`, `jql_in`,
`jql_issue_keys`, `jql_order_by`, and `jql_string` helpers, so a caller value cannot
change the query. `jql_in` and `jql_issue_keys` accept at most `MAX_JQL_VALUES` (100)
values. `search_issues` returns only the issues that the credential can see. A query
that matches more than `MAX_SEARCH_ISSUES` (1000) issues raises an error, so the result
is never truncated.

### `not_evaluated` behavior

A read never returns an empty list for a failed domain. The errors are:

| Condition | Exception | Policy action |
|-----------|-----------|---------------|
| The account cannot read the domain, or the site plan does not include it | `JiraNotEvaluatedError` | Record `not_evaluated()` on `exc.resource` |
| `get_issue` names a project that the account cannot browse | `JiraIssueForbiddenError` | Record `not_evaluated()` on the changed resource |
| The domain read failed, or the record breaks the contract | `ProviderEnumerationError` | Let the error surface as ERROR |
| The run has no connector | `ProviderConfigurationError` | Let the error surface as ERROR |

`JiraNotEvaluatedError` carries `domain`, `status` (`forbidden` or `unavailable`),
`failure_kind`, and `resource`. `resource` is the `Jira::Site::Site` resource of the site.
`JiraIssueForbiddenError` is a subclass with `domain="issue"`, `status="forbidden"`, and
`issue_key`. Catch `JiraNotEvaluatedError` to handle both. A `not_evaluated` finding keeps
the resource in the population without a verdict. Never record a pass, a skip, or an
empty result for an unread domain.

`get_issue` returns `IssueNotFound` when the project of the key is visible and no issue
under the key is visible to the credential. `IssueNotFound` does not prove that no issue
exists. Jira gives the same answer for an issue that an issue security level hides, and
for an issue that moved into a project that the account cannot browse.

An empty list from a collected domain is valid data. Choose an explicit rule for an
empty population. The bundled defaults record ERROR for an empty permission scheme list
or an empty group list, because every site has a default scheme and groups.

### Public models

The models are frozen dataclasses exported from `calethia.jira`.

| Model | Fields |
|-------|--------|
| `Project` | `id`, `key`, `name`, `project_type_key`, `style`, `roles`, `resource_id`, `account_id`, `site`, `evidence` |
| `ProjectRole` | `id`, `name`, `actors` |
| `RoleActor` | `actor_type`, `account_id`, `group_id`, `group_name` |
| `PermissionScheme` | `id`, `name`, `description`, `grants`, `project_ids`, `project_keys`, `resource_id`, `account_id`, `site`, `evidence` |
| `PermissionGrant` | `id`, `permission`, `holder_type`, `holder_parameter`, `holder_value` |
| `Group` | `group_id`, `name`, `member_count`, `resource_id`, `account_id`, `site`, `evidence` |
| `GlobalPermission` | `key`, `name`, `held_by_connection`, `resource_id`, `account_id`, `site`, `evidence` |
| `AuditRecord` | `id`, `created`, `category`, `summary`, `event_source`, `author_account_id`, `object_type`, `object_id`, `associated_items`, `changed_fields`, `resource_id`, `account_id`, `site`, `evidence` |
| `AuditItem` | `type_name`, `id` |
| `AuditWindow` | `start`, `end` |
| `Workflow` | `id`, `name`, `description`, `scope_type`, `status_ids`, `transitions`, `resource_id`, `account_id`, `site`, `evidence` |
| `WorkflowTransition` | `id`, `name`, `type`, `to_status_id`, `from_status_ids`, `conditions`, `validators`, `actions` |
| `WorkflowRule` | `rule_key`, `parameters` |
| `WorkflowRuleParameter` | `name`, `value` |
| `WorkflowScheme` | `id`, `name`, `description`, `default_workflow`, `issue_type_mappings`, `project_ids`, `project_keys`, `resource_id`, `account_id`, `site`, `evidence` |
| `IssueTypeWorkflow` | `issue_type_id`, `workflow_name` |
| `ProjectWorkflowScheme` | `project_id`, `project_key`, `scheme_id`, `scheme_name`, `site` |
| `Issue` | `id`, `key`, `project_key`, `summary`, `status_name`, `status_category_key`, `issue_type_name`, `labels`, `assignee_account_id`, `reporter_account_id`, `created`, `updated`, `resolved`, `resource_id`, `account_id`, `site`, `evidence` |
| `IssueNotFound` | `issue_key`, `site`, `evidence` |
| `IssueSearchResult` | `jql`, `issues` |

`Project`, `PermissionScheme`, `Group`, `GlobalPermission`, `AuditRecord`, `Workflow`,
`WorkflowScheme`, and `Issue` have `to_resource()`. Use the conversions for finding
attribution. `PermissionGrant.is_known_holder_type` is False for a holder type outside
`KNOWN_HOLDER_TYPES`. Record `not_evaluated` for an unknown holder type, because the
policy cannot tell who holds the grant. Never copy a member name, an email, or an issue
summary into finding details.

### Bundled default policies

The SDK ships five Jira defaults as source examples in `sdk/examples/jira_*.py`, not as a
`calethia.policies.jira` package. Copy the complete example before you adapt its rule.
Each default records one `not_evaluated` finding on the site for a forbidden or
unavailable domain.

| Policy ID | Rule | SOC2 | ISO27001 | Parameters |
|-----------|------|------|----------|------------|
| `jira.project.no_anonymous_access` | No permission scheme grants `BROWSE_PROJECTS` to `anyone` | `CC6.1` | `A.5.15` | None |
| `jira.permission_scheme.no_open_admin_grants` | No scheme grants `ADMINISTER_PROJECTS` to an open audience or a large group | `CC6.3` | `A.8.2` | `max_group_members` (default 10) |
| `jira.admin.group_size_limit` | Each administrator group has at most `max_members` members | `CC6.3` | `A.8.2` | `admin_group_names`, `max_members` (default 5) |
| `jira.workflow.approval_before_done` | Each transition into Done in a change project has an approval rule | `CC8.1` | `A.8.32` | `change_project_keys`, `done_status_ids`, `done_transition_names`, `approval_rule_keys` |
| `jira.audit.records_present` | The audit log holds a record in the lookback window | `CC7.2` | `A.8.15` | `lookback_days` (default 30) |

`approval_before_done` gives `not_evaluated` with the reason `no_parameter` until you set
`change_project_keys`. `records_present` gives `not_evaluated` when the site plan has no
audit log.

### Change-link policies (cross-provider)

Two shipped policies check that each merged change links to a Jira issue. The
source-control provider is the primary provider, and Jira is the secondary provider. The
runtime runs each policy only when both contexts are bound. The shared rule is in
`calethia.jira.change_links`. Read `sdk/docs/jira-change-links.md` for every reason code.

| Policy ID | Primary provider | SOC2 | ISO27001 | Source |
|-----------|------------------|------|----------|--------|
| `change.github_pr_links_jira_issue` | GitHub | `CC8.1` | `A.8.32` | `sdk/examples/github_pr_links_jira_issue.py` |
| `change.gitlab_mr_links_jira_issue` | GitLab | `CC8.1` | `A.8.32` | `sdk/examples/gitlab_mr_links_jira_issue.py` |

Both read `project_keys`, `window_days` (default 90), `exempt_authors`, and
`exempt_title_prefixes`. The GitHub policy also reads `exempt_bot_accounts`. An empty
`project_keys` gives `not_evaluated` with the reason `no_parameter`. The issue status
never changes the result.

The pattern for a custom cross-provider policy is:

1. Enumerate the changes with the primary provider facade.
2. Extract issue keys with `extract_issue_keys`, and keep the keys of allowed projects.
3. Look up each key with `get_issue`. `IssueNotFound` is a failure.
4. Record `not_evaluated` for a `JiraNotEvaluatedError`. Never pass a change that Jira
   could not check.

Worked example: each GitHub pull request merged in the last 30 days must cite an existing
issue in an allowed Jira project.

```python
# policies/github_pr_cites_jira_issue.py
from datetime import UTC, datetime, timedelta

from calethia import Result, Severity, error, fail, not_evaluated, pass_, policy, result, skip
from calethia.frameworks import ISO27001, SOC2
from calethia.github import pulls
from calethia.jira import IssueNotFound, JiraNotEvaluatedError, get_issue
from calethia.jira.change_links import extract_issue_keys
from calethia.json_types import is_object_list
from calethia.parameters import Param
from calethia.resource_types import ResourceTypes


@policy(
    id="change.github_pr_cites_jira_issue",
    name="Merged Pull Requests Cite an Existing Jira Issue",
    severity=Severity.MEDIUM,
    resource_types=[ResourceTypes.GitHub.REPOS_PULL_REQUEST],
    frameworks=[SOC2("CC8.1"), ISO27001("A.8.32")],
    parameters={
        "project_keys": Param(type=list[str], default=[], description="Jira project keys that count"),
    },
)
def check_pr_cites_jira_issue() -> Result:
    """Require an existing Jira issue for each pull request merged in the last 30 days."""
    raw_keys = pulls.get_param("project_keys", default=[])
    if not is_object_list(raw_keys):
        error("project_keys must be a list of Jira project keys")
        return result()
    projects = {key for key in raw_keys if isinstance(key, str)}
    if not projects:
        error("Set project_keys to the Jira projects that record changes")
        return result()
    since = datetime.now(UTC) - timedelta(days=30)
    for repo in pulls.list_repositories():
        merged = pulls.list_merged_pull_requests(repo.name, since)
        skip(repo.to_resource(), f"Collection scope: {len(merged)} merged pull request(s)")
        for pull_request in merged:
            resource = pull_request.to_resource()
            texts = (pull_request.title, pull_request.body, pull_request.head_ref)
            keys = [key for key in extract_issue_keys(*texts) if key.rsplit("-", 1)[0] in projects]
            if not keys:
                fail(resource, "Pull request cites no Jira issue key", {"reason_code": "no_issue_key"})
                continue
            try:
                found = [key for key in keys if not isinstance(get_issue(key), IssueNotFound)]
            except JiraNotEvaluatedError as exc:
                message = f"Jira cannot check the issue key: {exc.status}"
                not_evaluated(resource, message, {"reason_code": "jira_read"})
                continue
            if found:
                pass_(resource, f"Pull request links Jira issue {found[0]}", {"reason_code": "linked"})
            else:
                fail(resource, "Jira finds no cited issue", {"reason_code": "issue_not_found", "keys": keys})
    return result()
```

The worked example looks up every key and records `not_evaluated` when one key is
unreadable. The shipped policies also pass a change when another key gives an issue, look
up each key once per run, and support exemptions. Start from the shipped source when you
need that behavior. Use `parse_settings` from `calethia.jira.change_links` to reject a
malformed project key.

## Intune (`calethia.intune`)

Use the zero-argument facade policy shown in [SKILL.md](SKILL.md). All reads use one
cached connector snapshot. Intune checks are read-only; no write operation is exposed.
The connection requires Microsoft Graph application permissions
`DeviceManagementManagedDevices.Read.All` and `DeviceManagementConfiguration.Read.All`,
with tenant admin consent. Calethia supplies the connector and credentials at run time.
The local `calethia run` command cannot construct an Intune provider context.

### Context and reads

`IntuneContext` takes `IntuneContextConfig`, which inherits `ContextConfig`.
Set `tenant_id` to a nonempty Entra tenant ID and set `account_id` to the same value.
The platform uses `set_connector(connector: IntuneConnector)` to inject a collector.
`IntuneConnector.collect_data()` returns the tenant-bound collection. Policies should use
the public facades below. The context exposes the same methods for compatibility use.
`tenant_id` and `connector` are read-only context properties.

| Facade and context method | Return type | Meaning |
|---------------------------|-------------|---------|
| `devices()` | `list[ManagedDevice]` | All devices in the complete snapshot |
| `device(device_id: str)` | `ManagedDevice \| None` | Device with that ID, or `None` if absent |
| `compliance_policies()` | `list[CompliancePolicy]` | All policies in the complete snapshot |

An unavailable collection raises `IntuneUnavailableError`, with `resource_type` and
`failure_code` (`permission_denied` or `resource_not_found`). A missing connector raises
`ProviderConfigurationError`. Invalid tenant scope, evidence, or snapshot data raises
`ProviderEnumerationError`. Never replace these errors with an empty list.
A complete empty collection is distinct from an unavailable collection. The bundled
defaults fail with a tenant finding for either case. Custom policies must choose an
explicit empty-population rule; the worked example records ERROR.

`last_sync` is the device's last check-in, not the collection retrieval time. Treat a
missing, naive, future-dated, or stale timestamp as unverified posture. A recent snapshot
can contain stale devices. Do not pass a device based only on an old compliant state.

### Public models

The models are frozen dataclasses exported from `calethia.intune`.

| Model | Fields |
|-------|--------|
| `ManagedDevice` | `id`, `name`, `os_type`, `os_version`, `compliance_state`, `is_encrypted`, `encryption_kind`, `last_sync`, `owner_type`, `tenant_id`, `resource_id`, `evidence` |
| `CompliancePolicy` | `id`, `name`, `type_name`, `settings`, `assignments`, `status_overview`, `tenant_id`, `resource_id`, `evidence` |
| `CompliancePolicySettings` | `bitlocker_required`, `storage_encryption_required`, `minimum_os_version`, `password_required` |
| `PolicyAssignment` | `id`, `target_type`, `group_id`, `filter_type`, `filter_id` |
| `CompliancePolicyStatusOverview` | `pending_count`, `not_applicable_count`, `success_count`, `error_count`, `failed_count`, `last_update_at`, `configuration_version` |

`ManagedDevice.to_resource()` returns `Intune::DeviceManagement::ManagedDevice`.
`CompliancePolicy.to_resource()` returns `Intune::DeviceManagement::CompliancePolicy`.
Resource IDs include the tenant identity. Use these conversions for finding attribution.
`os_type` is `windows`, `macos`, `ios`, `ipados`, `android`, or `unknown`.
Optional posture fields use `None` for unknown values; unknown encryption never passes.
Policy settings depend on the policy subtype. The collector exposes no iOS encryption
requirement setting, so the encryption default fails iOS verification.

### Bundled default policies

Each default maps to SOC2 and ISO27001. Policy IDs and mappings are:

| Policy ID | Rule | SOC2 | ISO27001 |
|-----------|------|------|----------|
| `intune.devices.encryption_enabled` | Encryption explicitly enabled | `CC6.1` | `A.8.24` |
| `intune.devices.compliant` | State equals `compliant` | `CC7.1` | `A.8.9` |
| `intune.devices.os_version_supported` | Numeric OS version meets the configured floor | `CC7.1` | `A.8.8` |
| `intune.devices.checked_in_recently` | Known check-in within the stale window | `CC7.2` | `A.8.16` |
| `intune.compliance.policies_assigned` | Recognized positive assignment exists | `CC6.1` | `A.8.9` |
| `intune.compliance.encryption_required` | Supported subtype requires encryption | `CC6.1` | `A.8.24` |
| `intune.compliance.password_required` | Supported subtype requires password or passcode | `CC6.1` | `A.5.17` |
| `intune.compliance.os_version_min` | Supported subtype sets a nonzero numeric minimum | `CC7.1` | `A.8.8` |

`checked_in_recently` declares `max_stale_days`, default 30, minimum 1.
`os_version_supported` declares `windows_min_version="10.0.22000"`,
`macos_min_version="14.0"`, `ios_min_version="17.0"` (also applies to iPadOS), and
`android_min_version="13.0"`. These are organization baselines, not vendor support dates.
All other Intune defaults have no parameters. The stale-window default has MEDIUM severity;
the other defaults have HIGH severity. Assignment checks prove a positive target exists;
they do not prove effective coverage after exclusions and filters.

## Rippling (`calethia.rippling`)

### Authentication and population scope

Use a customer-issued, read-only API token from the customer's Rippling Developer app.
The token belongs to one company and needs `companies.read`, `workers.read`, and
`users.read`. The customer owns token scope, rotation, and revocation. Calethia stores
customer tokens in the encrypted per-organization Credential store. Policies never read
tokens. The SDK requires a trusted, company-bound connector; local `calethia run` cannot
construct that connector.

The baseline includes every account returned by fully paginated `GET /users/`.
The collector also fully paginates `GET /workers/`. Reconciliation compares `user.id`
with `worker.user_id`, rather than counts or email addresses. Each baseline ID must
match exactly one worker. Rippling users are authentication accounts; workers are
employment profiles. Do not assume that every workforce record has a directory account.
Do not silently discard missing, duplicate, redacted, or unusable associations.
Workers associated with valid IDs outside the returned directory do not enter the
scoped result. All observed worker associations must still be usable and unique.

The supported population scope is `rippling_returned_user_directory`. Reconciliation
proves worker coverage of the returned directory. Reconciliation does not prove admin
permissions or company-wide workforce completeness. Company-wide `coverage_status`
remains `unknown`, and collection `availability` remains `unavailable`, even when the
directory reconciles. Historical and terminated-worker coverage requires an authoritative
source for that population. A connection success cannot establish that coverage.

### Public imports and resources

Import `Worker`, `WorkerStatus`, `EmploymentType`, `TerminationType`,
`RipplingUnavailableError`, `list_directory_workers`, `list_workers`, `get_worker`,
and `get_param` from `calethia.rippling`.
`RipplingContext`, `RipplingContextConfig`, and `RipplingConnector` are public runtime
integration types. Policy authors should use the facade instead of constructing contexts.

| Facade | Return type | Availability |
|--------|-------------|--------------|
| `list_directory_workers()` | `list[Worker]` | Requires complete, fresh directory reconciliation |
| `list_workers()` | `list[Worker]` | Raises while company-wide coverage remains unknown |
| `get_worker(worker_id: str)` | `Worker \| None` | Requires the same company-wide coverage gate |
| `get_param(name, default)` | `object` | Reads a declared policy parameter; default is optional |

`Worker` is a frozen, validated Pydantic model. Its fields are:

| Model | Fields |
|-------|--------|
| `Worker` | `provider`, `contract_version`, `api_version`, `company_id`, `id`, `user_id`, `work_email`, `employment_type`, `status`, `start_date`, `end_date`, `termination_type` |

`provider="rippling"`, `contract_version="1.1.0"`, and `api_version="unversioned"`
identify the approved contract. `company_id` and `id` are bounded identifiers.
`user_id` is optional in the model, but missing associations block scoped reads.
`work_email` is an in-memory join key. Never copy email or names into findings,
logs, resources, or evidence. `start_date` is a date; `end_date` and `termination_type`
can be `None`. Terminated workers require both termination fields.

`EmploymentType` contains `EMPLOYEE` and `CONTRACTOR`. `WorkerStatus` contains `INIT`,
`HIRED`, `ACCEPTED`, `ACTIVE`, and `TERMINATED`. `TerminationType` contains `VOLUNTARY`,
`INVOLUNTARY`, `RETIREMENT`, `DEATH`, `ABANDONMENT`, `OFFER_DECLINED`, `RESCIND`, and `RENEGE`.
Use `worker.to_resource()` for `ResourceTypes.Rippling.WORKER`
(`Rippling::Workforce::Worker`). The canonical ID is
`rippling/{company_id}/Worker/{id}`; the resource name is the worker ID.

### Unavailable results

Let `RipplingUnavailableError` or `ProviderEnumerationError` surface as ERROR.
An explicit handler may call top-level `error()` with a fixed message or the public
exception `reason`. Never expose the raw exception, substitute an empty collection,
or record a pass or skip. Partial pages, failed requests, stale observations, company
mismatch, unresolved associations, and an empty directory baseline cannot pass.
Revoked or invalid credentials require reconnection. Missing permissions leave collection
incomplete. Rate limits and server failures use bounded retries; exhausted retries cannot
establish a complete collection. The collector discards fields outside the lifecycle allowlist.

Scoped findings and signed evidence carry `population_scope`, `coverage_status`, and
directory reconciliation state. Keep those facts when adapting an example. A successful
scoped result still reports incomplete company workforce coverage. Legacy contract `1.0.0`
snapshots cannot authorize directory reads.

### Shipped default lifecycle examples

The SDK ships these defaults as source examples, rather than a `calethia.policies.rippling`
package. Copy the complete example from the SDK repository before adapting its rule.
All examples use `rippling_returned_user_directory` and retain unknown company coverage.

| Policy ID | Source path | Eligible population and rule |
|-----------|-------------|------------------------------|
| `rippling.workforce.current_activation` | `sdk/examples/rippling_current_activation.py` | Observed non-terminated directory workers whose start date is before today must be `ACTIVE` |
| `rippling.workforce.termination_lifecycle_consistent` | `sdk/examples/rippling_termination_lifecycle.py` | All observed directory workers; validate status and end-date consistency |
| `rippling.offboarding.okta_access_removal_sla` | `sdk/examples/rippling_okta_access_removal_sla.py` | Observed terminated directory workers; check matched Okta account deprovisioning within the calendar SLA |

Current activation does not prove onboarding task completion, provisioning approval, or
historical activation by a start-date deadline. Terminated workers and workers starting
today or later remain `not_evaluated`. An empty eligible population records ERROR.
Termination consistency allows a future scheduled end date on a non-terminated worker.
A reached end date requires terminated status. Neither termination example proves complete
historical termination coverage.

The Okta example uses trimmed, case-folded exact work email and ignores login aliases.
The Okta read includes deprovisioned users. Missing or ambiguous accounts, duplicate join
keys, unusable timestamps, invalid lifecycle data, and provider failures cannot pass.
An account within its removal window remains `not_evaluated` until removal occurs.
No observed terminated workers produces ERROR. `sla_days` defaults to 1 and must be a
non-negative integer. `termination_timezone` defaults to `UTC` and must be an IANA name.
The deadline includes the final calendar day's end in that timezone. Only the Okta example
maps to `SOC2("CC6.3")`; the activation and consistency examples have no framework mapping.
All three have HIGH severity. No example changes HR records or deactivates accounts.
Payroll, compensation, benefits, payment operations, and provider writes are outside scope.

Current activation example (the complete shipped policy):

```python
"""Check current activation for workers after their start date.

This policy evaluates the fully reconciled returned user directory. It does not
prove onboarding completion, provisioning approval, or historical activation.
"""

from datetime import UTC, date, datetime

from calethia import Result, Severity, error, fail, not_evaluated, pass_, policy, result
from calethia.resource_types import ResourceTypes
from calethia.rippling import Worker, WorkerStatus, list_directory_workers

_SCOPE = "rippling_returned_user_directory"
_COVERAGE = "unknown"


def _today() -> date:
    """Return today's UTC date through a seam used by deterministic tests."""
    return datetime.now(UTC).date()


def _details(worker: Worker, reason: str) -> dict[str, object]:
    """Return approved lifecycle facts without names or work email."""
    return {
        "reason_code": reason,
        "population_scope": _SCOPE,
        "coverage_status": _COVERAGE,
        "directory_reconciliation": "matched",
        "company_id": worker.company_id,
        "worker_id": worker.id,
        "user_id": worker.user_id,
        "status": worker.status.value,
        "start_date": worker.start_date.isoformat(),
        "end_date": worker.end_date.isoformat() if worker.end_date else None,
    }


@policy(
    id="rippling.workforce.current_activation",
    name="Rippling Workers Are Currently Active After Start",
    severity=Severity.HIGH,
    resource_types=[ResourceTypes.Rippling.WORKER],
    frameworks=[],
)
def check_current_activation() -> Result:
    """Require current ACTIVE status after the observed start date."""
    workers = list_directory_workers()
    today = _today()
    eligible_count = 0

    for worker in workers:
        resource = worker.to_resource()
        if worker.status is WorkerStatus.TERMINATED:
            not_evaluated(
                resource,
                "Terminated worker is excluded from current activation evaluation",
                _details(worker, "terminated_excluded_from_activation"),
            )
        elif worker.start_date >= today:
            not_evaluated(
                resource,
                "Worker start date has not passed",
                _details(worker, "start_date_not_passed"),
            )
        else:
            eligible_count += 1
            if worker.status is WorkerStatus.ACTIVE:
                pass_(resource, "Worker is ACTIVE after the start date", _details(worker, "active_after_start"))
            else:
                fail(
                    resource,
                    "Worker is not ACTIVE after the start date",
                    _details(worker, "not_active_after_start"),
                )

    if eligible_count == 0:
        error(f"No eligible non-terminated workers were observed in {_SCOPE}")
    return result()
```

## Deel (`calethia.deel`)

### Authentication and data limits

Deel policies only read the people roster of one Deel organization. The customer creates
an organization API token in the Deel Developer Center. Select only the read-only
`people:read` and `organizations:read` scopes. Do not select a write, payroll, tax,
compensation, benefits, or identity-document scope. Deel cannot report the scopes of a
token, so Calethia cannot detect an extra scope. The token user also needs the
`people_person_status.view` permission. Without that permission, Deel omits
`person_status`, and the roster is unavailable. The customer owns token scope, rotation,
and revocation. Calethia stores the token in the encrypted per-organization Credential
store. Policies never read the token.

The Calethia platform injects the organization-bound collector into `DeelContext`. A local
`calethia run` refuses Deel policies, because only the platform supplies the collector.

The collector reads every page of the roster. It retries HTTP 429, 500, 502, 503, and 504
with bounded backoff, at most three attempts for each request. An invalid or revoked token
marks the connection for reconnection. A missing permission, a missing page, or exhausted
retries makes the roster unavailable. The collector discards every field outside the
allowlist below. Names, addresses, birth dates, nationalities, employments, compensation,
payroll, and payment data never reach a policy.

### Public imports and resources

Import `Person`, `PersonStatus`, `TerminationStatus`, `DeelUnavailableError`,
`list_people`, `get_person`, and `get_param` from `calethia.deel`.
`DeelContext`, `DeelContextConfig`, and `DeelConnector` are public runtime integration
types. Policy authors use the facade and do not construct contexts.

| Facade | Return type | Availability |
|--------|-------------|--------------|
| `list_people()` | `list[Person]` | Requires a fresh, complete, non-empty roster |
| `get_person(person_id: str)` | `Person \| None` | Requires the same roster gate; raises `ValueError` for a malformed ID |
| `get_param(name, default)` | `object` | Reads a declared policy parameter; default is optional |

`Person` is a frozen, validated Pydantic model. Its fields are:

| Model | Fields |
|-------|--------|
| `Person` | `provider`, `contract_version`, `api_version`, `organization_id`, `id`, `work_email`, `person_status`, `hiring_status`, `hiring_type`, `start_date`, `termination_status`, `termination_last_day` |

`provider="deel"`, `contract_version="1.0.0"`, and `api_version="2026-01-01"` identify the
approved contract. `organization_id` and `id` are bounded identifiers. `hiring_status` and
`hiring_type` are bounded lowercase tokens; `hiring_type` can be `None`. `start_date`,
`termination_status`, and `termination_last_day` can be `None`. `work_email` is an
in-memory join key. Never copy the email or a name into findings, logs, resources, or
evidence. Use `person.lifecycle_details()` for finding details: the method returns the
identifiers, statuses, and dates without the email.

`PersonStatus` contains `ACTIVE`, `NOT_STARTED`, and `INACTIVE`. `TerminationStatus`
contains `PENDING`, `CONTRACT_TERMINATION_DATA_COLLECTED`, `IN_PROGRESS`, `COMPLETED`,
`FAILED`, and `CANCELED`. Use `person.to_resource()` for `ResourceTypes.Deel.PERSON`
(`Deel::Workforce::Person`). The canonical ID is
`deel/{organization_id}/Person/{id}`; the resource name is the person ID.

### Unavailable results

`list_people()` returns people only for a collection that is at most 24 hours old, fully
paginated, version-matched, bound to the same organization, and not empty. Every other
state marks the population incomplete and raises:

| Condition | Exception | `reason` |
|-----------|-----------|----------|
| The collection failed | `DeelUnavailableError` | The backend failure code, such as `authentication`, `authorization`, or `pagination` |
| The roster is empty | `DeelUnavailableError` | `empty_population` |
| The collection breaks the SDK contract | `ProviderEnumerationError` | `provider_data` |
| The collection is stale, future-dated, or has no UTC timestamp | `ProviderEnumerationError` | `stale_collection` |
| The collector raised an exception | `ProviderEnumerationError` | `provider_unreachable` |

`DeelUnavailableError` is a subclass of `ProviderEnumerationError`. Let either error
surface as ERROR. An explicit handler may call top-level `error()` with a fixed message or
the public `reason`. Never expose the raw exception, substitute an empty list, or record a
pass or skip for an unavailable roster.

### Shipped default lifecycle policies

The SDK has no `calethia.policies.deel` package. It ships these defaults as source
examples. Copy the complete example from the SDK repository before you adapt its rule.
Each policy reads the roster through `list_people()`, so no policy can pass on a partial
roster. Each finding carries `reason_code` and the fields of `lifecycle_details()`.

| Policy ID | Source path | Frameworks | Rule |
|-----------|-------------|------------|------|
| `deel.onboarding.completion` | `sdk/examples/deel_onboarding_completion.py` | `SOC2("CC6.2")` | A `NOT_STARTED` person after the start date fails; an `ACTIVE` person passes |
| `deel.offboarding.termination_lifecycle` | `sdk/examples/deel_termination_lifecycle.py` | `SOC2("CC6.2")` | An open termination after the last day plus `grace_days` fails, a `FAILED` termination fails, and a completed termination fails when the person is not `INACTIVE` after `grace_days` |
| `deel.offboarding.okta_access_removal_sla` | `sdk/examples/deel_okta_access_removal_sla.py` | `CCF("access-deprovisioning")`, `SOC2("CC6.3")` | The matched Okta user is `DEPROVISIONED` by the end of the last day plus `sla_days` in `termination_timezone` |

The onboarding policy has MEDIUM severity; the two offboarding policies have HIGH
severity. The two HR policies observe Deel records only and do not prove access removal.
The onboarding policy records an ERROR for a `NOT_STARTED` person without a start date.
The termination policy records an ERROR for an open termination without a last day,
and for a completed termination without a last day when the person is not `INACTIVE`.
`grace_days` defaults to 1 and accepts 0 to 365.

The access-removal policy needs both a Deel and an Okta connection. A person is terminated
when the termination is `PENDING`, `CONTRACT_TERMINATION_DATA_COLLECTED`, `IN_PROGRESS`,
or `COMPLETED`, or when the person is `INACTIVE` without a termination. The join trims and
case-folds the Deel work email and the Okta email; Okta login aliases are not used. A
missing last day, a missing work email, no Okta match, more than one Okta match, a
duplicate Deel email, an unusable Okta timestamp, and an Okta read failure each record an
ERROR and never pass. An
account within the removal window remains `not_evaluated`. `sla_days` defaults to 1 and
must be a non-negative integer. `termination_timezone` defaults to `UTC` and must be an
IANA name. The Okta rule is public in `calethia.okta.access_removal`, which the Rippling
access-removal policy also uses. No policy changes HR records or deactivates accounts.
Payroll, compensation, benefits, payment operations, and provider writes are outside scope.

Onboarding completion example (the complete shipped policy):

```python
"""Check that Deel workers complete onboarding by their start date.

A Deel person must have the ACTIVE person status after the start date.
A NOT_STARTED person on a day after the start date has overdue onboarding. A person
without a start date records an evaluation error instead of a verdict.

Compliance Mapping:
- SOC 2 CC6.2: the HR record registers the worker before access is granted.
"""

from datetime import UTC, date, datetime

from calethia import Result, Severity, error, fail, not_evaluated, pass_, policy, result
from calethia.deel import Person, PersonStatus, list_people
from calethia.frameworks import SOC2
from calethia.resource_types import ResourceTypes

_DATA_ERRORS = frozenset({"missing_start_date"})

_MESSAGES: dict[str, str] = {
    "not_onboarding": "Person is inactive and outside the onboarding population",
    "missing_start_date": "Person has no start date for the onboarding check",
    "onboarding_complete": "Person is active",
    "onboarding_pending": "Person has not started and the start date is today or later",
    "onboarding_overdue": "Person has not started after the start date",
}


def _today() -> date:
    """Return today's UTC date through a seam used by deterministic tests."""
    return datetime.now(UTC).date()


def _reason(person: Person, today: date) -> str:
    """Classify one person without calling provider facades."""
    if person.person_status is PersonStatus.INACTIVE:
        return "not_onboarding"
    if person.person_status is PersonStatus.ACTIVE:
        return "onboarding_complete"
    if person.start_date is None:
        return "missing_start_date"
    if person.start_date >= today:
        # Deel can change the status during the start date, so that day is still pending.
        return "onboarding_pending"
    return "onboarding_overdue"


@policy(
    id="deel.onboarding.completion",
    name="Deel Workers Complete Onboarding by Start Date",
    severity=Severity.MEDIUM,
    resource_types=[ResourceTypes.Deel.PERSON],
    frameworks=[SOC2("CC6.2")],
    remediation=(
        "Complete the Deel onboarding for each person who has not started after the start date, "
        "or correct the start date in Deel. Add a start date for each person who has none."
    ),
)
def check_onboarding_completion() -> Result:
    """Require the ACTIVE person status after the start date."""
    today = _today()
    counts: dict[str, int] = {}
    for person in list_people():
        reason = _reason(person, today)
        details: dict[str, object] = {"reason_code": reason, **person.lifecycle_details()}
        resource = person.to_resource()
        message = _MESSAGES[reason]
        if reason == "onboarding_complete":
            pass_(resource, message, details)
        elif reason == "onboarding_overdue":
            fail(resource, message, details)
        else:
            not_evaluated(resource, message, details)
        counts[reason] = counts.get(reason, 0) + 1

    error_reasons = sorted(reason for reason in _DATA_ERRORS if counts.get(reason, 0))
    if error_reasons:
        error("Onboarding evaluation has incomplete person data: " + ", ".join(error_reasons))
    return result()
```

## Gusto (`calethia.gusto`)

### Authentication and data limits

Gusto policies only read the employee roster of one Gusto company. A Gusto company admin
authorizes the Calethia app through the OAuth 2.0 authorization-code flow. Calethia
requests only the read-only `employees:read` and `employments:read` scopes, and never a
compensation, payroll, benefits, or payment scope. Calethia operates the OAuth app, and
the app client secret is a platform secret. The access and refresh tokens of the customer
grant live in the encrypted per-organization Credential store. Gusto rotates the refresh
token, and Calethia stores the rotated token. Policies never read a token. A rejected or
revoked grant marks the connection for reconnection, and the roster becomes unavailable
until the admin reconnects. Until Gusto approves the app for production, a connection
reads the Gusto demo environment.

The Calethia platform injects the company-bound collector into `GustoContext`. A local
`calethia run` refuses Gusto policies, because only the platform supplies the collector.

The collector reads every page of employees and looks up the termination of each employee
that may have one. It retries HTTP 429, 5xx, and transport failures with bounded backoff.
A missing scope, a missing page, a failed termination lookup, or exhausted retries makes
the roster unavailable or incomplete. The collector discards every field outside the
allowlist below. Names, personal email, phone numbers, birth dates, SSN data, addresses,
jobs, compensation, payroll, and paid time off never reach a policy.

### Public imports and resources

Import `Employee`, `OnboardingStatus`, `TerminationState`, `GustoUnavailableError`,
`list_employees`, `get_employee`, and `get_param` from `calethia.gusto`. `GustoContext`,
`GustoContextConfig`, and `GustoConnector` are public runtime integration types. Policy
authors use the facade and do not construct contexts.

| Facade | Return type | Availability |
|--------|-------------|--------------|
| `list_employees()` | `list[Employee]` | Requires a fresh, complete, non-empty roster |
| `get_employee(employee_id: str)` | `Employee \| None` | Requires the same roster gate; raises `ValueError` for a malformed ID |
| `get_param(name, default)` | `object` | Reads a declared policy parameter; default is optional |

`Employee` is a frozen, validated Pydantic model. Its fields are:

| Model | Fields |
|-------|--------|
| `Employee` | `provider`, `contract_version`, `api_version`, `company_uuid`, `id`, `work_email`, `department`, `hire_date`, `onboarded`, `onboarding_status`, `termination_state`, `termination_effective_date`, `unknown_fields` |

`provider="gusto"`, `contract_version="1.0.0"`, and `api_version="2025-06-15"` identify the
approved contract. `company_uuid` is the bound company and `id` is a bounded identifier.
`department`, `hire_date`, `onboarded`, `onboarding_status`, and
`termination_effective_date` can be `None`. A `None` value outside `unknown_fields` means
that Gusto holds no value. A field in `unknown_fields` means that Calethia could not read
the value, and `list_employees()` then raises instead of returning the employee.
`work_email` is an in-memory join key. The model hides the email from its representation
and from `model_dump()`. Never copy the email or a name into findings, logs, resources,
or evidence. Use `employee.lifecycle_details()` for finding details: the method returns
the identifiers, statuses, and dates without the email.

`OnboardingStatus` contains `onboarding_completed`, `admin_onboarding_incomplete`,
`self_onboarding_pending_invite`, `self_onboarding_invited`,
`self_onboarding_invited_started`, `self_onboarding_invited_overdue`,
`self_onboarding_completed_by_employee`, and `self_onboarding_awaiting_admin_review`.
`TerminationState` contains `not_terminated`, `scheduled`, `terminated`, and `unavailable`.
Use `employee.to_resource()` for `ResourceTypes.Gusto.EMPLOYEE`
(`Gusto::Workforce::Employee`). The canonical ID is
`gusto/{company_uuid}/Employee/{id}`; the resource name is the employee ID.

### Unavailable results

`list_employees()` returns employees only for a collection that is at most 24 hours old,
complete, version-matched, bound to the same company, free of unknown fields, and not
empty. Every other state marks the population incomplete and raises:

| Condition | Exception | `reason` |
|-----------|-----------|----------|
| The collection failed | `GustoUnavailableError` | The backend failure code, such as `access_denied` or `reauthorization_required` |
| The collection is partial, or an employee has an unknown field or an unavailable termination | `GustoUnavailableError` | `incomplete_collection` |
| The roster is empty | `GustoUnavailableError` | `empty_population` |
| The collection breaks the SDK contract | `ProviderEnumerationError` | `provider_data` |
| The collection is stale, future-dated, or has no UTC timestamp | `ProviderEnumerationError` | `stale_collection` |
| The collector raised an exception | `ProviderEnumerationError` | `provider_unreachable` |

`GustoUnavailableError` is a subclass of `ProviderEnumerationError`. Let either error
surface as ERROR. An explicit handler may call top-level `error()` with a fixed message or
the public `reason`. Never expose the raw exception, substitute an empty list, or record a
pass or skip for an unavailable roster.

### Shipped default lifecycle policies

The SDK has no `calethia.policies.gusto` package. It ships these defaults as source
examples. Copy the complete example from the SDK repository before you adapt its rule.
Each policy reads the roster through `list_employees()`, so no policy can pass on a
partial roster. Each finding carries `reason_code` and the fields of `lifecycle_details()`.

| Policy ID | Source path | Frameworks | Rule |
|-----------|-------------|------------|------|
| `gusto.onboarding.completion` | `sdk/examples/gusto_onboarding_completion.py` | `SOC2("CC6.2")` | A not-onboarded employee after the hire date fails; an onboarded employee passes |
| `gusto.offboarding.termination_lifecycle` | `sdk/examples/gusto_termination_lifecycle.py` | `SOC2("CC6.2")` | A `scheduled` termination that is not in effect after the effective date plus `grace_days` fails; a `terminated` employee passes |
| `gusto.offboarding.okta_access_removal_sla` | `sdk/examples/gusto_okta_access_removal_sla.py` | `CCF("access-deprovisioning")`, `SOC2("CC6.3")` | The matched Okta user is `DEPROVISIONED` by the end of the effective date plus `sla_days` in `termination_timezone` |

The onboarding policy has MEDIUM severity; the two offboarding policies have HIGH
severity. The two HR policies observe Gusto records only and do not prove access removal.
The onboarding policy skips `terminated` employees, and a `scheduled` termination stays
in its population. The onboarding policy records an ERROR for an employee without an
`onboarded` flag, for a flag that contradicts the onboarding status, and for a
not-onboarded employee without a hire date. The termination policy records an ERROR for a
`scheduled` or `terminated` employee without an effective date. `grace_days` defaults to 1
and accepts 0 to 365.

The access-removal policy needs both a Gusto and an Okta connection. An employee is
terminated when the termination state is `scheduled` or `terminated`. A future effective
date stays pending. The join trims and case-folds the Gusto work email and the Okta
email; Okta login aliases are not used. A missing effective date, a missing work email,
no Okta match, more than one Okta match, a duplicate Gusto email, an unusable Okta
timestamp, and an Okta read failure each record an ERROR and never pass. An account within
the removal window remains `not_evaluated`. `sla_days` defaults to 1 and must be a
non-negative integer. `termination_timezone` defaults to `UTC` and must be an IANA name.
The Okta rule is public in `calethia.okta.access_removal`, which the Deel and Rippling
access-removal policies also use. No policy changes HR records or deactivates accounts.
Payroll, compensation, benefits, payment operations, and provider writes are outside scope.

Onboarding completion example (the complete shipped policy):

```python
"""Check that Gusto employees complete onboarding by their hire date.

A Gusto employee must have the onboarded flag after the hire date. An employee who
is not onboarded on a day after the hire date has overdue onboarding. A missing
hire date, a missing onboarded flag, or an onboarded flag that contradicts the
onboarding status records an evaluation error instead of a verdict.

Compliance Mapping:
- SOC 2 CC6.2: the HR record registers the worker before access is granted.
"""

from datetime import UTC, date, datetime

from calethia import Result, Severity, error, fail, not_evaluated, pass_, policy, result
from calethia.frameworks import SOC2
from calethia.gusto import Employee, OnboardingStatus, TerminationState, list_employees
from calethia.resource_types import ResourceTypes

_DATA_ERRORS = frozenset({"missing_onboarding_state", "onboarding_state_conflict", "missing_hire_date"})

_MESSAGES: dict[str, str] = {
    "not_onboarding": "Employee is terminated and outside the onboarding population",
    "missing_onboarding_state": "Employee has no onboarded flag for the onboarding check",
    "onboarding_state_conflict": "Employee's onboarded flag contradicts the onboarding status",
    "missing_hire_date": "Employee has no hire date for the onboarding check",
    "onboarding_complete": "Employee is onboarded",
    "onboarding_pending": "Employee is not onboarded and the hire date is today or later",
    "onboarding_overdue": "Employee is not onboarded after the hire date",
}


def _today() -> date:
    """Return today's UTC date through a seam used by deterministic tests."""
    return datetime.now(UTC).date()


def _reason(employee: Employee, today: date) -> str:
    """Classify one employee without calling provider facades."""
    if employee.termination_state is TerminationState.TERMINATED:
        return "not_onboarding"
    if employee.onboarded is None:
        return "missing_onboarding_state"
    status = employee.onboarding_status
    if status is not None and employee.onboarded != (status is OnboardingStatus.ONBOARDING_COMPLETED):
        return "onboarding_state_conflict"
    if employee.onboarded:
        return "onboarding_complete"
    if employee.hire_date is None:
        return "missing_hire_date"
    if employee.hire_date >= today:
        # Onboarding can finish during the hire date, so that day is still pending.
        return "onboarding_pending"
    return "onboarding_overdue"


@policy(
    id="gusto.onboarding.completion",
    name="Gusto Employees Complete Onboarding by Hire Date",
    severity=Severity.MEDIUM,
    resource_types=[ResourceTypes.Gusto.EMPLOYEE],
    frameworks=[SOC2("CC6.2")],
    remediation=(
        "Complete the Gusto onboarding for each employee who is not onboarded after the hire date, "
        "or correct the hire date in Gusto. Add a hire date for each employee who has none."
    ),
)
def check_onboarding_completion() -> Result:
    """Require the onboarded flag after the hire date."""
    today = _today()
    counts: dict[str, int] = {}
    for employee in list_employees():
        reason = _reason(employee, today)
        details: dict[str, object] = {"reason_code": reason, **employee.lifecycle_details()}
        resource = employee.to_resource()
        message = _MESSAGES[reason]
        if reason == "onboarding_complete":
            pass_(resource, message, details)
        elif reason == "onboarding_overdue":
            fail(resource, message, details)
        else:
            not_evaluated(resource, message, details)
        counts[reason] = counts.get(reason, 0) + 1

    error_reasons = sorted(reason for reason in _DATA_ERRORS if counts.get(reason, 0))
    if error_reasons:
        error("Onboarding evaluation has incomplete employee data: " + ", ".join(error_reasons))
    return result()
```

## Salesforce (`calethia.salesforce`)

### Connection and data limits

Salesforce policies read security inventory from one Salesforce organization. The customer creates
an External Client App, enables the OAuth client credentials flow, and assigns a Run As integration
user. Calethia stores the consumer key, consumer secret, and HTTPS My Domain URL only in the encrypted
per-organization `Credential` store. Calethia keeps access tokens in memory for the query session.
The platform verifies the 18-character Salesforce Organization ID and supplies the bound collector.
Use the facade in policies. A local `calethia run` cannot supply the Salesforce collector.

Give the Run As user `API Enabled` and organization-wide read access to the queried objects and
fields. The Tooling API read for `SecurityHealthCheckRisks` requires `View Setup and Configuration`.
The `TwoFactorMethodsInfo` read requires `Manage Multi-Factor Authentication in API`. Grant read
access to `Organization`, `User`, `PermissionSetAssignment` and its related `PermissionSet` fields,
and `SetupAuditTrail` for the corresponding reads.

Group and Essentials editions lack standard API access. Professional Edition can obtain access
through the Web Services API add-on. Treat `API_DISABLED_FOR_ORG` as terminal. The connector stops
collection and returns no resources regardless of edition. An edition restriction specific to the
Tooling API or Health Check makes only the Health Check population unavailable.

The Setup Audit Trail covers a fixed 180-day window ending at collection time. A complete query with
zero rows verifies an empty population for that window only. Use other evidence for earlier dates.
The SDK exposes Health Check comparisons against the Salesforce baseline.

### Public imports and resources

Import the facade functions and result models from `calethia.salesforce`. Use `row.to_resource()`
for findings and `row.details()` for the approved fields in JSON format. The catalog uses
`salesforce_organization_id` for account scope and retains inactive users. Resource IDs have the form
`salesforce/{salesforce_organization_id}/{type_name}/{record_key}`. Use `to_resource()` to get the
exact ID, including any suffix for repeated normalized rows.

| Facade | Return type | Salesforce source | `ResourceTypes.Salesforce` member |
|--------|-------------|-------------------|----------------------------------|
| `list_users()` | `list[User]` | `User`, including inactive users | `USER` |
| `list_permission_assignments()` | `list[PermissionAssignment]` | `PermissionSetAssignment`, including profile-owned grants | `PERMISSION_ASSIGNMENT` |
| `list_mfa_methods()` | `list[MfaMethods]` | `TwoFactorMethodsInfo` | `MFA_METHODS` |
| `list_health_check_risks()` | `list[HealthCheckRisk]` | `SecurityHealthCheckRisks` through the Tooling API | `HEALTH_CHECK_RISK` |
| `list_setup_audit_events()` | `list[SetupAuditEvent]` | `SetupAuditTrail` | `SETUP_AUDIT_EVENT` |

All models include `salesforce_organization_id` and `contract_version` (`1.0.0`).

| Model | Other public fields |
|-------|---------------------|
| `User` | `id`, `is_active`, `user_type`, `profile_id`, `last_login_date` |
| `PermissionAssignment` | `assignee_id`, `is_owned_by_profile`, `permissions_modify_all_data`, `permissions_view_all_data`, `permissions_manage_users`, `permissions_customize_application` |
| `MfaMethods` | `user_id`, `has_user_verified_email_address`, `has_user_verified_mobile_number`, `has_salesforce_authenticator`, `has_totp`, `has_u2f`, `has_built_in_authenticator`, `has_temp_code` |
| `HealthCheckRisk` | `risk_type`, `setting`, `setting_group`, `org_value`, `standard_value` |
| `SetupAuditEvent` | `id`, `action`, `section`, `created_date`, `created_by_id` |

`User.last_login_date`, all five Health Check fields, and `SetupAuditEvent.section` can be `None`.
Timestamps carry a UTC offset. Join `PermissionAssignment.assignee_id` and `MfaMethods.user_id` to
`User.id`. The shipped defaults compare the first 15 characters case-sensitively to match both
Salesforce ID lengths.

### Unavailable results

The SDK validates each requested population before returning rows. A missing permission, failed page,
or incomplete query leaves that population unavailable. An MFA query that reaches 2,500 rows cannot
verify completeness. The SDK rejects stale collections older than 24 hours. If the bound collector
cannot supply the requested population, the SDK marks the population incomplete, records ERROR,
and raises `SalesforceUnavailableError`. A missing collector raises `ProviderConfigurationError`.
A missing active Salesforce binding raises `EnvironmentScopeError`. Let these errors surface in
policies. When a resource is available but the evidence is insufficient, use `needs_review` for manual
verification or `not_evaluated` when the policy cannot evaluate the resource. Never substitute an
empty population or record a pass for missing permissions or incomplete data. A revoked credential
causes ERROR and requires reconnection.

Salesforce MFA flags report registration in Salesforce. They cannot determine whether an SSO identity
provider enforces MFA. If there is no qualifying Salesforce method, record `needs_review` and verify
MFA at the identity provider. Verified contact flags and temporary codes do not prove registration.
`has_u2f` covers legacy security keys. Treat newer key registrations as unknown from that flag alone.

### Shipped default policies

The SDK ships the four HIGH severity policies below. The privileged-user policies cover active users
whose profile or permission set grants Modify All Data, View All Data, Manage Users, or Customize
Application. The Setup Audit Trail is available for custom policies.

| Policy ID | Public import from `calethia.policies.salesforce` | Rule |
|-----------|---------------------------------------------------|------|
| `salesforce.auth.privileged_users_mfa_registered` | `check_privileged_users_mfa_registered` | Passes a user with Salesforce Authenticator, TOTP, U2F, or a built-in authenticator. Marks other users for review. |
| `salesforce.access.privileged_users_recently_active` | `check_privileged_users_recently_active` | Requires a login within `max_inactive_days` (default `90`). Fails users with missing or old logins. Flags future login timestamps for review. |
| `salesforce.access.modify_all_data_limited` | `check_modify_all_data_limited` | Counts each active user with Modify All Data once. Fails if the count exceeds `max_modify_all_data_users` (default `3`). |
| `salesforce.security.health_check_no_high_risk` | `check_health_check_no_high_risk` | Fails `HIGH_RISK`. Passes `MEETS_STANDARD`, `MEDIUM_RISK`, or a verified empty population. Flags unrecognized or missing risk types for review. |

### Example policy

Check whether active users have a recorded login. Keep one `@policy` in the policy file.

```python
from calethia import ResourceTypes, Result, Severity, fail, not_evaluated, pass_, policy, result
from calethia.frameworks import SOC2
from calethia.salesforce import list_users


@policy(
    id="custom.salesforce.active_users_have_signed_in",
    name="Active Salesforce Users Have Signed In",
    severity=Severity.MEDIUM,
    resource_types=[ResourceTypes.Salesforce.USER],
    frameworks=[SOC2("CC6.2")],
)
def check() -> Result:
    for user in list_users():
        resource = user.to_resource()
        if not user.is_active:
            not_evaluated(resource, "The user is inactive.")
        elif user.last_login_date is None:
            fail(resource, "The active user has no recorded login.")
        else:
            pass_(resource, "The active user has a recorded login.")
    return result()
```

## Entra ID (`calethia.entra`)

### Connection and data limits

Entra ID policies only read one Microsoft Entra tenant. The customer registers an
application in the tenant and grants it read-only Microsoft Graph application
permissions. The Calethia platform injects the tenant-bound connector into
`EntraContext`. Policies never construct credentials or a Graph client. A local
`calethia run` cannot build an Entra ID context on a laptop, because only the platform
supplies the connector. The context collects once for each policy run and reuses the
collection for every read. The applications read never returns a secret
value. `PasswordCredential` and `KeyCredential` hold only the expiry metadata of a
credential.

### Modules and reads

Import every public name from `calethia.entra`. The table shows the module that defines
each model and the facade read that returns it.

| Module | Public models | Facade reads |
|--------|---------------|--------------|
| `calethia.entra.users` | `User` | `list_users()` |
| `calethia.entra.groups` | `Group` | `list_groups()` |
| `calethia.entra.roles` | `DirectoryRole`, `RoleAssignment`, `RoleAssignmentMember`, `PimSchedule` | `list_directory_roles()`, `list_role_assignments()`, `list_pim_schedules()` |
| `calethia.entra.conditional_access` | `ConditionalAccessPolicy`, `ConditionalAccessTargets`, `GrantControls` | `list_conditional_access_policies()` |
| `calethia.entra.applications` | `Application`, `ServicePrincipal`, `PasswordCredential`, `KeyCredential` | `list_applications()`, `list_service_principals()` |
| `calethia.entra.authorization_policy` | `AuthorizationPolicy`, `GuestAccessLevel` | `get_authorization_policy()` |
| `calethia.entra.security_defaults` | `SecurityDefaults` | `get_security_defaults()` |

`DatasetUnavailableError`, `FieldAvailability`, `EntraConnector`, and `EntraContext` are
also public. Policy authors use the facade and do not construct contexts.

Useful model helpers:

- `User.is_guest` marks a guest user. `list_users()` returns guests with the members.
- `User.days_since_signin` counts interactive sign-ins only. `User.days_since_activity`
  uses `User.last_activity_at`, the latest interactive, non-interactive, or successful
  sign-in.
- `DirectoryRole.is_privileged` is `True` only for a built-in role on the backend list of
  privileged role templates. The display name never decides privilege.
- `RoleAssignment.is_group_principal` marks a group principal. `RoleAssignment.members`
  holds the direct group members, and a nested group has `nested_unexpanded=True`.
- `RoleAssignment.is_permanent` joins the active PIM assignment schedules.
  `PimSchedule.is_eligible` and `PimSchedule.is_permanent` describe one schedule.
- `ConditionalAccessPolicy.is_enforced` is `True` only for the `enabled` state.
  `ConditionalAccessPolicy.is_report_only` marks a report-only policy.
  `ConditionalAccessPolicy.requires_mfa()` and `ConditionalAccessPolicy.blocks_legacy_auth()`
  give `True` only for an enforced policy. The helpers do not check the user or
  application targets. Use `ConditionalAccessTargets.includes_all_users` and
  `ConditionalAccessTargets.includes_all_applications` for the targets.
- `Application.nearest_credential_expiry` and `Application.days_until_expiry` cover the
  password and key credentials. `ServicePrincipal.nearest_credential_expiry` joins the
  application registration with the same `app_id`.
- `AuthorizationPolicy.guest_access` is a `GuestAccessLevel`: `member_like`, `limited`,
  `restricted`, or `unknown`.
- `SecurityDefaults.is_enabled` states whether the tenant uses security defaults.

Every model has `.to_resource()`, except `PimSchedule` and the nested value models.

### License gates and unavailable data

Each dataset has a status in the collection run. A dataset that the run did not collect
has the status `unavailable_license` or `denied`.

| Dataset | Policy-facing data | License | Graph application permissions |
|---------|--------------------|---------|-------------------------------|
| `users` | `list_users()` | None | `User.Read.All`, `AuditLog.Read.All` |
| `mfa_registration` | `User.mfa_registered`, `User.mfa_capable`, `User.methods_registered` | P1 (`entra_p1`) | `AuditLog.Read.All` |
| `sign_in_activity` | `User.last_sign_in_at`, `User.last_non_interactive_sign_in_at`, `User.last_successful_sign_in_at` | P1 (`entra_p1`) | `AuditLog.Read.All`, `User.Read.All` |
| `groups` | `list_groups()` | None | `Group.Read.All` |
| `authorization_policy` | `get_authorization_policy()` | None | `Policy.Read.All` |
| `security_defaults` | `get_security_defaults()` | None | `Policy.Read.All` |
| `conditional_access_policies` | `list_conditional_access_policies()` | P1 (`entra_p1`) | `Policy.Read.All` |
| `directory_roles` | `list_directory_roles()` | None | `RoleManagement.Read.Directory` |
| `role_assignments` | `list_role_assignments()` | None | `Group.Read.All`, `RoleManagement.Read.Directory` |
| `pim_schedules` | `list_pim_schedules()`, `RoleAssignment.is_permanent` | P2 (`entra_p2`) | `RoleManagement.Read.Directory` |
| `applications` | `list_applications()`, `ServicePrincipal.nearest_credential_expiry` | None | `Application.Read.All` |
| `service_principals` | `list_service_principals()` | None | `Application.Read.All` |

P2 includes P1. A tenant without P1 has no Conditional Access data. Security defaults
stay available on every tier, so a policy can evaluate the free-tier alternative to
Conditional Access.

A facade read raises `DatasetUnavailableError` when the run did not collect its own
dataset. The read never returns an empty list for an uncollected dataset. An empty list
is valid only for a collected dataset. The error carries these fields:

- `dataset`: the dataset name, such as `conditional_access_policies`.
- `status`: `unavailable_license` or `denied`.
- `reason`: `license` for `unavailable_license`, and `permission` for `denied`.
- `required_license`: `entra_p1` or `entra_p2`, only for `unavailable_license`.
- `required_permissions`: the Graph application permissions, only for `denied`.

`DatasetUnavailableError` is a subclass of `ProviderEnumerationError`. The dataset is not
evaluable. Let the error surface as ERROR, or catch it and record `error()` with the
dataset, the status, the reason, and the license or permissions. Never substitute an
empty list, and never record a pass or a skip for an unavailable dataset.

A joined field source fails softly. An uncollected `mfa_registration` dataset or
`sign_in_activity` status sets the affected `User` fields to `None`. An uncollected
`pim_schedules` dataset sets `RoleAssignment.is_permanent` to `None`. An uncollected
`applications` dataset sets `ServicePrincipal.nearest_credential_expiry` to `None`. A
`None` value means "unknown" and never means a pass. Call `availability(field_name)` on
the model to read the `FieldAvailability`: `collected`, `unavailable_license`, `denied`,
or `missing`. Record ERROR for `unavailable_license` or `denied`, because the whole
source is absent. Use `not_evaluated()` for a single `missing` value.

### Example: no report-only Conditional Access policy

The example reads Conditional Access data, so the tenant needs P1. A tenant without P1
gives ERROR with the license, never a pass.

```python
"""Check that no Entra ID Conditional Access policy stays in report-only mode.

A report-only policy logs its result and enforces nothing. Each enforced policy passes.
Each report-only policy fails. A disabled policy is skipped.

The Conditional Access data needs the Microsoft Entra ID P1 license (entra_p1).
"""

from calethia import ResourceTypes, Result, Severity, error, fail, pass_, policy, result, skip
from calethia.entra import DatasetUnavailableError, list_conditional_access_policies
from calethia.frameworks import ISO27001, SOC2


@policy(
    id="entra.policies.no_report_only_policies",
    name="Entra ID Conditional Access Policies Are Enforced",
    severity=Severity.MEDIUM,
    resource_types=[ResourceTypes.Entra.CONDITIONAL_ACCESS_POLICY],
    frameworks=[SOC2("CC6.1"), ISO27001("A.8.5")],
    remediation=(
        "In the Microsoft Entra admin center, open Protection > Conditional Access. "
        "Set each report-only policy to On, or delete the policy."
    ),
)
def check_no_report_only_policies() -> Result:
    """Fail each Conditional Access policy that stays in report-only mode."""
    try:
        policies = list_conditional_access_policies()
    except DatasetUnavailableError as exc:
        # The run has no Conditional Access data, so no policy is evaluable.
        # Record an evaluation error. An empty result would read as compliant.
        if exc.required_license is not None:
            requirement = exc.required_license
        else:
            requirement = ", ".join(exc.required_permissions)
        error(f"Entra ID dataset {exc.dataset} is {exc.status}: {exc.reason}; requires {requirement}")
        return result()

    for ca_policy in policies:
        resource = ca_policy.to_resource()
        label = ca_policy.display_name or ca_policy.id
        details: dict[str, object] = {"policy_id": ca_policy.id, "state": ca_policy.state}
        if ca_policy.is_enforced:
            pass_(resource, f"Conditional Access policy {label} is enforced", details)
        elif ca_policy.is_report_only:
            fail(resource, f"Conditional Access policy {label} is report-only and enforces nothing", details)
        else:
            skip(resource, f"Conditional Access policy {label} is disabled")
    return result()
```

### Bundled default policies

The SDK ships these defaults in `calethia.policies.entra`. Each default policy records
ERROR for an uncollected dataset. The message names the dataset, the status, the reason,
and the license or permissions to grant.

| Policy ID | Frameworks | Severity | License |
|-----------|------------|----------|---------|
| `entra.users.mfa_registered` | `SOC2("CC6.1")`, `ISO27001("A.8.5")` | HIGH | P1 (`entra_p1`) |
| `entra.users.stale_accounts_disabled` | `SOC2("CC6.2")`, `ISO27001("A.5.18")` | MEDIUM | P1 (`entra_p1`) |
| `entra.users.guest_access_limited` | `SOC2("CC6.3")`, `ISO27001("A.5.15")` | MEDIUM | None |
| `entra.roles.global_admin_limited` | `SOC2("CC6.3")`, `ISO27001("A.8.2")` | HIGH | None |
| `entra.roles.admin_mfa_registered` | `SOC2("CC6.1")`, `ISO27001("A.8.5")` | CRITICAL | P1 (`entra_p1`) |
| `entra.roles.no_permanent_assignments` | `SOC2("CC6.3")`, `ISO27001("A.8.2")` | HIGH | P2 (`entra_p2`) |
| `entra.roles.pim_in_use` | `SOC2("CC6.3")`, `ISO27001("A.8.2")` | MEDIUM | P2 (`entra_p2`) |
| `entra.policies.mfa_required_for_all_users` | `SOC2("CC6.1")`, `ISO27001("A.8.5")` | HIGH | P1 (`entra_p1`) |
| `entra.policies.legacy_auth_blocked` | `SOC2("CC6.6")`, `ISO27001("A.8.20")` | HIGH | P1 (`entra_p1`) |
| `entra.policies.baseline_access_control` | `SOC2("CC6.1")`, `ISO27001("A.8.5")` | HIGH | None |
| `entra.applications.no_expiring_secrets` | `SOC2("CC6.1")`, `ISO27001("A.5.17")` | MEDIUM | None |

`entra.policies.baseline_access_control` passes on enforced Conditional Access policies or
on security defaults. Without P1, the policy evaluates security defaults only.

## Jamf Pro (`calethia.jamf`)

### Connection and reads

Jamf Pro has a registered facade. Write zero-argument facade policies that import
`list_computers` from `calethia.jamf`. The facade reads the computers context of the
active run. Jamf Pro checks are read-only. The customer creates a Jamf Pro API client with
an API role that grants the "Read Computers" privilege. The screen lock fields also need
read access to macOS configuration profiles, because the context reads each installed
profile through the Classic API. The context exchanges the client credentials for a bearer
token and keeps the token in memory only.

The platform supplies `JamfContextConfig` with `JamfCredentials` (`base_url`, `client_id`,
`client_secret`). `base_url` is a bare HTTPS origin such as `https://acme.jamfcloud.com`,
with an optional port and no path. A local `calethia run` builds the context from
`--var base_url=... client_id=... client_secret=...` or from `JAMF_BASE_URL`,
`JAMF_CLIENT_ID`, and `JAMF_CLIENT_SECRET`.

| Facade and context method | Return type | Meaning |
|---------------------------|-------------|---------|
| `list_computers()` | `list[Computer]` | Every computer in the Jamf Pro inventory |

`list_computers()` reads every inventory page or raises. No path returns a partial list.
Rejected credentials or a second HTTP 401 raise `JamfAuthenticationError`, with `reason`
set to `authentication`, `authorization`, `provider_unavailable`, or `provider_response`.
HTTP 403, an upstream error, or an unreadable page raises `ProviderEnumerationError`.
Persistent throttling raises `RateLimitError`. An inventory above the page cap raises
`PaginationLimitError`. Let each error surface as ERROR. Never replace an error with an
empty list. A complete empty inventory is a separate case, and the policy must choose an
explicit rule for it.

### The `Computer` model

`Computer` is a frozen Pydantic model exported from `calethia.jamf`. Each field is from
the Jamf Pro inventory or the installed configuration profiles.

| Group | Fields |
|-------|--------|
| Identity | `host`, `id`, `serial_number`, `name`, `model`, `assigned_username` |
| Management | `managed`, `supervised`, `last_contact_time`, `report_date` |
| Operating system | `os_version`, `os_build` |
| Disk encryption | `filevault2_state`, `filevault_enabled`, `recovery_key_valid` |
| Security | `sip_enabled`, `gatekeeper_status`, `firewall_enabled`, `secure_boot_level` |
| Screen lock | `screen_lock_status`, `screen_lock_idle_seconds`, `screen_lock_password_required`, `screen_lock_delay_seconds` |
| Unknown data | `unknown_fields` |

`Computer.to_resource()` returns a resource of type `ResourceTypes.Jamf.COMPUTER`
(`Jamf::DeviceManagement::Computer`). The resource ID has the form
`jamf/<host>/Computer/<id>`. `host` is the Jamf Pro server identity, so two servers keep
separate resources. Declare `resource_types=[ResourceTypes.Jamf.COMPUTER]` on each Jamf Pro
policy.

### Unknown data never passes

A field value of `None` means that Calethia could not read the value. `None` never means
healthy. `unknown_fields` lists each field whose inventory section failed. Only an explicit
healthy provider value becomes `True`. `assigned_username` is the one exception: `None`
means that no user is assigned.

`screen_lock_status` is a `ScreenLockStatus` with the values `configured`,
`not_configured`, and `unknown`. Screen lock values come from the `com.apple.screensaver`
and `com.apple.mobiledevice.passwordpolicy` payloads of the installed profiles. Across
profiles, the strictest value wins. When a profile read fails, the screen lock fields of
each affected computer are `None` and the status is `unknown`. The context also records an
error that names each unread profile ID, so the run reports ERROR. A `configured` status
can still hold `None` for one setting, for example an idle time that no profile sets. Check
each value that the policy needs.

### Example: screen lock idle time

The example reads `screen_lock_idle_seconds`. An unknown or missing idle time fails the
computer, because the idle limit cannot be proven. The example checks the idle time only.
`jamf.computers.screen_lock_configured` also requires a password on wake and a short wake
delay.

```python
"""Check that each Jamf Pro computer starts the screen saver within 10 minutes.

An unknown idle time fails the computer. A profile that Calethia could not read
cannot prove the idle limit, so unknown data is never a pass.
"""

from calethia import ResourceTypes, Result, Severity, error, fail, pass_, policy, result
from calethia.frameworks import ISO27001, SOC2
from calethia.jamf import list_computers

MAX_IDLE_SECONDS = 600


@policy(
    id="custom.jamf.screen_lock_idle_limit",
    name="Jamf Pro Computers Start the Screen Saver Within 10 Minutes",
    severity=Severity.MEDIUM,
    resource_types=[ResourceTypes.Jamf.COMPUTER],
    frameworks=[SOC2("CC6.1"), ISO27001("A.8.9")],
    remediation=(
        "In Jamf Pro, open Computers > Configuration Profiles. "
        "Set idleTime in a Screen Saver payload to 600 seconds or less, "
        "and scope the profile to the affected computers."
    ),
)
def check_screen_lock_idle_limit() -> Result:
    """Fail each computer whose idle time is unknown or above the limit."""
    computers = list_computers()
    if not computers:
        error("Jamf Pro returned no computers; the screen lock cannot be verified")
        return result()
    for computer in computers:
        resource = computer.to_resource()
        idle = computer.screen_lock_idle_seconds
        details: dict[str, object] = {
            "screen_lock_status": computer.screen_lock_status.value,
            "idle_seconds": idle,
            "max_idle_seconds": MAX_IDLE_SECONDS,
        }
        if idle is None:
            fail(resource, "Screen lock idle time is unknown or not set", details)
        elif idle > MAX_IDLE_SECONDS:
            fail(resource, f"Screen lock idle time {idle}s exceeds {MAX_IDLE_SECONDS}s", details)
        else:
            pass_(resource, f"Screen lock idle time {idle}s is within the limit", details)
    return result()
```

### Bundled default policies

The SDK ships these defaults in `calethia.policies.jamf`. Each default reads
`list_computers()` and targets `ResourceTypes.Jamf.COMPUTER`.

| Policy ID | Severity | SOC2 | ISO27001 | Passing condition |
|-----------|----------|------|----------|-------------------|
| `jamf.computers.filevault_enabled` | HIGH | `CC6.1` | `A.8.24` | The FileVault 2 state is `ENCRYPTED` |
| `jamf.computers.os_version_supported` | MEDIUM | `CC7.1` | `A.8.8` | The macOS version is at or above `minimum_os_version` |
| `jamf.computers.screen_lock_configured` | MEDIUM | `CC6.1` | `A.8.9` | A password is required on wake, and idle time and wake delay are within the limits |
| `jamf.computers.managed_and_checking_in` | MEDIUM | `CC6.8` | `A.8.9` | The computer is managed and contacted Jamf Pro within `max_days_since_contact` days |

| Policy ID | Parameter | Default | Accepted values |
|-----------|-----------|---------|-----------------|
| `jamf.computers.os_version_supported` | `minimum_os_version` | `"14.0"` | A nonzero version with one to eight numeric dotted components |
| `jamf.computers.screen_lock_configured` | `max_idle_seconds` | `900` | An integer of at least 1 |
| `jamf.computers.screen_lock_configured` | `max_password_delay_seconds` | `5` | An integer of at least 0 |
| `jamf.computers.managed_and_checking_in` | `max_days_since_contact` | `14` | An integer of at least 1 |

`jamf.computers.filevault_enabled` has no parameters. An invalid parameter value makes the
run an error before any computer is evaluated. The version default is an organization
baseline, not an Apple end-of-support date. Each default fails a computer with unknown data
and records the reason in the finding details. When Jamf Pro returns no computers, each
default records one skip on the `jamf/<host>/collection/computers` resource. The run then
resolves to NOT_APPLICABLE, never to a pass.

## 1Password (`calethia.onepassword`)

Write zero-argument policies that import the read operation from `calethia.onepassword`.
Use each model's `to_resource()` method to attach a finding to its record.

| Operation | Return type | Resource type | Fields |
|-----------|-------------|---------------|--------|
| `list_users()` | `list[User]` | `ResourceTypes.OnePassword.USER` | `id`, `email`, `display_name`, `state`, `create_time` |
| `list_sign_in_attempts()` | `list[SignInAttempt]` | `ResourceTypes.OnePassword.SIGN_IN_ATTEMPT` | `timestamp`, `result`, `reason`, `stage`, `user_id`, `user_email` |
| `list_mfa_events()` | `list[MfaEvent]` | `ResourceTypes.OnePassword.MFA_EVENT` | `timestamp`, `action` (`user.mfa.create`, `user.mfa.update`, `user.mfa.disable`, `account.mfa.disable`), `target_id`, `actor_email` |

All three models also expose `account_uuid`. The two event models expose `occurrence` to distinguish identical records.
The sign-in window is 30 days. The MFA audit window is 90 days.

The `reason`, `stage`, `user_id`, and `user_email` fields of a `SignInAttempt` are `None` when 1Password sends no value. A successful sign-in has `result` `success`. A `stage` of `mfa`
shows MFA. A `stage` of `credentials` can be a federated sign-in or a sign-in without MFA, so record `needs_review()` for it.
The prefix of an `MfaEvent` action shows whether `target_id` names a user or the account.

### Context configuration

Use a platform run with a 1Password connection. The connection needs the account region (`us`, `ca`, `eu`, or `ent`)
and the client ID and secret of an Events Reporting OAuth application with the **View audit events** (`audit-events.view`) scope.
For the roster, add the client ID and secret of a separate Users API OAuth application with the **Client credentials** grant and **View users** (`users.view`) scope.
Accounts that use automated provisioning cannot supply a Users API roster.

The SDK context expects the platform to supply a connector bound to the account UUID. The connector uses the connection
credentials and region to supply the collection. Keep credentials out of policy code. Local `calethia run` rejects 1Password policies.

A missing capability raises `CapabilityUnavailable`. An incomplete or invalid read raises `OnepasswordReadError`.
The default policies record a skip and an `ERROR`, respectively. Follow the same rule when you handle these exceptions in custom policies.
Keep user email addresses and display names out of findings.

### Example policy

```python
from calethia import ResourceTypes, Result, Severity, fail, pass_, policy, result, skip
from calethia.onepassword import CapabilityUnavailable, list_users


@policy(
    id="custom.onepassword.active_users_have_display_names",
    name="Active 1Password Users Have Display Names",
    severity=Severity.LOW,
    resource_types=[ResourceTypes.OnePassword.USER],
)
def check() -> Result:
    try:
        users = list_users()
    except CapabilityUnavailable:
        # The roster is unavailable (for example not_configured or missing_scope).
        # No user is evaluated, so the result is NOT_APPLICABLE, never a pass.
        return result()
    for user in users:
        resource = user.to_resource()
        if user.state != "ACTIVE":
            skip(resource, "The user is inactive.")
        elif user.display_name.strip():
            pass_(resource, "The active user has a display name.")
        else:
            fail(resource, "The active user has no display name.")
    return result()
```

### Default policies

The SDK ships three High-severity policies in `calethia.policies.onepassword`.

| Policy ID | Check | Partial SOC 2 coverage |
|-----------|-------|------------------------|
| `onepassword.sign_ins.use_mfa` | Successful sign-ins reach the `mfa` stage. Any other stage records `NEEDS_REVIEW`. | CC6.1 |
| `onepassword.mfa.not_disabled` | The audit window contains no `user.mfa.disable` or `account.mfa.disable` events. | CC6.1, CC7.2 |
| `onepassword.users.are_current_people` | Active users match current people records or active users in Google Workspace, Okta, or Microsoft Entra ID. The policy records `NEEDS_REVIEW` for active users if no source is available. | CC6.2, CC6.3 |

## AI questions (`calethia.ai`)

A policy can ask a model to read a fact from a screenshot or a text into a typed
observation. The model reads facts, and the Python code of the policy decides pass or
fail. [ai.md](ai.md) has the worked toggle example and a unit test.

| Name | Import | Purpose |
|------|--------|---------|
| `AiRequirement(model=None, max_tokens=None, max_calls=20, min_confidence=0.9)` | `calethia.ai` | The value of `@policy(ai=...)`. The runtime binds a model client only for a policy with this declaration |
| `ai.ask(target, question, schema, min_confidence=None, *, resource=None)` | `from calethia import ai` | Answer a question about a target. Returns the observation or `None` |
| `ai.interpret(target, schema, min_confidence=None, *, resource=None)` | `from calethia import ai` | `ask` without a question. The field descriptions say what to read |
| `Observation` | `calethia.ai` | Base class that declares the reserved fields, for a policy that reads them |
| `BBox` | `calethia.ai` | The `cited_region` rectangle, in screenshot pixels |
| `ai.bind_ai_client(client)` | `from calethia import ai` | Bind a fake `AiClient` in a unit test |
| `AiResponse(output, model_id, input_tokens=None, output_tokens=None)` | `calethia.ai` | What an `AiClient` method returns |
| `AiCapExceededError(cap)` | `calethia.ai` | A call passed a run cap: `max_tokens`, `max_calls`, or `call_timeout`. An `AiRateLimitedError` |

**Run caps.** A policy run makes at most `max_calls` calls. It spends at most `max_calls`
times (`max_tokens` plus a 34,368-token input allowance). Each call waits at most 180 seconds. A call past a cap raises
`AiCapExceededError`, and the cap stays hit for the rest of the run.

**Targets.** A `calethia.browser.Capture` sends the screenshot and page text, and the
default resource is the capture page. A `str` sends the text and requires `resource=`.
Each resource takes one AI interpretation in a run. A second call after an observation or a
`needs_review` finding raises `ValueError`.

**Schema rules.** A frozen Pydantic model with `extra="forbid"`. Every field has no
default and the type `X | None`. The docstring and the field descriptions become the
strict JSON schema that the model receives. A schema that breaks a rule raises
`ObservationSchemaError`.

**Reserved fields.** Every observation carries `confidence: float` (the model's own
estimate, 0 to 1) and `cited_region: BBox | None` (`None` for a text input). A schema
that declares either field must subclass `Observation`.

**Confidence gate.** The threshold is the call's `min_confidence`, then the
`AiRequirement` value, then `0.9`. Below it, the call records a `needs_review` finding with
the message `confidence below threshold` and the details `confidence` and
`min_confidence`, and returns `None`. The observation never reaches the policy code.

**Failures.** A failed call records an `error` finding with the message
`AI interpretation failed: <reason>` and returns `None`. The policy is ERROR.

| Reason | Cause |
|--------|-------|
| `not_configured` | The bound client could not start a provider call |
| `rate_limited` | The provider rejected the call with a rate limit |
| `cap_exceeded` | The call passed a run cap. `details["cap"]` and the message name the cap |
| `model_error` | The provider call failed, or the model refused |
| `schema_invalid` | The client output is not a valid response for the schema |
| `image_missing` | The capture has an empty screenshot |

A call from a policy without `ai=` raises `AiNotConfiguredError`, and lint reports CAL028.

**Configuration.** The optional `ai:` section of `config/calethia.yaml` holds `provider`
(`anthropic`, `openai`, `gemini`, `bedrock`, or `vertex`), `model`, and `max_tokens`, and
never a key. `calethia run` reads `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, or `GEMINI_API_KEY`
for the configured provider only. `bedrock` reads no key: the AWS credential chain signs each
call, and `AWS_REGION`, `AWS_DEFAULT_REGION`, or the `AWS_PROFILE` profile names the region.
`vertex` reads no key: Google Application Default Credentials sign each call,
`GOOGLE_CLOUD_PROJECT` names the project, and `GOOGLE_CLOUD_LOCATION` names the location
(default `global`). A missing key, region, project, or extra exits with code `2` before any
policy runs. The extras are `calethia[ai-anthropic]`, `calethia[ai-openai]`,
`calethia[ai-gemini]`, `calethia[ai-bedrock]`, `calethia[ai-vertex]`, and `calethia[ai]`. `--preflight` prints the provider, model, and token limit of each AI
policy without a model call. The hosted runtime sends each AI call through the Calethia
LLM gateway with a per-run token, and the evaluator holds no provider key. An install
without the gateway binds no client, and a hosted AI call raises `AiNotConfiguredError`.

## Testing helpers (`calethia.testing`)

Assertions: `assert_policy_passes`, `assert_policy_fails`, `assert_policy_error`, `assert_needs_review`,
`assert_finding_count(result, passed=?, failed=?, skipped=?, total=?)`,
`assert_has_finding_for_resource`, `assert_finding_message_contains`.

Mock builders: `create_mock_users(count, with_console=, with_mfa=, with_old_keys=,
key_age_days=)`, `MockIAMUser`, `MockAccessKey`; `mock_context()` returns a bare
`BaseContext` for provider-free tests.

A skip-only run yields `PolicyStatus.NOT_APPLICABLE` with the skip excluded from
`resources_evaluated` — assert it explicitly:

```python
from calethia.testing import mock_context
from calethia.types import PolicyStatus, Resource

ctx = mock_context()
resource = Resource(
    resource_type="Example::Device", resource_id="retired",
    resource_name="Retired device", region="global", account_id="example",
)
ctx.skip(resource, "Device is retired")
result = ctx.result()
assert result.status == PolicyStatus.NOT_APPLICABLE
```

## Narrative policy documents (`calethia.documents`)

Some SOC 2 controls are satisfied by a written policy rather than by a technical check.
`calethia.documents` ships the core SOC 2 narrative documents as byte-deterministic
Markdown templates, each declaring the `(framework, control_id, aspect_key)` triples it
covers.

| Name | Purpose |
|------|---------|
| `render(template, org_facts, slot_values=None)` | Render a template to Markdown. Pure: no clock, environment, filesystem, network, or randomness |
| `get_document_templates()` | Every shipped template, keyed by `document_id` |
| `is_in_coverage_scope(control_id)` | Whether a criterion is inside the library's scope |
| `format_effective_date(date)` | Deterministic date formatting for rendered output |
| `DocumentTemplate` | A template: `document_id`, `title`, `body`, `declared_mappings`, `slots` |
| `OrgFacts` | Per-org substitution values — the only source of per-org text |
| `ControlMapping` | One `(framework, control_id, aspect_key)` triple a document covers |
| `ProseSlot` | A named hole in a template body, with complete default prose |
| `OUT_OF_SCOPE_CONTROL_PREFIXES` | Control-id prefixes the library does not cover |
| `DOCUMENT_CONTENT_VERSION` | Content version stamped onto generated documents |

**These are template-authoring types, not a policy-authoring path.** A narrative control
is closed by a document, not by a `@policy` — do not scaffold a check that cannot express
the control. Write the document in the policy repository: `calethia document new` starts it from
a template, and `calethia document declare` declares an existing file. Both commands write a
`PolicyDocument` with its `Covers` mappings, which `calethia.documents` also exports. Through the
Calethia MCP server, the `list_documents` tool reads the organization's documents, the
`link_document` tool links a Google Drive or Confluence document, and the `generate_document` tool
generates the SOC 2 document set. The write tools need a key with `documents:write`. See [mcp.md](mcp.md#the-document-step) for the
steps and the read-only key case, and `calethia:evaluate-results` for when to reach for a
document.

## CLI scaffolding commands

| Command | Purpose |
|---------|---------|
| `calethia init [directory] [--force]` | Scaffold a policies repo (`policies/`, README, lint CI workflow); re-runnable, skips existing files |
| `calethia new <provider>.<service>.<name> [--directory policies] [--force]` | Generate a lint-clean policy skeleton; exit 1 = would overwrite, exit 2 = invalid spec |
