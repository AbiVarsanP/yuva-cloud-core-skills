# AWS Core Services

## Amazon EC2
Elastic Compute Cloud provides virtual servers. Important concepts include instances, AMIs, instance types, key pairs, security groups and EBS volumes.

Practical learning evidence: Inspected existing EC2 instances using AWS CLI, identified instance state and type, examined an Amazon Linux 2023 AMI, Availability Zone, IP configuration and SSH security-group rule.

## Amazon S3
Simple Storage Service provides scalable object storage. Data is stored in buckets as objects. Important concepts include bucket policies, versioning, encryption and lifecycle rules.

Learning focus: Bucket creation, object upload/download, access permissions and storage protection.

## AWS IAM
Identity and Access Management controls access to AWS resources using users, groups, roles and policies.

Practical learning evidence: Root and IAM MFA, administrative group, S3 read-only user, managed policies, inline permissions and policy simulator exercises.

## Amazon VPC
Virtual Private Cloud provides an isolated network in AWS. Key components include CIDR ranges, subnets, route tables, internet gateways, NAT gateways and security groups.

Practical learning evidence: Created and inspected VPC and subnet configurations and practised public/private network architecture.

## Amazon RDS
Relational Database Service provides managed relational databases.

Practical learning evidence: PostgreSQL RDS exercises, database connectivity from EC2 and security-group configuration for database access.

## AWS Lambda
Lambda runs code in response to events without requiring users to manage servers.

Concepts studied: Functions, triggers, execution roles, runtime environments and event-driven architecture.

## Amazon CloudWatch
CloudWatch collects metrics and logs and supports alarms for monitoring AWS resources and applications.

Concepts studied: Metrics, logs, dashboards, alarms and operational monitoring.

## Example architecture
A web application can run on EC2 in a VPC, store relational information in RDS, store uploaded files in S3 and use IAM for permissions. CloudWatch can monitor application and infrastructure metrics.

## Key takeaway
AWS services work together to build scalable, secure and manageable cloud applications.
