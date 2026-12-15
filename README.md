# AWS DevOps Infrastructure Automation Platform

![AWS](https://img.shields.io/badge/Cloud-AWS-232F3E?logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white)
![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?logo=jenkins&logoColor=white)
![Ansible](https://img.shields.io/badge/Automation-Ansible-EE0000?logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Containers-Docker-2496ED?logo=docker&logoColor=white)

An end-to-end DevOps automation project that brings together AWS infrastructure provisioning, Jenkins CI/CD, Ansible configuration management and Docker-based application delivery.

The goal is to make infrastructure and deployments repeatable, auditable and less dependent on manual server configuration.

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
| Operating system | Linux |

## Infrastructure and application design

The project provisions separate EC2 instances for frontend and backend workloads.

- **Frontend:** Dockerized web application served by Nginx.
- **Backend:** Python Flask application served by Gunicorn.
- **Networking:** VPC, public subnet, internet gateway, route table and security groups.
- **Automation:** Terraform outputs are used to generate Ansible inventory rather than hardcoding instance addresses.

## CI/CD stages

<details>
<summary>Expand pipeline stages</summary>

1. Workspace cleanup.
2. Source code checkout.
3. Terraform initialisation.
4. Infrastructure provisioning.
5. Terraform output extraction.
6. Dynamic inventory generation.
7. SSH connectivity validation.
8. Frontend deployment.
9. Backend deployment.
10. Application health checks and deployment summary.

</details>

## Repository structure

```text
.
├── ansible/
├── terraform/
├── frontend-app/
├── backend-app/
├── jenkins/
├── README.md
└── .gitignore
```

## Engineering practices

- Infrastructure defined as code.
- Reusable and repeatable provisioning.
- Dynamic inventory instead of fixed host addresses.
- Separation of frontend and backend workloads.
- Automated service deployment and health validation.
- Secure handling of SSH keys and Jenkins credentials.

## Run / validate

The exact commands depend on your configured AWS account, backend and Jenkins credentials. Typical Terraform validation commands are:

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
```

Review the plan and confirm the target AWS account and region before applying infrastructure.

## Security notes

Use least-privilege IAM roles, restrict SSH access, store Jenkins credentials in the credentials store, and never commit private keys or populated secrets. Enable encryption and access controls for remote Terraform state.

---
Maintained by **Rahul Bonkur**.
