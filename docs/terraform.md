# Terraform and Infrastructure as Code

## What is Terraform?
Terraform is an Infrastructure as Code tool used to define, provision and manage infrastructure through configuration files.

## Main concepts
- Provider: Plugin that interacts with a platform such as AWS.
- Resource: Infrastructure object managed by Terraform.
- Variable: Input value used in configuration.
- Output: Value displayed after operations.
- State: Records the infrastructure managed by Terraform.
- Plan: Previews proposed infrastructure changes.
- Apply: Executes approved changes.
- Destroy: Removes resources managed by the configuration.

## Typical workflow
1. Write configuration files.
2. Run terraform init.
3. Run terraform validate.
4. Run terraform plan.
5. Review the proposed changes.
6. Run terraform apply when ready.
7. Inspect resources and clean up when appropriate.

## Example resource
resource "aws_vpc" "learning_vpc" {
  cidr_block = "10.0.0.0/16"
}

## Practical learning evidence
Created AWS infrastructure with Terraform, including VPC and subnet resources. Practised planning, applying, inspecting state and destroying test resources.

## Best practices
Review plans before applying, protect state files, avoid hardcoding secrets, use variables, keep configurations organized and clean up test infrastructure.

## Key takeaway
Terraform makes infrastructure repeatable, reviewable and easier to manage through code.
