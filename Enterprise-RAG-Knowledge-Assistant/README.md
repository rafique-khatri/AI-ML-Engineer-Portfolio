# Enterprise-RAG-Knowledge-Assistant

## Overview
Enterprise knowledge assistant using RAG, vector search and citations.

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

# Mermaid Diagrams----
"""flowchart TD

A[PDF DOCX SharePoint]
B[Document Loader]
C[Chunking]
D[Embeddings]
E[Vector Store]
F[RAG Engine]
G[LLM]
H[Answer + Citations]

A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
G --> H"""

name: RAG Pipeline

on:
  push:
    branches: [main]

jobs:
  test-rag:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - run: python -m pip install -r requirements.txt

      - run: pytest tests/

      - run: docker build -t enterprise-rag .

      """AZURE ARCHITECTURE"""
Users
 ↓
Azure Front Door
 ↓
API Management
 ↓
Azure OpenAI
 ↓
Azure AI Search
 ↓
Cosmos DB
 ↓
Application Insights