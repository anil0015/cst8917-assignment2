# Serverless Service Alternatives Report  
Course: CST8917 – Serverless Applications  
Student: Abijith Anil  

---

## Overview

This report compares serverless services across Microsoft Azure, Amazon Web Services (AWS), and Google Cloud Platform (GCP). The goal is to understand how different cloud providers offer similar capabilities for building scalable, event-driven applications.

---

## Why Serverless?

Serverless computing allows developers to build and run applications without managing infrastructure.

Benefits:
- No server management  
- Automatic scaling  
- Pay-per-use pricing  
- Faster development  

---

# Core Service Comparisons

---

## 1. Serverless Compute

| Feature | Azure Functions | AWS Lambda | Google Cloud Functions |
|---|---|---|---|
| Type | Event-driven compute | Event-driven compute | Event-driven compute |
| Triggers | HTTP, Queue, Timer, Event Grid | API Gateway, S3, SQS | HTTP, Pub/Sub, Storage |
| Scaling | Automatic | Automatic | Automatic |
| Monitoring | Azure Monitor | CloudWatch | Cloud Monitoring |

Insight:  
Azure is developer-friendly with bindings, AWS is mature and widely used, and GCP is simple and easy to use.

---

## 2. Workflow Orchestration

| Feature | Durable Functions | AWS Step Functions | Google Workflows |
|---|---|---|---|
| Type | Code-based workflows | Visual workflows | YAML-based workflows |
| Patterns | Fan-out, chaining | Parallel, sequential | API orchestration |
| State | Managed | Managed | Managed |

Insight:  
AWS Step Functions is strong for enterprise workflows, while Azure Durable Functions is easier for developers.

---

## 3. Event Messaging Systems

| Feature | Azure Service Bus | AWS SQS + SNS | Google Pub/Sub |
|---|---|---|---|
| Messaging Type | Queue + Topics | Queue + Pub/Sub | Pub/Sub |
| Reliability | High | High | High |
| Ordering | Supported | FIFO available | Limited |

Insight:  
Azure Service Bus is enterprise-grade, AWS splits features, and GCP focuses on simplicity.

---

## 4. Event Routing

| Feature | Azure Event Grid | AWS EventBridge | Google Eventarc |
|---|---|---|---|
| Purpose | Event routing | Event bus | Event routing |
| Filtering | Advanced | Rule-based | Trigger-based |
| Integration | Azure services | AWS + SaaS | GCP services |

Insight:  
EventBridge is best for integrations, while Event Grid is simpler for Azure environments.

---

## 5. Event Streaming / Big Data

| Feature | Azure Event Hubs | AWS Kinesis | Google Pub/Sub |
|---|---|---|---|
| Use Case | Streaming data | Streaming data | Messaging + streaming |
| Scaling | Partitions | Shards | Auto |
| Analytics | Strong Azure integration | Strong AWS tools | BigQuery integration |

Insight:  
Kinesis gives more control, Event Hubs integrates well with Azure analytics, and Pub/Sub is easiest to use.

---

# Additional Services

---

## 6. API Management

| Feature | Azure API Management | AWS API Gateway | Google API Gateway |
|---|---|---|---|
| Purpose | Manage APIs | Expose APIs | Manage APIs |
| Security | OAuth, JWT | IAM, Cognito | IAM |
| Monitoring | Built-in | CloudWatch | Cloud Monitoring |

Insight:  
AWS API Gateway is widely used, while Azure provides strong enterprise API tools.

---

## 7. Serverless Containers

| Feature | Azure Container Apps | AWS Fargate | Google Cloud Run |
|---|---|---|---|
| Type | Container-based serverless | Serverless containers | Serverless containers |
| Scaling | Auto | Auto | Auto |
| Use Case | Microservices | Containers without servers | HTTP apps |

Insight:  
Cloud Run is simplest, Fargate is powerful, and Azure integrates well with its ecosystem.

---

## 8. Storage (Serverless Data Layer)

| Feature | Azure Blob Storage | AWS S3 | Google Cloud Storage |
|---|---|---|---|
| Type | Object storage | Object storage | Object storage |
| Scaling | Unlimited | Unlimited | Unlimited |
| Use Case | Files, backups | Static hosting, storage | Data storage |

Insight:  
All are similar, but AWS S3 is the most mature and widely used.

---

# Pricing Overview

| Model | Azure | AWS | GCP |
|---|---|---|---|
| Compute | Pay per execution | Pay per execution | Pay per execution |
| Messaging | Pay per operation | Pay per request | Pay per data |
| Streaming | Throughput units | Shards | Data volume |

Insight:  
All providers use pay-as-you-go pricing, but costs vary based on usage.

---

# Strengths Comparison

| Platform | Strength |
|---|---|
| Azure | Strong developer experience and integration |
| AWS | Largest ecosystem and flexibility |
| GCP | Simplicity and strong data services |

---

# Conclusion

Azure, AWS, and GCP all offer powerful serverless services, but each has its strengths:

- Azure is best for developer productivity and Microsoft integration  
- AWS is best for scalability and enterprise use  
- GCP is best for simplicity and data-focused applications  

The right choice depends on project requirements, team experience, and cost considerations.

---

# References

- Microsoft Azure Documentation  [https://learn.microsoft.com/en-us/azure/?product=popular]
- AWS Documentation  [https://aws.amazon.com] 
- Google Cloud Documentation  [https://docs.cloud.google.com/docs]
