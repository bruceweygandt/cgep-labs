# Compliant GCS Bucket Module

This Terraform module creates a Google Cloud Storage bucket with its security controls built in. Consumers choose business settings such as environment and retention. They cannot turn the controls off.

| Control | How the module enforces it |
|---|---|
| SC-12 | Creates a customer-managed encryption key in Cloud KMS |
| SC-13 / SC-28 | Encrypts data at rest with that key, which rotates every 90 days |
| AC-3 | Uniform bucket-level access, with public access blocked |
| AU-11 | Retention policy, with at least 365 days required for prod |
| CM-6 | Four required labels that consumers cannot remove |

## How I tested it

- **Dev (30 days):** planned and applied
- **Prod (365 days):** planned only
- **Negative test (prod with 30 days):** rejected by `terraform plan` before anything was created

Evidence is in `evidence/lab-2-4/`.

## Limitations

- The retention policy is not locked, so an administrator can still change it. A real production bucket may need a locked policy.
- In the attestation, `encryption_algorithm` is fixed text and `retention_period_days` repeats the input. Check the live bucket to confirm what was deployed.
