---
status: accepted
date: 2026-12-15
feature: 3
---

# 0007 — Host the AWS environments with Terraform

Feature: [SnagList](../features/snaglist/03-architecture.md)

## Context

The owner selected organisation-managed UK AWS for live and a separate synthetic test environment. The exercise favours managed services and requires Terraform and GitHub Actions for infrastructure and deployment. Photos must be private and recoverable alongside report data.

## Decision

### Environment and network boundaries

Use AWS London for deployed test and live. Put the deployed exercise in an approved training or non-production account. Put the intended live workload in the organisation's production account boundary, separate from non-production. Reuse existing accounts where suitable. Separate credentials, Terraform state, deployment roles, identity issuers and data stores. Test roles have no access to deploy to live or read live data. The account boundary limits the effect of a mistaken deploy or permission grant and gives the organisation separate cost and policy controls. [AWS account management and separation](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/aws-account-management-and-separation.html)

Within each environment, keep both SPAs and the API in one ECS Fargate service. The network boundary controls traffic to that service and its dependencies. Only the HTTPS load balancer accepts browser traffic. Private tasks accept requests only from the load balancer, and private PostgreSQL accepts connections only from authorised application and migration tasks. The private versioned S3 bucket uses a scoped IAM policy and public access blocking. Provide controlled outbound access for identity discovery and AWS dependencies. Put credentials in Secrets Manager and use separate execution, migration and application permissions. [AWS Fargate task networking](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-task-networking.html)

### Shared Terraform modules and environment configuration

Use separate Terraform root configurations for training test and live that call the same modules for ingress and application deployment, data stores, permissions and operations. A root supplies its account, naming, approved networking, sizing, retention and identity settings. Reference a platform-managed VPC, HTTPS listener and outbound path where they meet the workload's boundaries and the platform owner makes them available. Otherwise the root provisions an environment VPC and the necessary ingress and outbound path. Keep the training network separate from live. The course's AWS workspace network is designed for public-subnet EC2 workspaces and supplies no private workload subnets or NAT, so availability of a suitable SnagList deployment network must be established separately. [Course AWS lab baseline](https://github.com/jamiemitchellconsultants/pencils-down-training/blob/0019e5da186a511e68c2809beaa417993973e989/docs/baseline/aws-lab.md)

Keep TLS, private tasks and data stores, public access blocking, encryption, scoped roles and separated state in both configurations. The ALB and RDS subnet group need subnets in at least two Availability Zones even with one test task and a Single-AZ database. Configure test and live with separately scoped GitHub OIDC roles and encrypted, versioned state with S3 lock files. Review Terraform plans in pull requests and apply through the matching GitHub environment. Promote the tested image digest. Run compatible migrations as one-off tasks and exercise rollback to the previous digest. [ALB subnet requirements](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html) · [RDS subnet group requirements](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html) · [Terraform S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)

### Capacity, resilience and cost

| Concern | Deployed training test | Intended live |
| --- | --- | --- |
| When provisioned | After the first working local slice. One shared, short-lived synthetic environment for deployed acceptance. The AWS workspace, if used, is a place to run Compose. | At live delivery, in the organisation's production boundary in London. |
| Capacity | One small Fargate task and a small Single-AZ RDS for PostgreSQL instance. Keep test sizing fixed and tune it if it impedes acceptance. | At least two tasks distributed across Availability Zones, with autoscaling under load and a Multi-AZ database. Size from measured workload. |
| Recovery | Short backup and log retention, versioned private photo storage, service health checks and a deployment rollback exercise. A failed task or database outage can interrupt the exercise. | Multi-AZ service, database failover and resilient egress. Start with 14 days of database point-in-time recovery and keep photo versions recoverable for at least as long. Rehearse recovery of report-to-photo links in isolation before live. |
| Operations | Basic logs, health checks and cost tags and alerts. Run photo cleanup on demand from the shared application image. Apply, test, roll back and tear down the environment through the training pipeline. | CloudWatch service and database alarms with an operator response, scheduled photo cleanup, release approval, recovery checks and production monitoring. |

First validate Terraform and the delivery flow in CI with Compose, with no AWS workload required. The deployed exercise then uses Terraform, GitHub Actions OIDC, image deployment, HTTPS, real Keycloak sign-in, database migration and the acceptance tests, including uploads to private object storage. These activities use the same module paths and deployment workflow as live. [Course deployed acceptance](https://github.com/jamiemitchellconsultants/pencils-down-training/blob/0019e5da186a511e68c2809beaa417993973e989/student/08-user-acceptance.md)

Estimate London costs for the planned test window and for a full month of live operation once account and network inputs are known. Count running tasks, RDS, the load balancer, any dedicated outbound gateway, data transfer, stored photo versions, logs and backups. Reuse an approved ingress or egress service when it is available. Budget for an ALB and egress in the standalone test plan if it is unavailable. Test teardown removes the chargeable workload resources it owns, including its load balancer or outbound gateway if dedicated. Shared foundations and retained state have independent lifetimes. [AWS Pricing Calculator](https://calculator.aws/) · [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/) · [Elastic Load Balancing pricing](https://aws.amazon.com/elasticloadbalancing/pricing/)

## Consequences

The organisation operates one application service and one managed database per cloud environment. Using the same modules tests the production deployment path with temporary training capacity. Live adds redundancy and operational ownership. Its recovery model covers a single Availability Zone failure and restoration from backups in London. Confirm actual account, network, budget and capacity before the corresponding deployment.

## Alternatives considered

- Managing application and database servers on EC2 would add patching and failover work. The course's EC2 workspaces remain available for local-style Compose exercises.
- Lambda would change the hosting and database connection model between local runs and live. Fargate runs the same container image in both.
- Sharing a live database or bucket with test would weaken the boundary around reports and evidence.
