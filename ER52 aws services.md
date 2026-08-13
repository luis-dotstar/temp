# AWS services used by the dotstar DX platform

**Compiled 2026-08-13** by inventorying actual imports — CDK service modules
across `dotstar-iac-shared/src` and `dotstar-dx-platform`, plus `@aws-sdk/client-*`
usage in runtime code. It is what the code uses, not what an architecture
diagram says it uses.

**Scope note.** Most infrastructure now lives in `dotstar-iac-shared` (the
per-tenant CDK constructs); `dotstar-dx-platform` composes those into tenant
stacks and holds the runtime handlers. Both were scanned.

## Compute

| Service | Where | Notes |
|---|---|---|
| **Lambda** | Everywhere | The dominant compute model — every connector, the dispatch router, the API handlers, the agent backend. Bundled via `lambda-nodejs`. |
| **ECS Fargate** | `postgrest.construct.ts` | **Only** long-running compute in the platform. Runs PostgREST (container port 3000) in front of RDS. Cluster, task definition, and service, with separate execution and task roles. |
| **ElastiCache** | `n8n-hosted.construct.ts` | Present in iac-shared but **not wired into any dotstar tenant stack** — the optional n8n orchestration upgrade. Listed for completeness; not deployed. |

## Data stores

| Service | Where | Notes |
|---|---|---|
| **RDS for PostgreSQL** | `postgrest.construct.ts` | PostgreSQL **16**, single instance (not Aurora), in `PRIVATE_ISOLATED` subnets. Encrypted at rest with the tenant KMS key, 20 GB default, Multi-AZ forced on in production. This is the dx-db operational data store. |
| **S3** | Multiple | Payload/object storage, SPA static assets, and TLS/access logs. |
| **DynamoDB** | `ws-control-plane.construct.ts` | One table — WebSocket connection tracking for the agent's real-time channel. |

## Messaging and eventing

| Service | Notes |
|---|---|
| **SQS** | Outbound delivery queues, one per protocol (sftp/api/…), plus DLQs. |
| **EventBridge** | Platform event bus — payload status changes, dispatch triggers. |
| **SNS** | Alerting/notification fan-out (with subscriptions). |
| **SES / SES v2** | The email connector: outbound delivery and inbound receipt rules (`ses-actions`). |

## API and edge

| Service | Notes |
|---|---|
| **API Gateway (REST)** | core-api and mapper-api — the SPA's backends. |
| **API Gateway v2 (HTTP + WebSocket)** | The agent API and the agent WebSocket control plane. |
| **CloudFront** | SPA distribution (two per tenant: benefits-app and tenant-mgmt), with S3 origins. |
| **Application Load Balancer (ELBv2)** | Internal-only (`internetFacing: false`) ALB fronting the PostgREST Fargate service. ⚠️ Listener is **plaintext HTTP** unless a certificate is supplied, and our tenant builder deliberately omits one — TLS here is a known follow-up. |
| **AWS WAF v2** | Attached to the core-api and mapper-api gateways. |
| **ACM** | TLS certificates for the CloudFront/API custom domains. |
| **Route 53** | Hosted-zone records and alias targets for tenant domains. |

## Security and identity

| Service | Notes |
|---|---|
| **IAM** | Roles/policies throughout — least-privilege per Lambda, per task. |
| **KMS** | Customer-managed keys encrypting RDS storage, secrets, SQS, and log groups. |
| **Secrets Manager** | The dx-db JWKS (combined Auth0 RS256 + platform HS256 service key), the RDS master secret, and connector credentials. Rotation via AWS's `SecretRotation`; **rotation cannot be disabled in production**. |
| **SSM Parameter Store** | Non-secret runtime configuration and secret *pointers* (the `*_PARAMETER` convention). |
| **STS** | Runtime `AssumeRole` for cross-account S3 delivery into customer buckets. |
| **AWS Signer** | Lambda code-signing configuration types. |

## Networking

Provisioned through `aws-ec2` constructs rather than a distinct service:

- **VPC** with a three-tier subnet layout — public, private-with-egress, and `PRIVATE_ISOLATED` for the data tier
- **Security groups** — separate SGs for RDS, the Fargate task, and the ALB
- **Interface VPC endpoints** ×5: ECR API, ECR Docker, Secrets Manager, CloudWatch Logs, KMS
- **Gateway VPC endpoint** for S3
- **NAT** for egress from the private tier

The endpoints exist so PostgREST tasks in isolated subnets can pull images and
read secrets without internet egress.

## Observability

| Service | Notes |
|---|---|
| **CloudWatch Logs** | All Lambda and ECS logs, KMS-encrypted. |
| **CloudWatch** | Custom metrics and per-tenant dashboards (the `monitoring` stack). |
| **X-Ray** | Distributed tracing via Lambda Powertools' `Tracer` (12 modules). |

## AI

| Service | Notes |
|---|---|
| **Amazon Bedrock** | `bedrock-runtime` — the agent backend's model calls. |

## Registry and deployment

| Service | Notes |
|---|---|
| **ECR** | The PostgREST image is pulled by registry URI. ⚠️ **No ECR repository is created by the construct** — the image reference is passed in. Mirroring the dx-db image from GHCR into ECR is outstanding work. |
| **CloudFormation** | Every stack is CDK-synthesized CloudFormation. |