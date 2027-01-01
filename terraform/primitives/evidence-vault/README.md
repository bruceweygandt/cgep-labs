# Lab 2.5: Evidence Vault

In this lab I built an S3 vault that protects compliance evidence from being changed or deleted, then tested it by trying to delete a file.

## What I built

- **A vault:** an S3 bucket with Object Lock, which locks every file when it is uploaded
- **A capture script:** [`capture-evidence.sh`](../../../scripts/capture-evidence.sh), from the course, collects the Terraform plan, state, version and Git commit. It records a SHA-256 hash of each file and uploads them as one bundle.

| Control | How the vault supports it |
|---|---|
| AU-9 | Object Lock protects stored evidence from deletion |
| AU-11 | Every file gets a retention period automatically |
| SC-28 | Files are encrypted at rest with AES256 |
| AC-3 | All public access is blocked |

The control mapping is my own.

## The test

I uploaded a bundle from my Lab 2.3 bucket and tried to delete it with a full-access account. AWS refused because the file was locked.

Evidence is in [`evidence/lab-2-5`](../../../evidence/lab-2-5):

- `receipt.json`: which file was stored, where and when
- `retention.json`: the lock mode and end date
- `delete-denied.txt`: the refused delete (AWS account ID removed)

## Governance or compliance mode?

| Mode | Can a locked file be deleted early? |
|---|---|
| Governance | Yes, by someone with a special permission who uses an override |
| Compliance | No, not even by an administrator |

I used governance mode with a one-day lock so I could remove the lab afterward. I also confirmed that the override works, which is why real audit evidence should use compliance mode or tightly control that permission.

## Limitations

- The vault is temporary. The receipt records a file that no longer exists after cleanup.
- The bundle is hashed but not signed, so it does not prove who created it.
- Terraform state can contain sensitive values, so access to a real vault should be restricted.

## How to run it

From the repo root:

```bash
terraform -chdir=terraform/primitives/evidence-vault init
terraform -chdir=terraform/primitives/evidence-vault plan -out=tfplan
terraform -chdir=terraform/primitives/evidence-vault apply tfplan
```
