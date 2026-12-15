<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=260&section=header&text=AWS%20DEVOPS%20INFRASTRUCTURE&fontSize=34&fontColor=ffffff&fontAlignY=38&desc=CLOUD%20ENGINEERING%20%20%E2%80%A2%20%20IaC%20%20%E2%80%A2%20%20CI%2FCD&descSize=14&descAlignY=58&animation=twinkling&color=0:050816,18:00f5ff,48:6366f1,78:ec4899,100:090b1a&stroke=00f5ff&strokeWidth=2" width="100%" alt="AWS DEVOPS INFRASTRUCTURE"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=2800&pause=900&color=00f5ff&center=true&vCenter=true&width=760&lines=CLOUD%20ENGINEERING%20%20%E2%80%A2%20%20IaC%20%20%E2%80%A2%20%20CI%2FCD" alt="Animated project tagline"/>

[![GitHub](https://img.shields.io/badge/OPEN%20SOURCE-0B1020?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rahulbonkur/devops-infrastructure-project) [![Profile](https://img.shields.io/badge/ENGINEER-RAHUL%20BONKUR-111827?style=for-the-badge&logo=github&logoColor=00f5ff)](https://github.com/rahulbonkur)

</div>

---

![AWS](https://img.shields.io/badge/Cloud-AWS-232F3E?logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white)
![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?logo=jenkins&logoColor=white)
![Ansible](https://img.shields.io/badge/Automation-Ansible-EE0000?logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Containers-Docker-2496ED?logo=docker&logoColor=white)

An end-to-end DevOps automation project combining AWS infrastructure provisioning, Jenkins CI/CD, Ansible configuration management and Docker-based application delivery. The goal is repeatable, auditable deployments with less manual server configuration.

## Workflow

```mermaid
flowchart TD
  A[Developer pushes code] --> B[GitHub]
  B --> C[Jenkins pipeline]
  C --> D[Terraform init and plan]
  D --> E[AWS infrastructure]
  E --> F[Terraform outputs]
  F --> G[Dynamic Ansible inventory]
  G --> H[Ansible configuration]
  H --> I[Frontend and backend deployment]
  I --> J[Health checks]
```

## Technology stack

| Layer | Tools / services |
|---|---|
| Cloud | AWS EC2, VPC, IAM, S3 |
| Infrastructure as Code | Terraform |
| CI/CD | Jenkins |
| Configuration management | Ansible |
| Containers | Docker |
| Web tier | Nginx |
| Application tier | Python, Flask, Gunicorn |
| Source control | Git, GitHub |
| OS | Linux |

## Infrastructure design

The project provisions separate EC2 instances for frontend and backend workloads.

- **Frontend:** Dockerized web application served by Nginx.
- **Backend:** Python Flask application served by Gunicorn.
- **Networking:** VPC, public subnet, internet gateway, route table and security groups.
- **Automation:** Terraform outputs feed dynamic Ansible inventory instead of hardcoded host addresses.

## CI/CD stages

<details>
<summary>Expand pipeline stages</summary>

1. Workspace cleanup and source checkout.
2. Terraform initialisation and infrastructure provisioning.
3. Terraform output extraction and dynamic inventory generation.
4. SSH connectivity validation.
5. Frontend and backend deployment.
6. Application health checks and deployment summary.

</details>

## Repository structure

```text
.
├── ansible/
├── terraform/
├── frontend-app/
├── backend-app/
├── jenkins/
└── README.md
```

## Validate Terraform

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
```

Review the plan and confirm the AWS account and region before applying infrastructure.

## Security practices

Use least-privilege IAM roles, restrict SSH access, store Jenkins credentials in the credentials store, and never commit private keys or populated secrets. Enable encryption and access controls for remote Terraform state.

---
Maintained by **Rahul Bonkur**.
