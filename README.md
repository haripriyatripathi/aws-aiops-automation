
# aws cloud-native devops & aiops platform

**end-to-end microservices deployment on aws using docker, kubernetes, terraform, github actions, argocd, prometheus, grafana, and amazon bedrock.**

## project overview

this project implements a cloud-native e-commerce microservices platform with an integrated aiops assistant.

it covers:

- containerization and local orchestration using docker and docker compose.
- aws infrastructure provisioning using terraform.
- kubernetes deployment on amazon eks.
- ci/cd automation using github actions.
- gitops-based deployment management using argocd and kustomize.
- metrics collection and visualization using prometheus and grafana.
- log forwarding to amazon cloudwatch using aws fluent bit.
- ai-assisted incident investigation using amazon bedrock agents and aws lambda.

the platform consists of a boutique e-commerce application and an ai-powered sre assistant named **kira**.

---

## repository structure

```text
aws-aiops-automation/
├── aiops-assistant/
│   ├── lambda/
│   ├── schemas/
│   ├── app.py
│   └── readme.md
├── cloude/
│   └── claude-setup.md
├── deployment/
│   ├── boutique-microservices/
│   ├── infrastructure/
│   ├── gitops/
│   │   ├── k8s/
│   │   ├── argo-cd.yml
│   │   └── kustomization.yml
│   └── readme.md
├── .github/
│   └── workflows/
│       └── ci.yml
├── .gitignore
└── readme.md
```

---

## technology stack

| layer | technologies |
|---|---|
| application | react, node.js, postgresql |
| containerization | docker, docker compose |
| orchestration | kubernetes, amazon eks |
| infrastructure as code | terraform |
| ci/cd | github actions |
| gitops | argocd, kustomize |
| monitoring | prometheus, grafana |
| logging | aws fluent bit, amazon cloudwatch |
| aiops | amazon bedrock agents, aws lambda |
| development tools | claude code, mcp servers |

---

# boutique microservices — deployment

## overview

a containerized e-commerce application composed of independent frontend and backend services. the deployment workflow covers local docker execution, aws infrastructure provisioning, kubernetes orchestration, ci/cd, gitops, and observability.

## architecture

<p align="center">
  <img src="/deployment/images/workflow0.png" width="850">
</p>

---

<p align="center">
  <img src="/deployment/images/workflow2.png" width="850">
</p>

---

<p align="center">
  <img src="/deployment/images/workflow3.png" width="850">
</p>

---

<p align="center">
  <img src="/deployment/images/workflow4.png" width="850">
</p>

---

<p align="center">
  <img src="/deployment/images/workflow5.png" width="850">
</p>

---

## application services

| service | port | responsibility |
|---|---:|---|
| frontend | 3000 | react application |
| api gateway | 3001 | routes client requests to backend services |
| auth service | 3002 | authentication and registration |
| product service | 3003 | product catalog and inventory |
| order service | 3004 | cart and checkout |
| orders service | 3005 | order management and history |
| user service | 3006 | user profiles and accounts |
| postgresql | 5432 | persistent application data |
| prometheus | 9090 | metrics collection |
| grafana | 3007 | metrics dashboards |

---

# aiops assistant — kira

## ai-powered incident investigation

kira is an ai-assisted sre tool built with **amazon bedrock agents** and **aws lambda**. it provides a natural-language interface for retrieving infrastructure health, application logs, and operational metrics.

engineers can investigate operational issues using queries such as:

- why are users receiving http 503 errors?
- which pods are unhealthy?
- is cpu utilization increasing?
- what errors are appearing in application logs?

## interface

<p align="center">
  <img src="/aiops-assistant/images/kira (2).png" alt="kira - ai aiops assistant" width="850">
</p>

<p align="center">
  <img src="/aiops-assistant/images/kira (1).png" alt="kira - ai aiops assistant" width="850">
</p>

---

## capabilities

- natural-language incident investigation through amazon bedrock agents.
- cloudwatch log retrieval and analysis.
- prometheus metric queries.
- eks cluster, node group, and pod health retrieval.
- correlation of operational data to identify probable incident causes.
- evidence-based findings and remediation recommendations.

<p align="center">
  <img src="/aiops-assistant/images/architecture.png" alt="kira - ai aiops assistant" width="850">
</p>

## architecture

```text
streamlit interface (app.py)
          |
          v
amazon bedrock agent (kira)
          |
          +---- fetch_logs
          |       |
          |       +---- amazon cloudwatch logs
          |
          +---- fetch_metrics
          |       |
          |       +---- prometheus
          |
          +---- fetch_service_health
                  |
                  +---- amazon eks
                  +---- node groups
                  +---- pod health
```

the bedrock agent invokes lambda action groups to retrieve operational data from the configured monitoring and infrastructure services.
