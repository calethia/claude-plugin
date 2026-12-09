---
name: uninstall-aws-on-prem
description: Uninstall Calethia from the customer's own AWS account and remove the one-click runner stack. Use when the user asks to uninstall or remove Calethia from AWS, to delete the Calethia runner stack, to recover a stack in DELETE_FAILED with CALETHIA_DELETE_REFUSED, to read a setup_uninstall_failed code, or to find the secrets, KMS keys, buckets, log groups, and snapshot that an uninstall leaves behind. Walks the evidence export, the signed uninstall from the Calethia operator, the stack update with SetupAction=uninstall, the offboarding wait, the stack delete, and a read-only sweep for stray resources. Shows each deletion first, names the resource, states that it is permanent, and runs it only after the user agrees. Covers only the AWS one-click install. Does not cover GCP, the isolated Terraform install, or the CLI sign-in (that is calethia:setup). Never asks for an AWS credential or a secret value in the chat.
---

# Uninstalling Calethia from AWS

This skill removes a one-click AWS install. The uninstall permanently removes the workloads,
the database, the evidence, and the encryption keys of the install. Each step below states one
action and its stop condition. Do the steps in order.

Shared facts are in [aws-on-prem-reference.md](../aws-on-prem-reference.md): the rules, the stack
parameters and outputs, the failure codes, the resources that an uninstall keeps, the sweep,
and the known issues. This skill restates none of them.

## 1. Read the reference

Read [aws-on-prem-reference.md](../aws-on-prem-reference.md) now. Follow its "Rules for both
skills" in every step of this skill. Read its "Known issues" section, and tell the user about
each open issue that applies.

Stop condition: the reference is read. When the user asks about GCP or the isolated Terraform
install, follow the scope rule of the reference and stop.

## 2. Identify the install

Ask the user for the stack name, the Region, and the AWS CLI profile. After the user agrees to
read-only commands, read the stack status, the install ID, and the outputs:

```bash
aws cloudformation describe-stacks --stack-name <STACK_NAME> --region <REGION> --query 'Stacks[0].StackStatus' --output text
aws cloudformation describe-stacks --stack-name <STACK_NAME> --region <REGION> --query "Stacks[0].Parameters[?ParameterKey=='InstallId'].ParameterValue" --output text
aws cloudformation describe-stacks --stack-name <STACK_NAME> --region <REGION> --query 'Stacks[0].Outputs' --output table
```

Record the install ID and each output. The sweep in step 8 needs them after the stack is gone.

- `DELETE_FAILED`: go to "Recover a stack in DELETE_FAILED".
- `CREATE_COMPLETE`, `UPDATE_COMPLETE`, or `UPDATE_ROLLBACK_COMPLETE`: go to step 3.
- `ROLLBACK_COMPLETE`: the create failed and the rollback removed the install. Go to step 7.

Stop condition: the install ID and the outputs are recorded.

## 3. Export the evidence

Tell the user that the uninstall deletes the evidence of every organization on the install.
Ask the user to export the evidence that their retention policy needs, and to open the export
to test it. Ask the user to record the retention decision.

Stop condition: the user confirms that the export is complete and tested. Do not continue
without this confirmation.

## 4. Ask the Calethia operator for the signed uninstall

Tell the user to ask their Calethia operator to enqueue the signed uninstall for the install.
The user gives the operator the install ID, the cloud `aws`, the account ID, the Region, and the
retention decision. Tell the user not to start an install or an upgrade during the uninstall.
Tell the user to keep the runner stack until step 6.

Stop condition: the operator confirms that the signed uninstall is enqueued. Do not go to step
5 before the confirmation. See CAL-3298 in "Known issues" of the reference.

## 5. Update the stack with SetupAction=uninstall

Tell the user that this update starts the destroy and that the destroy is permanent. After the
user agrees, tell the user to do these console actions:

1. Open CloudFormation in the stack Region and select the runner stack.
2. Choose **Update stack**, **Make a direct update**, then **Use existing template**.
3. Set `SetupAction` to `uninstall`. Keep all other parameter values.
4. Acknowledge that CloudFormation can create named IAM resources, and submit the update.

Read the stack status with the first command of step 2 about every 10 minutes:

- `UPDATE_IN_PROGRESS`: keep waiting.
- `UPDATE_COMPLETE`: read the install marker with sweep step 9 of the reference. Go to step 6
  when the value contains `"state":"uninstalled"`.
- `UPDATE_ROLLBACK_IN_PROGRESS` or `UPDATE_ROLLBACK_COMPLETE`: the uninstall failed. Read the
  code from the setup status parameter with the `get-parameter` command of "Setup status and
  failure codes" in the reference. For `setup_uninstall_failed`, read the setup log group of the
  `SetupLogGroupName` output. Look up the code in the reference, tell the user the recovery, and
  repeat this step after the user corrects the cause. Check CAL-2960 in "Known issues".

Stop condition: the stack is in `UPDATE_COMPLETE` and the marker reads `uninstalled`.

## 6. Wait for the control plane to offboard

The runner attests that the install is empty on its next wake. Then the Calethia control plane
offboards the install. Tell the user to open **Settings → Host My Data** and to wait until the
install status is `uninstalled`. The runner attests again every five minutes.

Stop condition: the status is `uninstalled`. When the status stays `active` for more than one
hour, tell the user to contact the Calethia operator. Do not delete the stack while the status
is `active`, because the runner must stay to attest.

## 7. Delete the stack

Show the delete command. Tell the user that the delete is permanent and removes the runner
stack, its runner service, and its network. Run the command only after the user agrees:

```bash
aws cloudformation delete-stack --stack-name <STACK_NAME> --region <REGION>
```

Then wait and read the result:

```bash
aws cloudformation wait stack-delete-complete --stack-name <STACK_NAME> --region <REGION>
```

- The wait ends without output: the stack is deleted. Go to step 8.
- The stack is in `DELETE_FAILED` with `CALETHIA_DELETE_REFUSED`: go to "Recover a stack in
  DELETE_FAILED".
- The delete fails because of termination protection: step 5 did not complete. Return to step 5.
- Another `DELETE_FAILED` reason: read the stack event reasons as the reference shows, and look
  up the code.

Stop condition: the stack is deleted.

## 8. Sweep for stray resources

Run each read-only command of "Stray-resource sweep" in the reference. Compare the result with
"Resources that an uninstall keeps". Report each resource to the user with its name and the
reason that it stays.

Ask the user which kept resources to delete. Before a secret delete, run sweep step 4 for the
secret. When the secret names another stack that still exists, another install uses the secret:
do not propose a delete. Ask the user to confirm that no other install in the account uses the
secrets, and that the final snapshot is no longer needed. Name the snapshot from the output of
sweep step 8. The secrets protect that snapshot.

For each resource that the user picks, show the one delete command from the reference. Name the
resource, and state that the deletion is permanent. Run the command only after the user agrees.
For a state bucket, tell the user to use the Amazon S3 console, as the reference states.

Report any other resource with the install tag. Investigate the resource with the user. Do not
delete a resource that the reference does not name.

Stop condition: the user has a list of each kept resource and its decision.

## Recover a stack in DELETE_FAILED

A stack delete fails with `CALETHIA_DELETE_REFUSED` while Calethia is installed. CloudFormation
does not accept a stack update in `DELETE_FAILED`, so run the uninstall from the ECS console.
First complete steps 3 and 4. Then tell the user that the uninstall is permanent. After the user
agrees, tell the user to do these console actions:

1. Open the ECS console in the stack Region. Select the cluster that the `RunnerClusterName`
   stack output names.
2. Choose **Run new task**. Select the launch type `FARGATE` and the task definition family
   `<STACK_NAME>-setup`, latest revision.
3. Under networking, select the runner VPC, the subnets `RunnerPrivateSubnetA` and
   `RunnerPrivateSubnetB` of the stack, and the security group `RunnerSecurityGroup`. Turn off
   the public IP.
4. Under container overrides, set the command of the setup container to `uninstall`.
5. Run the task, and wait until the task stops.

Then read the install marker with sweep step 9 of the reference.

- The task stopped with exit code 0, and the marker contains `"state":"uninstalled"`: go to
  step 6, then step 7.
- The task stopped with another exit code: read the code from the setup status parameter as in
  step 5. Look up the code in the reference, and tell the user the recovery.

Stop condition: the marker reads `uninstalled`, or the user has the failure code and its
recovery.
