# Azure

This page connects the provider `azure` with Terraform. Calethia reads Azure subscriptions
through an Entra application and its service principal with the built-in **Reader** role.
Calethia reads configuration and metadata only.

When the catalog entry of `azure` has the `connect` value `dashboard`, this install connects
Azure from the dashboard only. Do steps 1 to 3 of this page, then tell the user to connect Azure
from the integrations page of the dashboard. Run `calethia connections providers --json --api-url <organization URL>`
to read the catalog.

## Rules for this provider

- Propose each `az`, `terraform`, and `calethia` command to the user. Run a command only after
  the user agrees. The `az ad app federated-credential`, `az ad app credential reset`, and
  `az tag` commands change the user's tenant or subscriptions. The `az ad app list`,
  `az ad sp show`, `az role assignment list`, and `az ad app federated-credential list` commands
  only read.
- A client secret is a secret. Never read the secret file, never print it, and never pass its
  text to a command. The `calethia` CLI reads the file through `--field-file`.
- Terraform creates no client secret. Do not add an `azuread_application_password` resource:
  its secret value would enter the Terraform state.
- Use only the commands and the flags that this page and [SKILL.md](SKILL.md) name.

Ask the user for the tenant ID and for the subscriptions to check. A tenant ID and a subscription
ID are not secrets. Propose `az login --tenant <tenant ID>` before the plan. The provider blocks
of the root module can use another tenant than the `az` CLI. The plan shows the output
`calethia_tenant_id`, the tenant that the `azuread` provider block uses. Confirm that tenant ID
with the user before the apply.

## 1. Write the block

Put the subscription IDs in place of `<subscription ID>`. Keep the display name, the sign-in
audience, and the role word for word.

```hcl
locals {
  calethia_subscription_ids = ["<subscription ID>"]
}

resource "azuread_application" "calethia" {
  display_name     = "calethia-compliance-reader"
  sign_in_audience = "AzureADMyOrg"
}

resource "azuread_service_principal" "calethia" {
  client_id = azuread_application.calethia.client_id
}

resource "azurerm_role_assignment" "calethia_reader" {
  for_each             = toset(local.calethia_subscription_ids)
  scope                = "/subscriptions/${each.value}"
  role_definition_name = "Reader"
  principal_id         = azuread_service_principal.calethia.object_id
  principal_type       = "ServicePrincipal"
}

data "azuread_client_config" "calethia" {}

output "calethia_tenant_id" {
  value = data.azuread_client_config.calethia.tenant_id
}

output "calethia_client_id" {
  value = azuread_application.calethia.client_id
}
```

For a management group, use the scope
`/providers/Microsoft.Management/managementGroups/<management group ID>` instead. A role
assignment can take some minutes to take effect.

When the root module has no Azure providers, add a `terraform` block that requires
`hashicorp/azuread` version 3.0 or later and `hashicorp/azurerm` version 4.0 or later. Add a
`provider "azuread"` block with the tenant ID, and a `provider "azurerm"` block with
`features {}`, one subscription ID, and `resource_provider_registrations = "none"`. Without
that setting, the `azurerm` provider registers resource providers in the subscription outside
the plan.

## 2. What Calethia can read

The Reader role covers each read that the Azure connector and the Azure policies of Calethia
need:

- `Microsoft.Resources/subscriptions/read`
- `Microsoft.Storage/storageAccounts/read`
- `Microsoft.Network/networkSecurityGroups/read`
- `Microsoft.KeyVault/vaults/read`
- `Microsoft.Authorization/roleAssignments/read`
- `Microsoft.Authorization/roleDefinitions/read`
- `Microsoft.Insights/diagnosticSettings/read`
- `Microsoft.Management/managementGroups/read`

Reader reads configuration and metadata. Reader reads no storage data, key vault secret, or
key. Tell the user about these reads. Assign no role that writes.

Then plan, review, and apply as step 3 of [SKILL.md](SKILL.md) states. The output
`calethia_client_id` is the client ID. A client ID is not a secret.

## 3. Existing resources

Entra ID accepts a second application with the same display name, so the apply does not fail
when the user holds the application from the CLI path. Before the first plan, propose this
command, which only reads:

```bash
az ad app list --display-name calethia-compliance-reader --query "[].{appId:appId,id:id}" --output json
```

When the list is empty, continue. When the list has one entry, ask the user to use that
application. Read the client ID from `appId` and the object ID from `id`. Then propose this
command, which only reads the service principal:

```bash
az ad sp show --id <client ID> --query id --output tsv
```

Then propose this command, which only reads the roles of the service principal. Run it once for
each subscription of the block:

```bash
az role assignment list --assignee <service principal object ID> --all --subscription <subscription ID> --query "[].{id:id,role:roleDefinitionName,scope:scope}" --output json
```

When an entry has a role other than `Reader`, or a scope other than `/subscriptions/<subscription ID>`,
stop this provider. Tell the user that the application `calethia-compliance-reader` holds other
access. The command shows no role that a management group grants. Ask the user to confirm that
the service principal has no such role.

Add these `import` blocks, with the object IDs from the two commands, and plan again. Add one
`azurerm_role_assignment` block for each subscription whose list has the `Reader` entry, with the
`id` of that entry:

```hcl
import {
  to = azuread_application.calethia
  id = "/applications/<application object ID>"
}

import {
  to = azuread_service_principal.calethia
  id = "/servicePrincipals/<service principal object ID>"
}

import {
  to = azurerm_role_assignment.calethia_reader["<subscription ID>"]
  id = "<role assignment ID>"
}
```

When the plan changes the existing application, such as its sign-in audience, or the user
reports other roles or permissions on it, stop this provider. Tell the user that the application
`calethia-compliance-reader` holds other access. When the list has more than one entry, stop this
provider and ask the user to remove the extra applications first.

## 4. Choose the authentication method

The catalog field `auth_method` takes `federated` or `client_secret`. Federation uses no secret,
so offer it first.

### Federated

Run the discover step:

```bash
calethia connections step azure discover --field auth_method=federated --field tenant_id=<tenant ID> --field client_id=<client ID> --api-url <organization URL>
```

When `phase` is `ownership_required`, the step shows `federation_issuer`,
`federation_subject`, `federation_audience`, `ownership_tag_name`, and `ownership_tag_value`.
The step saves `challenge_token` as a carry output. Show each value to the user.

When step 3 found an existing application, propose this command, which only reads its federated
credentials:

```bash
az ad app federated-credential list --id <client ID> --query "[?name=='calethia'].id" --output tsv
```

Add this block. Put each step output, word for word, in place of its name:

```hcl
resource "azuread_application_federated_identity_credential" "calethia" {
  application_id = azuread_application.calethia.id
  display_name   = "calethia"
  issuer         = "<federation_issuer>"
  subject        = "<federation_subject>"
  audiences      = ["<federation_audience>"]
}
```

When the command printed a credential ID, also add this `import` block:

```hcl
import {
  to = azuread_application_federated_identity_credential.calethia
  id = "<application object ID>/federatedIdentityCredential/<credential ID>"
}
```

Plan, review, and apply again. The plan must only add or import the federated credential, or
update the issuer, the subject, or the audience of the imported credential. Then ask the
user for one subscription that the service principal can read. The ownership tag is a one-time
proof, so Terraform does not manage it. Propose:

```bash
az tag update --resource-id /subscriptions/<ownership subscription ID> --operation Merge --tags <ownership_tag_name>=<ownership_tag_value>
```

Then run the discover step again with that subscription. The CLI sends the saved
`challenge_token`:

```bash
calethia connections step azure discover --field auth_method=federated --field tenant_id=<tenant ID> --field client_id=<client ID> --field ownership_subscription_id=<ownership subscription ID> --api-url <organization URL>
```

### Client secret

Ask the user for a path for the secret file outside any Git repository, for example
`~/calethia-azure-secret.txt`. A path is not a secret. Then propose this command. The command
writes the secret value to a file that only the user can read. The secret value never appears in
the output:

```bash
(umask 077 && az ad app credential reset --id <client ID> --append --display-name calethia --years 1 --query password --output tsv > <secret file path>)
```

Then run the discover step:

```bash
calethia connections step azure discover --field auth_method=client_secret --field tenant_id=<tenant ID> --field client_id=<client ID> --field-file client_secret=<secret file path> --api-url <organization URL>
```

## 5. Pick the subscriptions

When `phase` is `discovered`, the step shows `subscriptions`: a JSON list. Each entry has
`subscription_id`, `display_name`, `state`, and `selectable`. Show the entries to the user. The
user picks one or more entries whose `selectable` is `true`. When the list is empty, the Reader
assignment did not take effect yet. Wait some minutes and run the discover step again.

## 6. Connect

Put the picked subscription IDs, separated by commas, in `subscription_ids`. For federation,
propose:

```bash
calethia connections create azure --field auth_method=federated --field tenant_id=<tenant ID> --field client_id=<client ID> --field ownership_subscription_id=<ownership subscription ID> --field subscription_ids=<subscription IDs> --api-url <organization URL>
```

For a client secret, propose:

```bash
calethia connections create azure --field auth_method=client_secret --field tenant_id=<tenant ID> --field client_id=<client ID> --field-file client_secret=<secret file path> --field subscription_ids=<subscription IDs> --api-url <organization URL>
```

Calethia repeats the check and the discovery before it saves the connection. Then confirm the
connection as step 5 of [SKILL.md](SKILL.md) states.

## 7. Delete the secret file

After the create command ends, tell the user to delete the secret file. Calethia keeps its own
encrypted copy. Propose this command:

```bash
rm <secret file path>
```

Delete the file also when the discover step or the connect failed. A retry creates a new secret
in step 4. The unused secret stays on the app until the user deletes it on the **Certificates &
secrets** page of the app registration.
