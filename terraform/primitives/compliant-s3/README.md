# Lab 2.3: Compliant S3 Bucket

In this lab I used Terraform to build an S3 bucket with its security controls defined in code, then saved the plan and state as machine-readable compliance evidence.

## What I built

Terraform manages 11 resources in `us-east-2`: a primary data bucket, a separate log bucket, their security settings, and a random suffix that keeps the bucket names unique.

| Control | How it is implemented | Terraform resource |
|---|---|---|
| SC-28 | AES256 encryption at rest on both buckets | `aws_s3_bucket_server_side_encryption_configuration` |
| AC-3 | All four public access block settings on both buckets | `aws_s3_bucket_public_access_block` |
| AU-3 | Access logs sent to the log bucket under `access-logs/` | `aws_s3_bucket_logging` |
| AU-6 | Logs kept in one place so they can be reviewed | `aws_s3_bucket_logging` |
| CM-6 | Versioning, plus four standard tags on both buckets | `aws_s3_bucket_versioning`, `default_tags` |

This lab makes logs available for AU-6. It does not include a log review process.

## Evidence

Both files are in `evidence/lab-2-3/`:

- `plan.json`: what Terraform intended to create
- `state.json`: what Terraform recorded after the apply

The plan shows 10 resources to add instead of 11 because the random suffix already existed from an earlier attempt.

## Problem I solved

My first apply failed with `AccessDenied` on `s3:CreateBucket`. The error pointed to an explicit deny in a service control policy. I ran the same read-only AWS command in two regions and found that my account blocks `us-east-1` but allows `us-east-2`. Changing the provider region fixed it.

**What I learned:** a service control policy overrides IAM permissions, so even a full-access role can be denied.

## How to run it

```bash
export TF_VAR_project_name=cgep-lab TF_VAR_environment=dev
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

## How to verify it

These commands check the settings in AWS directly instead of relying on Terraform state:

```bash
BUCKET=$(terraform output -raw bucket_name)
aws s3api get-bucket-encryption --bucket "$BUCKET" --region us-east-2
aws s3api get-bucket-versioning --bucket "$BUCKET" --region us-east-2
aws s3api get-public-access-block --bucket "$BUCKET" --region us-east-2
aws s3api get-bucket-logging --bucket "$BUCKET" --region us-east-2
```

## Cleanup

Empty both buckets, then run `terraform destroy`.
