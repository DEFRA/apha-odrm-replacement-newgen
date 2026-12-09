# apha-odrm-replacement-newgen

## About ODRM

ODRM (Overseas Disease Risk Management) is an APHA (Animal and Plant Health Agency) system used to manage and assess disease risk associated with the import of animals, animal products, and other regulated goods from overseas. This repository contains the next-generation replacement of the existing ODRM system.

## Project Background

The current ODRM system is being replaced to modernize the technology stack, improve maintainability, and align with DEFRA's wider digital transformation strategy. This repository (`apha-odrm-replacement-newgen`) hosts the codebase for the replacement solution.

## Goals

- Replace the legacy ODRM application with a modern, maintainable solution.
- Improve performance, scalability, and reliability of risk assessment workflows.
- Align with DEFRA engineering standards and cloud-native practices.

## To-Be Solution Architecture

We are replacing the on-prem IBM Content Manager and IBM Records Manager with Newgen RMS and Newgen OmniDocs. The scope of this project is the Newgen integration points within ODRM:

- **Newgen RMS (JBoss)** - records storage, archiving, disposal & audit.
- **Newgen OmniDocs (JBoss)** - document & metadata management (ECM).
- **Newgen REST API** - exposes document operations consumed by Pega, including:
  - Declare document as record
  - Get document
  - Get document metadata
  - Search for document
  - Update document metadata
  - Delete document
  - Store document
  - Retrieve document
  - Update item
- **Newgen WebAPI** - document viewing & retrieval for Pega Infinity (CAM).
- Hosted on **AWS EC2** running **Red Hat JBoss Enterprise Application Platform**.

### Surrounding Components (not in scope)

- **Pega Infinity 25.1 (CAM)** - case management, with inbuilt PEGA Email and Outbound Email components.
- **Microsoft Entra ID (OIDC)** - SSO/authentication for RM users/admins accessing the RM Client.
- **Email Gateway (MS Exchange)** - sends/receives email notifications.
- **AWS services** - IAM, Secrets Manager, S3, EC2, PostgreSQL on RDS, Amazon CloudWatch.

## Getting Started

More detailed setup instructions, architecture documentation, and contribution guidelines will be added as the project progresses.
