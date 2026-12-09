# lambda-cicd

GitHub Actions workflows that deploy a Python Lambda function on pushes to `main`, and create a temporary CloudFormation stack for each pull request that is deleted when the PR closes.

![Architecture](docs/architecture.png)

## Prerequisites

- AWS account; all workflows use region `us-east-1`
- An existing Lambda function named `my-test-cicd-lambda` (runtime `python3.12`, handler `lambda_function.lambda_handler`)
- IAM credentials allowed to run CloudFormation `validate-template`/`deploy`/`delete-stack`, create and delete tagged S3 buckets, and `lambda:UpdateFunctionCode` [TODO: verify exact IAM policy]

## Setup

Add these GitHub repository secrets (Settings > Secrets and variables > Actions):

| Secret | Used by |
|---|---|
| `AWS_ACCESS_KEY_ID` | both workflows |
| `AWS_SECRET_ACCESS_KEY` | both workflows |

Hardcoded values to change when forking:

- Bucket name suffix `ekim20261204` in `cloudformation/s3-bucket.yml`
- Function name `my-test-cicd-lambda` in `lambda-deploy.yml`

## Workflows

| Workflow | Trigger | Action |
|---|---|---|
| `lambda-deploy.yml` | Push to `main` changing `lambda/**` | Installs `requirements.txt` into `lambda/`, zips it, runs `update-function-code` |
| `cfn-validate-pr.yml` (`validate-cfn`) | PR opened, synchronized, or reopened, changing `cloudformation/**` | Validates the template, deploys stack `pr-test-stack-<PR number>` with `Environment=test`, comments on the PR |
| `cfn-validate-pr.yml` (`cleanup-on-merge`) | PR closed (merged or not) | Deletes the stack and waits for deletion to finish |

Check a PR stack:

```bash
aws cloudformation describe-stacks --stack-name pr-test-stack-<PR number> \
  --query "Stacks[0].[StackStatus,Outputs]" --region us-east-1
```

## Design notes

- **One stack per PR.** Each PR deploys `pr-test-stack-<PR #>`, so concurrent PRs can't overwrite each other's test resources. Stacks are deleted when the PR closes, merged or not.
- **Wait for final state.** CloudFormation operations are asynchronous; `create-stack` returns once AWS accepts the request. The workflows use `aws cloudformation deploy` and `wait stack-delete-complete`, so a check only passes when the stack actually reached `CREATE_COMPLETE`/`UPDATE_COMPLETE` or was deleted.
- **Create or update.** `deploy` updates an existing stack, so new pushes to a PR don't fail with `AlreadyExistsException`.
- **Unique tag keys.** Duplicate keys in `Tags` don't fail the deploy; CloudFormation keeps only the last value.
- **Known failure modes:** a bucket name already taken by another account rolls the stack back (`ROLLBACK_COMPLETE`); a non-empty bucket blocks deletion (`DELETE_FAILED`). Both now fail the job instead of passing.

## Cleanup

- Automatic when the PR closes.
- Deletion fails if the bucket is not empty (the cleanup job turns red). Fix manually:

```bash
aws s3 rm s3://<bucket-name> --recursive
aws cloudformation delete-stack --stack-name pr-test-stack-<PR number> --region us-east-1
```

## Troubleshooting

- **Stack stuck in `ROLLBACK_COMPLETE`:** a failed first deploy leaves the stack in this state, and it can't be updated. Delete it, then push again:
  `aws cloudformation delete-stack --stack-name pr-test-stack-<PR number> --region us-east-1`
- **Cleanup job failed with `DELETE_FAILED`:** the bucket isn't empty. See Cleanup.
- **Deploy and cleanup both ran on merge:** `closed` must be listed in `pull_request.types`, and each job needs its own `if` on `github.event.action`. Removing either brings back the race on merge.
- **"No changes to deploy":** the template's resources didn't change. Comment-only edits don't count as changes.
- **Workflow ran although the latest push didn't touch `cloudformation/`:** for pull requests, the `paths` filter checks all of the PR's changes against `main`, not only the latest commit.

## Security

- Credentials come only from GitHub secrets. Do not commit access keys, `.env`, or account IDs.
- [TODO: replace stored access keys with GitHub OIDC and a least-privilege IAM role]

## Project structure

```
.github/workflows/
  cfn-validate-pr.yml   # per-PR stack: validate, deploy, cleanup
  lambda-deploy.yml     # Lambda code deploy on push to main
cloudformation/
  s3-bucket.yml         # test stack: one S3 bucket, Environment parameter
lambda/
  lambda_function.py    # handler
  requirements.txt      # dependencies (currently empty)
```
