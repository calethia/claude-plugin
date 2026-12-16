# Google Cloud

This page connects the provider `gcp` with Terraform. Calethia reads one Google Cloud project
through a service account key. The service account gets one custom role with configuration and
metadata reads only. The predefined role `roles/viewer` also grants data reads, such as
`storage.objects.get`, so do not grant it.

## Rules for this provider

- Propose each `gcloud`, `terraform`, and `calethia` command to the user. Run a command only
  after the user agrees. `gcloud iam service-accounts keys create` changes the user's project.
  The `gcloud iam roles describe` and `gcloud projects get-iam-policy` commands only read.
- The service account key file holds a private key. Never read the key file, never print it,
  and never pass its text to a command. The `calethia` CLI reads the file through
  `--field-file`.
- Terraform creates no key. Do not add a `google_service_account_key` resource: its private key
  would enter the Terraform state.
- Use only the commands and the flags that this page and [SKILL.md](SKILL.md) name.

Ask the user for the project ID. A project ID is not a secret. Before the plan, run
`gcloud config get-value account` and confirm the Google account with the user.

## 1. Write the block

Put the project ID in place of `<project ID>`. Keep the role ID, the account ID, and each
permission word for word.

```hcl
locals {
  calethia_project_id = "<project ID>"
}

resource "google_project_iam_custom_role" "calethia" {
  project = local.calethia_project_id
  role_id = "calethiaComplianceReader"
  title   = "Calethia Compliance Reader"
  stage   = "GA"
  permissions = [
    "iam.roles.get",
    "iam.serviceAccounts.list",
    "iam.serviceAccounts.get",
    "iam.serviceAccountKeys.list",
    "resourcemanager.projects.get",
    "resourcemanager.projects.getIamPolicy",
    "storage.buckets.list",
    "storage.buckets.get",
    "storage.buckets.getIamPolicy",
    "compute.instances.list",
    "compute.disks.list",
    "compute.firewalls.list",
    "compute.networks.list",
    "compute.subnetworks.list",
    "compute.regions.list",
    "compute.zones.list",
    "compute.projects.get",
    "dns.policies.list",
    "cloudsql.instances.list",
    "cloudsql.instances.get",
    "logging.sinks.list",
    "logging.logMetrics.list",
    "logging.buckets.list",
    "monitoring.alertPolicies.list",
    "monitoring.notificationChannels.list",
    "cloudkms.keyRings.list",
    "cloudkms.cryptoKeys.list",
    "cloudkms.cryptoKeys.get",
    "cloudkms.locations.list",
    "cloudkms.keyRings.getIamPolicy",
    "cloudkms.cryptoKeys.getIamPolicy",
    "cloudkms.cryptoKeyVersions.list",
    "container.clusters.list",
    "container.clusters.get",
    "cloudfunctions.functions.list",
    "cloudfunctions.functions.get",
  ]
}

resource "google_service_account" "calethia" {
  project      = local.calethia_project_id
  account_id   = "calethia-compliance-reader"
  display_name = "Calethia Compliance Reader"
}

resource "google_project_iam_member" "calethia" {
  project = local.calethia_project_id
  role    = google_project_iam_custom_role.calethia.id
  member  = google_service_account.calethia.member
}
```

The `google_project_iam_member` resource adds one binding. It does not change the other bindings
of the project. Grant no other role to the service account.

When the root module has no Google provider, add a `terraform` block that requires
`hashicorp/google` version 5.0 or later, and a `provider "google"` block.

## 2. What Calethia can read

The custom role holds configuration and metadata reads only: IAM roles and service accounts,
the project and its IAM policy, buckets and their IAM policies, Compute Engine resources, DNS
policies, Cloud SQL instances, logging sinks and metrics, monitoring alert policies and
notification channels, Cloud KMS key rings and keys and their IAM policies, GKE clusters, and
Cloud Functions. The role grants no object read, such as `storage.objects.get`, and no decrypt.
`iam.serviceAccountKeys.list` lists the key IDs of each service account, not the private keys.
Tell the user about these reads.

Then plan, review, and apply as step 3 of [SKILL.md](SKILL.md) states.

## 3. Existing resources

The user can hold the role `calethiaComplianceReader` or the service account
`calethia-compliance-reader` from the CLI path. The apply then fails with `alreadyExists` or
`Error 409`. Check the existing resources before Terraform manages them.

For the role, propose this command, which only reads the role:

```bash
gcloud iam roles describe calethiaComplianceReader --project=<project ID> --format="value(includedPermissions)"
```

Use the existing role only when it holds the same permissions as the block and no other
permission, and the user agrees. Otherwise, stop this provider and tell the user that the role
`calethiaComplianceReader` holds other permissions.

For the service account, propose this command, which only reads the project policy:

```bash
gcloud projects get-iam-policy <project ID> --flatten="bindings[].members" --filter="bindings.members:serviceAccount:calethia-compliance-reader@<project ID>.iam.gserviceaccount.com" --format="value(bindings.role)"
```

Use the existing service account only when the output is empty or holds only
`projects/<project ID>/roles/calethiaComplianceReader`, and the user agrees. Otherwise, stop this
provider and tell the user that the service account holds other roles. The command shows no role
that a folder or the organization grants. Ask the user to confirm that the service account has no
such role, and no grant on single resources, such as a bucket or another service account.

When the check passes, add the `import` block of each existing resource, then plan again:

```hcl
import {
  to = google_project_iam_custom_role.calethia
  id = "projects/<project ID>/roles/calethiaComplianceReader"
}

import {
  to = google_service_account.calethia
  id = "projects/<project ID>/serviceAccounts/calethia-compliance-reader@<project ID>.iam.gserviceaccount.com"
}
```

## 4. Write the key to a file

After the apply, ask the user for a path for the key file outside any Git repository, for
example `~/calethia-gcp-key.json`. A path is not a secret. Then propose this command:

```bash
gcloud iam service-accounts keys create <key file path> --iam-account=calethia-compliance-reader@<project ID>.iam.gserviceaccount.com
```

The command writes the key to the file and prints the key ID. If an organization policy refuses
the key, show the error line to the user and stop this provider. Keep the Terraform resources.
The user can then connect the project from the dashboard after an administrator allows the key.

## 5. Connect

Propose this command:

```bash
calethia connections create gcp --field project_id=<project ID> --field-file service_account_info=<key file path> --api-url <organization URL>
```

The CLI reads the key file and sends its text. Calethia checks the key before it saves the
connection. Then confirm the connection as step 5 of [SKILL.md](SKILL.md) states.

## 6. Delete the key file

After the create command ends, tell the user to delete the key file. Calethia keeps its own
encrypted copy of the key. Propose this command:

```bash
rm <key file path>
```

Delete the file also when the connect failed. A retry creates a new key in step 4. The unused
key stays on the service account until the user deletes it on the **Keys** tab of the service
account in the Google Cloud console.
