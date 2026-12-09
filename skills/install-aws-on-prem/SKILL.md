---
name: install-aws-on-prem
description: Install Calethia in the customer's own AWS account with the one-click runner stack. Use when the user asks to install Calethia on AWS, to host Calethia data in their AWS account, to launch the Calethia runner stack, to explain a stack parameter such as SetupAction, BedrockEnabled, BedrockRegion, LogRetentionDays, or IamPermissionsBoundaryArn, to turn on Amazon Bedrock, or to read a failed CALETHIA_SETUP_FAILED stack event. Walks the Launch Stack link from Settings, the stack parameters, the setup task result, and the first administrator sign-in, with one action and one stop condition per step. Covers only the AWS one-click install. Does not cover GCP, the isolated Terraform install, or the CLI sign-in (use calethia:setup for the CLI). Never asks for an AWS credential, the registration token, or a secret value in the chat.
---

# Installing Calethia on AWS

This skill guides the one-click AWS install. A Calethia runner stack in the user's AWS account
runs a setup task, and the setup task installs Calethia. Each step below states one action and
its stop condition.

Shared facts are in [aws-on-prem-reference.md](../aws-on-prem-reference.md): the rules, the stack
parameters, Amazon Bedrock, the failure codes, and the stack outputs. This skill restates none
of them.

## 1. Read the reference

Read [aws-on-prem-reference.md](../aws-on-prem-reference.md) now. Follow its "Rules for both
skills" in every step of this skill.

Stop condition: the reference is read. When the user asks about GCP or the isolated Terraform
install, follow the scope rule of the reference and stop.

## 2. Confirm the account and the Region

Ask the user for the target AWS account and the install Region. Ask which AWS CLI profile to
use, if any. A profile name is not a secret. After the user agrees to read-only commands, run:

```bash
aws sts get-caller-identity --query Account --output text
```

Compare the account ID with the target account. Tell the user to sign in to the same account
in the AWS console with an administrator identity.

Stop condition: the account ID matches. When the account differs, ask the user to select the
correct profile, and run the command again.

## 3. Check the service quotas

Tell the user that the stack checks the service quotas of the Region before it creates any
network resource. Explain `AutoRequestQuotaIncrease` from the parameter table of the reference.
Ask the user to keep `true` unless their account policy refuses automatic quota requests.

Stop condition: the user has chosen the value of `AutoRequestQuotaIncrease`.

## 4. Start the install in Calethia

Tell the user to do these actions as an organization administrator:

1. Open **Settings → Host My Data** at the Calethia organization URL.
2. Select AWS and the install Region from step 2.
3. Choose **Start Install**.

Stop condition: the panel shows **Open in AWS console**. When the panel shows
`An active or pending install already exists for this organization.`, ask the user whether the
earlier install failed. For a failed stack create, go to step 8.

## 5. Choose the stack parameters

Tell the user to choose **Open in AWS console**. The CloudFormation quick-create page opens in
the install Region. The link fills in `ControlPlaneUrl`, `RegistrationToken`, `InstallId`,
`OrgBinding`, and `InstallRegion`. Tell the user to keep these values and never to paste the
token into the chat.

Go through the other parameters with the user, in the order of the page. Explain each one from
the parameter table of the reference. Ask about these choices:

- **Email sender.** `calethia` needs no DNS work. `custom-domain` needs `Domain` and a choice of
  `EmailDnsRecords`.
- **Amazon Bedrock.** Explain the "Amazon Bedrock" section of the reference: the permission
  applies to every organization, the usage bills to the user's account, model access is needed,
  and only US Regions are allowed. The user can turn Bedrock on now or later (step 10).
- **IAM controls.** Ask whether a service control policy requires a permissions boundary, an
  approved IAM path, or tags. Then set `IamPermissionsBoundaryArn`, `IamRolePath`, and the stack
  tags. `IamRolePath` cannot change after the stack create.
- **Log retention.** Explain `LogRetentionDays`.

Tell the user to keep `SetupAction=install`, to keep `RunnerDesiredCount=1`, and to keep the
upgrade operation parameters empty.

Stop condition: the user has a value for each parameter on the page.

## 6. Create the stack

Tell the user to acknowledge the IAM capabilities and to choose **Create stack** in the console.
The registration token is valid for 60 minutes after Calethia issued it. Claude does not create
the stack from the CLI, because the quick-create page carries the token.

Ask the user for the stack name. A stack name is not a secret.

Stop condition: the user reports that the stack is in `CREATE_IN_PROGRESS`. When the token
expired before the create, tell the user to choose **Renew** in Settings, and return to step 5.

## 7. Wait for the setup task

Tell the user that an install usually takes 35 to 75 minutes, and that setup stops after 3
hours. The stack stays in `CREATE_IN_PROGRESS` until setup finishes. Read the stack status:

```bash
aws cloudformation describe-stacks --stack-name <STACK_NAME> --region <REGION> --query 'Stacks[0].StackStatus' --output text
```

Run the command again after about 10 minutes, as long as the user wants Claude to watch.

- `CREATE_IN_PROGRESS`: keep waiting.
- `CREATE_COMPLETE`: setup has turned on termination protection. Go to step 9.
- `CREATE_FAILED`, `ROLLBACK_IN_PROGRESS`, or `ROLLBACK_COMPLETE`: go to step 8.

Stop condition: the status is `CREATE_COMPLETE`, or the create failed.

## 8. Read a failed create

Read the stack event reasons with the `describe-stack-events` command of "Setup status and
failure codes" in the reference. Find the code after `CALETHIA_SETUP_FAILED code=`. Look up the
code in the two code tables of the reference. Tell the user the meaning and the recovery. Do not
add a cause that the code and the setup log do not state.

To launch again after the user corrects the cause:

1. The rolled-back stack is in `ROLLBACK_COMPLETE`, and the new stack uses the same name. Show
   the delete command. Tell the user that the delete is permanent and removes the failed stack:

   ```bash
   aws cloudformation delete-stack --stack-name <STACK_NAME> --region <REGION>
   ```

   Run the command only after the user agrees. Then wait:

   ```bash
   aws cloudformation wait stack-delete-complete --stack-name <STACK_NAME> --region <REGION>
   ```

2. Tell the user to get a new link in **Settings → Host My Data**. When the runner registered,
   choose **Relaunch**. When the runner did not register, choose **Renew** after the token
   expires, 60 minutes after issue.
3. Return to step 5.

The rollback removes the partial substrate and the three platform secrets of the failed launch.
The setup state bucket and its key stay, and the next launch adopts them.

Stop condition: the user has a new link, or the user stops the install.

## 9. Sign in as the first administrator

Tell the user that **Settings → Host My Data** now shows the install as complete. Tell the user
to follow the login link to the Calethia organization URL, and to sign in with the normal
Calethia account sign-in. The first administrator and later members use the same sign-in. No
separate data-plane enrollment exists.

Stop condition: the user reports a successful sign-in. When the sign-in fails, tell the user to
use the normal Calethia account recovery.

To install the `calethia` CLI and sign this computer in, use the `calethia:setup` skill.

## 10. Turn on Amazon Bedrock (optional)

Use this step when the user wants Amazon Bedrock after the install. Each item has one action:

1. Tell the user to enable model access in the Amazon Bedrock console of the Bedrock Region, for
   each Claude model that an organization can choose.
2. Tell the user to open CloudFormation in the install Region, select the runner stack, and
   choose **Update stack**, **Make a direct update**, then **Use existing template**. Set
   `BedrockEnabled` to `true`. Set `BedrockRegion` only when Bedrock runs in another Region.
   Keep all other values. Acknowledge the IAM capabilities and submit the update.
3. Read the stack status with the command of step 7 until it is `UPDATE_COMPLETE`. A failed
   update has a code in the stack events. Read the code as in step 8.
4. Tell an organization admin to open **Settings → AI Generation**, select **Organization
   provider**, choose Amazon Bedrock and a model, select **Test connection**, and save.

When **Test connection** shows a code, look up the code in "Amazon Bedrock failure codes" of the
reference.

Stop condition: **Test connection** succeeds, or the user stops.
