# AWS GenAI DevOps & Governance Lab

![Project Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![Python](https://img.shields.io/badge/Python-3.14-blue)
![AWS](https://img.shields.io/badge/Cloud-AWS-orange)
![Focus](https://img.shields.io/badge/Focus-GenAI%20%7C%20DevOps%20%7C%20Governance-green)

## 📌 Project Overview

This repository documents my hands-on learning journey in
Generative AI (GenAI), AWS cloud services, DevOps automation,
and AI governance.

The objective is to progressively design, develop, deploy,
monitor, and govern GenAI-powered applications using
modern cloud-native engineering practices.

Rather than focusing only on theoretical concepts, this
project emphasizes practical implementation, experimentation,
troubleshooting, security, and operational best practices.

The lab is developed using GitHub Codespaces to provide
a reproducible development environment.

---

## 🎯 Project Objectives

The primary objectives of this project are:

1. Understand Generative AI fundamentals and Large Language Models.
2. Explore Amazon Bedrock and foundation model capabilities.
3. Develop Python-based GenAI applications.
4. Implement prompt engineering techniques.
5. Explore Retrieval-Augmented Generation (RAG).
6. Build AI-powered DevOps troubleshooting assistants.
7. Integrate GenAI applications with CI/CD pipelines.
8. Containerize and deploy applications using Docker and Kubernetes.
9. Implement monitoring, logging, and observability.
10. Explore AI security, governance, and cost optimization.

---

## 🏗️ Target Architecture

The following represents the planned architecture.

```text
                    User / DevOps Engineer
                              |
                              v
                       API Interface
                              |
                              v
                    Python Application
                              |
                +-------------+-------------+
                |                           |
                v                           v
          Amazon Bedrock             Knowledge Retrieval
                |                           |
                v                           v
          Foundation Model           DevOps Runbooks
                |                           |
                +-------------+-------------+
                              |
                              v
                       AI Response
                              |
                              v
                     Validation Layer
                              |
                              v
                           User
```

Future iterations may incorporate:

- Amazon Bedrock
- AWS IAM
- AWS Lambda
- Amazon API Gateway
- Amazon CloudWatch
- Amazon S3
- Vector databases
- Docker
- Kubernetes
- GitHub Actions
- Terraform

> Note: This architecture represents the intended project direction.
> These components are not all implemented yet.

---

## 🛠️ Technology Stack

### Current Development Environment

| Technology | Purpose |
|---|---|
| GitHub | Source code management |
| GitHub Codespaces | Cloud-based development environment |
| Git | Version control |
| Python 3.14.2 | Application development |
| Python venv | Virtual environment management |
| pip | Python package management |
| Markdown | Technical documentation |

### Planned Technologies

| Technology | Planned Usage |
|---|---|
| Amazon Bedrock | Foundation model inference |
| AWS IAM | Access management |
| Amazon S3 | Document storage |
| AWS Lambda | Serverless execution |
| Amazon CloudWatch | Monitoring and logging |
| Docker | Application containerization |
| Kubernetes | Container orchestration |
| GitHub Actions | CI/CD automation |
| Terraform | Infrastructure as Code |
| Vector Database | Semantic search for RAG |
| Python Testing Frameworks | Automated testing |

---

## 📂 Repository Structure

```text
aws-genai-devops-governance-lab/
|
|-- app/
|   |-- __init__.py
|
|-- docs/
|
|-- examples/
|
|-- infrastructure/
|
|-- tests/
|   |-- __init__.py
|
|-- requirements.txt
|-- README.md
|-- .gitignore
```

### Directory Explanation

| Directory | Purpose |
|---|---|
| app/ | GenAI application source code |
| docs/ | Learning notes and implementation documentation |
| examples/ | Experimental scripts and examples |
| infrastructure/ | Infrastructure as Code configurations |
| tests/ | Automated tests |
| requirements.txt | Python dependencies |
| README.md | Project documentation |
| .gitignore | Files excluded from version control |

---

## 🚀 Getting Started

### Prerequisites

- GitHub account
- GitHub Codespaces or compatible Python development environment
- Python
- Git

AWS credentials are not required for the initial local exercises.

### Step 1: Clone the Repository

```bash
git clone https://github.com/praveenkumarchilakala-aanjaneya/aws-genai-devops-governance-lab.git

cd aws-genai-devops-governance-lab
```

### Step 2: Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 3: Activate the Virtual Environment

For Linux or GitHub Codespaces:

```bash
source .venv/bin/activate
```

### Step 4: Verify Python

```bash
python --version
```

### Step 5: Upgrade pip

```bash
python -m pip install --upgrade pip
```

### Step 6: Install Dependencies

```bash
python -m pip install -r requirements.txt
```

The dependency file will be updated as the project evolves.

---

## 📚 Learning Roadmap

This project follows an incremental, hands-on learning approach.

| Day | Topic | Status |
|---|---|---|
| Day 01 | GenAI Fundamentals and Environment Setup | In Progress |
| Day 02 | Amazon Bedrock Fundamentals | Planned |
| Day 03 | Python GenAI Application | Planned |
| Day 04 | GenAI for DevOps Troubleshooting | Planned |
| Day 05 | RAG Fundamentals | Planned |
| Day 06 | Embeddings and Vector Search | Planned |
| Day 07 | RAG Application Development | Planned |
| Day 08 | Prompt Engineering | Planned |
| Day 09 | AI Agents and Tool Integration | Planned |
| Day 10 | GenAI Security and Governance | Planned |

Additional modules will cover CI/CD, infrastructure,
deployment, monitoring, and cost optimization.

---

## 🧠 Core GenAI Concepts

The project explores the following concepts:

### Generative AI

AI systems capable of generating content such as text,
code, images, and documentation.

### Large Language Models

Models trained to process and generate natural language.

### Prompt Engineering

Designing effective instructions to guide model responses.

### Tokens

Units of text processed by language models.

### Hallucinations

Incorrect or unsupported information generated by AI models.

### Retrieval-Augmented Generation

A technique that retrieves external knowledge and provides
it as context for generating responses.

### Embeddings

Numerical representations of content used in semantic search.

### AI Agents

Systems that use AI models and tools to perform tasks.

---

## 🔍 Planned Practical Use Cases

### 1. Kubernetes Troubleshooting Assistant

Analyze Kubernetes errors and generate troubleshooting
recommendations.

Example:

```text
Input:
Pod status: CrashLoopBackOff
Reason: OOMKilled

Expected Output:
- Explanation of observed symptoms
- Possible root causes
- Investigation commands
- Recommended remediation options
```

### 2. DevOps Log Analysis Assistant

Analyze application and infrastructure logs to identify
potential operational issues.

### 3. RAG-Based Runbook Assistant

Retrieve relevant information from DevOps documentation
and generate grounded troubleshooting responses.

### 4. CI/CD Failure Analysis

Analyze pipeline failures and recommend investigation steps.

### 5. AI Governance and Security

Explore:

- IAM least-privilege access
- Data privacy
- Prompt injection risks
- Sensitive information handling
- Model output validation
- Audit logging
- Cost monitoring
- Human approval for critical actions

---

## 🔐 Security and Governance Principles

This project follows a security-first learning approach.

Key principles include:

1. Avoid committing AWS credentials or API keys.
2. Use least-privilege IAM permissions.
3. Avoid exposing sensitive information to models.
4. Validate AI-generated recommendations.
5. Require human approval for production changes.
6. Monitor model usage and costs.
7. Maintain appropriate audit logs.
8. Treat retrieved documents and model outputs as untrusted.

---

## 🧪 Development Workflow

Each learning activity follows a structured Git workflow.

```text
Create Feature Branch
        |
        v
Implement Learning Exercise
        |
        v
Test and Validate
        |
        v
Document Findings
        |
        v
Commit Changes
        |
        v
Push Feature Branch
        |
        v
Create Pull Request
        |
        v
Merge into Main
```

Example:

```bash
git checkout main

git pull origin main

git checkout -b feature/day01-genai-foundations
```

---

## 📊 Project Progress

### Day 01: GenAI Fundamentals

Completed:

- [x] Created GitHub repository
- [x] Initialized GitHub Codespaces
- [x] Created Day 1 feature branch
- [x] Verified Python installation
- [x] Created initial project directories
- [x] Configured Python virtual environment
- [x] Upgraded pip

In Progress:

- [ ] Document GenAI fundamentals
- [ ] Complete basic prompt engineering exercises
- [ ] Create Day 1 learning documentation
- [ ] Commit and push Day 1 changes

---

## 💰 Cost Management

The project prioritizes free and low-cost learning
environments whenever possible.

Initial exercises use GitHub Codespaces and local Python.

AWS resources will be introduced incrementally, with
attention to:

- Service pricing
- Usage monitoring
- Budget controls
- Resource cleanup
- Avoiding unnecessary infrastructure costs

---

## 📖 Documentation

Learning notes, implementation steps, troubleshooting
experiences, and validation results will be maintained
inside the `docs/` directory.

Documentation will distinguish between:

- Theoretical learning
- Hands-on implementation
- Proof-of-concept experiments
- Planned enhancements

---

## 👨‍💻 Author

**Praveenkumar