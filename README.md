# Calethia Claude Code Plugin

Official Claude Code skills for working with [Calethia](https://calethia.ai) compliance
policies — grounded in the real `calethia` SDK and CLI, not generic guidance.

## Skills

| Skill | Use it to |
|-------|-----------|
| `calethia:setup` | Install the `calethia` CLI, sign in to your organization, create and connect your policy repository, and connect your integrations: say "Set up Calethia for <organization URL>" |
| `calethia:terraform-setup` | Connect AWS, Google Cloud, or Azure with Terraform in your own repository and state backend, then confirm the connection |
| `calethia:write-policy` | Scaffold and author a new `@policy` from a compliance requirement, including a policy that asks a model to read a screenshot or document fact with `calethia.ai` |
| `calethia:fix-policy` | Resolve `calethia lint` errors (CAL001–CAL054), `calethia run` failures, and AI review or error findings |
| `calethia:evaluate-results` | Interpret `calethia run` / `calethia coverage` output, prioritize fixes, and tell a technical coverage gap apart from a narrative one a written policy document closes |
| `calethia:linear` | Connect Linear with a read-only key, run hosted starter policies, and fix findings |
| `calethia:export-controls` | Export every control and its Calethia status for a framework to a local CSV |
| `calethia:write-framework` | Scaffold and lint a customer-authored compliance framework pack |
| `calethia:write-extension` | Add a compliance process that Calethia does not have: record types, a policy, a checklist item, tests, and drafts from live systems |
| `calethia:checklist` | Ask what is next on a framework checklist, attest an item with `calethia checklist attest`, lint the checklist files, and get an ordered audit readiness plan |
| `calethia:answer-pbc-request` | Draft an answer with links for each row of an auditor's request list (CSV or XLSX) from Calethia controls, findings, documents, runs, evidence, and checklist attestations, and write `pbc-response-<date>.csv` |
| `calethia:run-risk-assessment` | Run the annual risk assessment: propose a risk register row by row, write `risk-register-<date>.csv` and `risk-assessment-<date>.md`, upload both as evidence, and attest `risk-assessment-completed` |
| `calethia:run-ir-tabletop` | Run an incident response tabletop as timed injects, write `ir-tabletop-<date>.md`, upload it, and attest `incident-response-tabletop-completed` |
| `calethia:review-vendors` | Run the annual vendor review: list each vendor file, collect new reports for expired high-criticality vendors, upload them, update `report_url`, `attestation`, and `last_reviewed`, write `vendor-review-<date>.md`, and attest `vendor-review-completed` |
| `calethia:write-system-description` | Draft the SOC 2 system description and management assertion from your repository and Calethia. |
| `calethia:install-aws-on-prem` | Install Calethia in your own AWS account with the one-click runner stack, and understand each stack parameter, such as the Amazon Bedrock settings |
| `calethia:uninstall-aws-on-prem` | Uninstall Calethia from your AWS account, delete the runner stack, and find the secrets, keys, buckets, and log groups that the uninstall keeps |

## Install

Run these two commands in Claude Code:

```
/plugin marketplace add calethia/claude-plugin
/plugin install calethia@calethia
```

Requires a Claude Code version with plugin support (if `/plugin` is missing, update Claude
Code). The skills use the `calethia` CLI. To install the CLI and sign in, ask Claude to
"Set up Calethia for <organization URL>". The `calethia:setup` skill proposes the install
command, and you approve the sign-in in the browser. The skill asks which certifications and
providers to cover, and offers only the options that your organization reports. The skill then
writes starter policies, pushes them to a new private GitHub or GitLab repository, and connects the repository. Last,
the skill connects the integrations that you pick and prints a setup summary. You enter each
integration secret at a hidden prompt in your own terminal, or name an environment variable
or a file path. The skill never asks for a key, a Git token, an integration secret, or a login
code in the chat.

## Connect the MCP server

The plugin registers the Calethia MCP server under the name `calethia`. Claude Code starts the
server with `calethia mcp serve` and passes `CALETHIA_API_KEY` and `CALETHIA_API_URL` from the
environment that starts Claude Code. With the server connected, the skills read live findings,
evidence, frameworks, controls, and documents from your organization. Without the server, the
results skill uses local `calethia run` and `calethia coverage` output.
With a CLI credential, the export skill can find framework IDs and write the CSV without the server.

1. Install an SDK release that includes the `mcp` extra (a release after 0.7.0) in the Python
   environment on your `PATH`:

   ```bash
   pip install 'calethia[mcp]'
   ```

2. Create an API key on your organization URL under **Settings**, then **API Keys**. Select
   the read scopes that the skills use: `runs:read`, `evidence:read`, `frameworks:read`,
   `documents:read`, and `checklists:read`. Add `documents:write` only if you want Claude to link or generate policy
   documents. See <https://docs.calethia.ai/sdk/mcp-server#tools-by-scope>.

3. Export the two variables in the shell that starts Claude Code:

   ```bash
   export CALETHIA_API_URL=https://acme.app.calethia.ai   # your organization URL
   export CALETHIA_API_KEY=<your-api-key>
   claude
   ```

4. Run `/mcp` in Claude Code and confirm that the plugin's `calethia` server is connected.

The plugin configuration holds no key. Keep the key in your shell environment or a secret
manager, and do not commit it. If you already added a `calethia` server by hand from the MCP
server page, remove that entry with `claude mcp remove calethia`, so that Claude Code starts one
server. When the variables are not set, the server uses the login that `calethia login` stored.
Without a login, the server starts with the `whoami` tool only, and that tool returns the sign-in
instruction. After you sign in, the next tool call connects the server without a restart.

## Updating

`.claude-plugin/plugin.json` holds the version, and `CHANGELOG.md` records each change. To get
the latest version, run `/plugin marketplace update calethia` in Claude Code.

## License

Source-available under the [Functional Source License 1.1 with an Apache 2.0 Future
License](LICENSE.md) (FSL-1.1-ALv2). Copyright 2026 Calethia. You may use, modify, and
redistribute it for any purpose except a Competing Use, and each version converts to
Apache-2.0 two years after release. Provided **as is**, without warranties and with
limited liability — see the Disclaimer section of [LICENSE.md](LICENSE.md).
