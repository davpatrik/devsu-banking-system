# Internet Banking System

## Overview

The Internet Banking System provides secure digital banking services through Web and Mobile applications. It enables customers to manage accounts, check balances, execute transfers, make payments, and receive real-time transaction notifications.

The solution follows a **cloud-native, microservices-based architecture**, primarily hosted on Microsoft Azure, with an emphasis on security, scalability, availability, and maintainability.

## Architecture

- **Frontend:** React SPA and React Native Mobile App.
- **API Management:** Azure API Management as the centralized API Gateway.
- **Backend:** Spring Boot microservices deployed on Azure Kubernetes Service (AKS).
- **Security:** OAuth 2.0 / OpenID Connect, token exchange, Zero Trust, and least-privilege access.
- **Messaging:** Apache Kafka for event-driven communication.
- **Observability:** OpenTelemetry for distributed tracing, metrics, and logs.


## Key Architectural Patterns

- Microservices Architecture.
- Event-Driven Architecture (EDA).
- Saga Orchestration for distributed transactions.
- Transactional Outbox and Inbox patterns.
- API Gateway.
- Zero Trust Security.
- High Availability and Disaster Recovery.

## Repository Structure

```text
devsu-banking-system/
├── ADR/                                # Architecture decision records
├── Diagrams/                           # C4 architecture diagrams
├── Investigations/                     # Mainly regulatory compliance and cost assessment
├── TSA/                                # Technology solutions assessment
├── BankingSystem-Design_Document.pdf   # Main deliverable
└── README.md
```
