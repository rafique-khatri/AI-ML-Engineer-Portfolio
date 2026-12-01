# AI-Data-Analyst-Agent

## Overview
AI Data Analyst Agent converts natural language questions into SQL, analytics, forecasts and executive insights.

## Business Problem
Organizations need scalable AI solutions that reduce manual effort and improve decision-making.

## Solution Architecture
Users -> API Layer -> AI Orchestration -> Data Layer -> Monitoring

## Key Features
- Enterprise-grade architecture
- Docker-ready deployment
- Cloud-native Azure/AWS design
- Security and observability
- CI/CD support

## Repository Structure
```text
/docs
/architecture
/src
/tests
/deployment
/demo
README.md
```

## Tech Stack
Python, FastAPI, LangGraph, OpenAI/Azure OpenAI, PostgreSQL, Vector Database, Docker, Kubernetes.

## Azure Architecture
Users -> Azure Front Door -> API Management -> Azure OpenAI -> Azure AI Search -> Cosmos DB -> Application Insights

## AWS Architecture
Users -> API Gateway -> Lambda/EKS -> Amazon Bedrock -> OpenSearch -> DynamoDB -> CloudWatch

## Sample Datasets
Synthetic sales, CRM, finance, operations and support datasets.

## Roadmap
Phase 1 MVP
Phase 2 Enterprise Features
Phase 3 Agentic AI Enhancements

## License
MIT

# Mermaid Architecture
flowchart LR

A[Business User]
B[FastAPI Gateway]
C[LLM Agent]
D[SQL Generator]
E[PostgreSQL]
F[Analytics Engine]
G[Forecast Engine]
H[Dashboard Generator]
I[Executive Insights]

A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
G --> H
H --> I

name: CI-CD

on:
  push:
    branches: [main]

jobs:
  build-test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - run: pip install -r requirements.txt

      - run: pytest

      - run: docker build -t ai-data-analyst-agent .

      """AI-Data-Analyst-Agent
│
├── docs
├── architecture
├── src
├── tests
├── deployment
├── demo
├── datasets
├── notebooks
├── Dockerfile
├── docker-compose.yml
└── README.md"""