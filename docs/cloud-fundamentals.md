# Cloud Computing Fundamentals

## What is cloud computing?
Cloud computing provides computing resources such as servers, storage, databases and networking through the internet. Users can provision resources when needed instead of purchasing and maintaining all physical infrastructure.

## Benefits
- Scalability: Resources can grow or shrink according to demand.
- Cost efficiency: Pay for the resources used.
- Availability: Deploy workloads across multiple Availability Zones.
- Flexibility: Access services from different locations.
- Managed services: Providers operate many underlying infrastructure components.

## Cloud service models

### Infrastructure as a Service (IaaS)
Provides virtual machines, storage and networking. The customer manages the operating system and applications.
Example: Amazon EC2.

### Platform as a Service (PaaS)
Provides a managed application platform. Developers focus mainly on application code and configuration.
Example: AWS Elastic Beanstalk.

### Software as a Service (SaaS)
Provides ready-to-use software over the internet.
Example: Gmail.

## Deployment models
- Public cloud: Cloud infrastructure operated by a provider and offered to multiple customers.
- Private cloud: Cloud infrastructure dedicated to one organization.
- Hybrid cloud: Combines private infrastructure with public cloud services.

## AWS global infrastructure
- Region: A separate geographic area where AWS operates infrastructure.
- Availability Zone: An isolated location within a Region.
- Edge location: Infrastructure used to deliver content with lower latency.

## Example architecture
A web application can run on EC2, store files in S3, use RDS for relational data, and use IAM to control access.

## Key takeaway
Service models describe what level of service is provided. Deployment models describe how the cloud infrastructure is made available.
