# Changelog

All notable changes to the Calethia Claude Code plugin. Versions follow semver; the
current version lives in `.claude-plugin/plugin.json`.

## 0.40.0

- `calethia:write-system-description` no longer attests to `system-description-approved` and
  `management-assertion-approved`. The approval of each document in Calethia completes its item. The skill fills the
  Name and Title lines of the management assertion before the approval, and writes no date.
- `calethia:checklist` explains the rule `document_approved`, and the readiness plan puts it in the documents phase.

## 0.39.3

- `calethia:write-policy` describes the 1Password Events Reporting OAuth application and the new fields of
  `SignInAttempt` and `MfaEvent`. The fields need an SDK release after 0.27.0. A custom policy that reads
  `category`, `type`, `target_user_uuid`, `target_user_email`, `object_type`, or `object_uuid` must change.

## 0.39.2

- `calethia:review-vendors` names `calethia vendor import` for a repository without vendor files. The
  command needs an SDK release after 0.27.0.

## 0.39.1

- The `calethia:review-vendors` reference documents the optional Trust Center subprocessor
  disclosure and tells reviewers to leave it as authored.

## 0.39.0

- `calethia:review-vendors` shows the report location, period, and expiry of each vendor, gives the location when it asks
  for a new report, and records `report_url`, `period_start`, and `expires_on`. A stated `expires_on` sets the expiry.
  Otherwise the report expires twelve months after `period_end`. The user still visits the vendor site and accepts any
  terms. The new fields need an SDK release after 0.27.0.

## 0.38.1

- `calethia:write-system-description` uses the draft that an older `documents:` entry of `config/calethia.yaml` names by
  `repo_path`, and does not start a skeleton in its place.
- `calethia:write-policy` names an existing document file after the checked key before `calethia document declare`.

## 0.38.0

- `calethia:write-extension` asks which numbers, columns, and order the reviewer needs, writes the optional `pages.py` of
  an extension, and tells the user to run `calethia extension preview`.

## 0.37.0

- `calethia:fix-policy` explains the lint rule CAL054 for the `pages.py` of a customer extension.

## 0.36.7

- The AWS role setup of `calethia:setup` and `calethia:terraform-setup` grants `lambda:ListAliases` and
  `lambda:GetFunctionUrlConfig`, which the built-in Lambda policies need to read the versions behind an alias
  and the auth type of a function URL.

## 0.36.6

- `calethia:setup` and `calethia:terraform-setup` grant `ec2:GetManagedPrefixListEntries` and
  `ssm:DescribeInstanceInformation` in the AWS permissions policy.

## 0.36.5

- The AWS setup references of `calethia:setup` and `calethia:terraform-setup` grant `iam:GetRole`,
  `iam:GetRolePolicy`, `iam:GetPolicy`, `iam:ListGroups`, `iam:ListGroupPolicies`, and
  `iam:GetGroupPolicy`, as the CloudFormation template does (CAL-4425).

## 0.36.4

- `calethia:write-extension` and `calethia:write-policy` name `calethia.pagerduty.Context` for PagerDuty
  record drafts and context-form policies.

## 0.36.3

- `calethia:write-extension` shows a `Completes` entry in `completes=(...)`, and says to install
  `calethia[dev]` in a virtual environment before the tests.
- `calethia:checklist` says that the scope item completes after a repository sync applies `scope.py`.

## 0.36.2

- `calethia:write-extension` says that a reviewer can sign a record in the dashboard or through an emailed
  link, and that a record from Git is unsigned.

## 0.36.1

- `calethia:write-extension` points to `calethia repo status` and the Repositories page for the rejected
  files of the last sync.

## 0.36.0

- New skill `calethia:write-extension` adds a compliance process that Calethia does not have. It asks for
  the process, the people, and the live systems, and scaffolds with `calethia extension new`. It writes
  the record type, the policy, the checklist entry, and the tests, and runs `calethia lint` and the tests
  until they pass. It drafts records from live systems with `calethia record draft` only when the user asks.

## 0.35.0

- `calethia:checklist` explains the basis `extension_policy` and the rule `policy_passed`, for items that
  a policy of a customer extension completes.

## 0.34.0

- `calethia:fix-policy` explains the lint rules CAL050 to CAL053 for customer extensions and their
  record files.

## 0.33.0

- The document step of `calethia:write-policy` writes policy documents as Python declarations in the
  policy repository. It starts from a template with `calethia document new` or from an existing file
  with `calethia document declare`, and it asks before the repository takes over a document from
  another source. This route needs no `documents:write` scope. The link and generate routes stay.
- `calethia:write-framework`, `calethia:checklist`, and `calethia:evaluate-results` point to the
  repository route.
- `calethia:write-system-description` declares both documents in `documents/*.py`.

## 0.32.0

- `calethia:write-policy` now covers 1Password connection requirements, the three read operations and
  their models, and the three default policies. The reference includes an example roster policy.

## 0.31.0

- New skill `calethia:write-system-description` drafts the SOC 2 system description and management
  assertion. It runs `calethia document new` when a skeleton is missing. It reads the scope,
  vendors, people, and policies and calls the Calethia MCP tools. It fills each section with
  sourced facts only and applies the carve-out method to subservice organizations. It ends each
  document with an Open questions list. Management approves each document in Documents. The
  checklist attestation cites the document key.

## 0.30.0

- New skill `calethia:review-vendors` runs the annual vendor review. It lists each `vendors/*.py`
  file, asks for the new report of each expired high-criticality vendor, reads complementary user
  entity controls from each SOC 2 report, uploads the reports, updates `attestation` and
  `last_reviewed`, writes and uploads `vendor-review-<date>.md`, and opens one pull request with
  the vendor changes and the `vendor-review-completed` attestation.

## 0.29.0

- New skill `calethia:run-ir-tabletop` facilitates an incident response tabletop. It reads the
  incident response plan, proposes three scenarios that fit the connected stack, runs one as timed
  injects, writes `ir-tabletop-<date>.md`, uploads it, and attests `incident-response-tabletop-completed`.
  It offers each action item as an issue draft and creates none unasked.

## 0.28.0

- The `setup` and `write-policy` skills describe endpoint verification for Google Workspace: the
  optional devices scope, the three setup steps, and the device count on the connect page.

## 0.27.0

- The new `calethia:run-risk-assessment` skill runs the annual risk assessment with you. It reads the
  scope, connections, vendors, and risk assessment policy, proposes a risk register row by row, and
  requires fraud risk (CC3.3) and changes since the last assessment (CC3.4). It writes
  `risk-register-<date>.csv` and `risk-assessment-<date>.md`, uploads both with
  `calethia evidence upload`, and opens the `risk-assessment-completed` attestation with
  `calethia checklist attest`.

## 0.26.0

- `calethia:checklist` adds a readiness review. It reads every item, reports a stale sync first,
  orders the open work in phases, names how to close each item, and lists the decisions to confirm
  with the audit firm. The review writes nothing without your request.

## 0.25.0

- `calethia:checklist` routes the `requirement_tested` and `endpoint_devices_reported` rule kinds.
  An attestation, a document, or a connection alone does not close these items.

## 0.24.0

- The new `calethia:answer-pbc-request` skill drafts answers to an auditor's request list. It reads
  a CSV or XLSX list, maps each row to controls, findings, documents, runs, signed evidence, and
  checklist attestations through the MCP server, and writes `pbc-response-<date>.csv` with one
  answer and its links for each row. A row without a match says "no evidence found" and names the
  closest control. The engineer reviews the file and sends it to the auditor.

## 0.23.0

- `calethia:write-policy` documents `calethia.tailscale`. The reference covers the four facade reads,
  the model fields, the OAuth client scopes, the unavailable reason codes, the collection limits, the
  five default policies, and one example. The example handles an unavailable read, an empty users
  list, and an unknown role or status separately.

## 0.22.0

- `calethia:write-policy` documents `calethia.ramp`. The reference covers the three facade reads,
  the model fields, the unavailable reason codes, the collection limits, the four default policies,
  and one example.
- `calethia:setup` connects Ramp through the dashboard. The user never enters the client secret in
  the chat.

## 0.21.0

- The new `calethia:linear` skill guides the read-only Linear connection, hosted starter runs,
  and fixes for the five Linear policies. Enter the Linear key only in the Calethia dashboard.
- `calethia connections create linear` opens the dashboard connect page and waits for the connection.

## 0.20.0

- `calethia:write-policy` documents `calethia.linear`. The reference covers the four facade reads,
  the model fields, the visible-teams scope, the unavailable reason codes, the read-only API key,
  the collection limits, the five default policies, and one example.

## 0.19.0

- New skill `calethia:terraform-setup` connects AWS, Google Cloud, or Azure with Terraform. Each
  cloud has one Terraform block that Claude adapts to the user's repository and state backend:
  the AWS role `CalethiaComplianceReadOnly`, the Google Cloud custom role and service account,
  or the Entra application, service principal, Reader assignment, and federated credential. The
  blocks grant the same access as the CLI references of `calethia:setup`. No block creates a
  service account key or a client secret. The skill shows the plan and what Calethia can read,
  applies only after the user agrees, connects with `calethia connections create`, and confirms
  the `connected` status. It adds an `import` block for a resource from the CLI path.
- `calethia:setup` step 8.3 offers Terraform for `aws`, `gcp`, and `azure`. When the repository
  holds Terraform, the step offers Terraform first. Otherwise it asks "CLI or Terraform?" once.

## 0.18.4

- `calethia:setup` attaches the AWS managed `SecurityAudit` policy to the AWS role, next to the
  inline `CalethiaComplianceChecks` policy. The Calethia CloudFormation template attaches the
  same two policies. An existing role passes the check when its only attached managed policy
  is `SecurityAudit`. The reference tells the user that `SecurityAudit` can read some
  configuration that may hold sensitive values, such as Lambda environment variables and
  CloudFormation templates. It also says that the inline `lambda:ListFunctions` and
  `lambda:GetFunction` actions return function environment variables.

## 0.18.3

- `calethia:write-policy` explains how to justify a framework tag. The reference shows a
  versioned source, an evidence scope, an `equivalent` example, a `partial` example, and an
  unsupported example. The platform counts a tag without a declared strength as `equivalent`, so
  the `partial` example carries no tag. The reference also checks the sample tags in the skill
  against what each run observes. The published-post example no longer carries a framework tag.
- `calethia:write-framework` adds `partial` and unmapped requirements to the example pack. A
  new subsection explains why a mapping row alone grants no coverage.

## 0.18.2

- `calethia:write-policy` lists the `vertex` AI provider. The provider reads no key. Google
  Application Default Credentials sign each call, `GOOGLE_CLOUD_PROJECT` names the project, and
  `GOOGLE_CLOUD_LOCATION` names the location (default `global`). The extra is
  `calethia[ai-vertex]`.

## 0.18.1

- `calethia:export-controls` runs each `calethia` command as its own Bash call, so a
  `Bash(calethia:*)` permission rule covers every command. Without an organization URL from the
  user or the stored login, the export omits `--api-url`, and the CLI resolves the target from
  `CALETHIA_API_URL`. The skill never writes the CSV from MCP data. When the CLI cannot run,
  Claude gives the user the command.

## 0.18.0

- `calethia:checklist` walks a framework checklist with the user. Claude reads the checklist
  through the MCP server or `calethia checklist show`, names the next open item, and routes a
  requirement item to `calethia:write-policy`. Claude attests an attestable item with
  `calethia checklist attest` only when the user asks, runs `calethia checklist lint`, and asks
  before the commit. An item that declares aspects needs an approved document as evidence and a
  pull request that a second person merges.

## 0.17.0

- `calethia:export-controls` exports a framework's controls and their Calethia status to a local
  CSV. Claude reports the file path and data row count. Claude asks before replacing a file.

## 0.16.0

- New skills `calethia:install-aws-on-prem` and `calethia:uninstall-aws-on-prem` (CAL-3369)
  guide the one-click AWS install and uninstall of the Calethia runner stack. The install skill
  walks the Launch Stack link, the stack parameters, the setup task result, and the first
  administrator sign-in. The uninstall skill walks the evidence export, the signed uninstall
  from the Calethia operator, the stack update with `SetupAction=uninstall`, the offboarding
  wait, the stack delete, and a read-only sweep for kept resources. The uninstall skill also
  recovers a stack in `DELETE_FAILED` through the ECS console.
- The shared file `skills/aws-on-prem-reference.md` holds the stack parameters, Amazon Bedrock,
  the Bedrock and setup failure codes, the resources that an uninstall keeps, the sweep
  commands, and the known issues. Claude shows each deletion first, names the resource, states
  that the deletion is permanent, and runs it only after the user agrees.

## 0.15.0

- `calethia:setup` has one provider reference for each of AWS, Google Cloud, Azure, Entra ID,
  Okta, and Google Workspace (CAL-3092). Step 8.3 links each reference. A reference lists the
  read-only permissions of the connector, the provider-side steps, the `aws`, `gcloud`, or `az`
  commands, and the `calethia connections step` and `create` commands. Claude proposes each
  cloud CLI command and runs it only after the user agrees. A key file or a secret file goes to
  the CLI through `--field-file`. The GCP, Azure, Entra ID, and Google Workspace references ask
  for a path outside any Git repository and tell the user to delete the file after the connect.
  The AWS and GCP references check an existing role or service account before reuse.
- `calethia:setup` uses `connections create` for GitHub and GitLab monitoring. The user
  enters a provider token on the dashboard connect page. The skill uses `repo connect`
  for policy repositories (CAL-3250).

## 0.14.0

- `calethia:setup` connects GitHub and GitLab policy repositories with a daily sync schedule
  (CAL-3238).
- The minimum CLI version is 0.13.0.

## 0.13.0

- `calethia:setup` reads the starter options with the `list_starter_options` MCP tool
  (CAL-3211). When the MCP server uses the organization from the sign-in step, step 7.2 calls
  the tool. Otherwise the skill runs `calethia init --starter --list`. The skill offers only
  the certifications and providers that the install reports, and keeps no list of its own.
- The minimum CLI version is 0.12.0.

## 0.12.0

- `calethia:setup` connects integrations and ends with a setup summary (CAL-3091). After the
  repository step, the skill reads `calethia connections providers --json` and
  `calethia connections list --json`. The skill proposes the providers of the saved starter
  profile first, skips each provider that is already connected, and lets the user pick. For
  the connect kind `fields`, the skill runs the `calethia connections step` commands, shows
  each `show` output, and gives the `calethia connections create` command. The user enters
  each secret field at the hidden prompt in their own terminal, or names an environment
  variable or a file path. For the kinds `authorize_url` and `dashboard`, the skill runs
  `calethia connections create`, tells the user what to approve in the browser, and waits.
  The skill reports a refused connect with the CLI text, and offers a retry or the next
  provider. After each provider the skill reads the setup status. At `complete` the skill
  prints the repository, the policy count, and the connected providers. The skill suggests a
  first run with the `start_run` tool or the dashboard, and starts no run. When the user picks
  no provider, setup stays open at the integration item.
- The minimum CLI version is 0.11.0.

## 0.11.0

- `calethia:setup` creates and connects the policy repository (CAL-3081). The skill reads the
  setup status and skips the step when a repository is connected. The skill asks the
  certifications and stack providers from `calethia init --starter --list`, and asks GitHub or
  GitLab. The skill runs `git init` and `calethia init --starter`, and runs `calethia lint` on
  the starter policies. With a signed-in `gh` or `glab`, the skill proposes the command that
  creates a private remote. Otherwise the user creates an empty repository and gives its URL.
  The skill commits and pushes, reads `calethia repo providers --json`, and offers the managed
  mode when the install offers one, else the token mode. In the token mode the user types the
  token at the hidden prompt of `calethia repo connect` in their own terminal. The skill never
  asks for the token in the chat. The skill waits with `calethia repo status --wait` and routes
  rejected files to `calethia:fix-policy`. The integration step is not available in this
  plugin version.
- The minimum CLI version is 0.10.0. When an MCP tool call fails with `CONNECTION_CLOSED`, the
  skill checks the CLI version and proposes the upgrade, because a PyPI release can arrive
  later than the plugin update (CAL-3075).

## 0.10.0

- The new `calethia:setup` skill installs the CLI and signs the user in (CAL-3074). The skill
  starts on "Set up Calethia for <organization URL>" or on a request to continue setup. The skill
  checks `calethia --version` against the minimum 0.9.0 and proposes one install command for
  `uv tool`, `pipx`, or `pip` with the `mcp` extra. The skill runs `calethia login` and confirms
  the login with `calethia whoami --api-url <organization URL> --json`. The skill reads the
  setup status through the MCP server and names the next open item. After a timeout or a
  `localhost` connection error, the user runs `calethia login` in a terminal and pastes the
  login code there. The skill never
  asks for a credential or the login code in the chat. Repository and integration steps are not
  available in this plugin version.

## 0.9.0

- The plugin installs from the public marketplace repository `calethia/claude-plugin` (CAL-3072).
  Run `/plugin marketplace add calethia/claude-plugin`, then `/plugin install calethia@calethia`.
  The docs archive download and its login step are removed. `/plugin marketplace update calethia`
  gets the latest version.

## 0.8.0

- `calethia:write-policy` documents the Slack workspace model (CAL-2973). `workspaces()` returns every
  workspace of a connection, `enterprise_id()` names the Enterprise Grid organization, and the
  one-workspace reads raise `multiple_workspaces` on an Enterprise org install.
- `calethia:write-policy` documents the `calethia.auth0` facade, public models, resource types,
  read-only connection scopes, and unavailable states. The reference explains the excluded tenant-member
  and end-user populations, lists the six defaults, and shows a public-API idle-session policy.
- `calethia:write-policy` documents the `calethia.digitalocean` facade, its eleven reads, public models
  and fields, resource types, token scopes, and unavailable reasons. The reference lists the five
  defaults and shows a tag-scoped Kubernetes policy. It states the data limits: no team members,
  no Spaces, no database encryption field, and no credential material.

- The plugin registers the Calethia MCP server (CAL-799). The manifest starts
  `calethia mcp serve` and passes `CALETHIA_API_KEY` and `CALETHIA_API_URL` from the
  environment that starts Claude Code. The README explains the `calethia[mcp]` install, the
  key scopes, and the `/mcp` check. A shell that already exports both variables, for example
  for `calethia tickets`, connects the server after the upgrade. Each tool that the key's
  scopes admit then becomes available, including the write tools of a key with a write scope.
- `calethia:evaluate-results` reads live findings with the `list_findings` and `get_finding`
  tools, and evidence with the `list_evidence` and `get_evidence` tools, when the server is
  connected. Without the server, or when a tool is absent or fails, the skill uses
  `calethia run` output and names the missing scope.
- `calethia:write-policy` suggests framework mappings from the `list_frameworks`,
  `list_controls`, and `get_control` tools. The new `mcp.md` companion file closes a narrative
  control with the `link_document` or `generate_document` tool, and describes the read-only
  state of a key without `documents:write`. The reference no longer calls documents
  platform-only.
- `calethia:write-framework` checks slugs and suggests CCF mappings with the same tools, and
  links a document to a custom framework.

## 0.7.0

- The `calethia.ai` guidance documents the per-policy run caps (CAL-784): `max_calls` on
  `AiRequirement`, the token and per-call timeout caps, `AiCapExceededError`, the
  `cap_exceeded` failure reason, and the `estimated` and `cap_exceeded` fields of `ai_usage`.
- `calethia:write-policy` teaches AI questions with `calethia.ai` in the new `ai.md` companion
  file: the `@policy(ai=AiRequirement(...))` declaration, `ai.ask` and `ai.interpret` with a frozen
  observation schema, the reserved `confidence` and `cited_region` fields, the `min_confidence`
  review gate, the `ai:` config section and provider keys, and a unit test with a fake client.
  A worked example reads a settings toggle from a screenshot, and the Python code decides the
  verdict. The reference gains a `calethia.ai` section, the `ai=` decorator parameter, and the
  `needs_review` finding helpers. An SDK test lints and runs the example and its unit test.
- `calethia:fix-policy` triages AI results: a `needs_review` finding below the confidence
  threshold, the fixed reasons of an `AI interpretation failed` error, `AiNotConfiguredError`,
  a missing provider key, and `ObservationSchemaError`. The skill never lowers `min_confidence`
  to clear NEEDS_REVIEW. The run status list now names TIMEOUT and NEEDS_REVIEW and exit code `3`.
- `calethia:evaluate-results` explains AI `needs_review` findings, the `ai_interpreted` record
  on a finding, and the AI usage section and JSON `ai_usage` field of `calethia run`.
- `calethia:write-policy` documents the `calethia.datadog` facade: its reads, models, resource types,
  the scoped application key, the site binding, the join-only email field, and the fail-closed reason codes.
  The reference lists the five Datadog default policies and states that the SAML policy depends on the
  org settings read path. An SDK test executes the SAML user-creation example and checks each documented name.

- `calethia:evaluate-results` documents the NEEDS_REVIEW status (CAL-701). The skill keeps these
  findings out of the pass and fail groups, reports each finding's `reason`, and lists exit code `3`.
  The `calethia:write-policy` reference lists NEEDS_REVIEW and TIMEOUT as overall statuses.

- `calethia:write-policy` documents the `calethia.zendesk` facade: its reads, models, resource types,
  OAuth scopes, the administrator authorizer, the Enterprise plan gate, and the fail-closed reason codes.
  The reference lists the six Zendesk default policies and states that remediation ticketing is outside
  the provider. An SDK test executes the password lockout example and checks each documented name.

- `calethia:write-policy` documents `calethia.zoom` operations, models, connection requirements,
  unavailable data, and shipped examples. An SDK drift test executes the guarded two-factor example.

- `calethia:write-policy` documents the Azure context, service modules, typed models,
  and precomputed properties. The reference includes the shipped HTTPS policy with SOC 2
  and ISO 27001 mappings. Connection guidance covers Reader access, management-plane scope,
  service principal secrets, and workload federation. SDK tests guard every documented Azure symbol.

- `calethia:write-policy` documents the `calethia.jamf` facade: `list_computers`, the
  `Computer` fields, `ResourceTypes.Jamf.COMPUTER`, and the rule that unknown data never
  passes. A worked example fails a computer with an unknown screen lock idle time. The
  reference lists the four Jamf Pro default policies with their parameters and defaults.
  `calethia:fix-policy` and `calethia:evaluate-results` explain Jamf Pro unknown data. An
  SDK test executes the example and checks each documented name against the SDK.
- `calethia:write-policy` documents Intune read operations, models, permissions, and
  default policy mappings. The worked encryption example rejects stale device posture
  and unavailable collections. An SDK test executes the documented example.
- `calethia:write-policy` documents the `calethia.jira` facade: its read operations,
  models, account permissions, and the `not_evaluated` rule for an unreadable domain.
  The skill states that an evidence-only Jira connection uses a read-only credential,
  and that ticket delivery on the same connection needs write access. The reference
  lists the five Jira default policies and the two change-link policies with their
  framework tags. A worked example links merged GitHub pull requests to Jira issues. An
  SDK test executes the example and compares the tables with the SDK.
- `calethia:write-policy` documents the `calethia.deel` facade: its imports, the `Person`
  fields, the read-only token scopes, the data limits, and the errors for an unavailable
  roster. The reference lists the three Deel lifecycle policies with their framework tags
  and shows the complete onboarding policy. An SDK test executes the example and compares
  the tables with the SDK.
- `calethia:write-policy` documents the `calethia.gusto` facade: its imports, the `Employee`
  fields, the read-only OAuth scopes, the data limits, and the errors for an unavailable
  roster. The reference lists the three Gusto lifecycle policies with their framework tags
  and shows the complete onboarding policy. An SDK test executes the example and compares
  the tables with the SDK.
- `calethia:write-policy` documents the `calethia.entra` facade: the module table for
  users, groups, roles, Conditional Access, and applications, the Entra ID P1 and P2
  license gate of each dataset, and the `DatasetUnavailableError` fields. A worked
  example records an unavailable dataset as ERROR and never as a pass. The reference
  lists the eleven Entra ID default policies with their framework tags.
  `calethia:fix-policy` and `calethia:evaluate-results` explain an Entra ID error that
  names a license or a permission. An SDK test executes the example and checks each
  documented name against the SDK.

## 0.6.0

- `calethia:write-policy` documents the `calethia.slack` facade: its read operations,
  model fields, `DatasetUnavailableError` handling, and the plan-tier rule that
  unavailable data never passes. The reference lists the five Slack default policies
  with their ids, framework tags, and the token or plan that each one needs.
- Records the `calethia:write-policy` PagerDuty guidance that landed after 0.5.0: the
  `calethia.pagerduty` facade, its context values, and the eight PagerDuty default
  policies.
- `calethia:evaluate-results` and `calethia:fix-policy` explain how to read a Slack
  evaluation error that cites a reason code.

## 0.5.0

- `calethia:write-policy` now uses registered provider facades and top-level finding
  helpers as the default authoring path. The skill labels one-argument context policies
  as a compatibility path for services without a registered facade.
- Facade-first policies require `calethia>=0.7.0`.

## 0.4.0

- `calethia:write-framework` scaffolds, imports, and lints a customer-authored
  compliance framework pack: declare your requirement list and its CCF crosswalk as typed
  Python, then commit it. Mutation is a commit, not an API call.

## 0.3.0

- `calethia:evaluate-results` no longer treats every uncovered control as a missing
  policy: narrative controls are closed by a written policy document, not a
  `calethia new` scaffold, and `calethia coverage` cannot see document coverage because
  it is static analysis of local `frameworks=[...]` declarations.
- `calethia:write-policy` documents the `calethia.documents` narrative policy document
  templates as template-authoring types, distinct from the policy-authoring path.

## 0.2.0

- `calethia:write-policy` now documents the `CCF()` common-control tag: one tag counts
  toward every framework its crosswalk entry satisfies.

## 0.1.0

Initial release.

- `calethia:write-policy` — scaffold and author compliance policies with `calethia new`
  and the `@policy` SDK (providers, framework mappings, parameters, testing).
- `calethia:fix-policy` — resolve `calethia lint` findings (CAL001–CAL011) and
  `calethia run` FAIL/ERROR results without weakening checks.
- `calethia:evaluate-results` — interpret `calethia run` and `calethia coverage` output
  into prioritized, plain-language summaries.
