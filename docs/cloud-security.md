# Cloud Security and Best Practices

## Shared responsibility
Cloud security is shared between the cloud provider and the customer. The provider secures the underlying cloud infrastructure, while customers remain responsible for areas such as identity permissions, data protection and application configuration according to the service used.

## IAM and least privilege
Grant only the permissions required for a task. Use roles and policies carefully, enable MFA and avoid unnecessary long-lived credentials.

## Network security
- Restrict security-group inbound rules.
- Avoid exposing administrative ports to all IP addresses.
- Use private subnets for resources that do not need direct public access.
- Allow only required application and database traffic.

## Data protection
Use encryption at rest and in transit. Protect credentials and never commit access keys, passwords or tokens to Git repositories.

## Practical learning evidence
Configured root and IAM MFA, created IAM groups and users, tested S3 read-only permissions, explored inline permissions and inspected EC2 SSH security-group rules.

## Security checklist
- Enable MFA.
- Follow least privilege.
- Restrict network access.
- Encrypt sensitive data.
- Protect secrets.
- Review logs and permissions.
- Remove unused resources.

## Key takeaway
Security should be considered throughout the design, deployment and operation of cloud infrastructure.
