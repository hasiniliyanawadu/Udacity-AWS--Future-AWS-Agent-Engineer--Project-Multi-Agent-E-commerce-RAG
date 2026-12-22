# Udacity AWS AI ML Scholarship Program <br> Future AWS Agent Engineer Nanodegree
# Project: Multi-Agent E-commerce RAG

A project submission for the **Udacity — Future AWS Agent Engineer Nanodegree**, focused on architecting, deploying, and verifying a multi-agent retrieval-augmented generation (RAG) workflow for e-commerce operations, complete with orchestration, knowledge bases, guardrails, observability evidence, and reference implementations.

## Project Structure

Based on the contents of `Project_Multi Agent E-commerce RAG/` in the repository:

```text
Project_Multi Agent E-commerce RAG/
├── .env.example
├── .gitignore
├── CODEOWNERS
├── LICENSE.md
├── README.md
├── requirements.txt
├── docs/
│   ├── PROJECT_PLAN.md
│   └── lessons_learned.md
├── project/
│   ├── README.md
│   └── starter/
│       ├── .gitignore
│       ├── README.md
│       ├── config.py
│       ├── requirements.txt
│       ├── diagrams/
│       │   ├── agents-and-tools-reference.png
│       │   ├── architecture-overview.png
│       │   └── request-flow-scenarios.png
│       ├── infrastructure/
│       │   ├── seed_data.py
│       │   └── starter_stack.yaml
│       ├── scripts/
│       │   └── xray_trace_demo.py
│       ├── src/
│       │   ├── agent_observability.py
│       │   ├── agent_orchestrator.py
│       │   ├── agent_utils.py
│       │   ├── bedrock_kb_retrieval.py
│       │   └── demo.py
│       └── tests/
│           └── test_agent.py
├── evidence/
│   ├── README.md
│   └── required/
│       ├── README.md
│       ├── agentcore-deployment/
│       ├── knowledge-bases/
│       ├── orchestrator-cli-test/
│       ├── test-score-120/
│       └── xray-service-map/
├── evidence-old/
│   ├── README.md
│   ├── TASK6-OBSERVABILITY-BUG.md
│   ├── additional-info/
│   ├── required/
│   └── required-3rd-redeploy/
└── REFERENCE_CODE/
    ├── lesson-01-implementing-multi-agent-architecture/
    ├── lesson-02-implementing-multi-model-multi-agent-systems/
    ├── lesson-03-implementing-agentic-parallelization-workflows/
    ├── lesson-04-implementing-agent-orchestration/
    ├── lesson-05-implementing-routing-in-multi-agent-systems/
    ├── lesson-06-implementing-shared-state-with-dynamodb/
    ├── lesson-07-saga-pattern-and-state-coordination/
    ├── lesson-08-implementing-multi-agent-rag/
    ├── lesson-09-implementing-guardrails-and-evaluation/
    ├── lesson-10-production-deployment-and-monitoring/
    └── lesson-11-inter-agent-communication-via-gateway/
```

## Included Deliverables

- **Project Implementation (`project/starter/`)**: Orchestrator (`agent_orchestrator.py`), Bedrock KB retrieval (`bedrock_kb_retrieval.py`), observability helpers (`agent_observability.py`, `agent_utils.py`), demo runner (`demo.py`), configuration (`config.py`), CloudFormation/seed scripts (`infrastructure/`), architecture diagrams (`diagrams/`), and unit tests (`tests/test_agent.py`)
- **Documentation (`docs/`)**: Project plan (`PROJECT_PLAN.md`) and retrospective notes (`lessons_learned.md`)
- **Verification & Evidence (`evidence/` & `evidence-old/`)**: Deployment captures, knowledge-base sync proofs, CLI test runs, test scores, and X-Ray service maps
- **Course Reference Code (`REFERENCE_CODE/`)**: Lessons 01–11 covering multi-agent architecture, routing, DynamoDB shared state, sagas, multi-agent RAG, guardrails, monitoring, and agent gateways[cite: 8]

## Getting Started

1. **Access the project folder in the repository**
   Browse or clone the repository and open `Project_Multi Agent E-commerce RAG`:
   ```bash
   git clone [https://github.com/hasiniliyanawadu/Udacity-AWS--Future-AWS-Agent-Engineer--Project-Multi-Agent-E-commerce-RAG.git](https://github.com/hasiniliyanawadu/Udacity-AWS--Future-AWS-Agent-Engineer--Project-Multi-Agent-E-commerce-RAG.git)
   cd "Udacity-AWS--Future-AWS-Agent-Engineer--Project-Multi-Agent-E-commerce-RAG/Project_Multi Agent E-commerce RAG"
   ```

2. **Configure environment and dependencies**
   Copy `.env.example` to `.env`, populate your required credentials/configuration, and install dependencies:
   ```bash
   cp .env.example .env
   pip install -r requirements.txt
   ```

## Upload to GitHub

Inside your project folder, initialize Git and push to your repository:

```bash
git init
git add .
git commit -m "Add Multi-Agent E-commerce RAG project"
git branch -M main
git remote add origin [https://github.com/hasiniliyanawadu/Udacity-AWS--Future-AWS-Agent-Engineer--Project-Multi-Agent-E-commerce-RAG.git](https://github.com/hasiniliyanawadu/Udacity-AWS--Future-AWS-Agent-Engineer--Project-Multi-Agent-E-commerce-RAG.git)
git push -u origin main
```

## Acknowledgments

- **AWS AI & ML Scholarship Program** and **Udacity** (*Future AWS Agent Engineer Nanodegree*) for the starter codebase, reference lessons, and evaluation guidelines.
