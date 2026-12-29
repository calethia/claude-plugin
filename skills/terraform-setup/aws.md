# AWS

This page connects the provider `aws` with Terraform. Calethia reads the AWS account through a
cross-account IAM role. The role trusts the Calethia hub role, and the `sts:ExternalId`
condition names the external ID of the organization. No access key leaves the AWS account.

## Rules for this provider

- Propose each `aws`, `terraform`, and `calethia` command to the user. Run a command only after
  the user agrees. The `aws` commands of this page only read.
- Before the plan, ask the user which AWS account to connect. The provider block of the root
  module can use another account than the `aws` CLI, for example through `assume_role` or
  `profile`. The plan shows the output `calethia_account_id`, the account that the provider
  block uses. Confirm that account ID with the user before the apply.
- Use only the commands and the flags that this page and [SKILL.md](SKILL.md) name.

## 1. Read the trust values

Run:

```bash
calethia connections step aws trust --api-url <organization URL>
```

The step shows two outputs:

- `external_id`: the external ID of the organization.
- `hub_role_arn`: the Calethia principal that assumes the role.

Both values are not secrets. Show them to the user.

The step shows the principal for an AWS commercial account. For an AWS GovCloud account, stop
this page. Tell the user to connect AWS from the AWS connect page of the dashboard, which shows
the GovCloud principal.

## 2. Write the block

Put the value of `hub_role_arn` in place of `<hub_role_arn>`, and the value of `external_id` in
place of `<external_id>`. Keep the role name, the policy names, and each action word for word.

```hcl
locals {
  calethia_hub_role_arn = "<hub_role_arn>"
  calethia_external_id  = "<external_id>"
}

resource "aws_iam_role" "calethia" {
  name                 = "CalethiaComplianceReadOnly"
  max_session_duration = 3600
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect    = "Allow"
        Principal = { AWS = local.calethia_hub_role_arn }
        Action    = "sts:AssumeRole"
        Condition = { StringEquals = { "sts:ExternalId" = local.calethia_external_id } }
      },
    ]
  })
}

resource "aws_iam_role_policy_attachment" "calethia_security_audit" {
  role       = aws_iam_role.calethia.name
  policy_arn = "arn:aws:iam::aws:policy/SecurityAudit"
}

resource "aws_iam_role_policy" "calethia" {
  name = "CalethiaComplianceChecks"
  role = aws_iam_role.calethia.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "IAMComplianceChecks"
        Effect = "Allow"
        Action = [
          "iam:GetAccountPasswordPolicy",
          "iam:GetCredentialReport",
          "iam:GenerateCredentialReport",
          "iam:GetAccountSummary",
          "iam:ListUsers",
          "iam:GetUser",
          "iam:GetLoginProfile",
          "iam:ListMFADevices",
          "iam:ListVirtualMFADevices",
          "iam:ListAccessKeys",
          "iam:ListUserPolicies",
          "iam:GetUserPolicy",
          "iam:ListUserTags",
          "iam:ListRoles",
          "iam:ListRolePolicies",
          "iam:ListRoleTags",
          "iam:ListAttachedRolePolicies",
          "iam:ListPolicies",
          "iam:GetPolicyVersion",
          "iam:GetRole",
          "iam:GetRolePolicy",
          "iam:GetPolicy",
          "iam:ListGroups",
          "iam:ListGroupPolicies",
          "iam:GetGroupPolicy",
        ]
        Resource = "*"
      },
      {
        Sid    = "S3ComplianceChecks"
        Effect = "Allow"
        Action = [
          "s3:ListAllMyBuckets",
          "s3:ListBucket",
          "s3:GetBucketLocation",
          "s3:GetBucketPublicAccessBlock",
          "s3:GetAccountPublicAccessBlock",
          "s3:GetEncryptionConfiguration",
          "s3:GetBucketVersioning",
          "s3:GetBucketLogging",
          "s3:GetLifecycleConfiguration",
          "s3:GetReplicationConfiguration",
          "s3:GetBucketObjectLockConfiguration",
          "s3:GetBucketPolicy",
          "s3:GetBucketPolicyStatus",
          "s3:GetBucketTagging",
        ]
        Resource = "*"
      },
      {
        Sid    = "EC2ComputeChecks"
        Effect = "Allow"
        Action = [
          "ec2:DescribeRegions",
          "ec2:DescribeInstances",
          "ec2:DescribeVolumes",
          "ec2:DescribeSnapshots",
          "ec2:DescribeSecurityGroups",
          "ec2:DescribeLaunchTemplateVersions",
          "ec2:DescribeImages",
          "ec2:DescribeImageAttribute",
          "ec2:GetEbsEncryptionByDefault",
          "ec2:GetEbsDefaultKmsKeyId",
          "ec2:GetManagedResourceVisibility",
          "ec2:DescribeFastLaunchImages",
          "ec2:GetManagedPrefixListEntries",
        ]
        Resource = "*"
      },
      {
        Sid    = "SSMChecks"
        Effect = "Allow"
        Action = [
          "ssm:DescribeInstanceInformation",
        ]
        Resource = "*"
      },
      {
        Sid    = "VPCNetworkChecks"
        Effect = "Allow"
        Action = [
          "ec2:DescribeVpcs",
          "ec2:DescribeVpcAttribute",
          "ec2:DescribeFlowLogs",
          "ec2:DescribeSubnets",
          "ec2:DescribeNatGateways",
          "ec2:DescribeVpcEndpoints",
          "ec2:DescribeRouteTables",
          "ec2:DescribeNetworkAcls",
          "ec2:DescribeVpcPeeringConnections",
          "ec2:DescribeTransitGateways",
          "ec2:DescribeTransitGatewayRouteTables",
          "ec2:DescribeTransitGatewayAttachments",
        ]
        Resource = "*"
      },
      {
        Sid    = "RDSChecks"
        Effect = "Allow"
        Action = [
          "rds:DescribeDBClusters",
          "rds:DescribeDBInstances",
        ]
        Resource = "*"
      },
      {
        Sid    = "KMSChecks"
        Effect = "Allow"
        Action = [
          "kms:ListKeys",
          "kms:DescribeKey",
          "kms:GetKeyPolicy",
          "kms:GetKeyRotationStatus",
          "kms:ListResourceTags",
        ]
        Resource = "*"
      },
      {
        Sid    = "CloudTrailChecks"
        Effect = "Allow"
        Action = [
          "cloudtrail:DescribeTrails",
          "cloudtrail:ListTrails",
          "cloudtrail:GetTrailStatus",
          "cloudtrail:GetEventSelectors",
          "cloudtrail:LookupEvents",
        ]
        Resource = "*"
      },
      {
        Sid    = "ConfigChecks"
        Effect = "Allow"
        Action = [
          "config:DescribeConfigurationRecorders",
          "config:DescribeConfigurationRecorderStatus",
          "config:DescribeDeliveryChannels",
          "config:DescribeDeliveryChannelStatus",
          "config:DescribeConformancePacks",
          "config:DescribeConformancePackStatus",
          "config:DescribeRetentionConfigurations",
        ]
        Resource = "*"
      },
      {
        Sid    = "GuardDutyChecks"
        Effect = "Allow"
        Action = [
          "guardduty:ListDetectors",
          "guardduty:GetDetector",
          "guardduty:ListFindings",
          "guardduty:GetFindings",
          "guardduty:ListIPSets",
          "guardduty:GetIPSet",
          "guardduty:ListPublishingDestinations",
        ]
        Resource = "*"
      },
      {
        Sid    = "SecurityHubChecks"
        Effect = "Allow"
        Action = [
          "securityhub:DescribeHub",
          "securityhub:GetEnabledStandards",
          "securityhub:ListEnabledProductsForImport",
          "securityhub:ListFindingAggregators",
          "securityhub:GetFindingAggregator",
          "securityhub:GetFindings",
        ]
        Resource = "*"
      },
      {
        Sid    = "EKSChecks"
        Effect = "Allow"
        Action = [
          "eks:ListClusters",
          "eks:DescribeCluster",
          "eks:DescribeClusterVersions",
          "eks:ListNodegroups",
          "eks:DescribeNodegroup",
        ]
        Resource = "*"
      },
      {
        Sid    = "ELBChecks"
        Effect = "Allow"
        Action = [
          "elasticloadbalancing:DescribeLoadBalancers",
          "elasticloadbalancing:DescribeListeners",
          "elasticloadbalancing:DescribeLoadBalancerAttributes",
          "elasticloadbalancing:DescribeLoadBalancerPolicies",
          "elasticloadbalancing:DescribeTags",
          "elasticloadbalancing:DescribeRules",
          "elasticloadbalancing:DescribeTargetGroups",
          "elasticloadbalancing:DescribeTargetGroupAttributes",
        ]
        Resource = "*"
      },
      {
        Sid    = "LambdaChecks"
        Effect = "Allow"
        Action = [
          "lambda:ListFunctions",
          "lambda:GetFunction",
          "lambda:GetPolicy",
          "lambda:ListTags",
          "lambda:GetFunctionConcurrency",
          "lambda:ListAliases",
          "lambda:GetFunctionUrlConfig",
        ]
        Resource = "*"
      },
      {
        Sid    = "SecretsManagerChecks"
        Effect = "Allow"
        Action = [
          "secretsmanager:ListSecrets",
          "secretsmanager:DescribeSecret",
          "secretsmanager:GetResourcePolicy",
        ]
        Resource = "*"
      },
      {
        Sid    = "SNSChecks"
        Effect = "Allow"
        Action = [
          "sns:ListTopics",
          "sns:GetTopicAttributes",
          "sns:ListSubscriptionsByTopic",
          "sns:ListTagsForResource",
        ]
        Resource = "*"
      },
      {
        Sid    = "ACMChecks"
        Effect = "Allow"
        Action = [
          "acm:ListCertificates",
          "acm:DescribeCertificate",
        ]
        Resource = "*"
      },
      {
        Sid    = "BackupChecks"
        Effect = "Allow"
        Action = [
          "backup:ListBackupVaults",
          "backup:DescribeBackupVault",
          "backup:GetBackupVaultAccessPolicy",
          "backup:ListBackupPlans",
          "backup:ListBackupSelections",
          "backup:GetBackupPlan",
        ]
        Resource = "*"
      },
      {
        Sid    = "WAFv2Checks"
        Effect = "Allow"
        Action = [
          "wafv2:ListWebACLs",
          "wafv2:GetWebACL",
          "wafv2:GetLoggingConfiguration",
          "wafv2:ListResourcesForWebACL",
          "wafv2:GetWebACLForResource",
          "wafv2:GetRuleGroup",
          "wafv2:DescribeManagedRuleGroup",
          "cloudfront:ListDistributionsByWebACLId",
          "cloudfront:ListDistributionTenantsByCustomization",
          "elasticloadbalancing:DescribeWebACLAssociation",
          "elasticloadbalancing:ListProxyWafAssociations",
          "appsync:ListResourcesForWebACL",
          "cognito-idp:ListResourcesForWebACL",
          "apprunner:ListAssociatedServicesForWebAcl",
          "ec2:DescribeVerifiedAccessInstanceWebAclAssociations",
          "amplify:ListResourcesForWebACL",
          "amplifygen3:ListResourcesForWebACL",
          "bedrock-agentcore:GatewayListResourcesForWebACL",
        ]
        Resource = "*"
      },
      {
        Sid    = "CloudWatchChecks"
        Effect = "Allow"
        Action = [
          "cloudwatch:DescribeAlarms",
          "logs:DescribeLogGroups",
          "logs:DescribeMetricFilters",
        ]
        Resource = "*"
      },
    ]
  })
}

data "aws_caller_identity" "calethia" {}

output "calethia_account_id" {
  value = data.aws_caller_identity.calethia.account_id
}

output "calethia_role_arn" {
  value = aws_iam_role.calethia.arn
}
```

When the root module has no AWS provider, add a `terraform` block that requires
`hashicorp/aws` version 5.0 or later, and a `provider "aws"` block. The IAM role is global, so
any Region works.

## 3. What Calethia can read

The role gets the AWS managed policy `SecurityAudit` and one inline policy,
`CalethiaComplianceChecks`. The Calethia CloudFormation template attaches the same two policies.

`SecurityAudit` can read some configuration that may hold sensitive values, such as Lambda
environment variables and CloudFormation templates. Tell the user about these reads.

The inline policy has configuration and metadata reads. The inline policy grants no object,
secret value, or decrypt reads, such as `s3:GetObject`, `secretsmanager:GetSecretValue`, or
`kms:Decrypt`. Some actions return more than metadata. `lambda:ListFunctions` and
`lambda:GetFunction` also return the environment variables of each function.
`lambda:GetFunction` also returns a short-lived URL that downloads the code package of the
function. Tell the user about these actions. Do not attach other managed policies.

Then plan, review, and apply as step 3 of [SKILL.md](SKILL.md) states.

## 4. Existing resources

The user can hold the role `CalethiaComplianceReadOnly` from the CLI path. The apply then fails
with `EntityAlreadyExists`. Check the existing role before Terraform manages it. Propose these
commands, which only read the role:

```bash
aws iam get-role --role-name CalethiaComplianceReadOnly --query Role.AssumeRolePolicyDocument --output json
aws iam list-attached-role-policies --role-name CalethiaComplianceReadOnly --output json
aws iam list-role-policies --role-name CalethiaComplianceReadOnly --output json
```

Show each output to the user. Use the existing role only when all of these are true:

1. The trust policy has the same statement as the block, and no other statement.
2. The role has no attached managed policy, or only the AWS managed policy `SecurityAudit`.
3. The role has no inline policy, or only the inline policy `CalethiaComplianceChecks`.

Otherwise, do not change the role and stop this provider. Tell the user that the role
`CalethiaComplianceReadOnly` holds other access.

When the role passes the check and the user agrees, add these `import` blocks. Add the second
block only when the role has `SecurityAudit`, and the third only when the role has
`CalethiaComplianceChecks`:

```hcl
import {
  to = aws_iam_role.calethia
  id = "CalethiaComplianceReadOnly"
}

import {
  to = aws_iam_role_policy_attachment.calethia_security_audit
  id = "CalethiaComplianceReadOnly/arn:aws:iam::aws:policy/SecurityAudit"
}

import {
  to = aws_iam_role_policy.calethia
  id = "CalethiaComplianceReadOnly:CalethiaComplianceChecks"
}
```

Then plan again. The plan imports the role and replaces the inline policy with the policy of the
block.

## 5. Connect

After the apply, read the role ARN from the output `calethia_role_arn`. Propose this command:

```bash
calethia connections create aws --field role_arn=<role ARN> --api-url <organization URL>
```

Calethia assumes the role with the external ID before it saves the connection. The default
Region is `us-east-1`. When the user names another Region, add `--field region=<region>`. To
name the account in the dashboard, add `--field label=<label>`.

IAM can take some seconds to make a new role usable. When the create command exits 1 right after
the apply, wait one minute and offer one retry. Then confirm the connection as step 5 of
[SKILL.md](SKILL.md) states. This page writes no key file.
