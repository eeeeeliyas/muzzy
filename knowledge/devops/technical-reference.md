# DevOps Technical Reference

> The core DevOps tool areas and how they fit together. A map, not a tutorial. Mirrors the CoderCo curriculum so advice stays consistent.

**Owner:** Mustafa
**Last updated:** 2026-06-07
**Related:** [lead-devops-thinking.md](lead-devops-thinking.md), [../../business-os/offers/coderco-affiliate.md](../../business-os/offers/coderco-affiliate.md), [../cv-writing/devops-cv-knowledge-base.md](../cv-writing/devops-cv-knowledge-base.md)

---

## The core stack

These are the areas CoderCo teaches to a mid level and that show up across DevOps roles:

| Area | Tools | What it's for |
|------|-------|---------------|
| Operating systems | Linux (Ubuntu, Amazon Linux) | The foundation everything runs on |
| Scripting | Bash, Python | Automating tasks |
| Version control | Git, GitHub | Tracking and collaborating on code/config |
| Networking | DNS, routing, VPC concepts | How systems talk to each other |
| Cloud | AWS (EC2, S3, IAM, VPC, Route 53, ECS, EKS), Azure | Where infrastructure lives |
| Infrastructure as Code | Terraform (modules, remote state) | Defining infra in code |
| Containers | Docker | Packaging applications |
| Orchestration | Kubernetes, Helm | Running containers at scale |
| CI/CD | GitHub Actions, GitLab CI, Azure DevOps | Automating build, test, deploy |
| Monitoring | Prometheus, Grafana, CloudWatch | Visibility into health and performance |

## How it fits together

```mermaid
flowchart LR
    Code["Code in Git"] --> CICD["CI/CD pipeline"]
    CICD --> Image["Docker image"]
    Image --> K8s["Kubernetes (Helm)"]
    IaC["Terraform"] --> Cloud["Cloud (AWS/Azure)"]
    K8s --> Cloud
    Cloud --> Monitor["Monitoring + alerting"]
```

A typical flow: write code and config in Git -> CI/CD builds and tests it -> packages it as a Docker image -> deploys to Kubernetes running on cloud infrastructure provisioned by Terraform -> monitored by Prometheus/Grafana/CloudWatch.

## How to learn it

The fastest path is structured learning plus a community: CoderCo (see [`../../business-os/offers/coderco-affiliate.md`](../../business-os/offers/coderco-affiliate.md)), then build real projects (see CV [projects guidance](../cv-writing/devops-cv-knowledge-base.md)).

## Deeper references

External resources and links: [`../references/README.md`](../references/README.md). `[TODO]` add curated links.
