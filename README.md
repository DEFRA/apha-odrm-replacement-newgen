# SAM ODRM (Operational Document and Records Management) Replacement — Newgen Solution

This repository supports the Newgen implementation and integration activities of the Defra SAM ODRM (Operational Document and Records Management) replacement programme for the Defra Animal and Plant Health Agency (APHA).

**Source status:** Architecture and environment details are based on the project HLD/HLSA (Defra HLSA - Newgen ODRM Replacement) materials and the supporting requirements documents in this workspace. Where the source documents differ or leave items unresolved, those items are identified as open decisions below.

## Project Objectives

- Replace legacy IBM Content Manager document management capabilities with Newgen OmniDocs.
- Replace legacy IBM Records Manager records management capabilities with Newgen RMS.
- Retire bespoke IBM/ODRM integration components where native Pega and Newgen capabilities provide a simpler supported alternative.
- Improve maintainability, reliability, scalability, security and operational supportability.
- Integrate Pega Infinity 25.1 with Newgen through supported REST APIs.
- Preserve documents, records, metadata, relationships and governance information during migration with validation and reconciliation.
- Align deployment and operations with applicable Defra engineering and AWS cloud standards.

## Solution Summary

| Area | Target state |
|---|---|
| ECM | Newgen OmniDocs 12.2 |
| Records management | Newgen RMS 5.0 |
| Application server | JBoss EAP 8.0 Update 3 |
| Java runtime | OpenJDK 17, 64-bit |
| Database | PostgreSQL 17.2 on Amazon RDS |
| Document storage | Amazon S3 |
| Compute | Two EC2 instances per environment, hosted in private subnets |
| API | Newgen REST API / WebAPI |
| Case management | Pega Infinity 25.1 |
| Integration | Newgen REST APIs and Newgen WebAPI |
| Identity | Microsoft Entra ID / OIDC for RM web access |
| Migration | RapidPro ETL |
| Monitoring | Amazon CloudWatch |
| Secrets | AWS Secrets Manager |

## Target Architecture

```
Defra AWS — Newgen environment
└── Private application subnets
    ├── Pega Infinity 25.1 (Case management)
    │     └── HTTPS REST API ──► ALB / optional NLB (TLS 1.2+)
    ├── Microsoft Exchange (Email gateway)
    │     └── Email notification / correspondence
    ├── EC2 1 — JBoss EAP 8.0 (Newgen API / OmniDocs / RMS)
    ├── EC2 2 — JBoss EAP 8.0 (Newgen API / OmniDocs / RMS)
    ├── PostgreSQL 17.2 RDS (metadata and records)
    ├── Amazon S3 (document content)
    ├── AWS Secrets Manager
    ├── Amazon CloudWatch
    └── AWS IAM
```

Detailed architecture information is available in Solution-Architecture.md.

## Key Workflows

### Pega calls Newgen

1. Pega resolves the REST Connector and authentication profile.
2. Pega sends an HTTPS request to the Newgen WebAPI through the ALB or approved private network route.
3. Newgen validates the caller, processes the request, and accesses OmniDocs/RMS.
4. Metadata is read or written in PostgreSQL RDS.
5. Document content is read or written in Amazon S3.
6. Pega receives the API response and continues the case or correspondence workflow.

Newgen operations include:

- Store, retrieve and update documents.
- Get document metadata and search for documents.
- Declare a document as a record.
- Delete documents where authorised.

Configuration and open integration decisions are documented in Pega-Calling-Newgen-WebAPI.md.

### Migration from IBM ODRM

```
On-premises ODRM
    │
    │ documents, metadata and mail items
    ▼
RapidPro ETL - AWS Shared Services
    │
    │ extract, transform and stage
    ▼
Newgen REST API
    │
    ├──► PostgreSQL RDS: metadata and records
    │
    └──► Amazon S3: document content
```

RapidPro migrates data and files from on-premises ODRM, stages transformed records, calls the Newgen API, and provides reconciliation output for validation and acceptance.

## AWS Infrastructure

Each environment is provisioned by the Cloud Centre of Excellence (CCoE) and should use separate accounts/VPCs and least-privilege identities unless a Defra-approved shared pattern is specified.

| Component | Purpose |
|---|---|
| Amazon VPC | Environment-specific network boundary |
| Private subnets | Host EC2, RDS and internal application resources |
| ALB | Preferred HTTPS entry point for the REST API and application access |
| Optional NLB | Static IP or required L4 routing; use only when the approved design requires it |
| EC2 | Host JBoss EAP, Newgen OmniDocs, RMS and REST API |
| RDS PostgreSQL | Store metadata and records data |
| S3 | Store actual document content |
| Secrets Manager | Store database and application credentials |
| CloudWatch | Collect logs, metrics and alarms |
| IAM | Provide least-privilege service identities |
| KMS | Encrypt data at rest and support key management |

## Environment Strategy

| Environment | Purpose | Availability pattern |
|---|---|---|
| Dev | Development and unit testing | Cost-efficient, usually Single-AZ |
| Test/SIT | Functional, integration and system testing | Mirrors Dev/Test dependencies |
| Training | Representative user training with masked or synthetic data | Isolated from live records |
| Pre-Prod/UAT | Acceptance, performance and production-like testing | Prefer Multi-AZ and production-like sizing |
| Prod | Live operations | Multi-AZ for application and database availability |

The environment requirements and CCoE activities are documented in Environments.md.

## Security and Compliance

- EC2 and RDS instances are placed in private subnets and do not have public IP addresses.
- HTTPS/TLS 1.2 or higher is required for external and cross-environment service communication.
- S3 content, RDS storage and EC2 volumes use approved encryption at rest.
- Database and API credentials are stored in Secrets Manager or the approved Pega credential store.
- Credentials are never committed to source control or maintained in plain-text configuration.
- IAM and security groups follow least privilege and explicit source allowlisting.
- CloudWatch, CloudTrail, AWS Config and GuardDuty are used to support monitoring, audit and threat detection.
- MFA and role-based access are required for privileged and application access.
- Backups and recovery procedures must be defined and tested.
- Sensitive or production data must not be supplied to unapproved AI or external processing services.

## Identity and Access

- Pega-to-Newgen authentication is to be confirmed as OAuth2 client credentials, API key or mTLS.
- RM User and RM Admin access to the RMS browser interface is designed around Microsoft Entra ID OIDC/SSO.
- OIDC redirect URIs, claims, role mappings and break-glass accounts must be confirmed and tested.
- Pega, Newgen and migration service accounts should be separate and approved by the owning teams.

Identity details are maintained in ODRM-OIDC-Configuration.md.

## Operational Requirements

- Newgen Application logs and EC2/JBoss metrics should be sent to CloudWatch.
- Alerts should cover failed API calls, authentication failures, elevated latency, EC2/JBoss health and RDS health.
- Backup, restore and failover procedures must be documented and tested.
- Handover should include endpoints, ARNs, IDs, credentials references, DNS names, runbooks and support contacts.
- Production changes should follow Defra change, security, availability and governance processes.

## Open Design Decisions

The following items require confirmation before implementation is complete:

1. Confirm the Pega-to-Newgen authentication mechanism.
2. Confirm the final Newgen REST API & WebAPI specification and endpoint paths.
3. Confirm VPC connectivity: peering, Transit Gateway, PrivateLink or an approved private/public route.
4. Confirm whether the load-balancer pattern requires ALB only or ALB in front of NLB.
5. Confirm the Newgen OIDC configuration, redirect URI, claims and role mapping.
6. Confirm EC2, RDS and S3 sizing based on concurrent users and document/record volume.
7. Confirm the CCoE-approved RHEL AMI and exact Linux distribution.
8. Confirm the exact Newgen OmniDocs 12.2 build and RMS package.
9. Confirm RDS backup retention, RPO/RTO, S3 lifecycle and record-retention requirements.
10. Confirm hardened installation procedures for Pre-Prod and Prod.
11. Confirm migration reconciliation rules and formal business sign-off process.
12. Complete and approve the operational runbooks and support model.

## Glossary

| Acronym | Full form |
|---|---|
| ALB | Application Load Balancer |
| AMI | Amazon Machine Image |
| APHA | Animal and Plant Health Agency |
| API | Application Programming Interface |
| ARN | Amazon Resource Name |
| AWS | Amazon Web Services |
| CCoE | Cloud Centre of Excellence |
| DNS | Domain Name System |
| EAP | Enterprise Application Platform |
| EC2 | Elastic Compute Cloud |
| ECM | Enterprise Content Management |
| ETL | Extract, Transform, Load |
| HTTPS | Hypertext Transfer Protocol Secure |
| IAM | Identity and Access Management |
| IBM | International Business Machines |
| KMS | Key Management Service |
| mTLS | Mutual Transport Layer Security |
| NLB | Network Load Balancer |
| ODRM | Operational Document and Records Management |
| OIDC | OpenID Connect |
| RDS | Relational Database Service |
| REST | Representational State Transfer |
| RHEL | Red Hat Enterprise Linux |
| RMS | Records Management System |
| RPO | Recovery Point Objective |
| RTO | Recovery Time Objective |
| S3 | Simple Storage Service |
| SIT | System Integration Testing |
| TLS | Transport Layer Security |
| UAT | User Acceptance Testing |
| VPC | Virtual Private Cloud |
