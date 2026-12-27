<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="BalaKrishna Mali, Senior DevOps Lead and SRE. Pipeline: commit, test, scan, promote, deploy, observe.">
</picture>

I lead DevOps and cloud work on AWS and Azure at Tech Mahindra in Hyderabad, India. On GitHub I build complete platforms in the open: the Terraform, the pipelines, the Kubernetes delivery and the monitoring that tells you when something breaks.

## Projects

These are working labs that I build end to end. The banks and shops in them are fictional.

### Card checkout platform
A bank's card checkout as five Python microservices, split into three repos so that infrastructure, code and releases change separately.

- **[card-checkout-infra](https://github.com/bkrrajmali/card-checkout-infra)**: Terraform for EKS and RDS PostgreSQL in a private network, with plan, apply and destroy run through GitHub Actions.
- **[card-checkout-app](https://github.com/bkrrajmali/card-checkout-app)**: the gateway, orders, customers, catalog and inventory services, with unit tests and one shared Dockerfile.
- **[card-checkout-gitops](https://github.com/bkrrajmali/card-checkout-gitops)**: one Helm chart for all five services. Argo CD deploys dev automatically, pull requests promote the same image to staging and prod, and prod waits for a manual sync.

### Orders on EKS
Two services in two languages, taken from pull request to smoke test.

- **[eks-orders-platform](https://github.com/bkrrajmali/eks-orders-platform)**: a FastAPI orders service and a Spring Boot inventory service. The pipeline lints, enforces 80% test coverage on Python, scans images with Trivy, deploys, then tests through the load balancer.
- **[eks-orders-deploy](https://github.com/bkrrajmali/eks-orders-deploy)**: the shared Helm chart, per-service values and the narrow cluster permissions the pipeline deploys with.
- **[terraform-aws-eks-platform](https://github.com/bkrrajmali/terraform-aws-eks-platform)**: the VPC, EKS cluster, ECR and IAM roles underneath, with separate validate, plan, apply and destroy jobs.

### Terraform building blocks

- **[aws-terraform-modules](https://github.com/bkrrajmali/aws-terraform-modules)**: 26 reusable, versioned AWS modules, one per resource, covering networking, IAM, EKS, RDS and CloudWatch. Most of my other repos are built from it.
- **[aws-eks-modules](https://github.com/bkrrajmali/aws-eks-modules)**: a smaller set of six modules that bundle a whole EKS platform into larger pieces.
- **[aws-banking-eks-infra](https://github.com/bkrrajmali/aws-banking-eks-infra)**: EKS and RDS with a step-by-step guide to building and deploying the app by hand.
- **[aws-banking-ec2-infra](https://github.com/bkrrajmali/aws-banking-ec2-infra)**: a single private server with no public IP and no SSH, reached only through Session Manager.

### Observability and SRE

- **[aws-banking-observability](https://github.com/bkrrajmali/aws-banking-observability)**: a monitoring lab on CloudWatch. EKS, EC2 and RDS each get their own dashboard, alarms and runbook, so an incident in one never blurs the others.
- **[central-monitoring](https://github.com/bkrrajmali/central-monitoring)**: one server that collects metrics, logs and traces from every project, using Prometheus, Loki, Tempo, Alertmanager and Grafana.

### Learning DevOps

- **[shop-devops](https://github.com/bkrrajmali/shop-devops)**: a small tea shop you can run with only Docker, including full monitoring and payments you can break on purpose. Work in progress.

## Toolbox

| Area | Tools |
|:--|:--|
| **Cloud** | AWS, Azure |
| **Infrastructure as code** | Terraform, Ansible |
| **Containers and delivery** | Kubernetes, Docker, Helm, Argo CD |
| **CI/CD** | GitHub Actions, Jenkins, Azure DevOps, GitLab |
| **Security and quality** | Trivy, SonarQube |
| **Observability** | Prometheus, Grafana, Loki, Tempo, CloudWatch |

## Get in touch

[Connect with me on LinkedIn](https://www.linkedin.com/in/balakrishna-m-148b66255)
