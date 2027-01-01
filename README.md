# GRC Engineering Labs

Hands-on labs where I build cloud infrastructure with security and compliance controls written into the code. Each lab uses Terraform to create real cloud resources and saves evidence of how they were configured.

The idea is simple: instead of checking for compliance after something is built, make the secure setup the default and let the system produce its own evidence.

## Labs

| Lab | What I built | Cloud | Links |
|---|---|---|---|
| **2.3** | A secure storage bucket with encryption, access logging and public access blocked | AWS | [Write-up](terraform/primitives/compliant-s3/README.md) · [Code](terraform/primitives/compliant-s3) · [Evidence](evidence/lab-2-3) |
| **2.4** | A reusable module that applies the same security controls to every bucket it creates | Google Cloud | [Write-up](terraform/modules/compliant-gcs-bucket/README.md) · [Code](terraform/modules/compliant-gcs-bucket) · [Evidence](evidence/lab-2-4) |
| **2.5** | A locked vault that stores compliance evidence and refuses normal deletion | AWS | [Write-up](terraform/primitives/evidence-vault/README.md) · [Code](terraform/primitives/evidence-vault) · [Script](scripts/capture-evidence.sh) · [Evidence](evidence/lab-2-5) |

### Lab 2.3: Compliant S3 bucket on AWS

I built a storage bucket that is encrypted, versioned, closed to the public and logged to a separate bucket.

**Problem I solved:** my first deployment was denied even though I had full access. I traced it to an organization-level policy that blocked the AWS region, then moved the deployment to an allowed region.

**Controls:** SC-28, AC-3, AU-3, AU-6, CM-6

### Lab 2.4: Reusable compliance module on Google Cloud

I built one module and used it for both a dev and a prod configuration. Teams can choose settings such as how long data is kept, but they cannot turn off the security controls.

**Key result:** I tested a production setup with only 30 days of data retention. The module rejected it before anything was created, because production requires at least 365 days.

- [Dev configuration](terraform/primitives/compliant-gcs/main.tf): deployed and checked against the live bucket
- [Prod configuration](terraform/primitives/compliant-gcs-prod/main.tf): planned only
- [Failed test](evidence/lab-2-4/negative-test.txt): output showing the rejected setup

**Controls:** SC-12, SC-13, SC-28, AC-3, AU-11, CM-6

### Lab 2.5: Tamper-resistant evidence vault on AWS

I built a storage vault that locks every file when it is uploaded, and used a script that collects Terraform evidence, records a SHA-256 hash of each file and uploads the bundle.

**Key result:** I tried to delete a locked evidence file with a full-access account, and AWS [refused](evidence/lab-2-5/delete-denied.txt).

**Controls:** AU-9, AU-11, SC-28, AC-3

## What the controls mean

These IDs come from NIST SP 800-53, a security control catalog used by programs such as FedRAMP.

| Control | In plain terms |
|---|---|
| AC-3 | Only authorized people and systems get access |
| AU-3 / AU-6 | Activity is logged with useful detail and can be reviewed |
| AU-9 | Logs and evidence are protected from changes and deletion |
| AU-11 | Records are kept for a required period |
| CM-6 | Systems use approved, consistent settings |
| SC-12 / SC-13 | Encryption keys are managed properly and strong encryption is used |
| SC-28 | Stored data is protected |

## Skills used

- **Infrastructure as code:** Terraform resources, reusable modules and input validation
- **Cloud security:** AWS S3, Google Cloud Storage, Cloud KMS and IAM
- **Compliance automation:** control mapping, machine-readable evidence and checks before deployment

## Repository layout

| Folder | Contents |
|---|---|
| [`terraform/primitives`](terraform/primitives) | Configurations for each lab |
| [`terraform/modules`](terraform/modules) | Reusable modules |
| [`evidence`](evidence) | Plans, test results and configuration records by lab |

## About

These labs follow the [GRC Engineering Club's CGE-P course](https://github.com/GRCEngClub/cgep-labs). The lab designs come from the course. I deployed them, solved the problems I ran into, and added write-ups and extra evidence. More labs will be added as I complete them.
