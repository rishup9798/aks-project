# AKS Production-Grade Project

> **Full DevOps stack on Azure** — Terraform provisions the infrastructure, Helm deploys the app, GitHub Actions automates everything, and Prometheus/Grafana keeps it observable.

![Stack](https://img.shields.io/badge/Kubernetes-AKS-326CE5?logo=kubernetes&logoColor=white)
![IaC](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?logo=github-actions&logoColor=white)
![Helm](https://img.shields.io/badge/Packaging-Helm-0F1689?logo=helm&logoColor=white)
![Security](https://img.shields.io/badge/Secrets-Azure_Key_Vault-0078D4?logo=microsoft-azure&logoColor=white)

---

## Table of Contents

- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [1. Provision Infrastructure](#1-provision-infrastructure)
  - [2. Apply RBAC & Network Policies](#2-apply-rbac--network-policies)
  - [3. Install Monitoring](#3-install-monitoring)
  - [4. Deploy the Application](#4-deploy-the-application)
- [CI/CD Pipeline](#cicd-pipeline)
- [Environment Configuration](#environment-configuration)
- [Security](#security)
- [Autoscaling](#autoscaling)
- [Monitoring & Alerts](#monitoring--alerts)

---

## Architecture

```
GitHub Actions (CI/CD)
       │
       ├── Terraform Apply ──► Azure Resource Group
       │                              ├── VNet + Subnets + NSG
       │                              ├── AKS Cluster
       │                              │     ├── System Node Pool (fixed)
       │                              │     └── User Node Pool (autoscale 1→10)
       │                              └── Azure Key Vault (secrets)
       │
       └── Helm Deploy ──────► AKS
                                    ├── myapp namespace
                                    │     ├── Deployment (RollingUpdate + HPA)
                                    │     ├── Service (Azure Load Balancer)
                                    │     ├── RBAC (least-privilege)
                                    │     └── NetworkPolicy (default-deny)
                                    └── monitoring namespace
                                          ├── Prometheus
                                          ├── Grafana
                                          └── AlertManager → Slack
```

---

## Project Structure

```
aks-project/
│
├── .github/workflows/
│   └── ci-cd.yml                   # Full 5-job CI/CD pipeline
│
├── terraform/                      # Infrastructure as Code
│   ├── main.tf                     # Root module — resource group + module wiring
│   ├── variables.tf                # All input variables with validation
│   ├── outputs.tf                  # Cluster name, Key Vault URI, kubeconfig command
│   ├── modules/
│   │   ├── aks/                    # AKS cluster, node pools, Log Analytics
│   │   ├── networking/             # VNet, subnets, NSG
│   │   └── keyvault/               # Azure Key Vault + access policies
│   └── environments/
│       ├── dev/terraform.tfvars    # Dev overrides (smaller VMs, fewer nodes)
│       └── prod/terraform.tfvars   # Prod overrides (larger VMs, HA node counts)
│
├── helm/myapp/                     # Helm chart for the application
│   ├── Chart.yaml
│   ├── values.yaml                 # All config — overridable per environment
│   └── templates/
│       ├── deployment.yaml         # Deployment + CSI Key Vault volume mount
│       ├── service.yaml            # LoadBalancer + HPA + SecretProviderClass
│       └── _helpers.tpl            # Shared template helpers
│
├── kubernetes/
│   ├── rbac/rbac.yaml              # Namespace, ServiceAccount, Role, RoleBinding
│   └── network-policy/
│       └── network-policy.yaml    # Default-deny + selective allow rules
│
└── monitoring/
    └── prometheus-values.yaml      # kube-prometheus-stack config + alert rules
```

---

## Prerequisites

| Tool | Minimum Version | Purpose |
|---|---|---|
| [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) | `>= 2.50` | Authenticate & manage Azure resources |
| [Terraform](https://developer.hashicorp.com/terraform/install) | `>= 1.5` | Provision infrastructure |
| [kubectl](https://kubernetes.io/docs/tasks/tools/) | `>= 1.28` | Interact with the cluster |
| [Helm](https://helm.sh/docs/intro/install/) | `>= 3.12` | Deploy the application |

---

## Getting Started

### 1. Provision Infrastructure

```bash
cd terraform

# Initialize with remote state backend (Azure Blob Storage)
terraform init -backend-config="environments/dev/backend.conf"

# Preview the changes
terraform plan -var-file="environments/dev/terraform.tfvars"

# Apply
terraform apply -var-file="environments/dev/terraform.tfvars"

# Fetch kubeconfig (command also printed as a Terraform output)
az aks get-credentials \
  --resource-group rg-aks-dev-eus \
  --name aks-myapp-dev \
  --overwrite-existing
```

### 2. Apply RBAC & Network Policies

```bash
kubectl apply -f kubernetes/rbac/
kubectl apply -f kubernetes/network-policy/
```

This creates:
- A dedicated `myapp` namespace
- A least-privilege `ServiceAccount` and `Role`/`RoleBinding`
- A **default-deny** `NetworkPolicy` with selective allow rules (Calico)

### 3. Install Monitoring

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  -f monitoring/prometheus-values.yaml
```

### 4. Deploy the Application

```bash
helm upgrade --install myapp ./helm/myapp \
  --namespace myapp --create-namespace \
  --set image.tag=<git-sha> \
  --set keyVault.vaultName=<your-keyvault-name> \
  --set keyVault.tenantId=$(az account show --query tenantId -o tsv) \
  --wait --atomic
```

> `--atomic` means Helm automatically rolls back to the last good release if the deployment fails.

---

## CI/CD Pipeline

The pipeline in `.github/workflows/ci-cd.yml` has five jobs:

```
Pull Request
  ├── [test]            Lint + unit tests + coverage upload
  └── [terraform-plan]  terraform plan → posts output as a PR comment

Merge to main
  ├── [test]            Lint + unit tests
  ├── [build]           Docker build → push to ACR → Trivy CVE scan (blocks on CRITICAL/HIGH)
  ├── [terraform-apply] terraform apply prod  ← requires manual approval in GitHub
  └── [deploy]          helm upgrade --atomic → kubectl rollout status → Slack on failure
```

**Required GitHub Secrets**

| Secret | Description |
|---|---|
| `AZURE_CREDENTIALS` | Service principal JSON for Azure login |
| `KEY_VAULT_NAME` | Name of the prod Key Vault |
| `AZURE_TENANT_ID` | Azure tenant ID |
| `SLACK_WEBHOOK_URL` | Incoming webhook for failure alerts |

---

## Environment Configuration

Two environments share the same Terraform modules — only the `.tfvars` differ.

| Setting | Dev | Prod |
|---|---|---|
| System node count | 1 | 2 |
| System VM size | `Standard_D2s_v3` | `Standard_D4s_v3` |
| User node min | 1 | 2 |
| User node max | 3 | 10 |
| User VM size | `Standard_D2s_v3` | `Standard_D4s_v3` |

To promote dev → prod, run the same `terraform apply` pointed at `environments/prod/terraform.tfvars`.

---

## Security

| Feature | How it's implemented |
|---|---|
| **Secrets management** | Azure Key Vault + CSI Secrets Store Driver — secrets never touch Kubernetes etcd |
| **No hardcoded secrets** | All secrets are injected as pipeline environment variables |
| **Pod RBAC** | Least-privilege `Role` scoped per namespace |
| **Network isolation** | Default-deny `NetworkPolicy` (Calico) with explicit allow rules |
| **Image scanning** | Trivy CVE scan in CI — pipeline fails on `CRITICAL` or `HIGH` severity |
| **Managed Identity** | AKS uses managed identity; no service principal credentials to rotate |
| **AAD integration** | AKS RBAC backed by Azure Active Directory |

---

## Autoscaling

**Pod-level (HPA)**
- Scales from `minReplicas: 2` → `maxReplicas: 10`
- Triggers at **70% CPU** or **80% Memory**
- Zero-downtime rolling update: `maxUnavailable: 0`

**Node-level (Cluster Autoscaler)**
- User node pool scales from `min_count` → `max_count` automatically
- System node pool remains fixed for stability

---

## Monitoring & Alerts

**Access Grafana**

```bash
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
# Open http://localhost:3000
# Username: admin  |  Password: <GRAFANA_ADMIN_PASSWORD>
```

**Configured Alert Rules**

| Alert | Condition | Severity | Channel |
|---|---|---|---|
| `HighCPUUsage` | CPU > 85% for 5 min | Warning | Slack `#alerts` |
| `PodCrashLooping` | Any pod restart detected | Critical | Slack `#alerts` |
| `DeploymentReplicasMismatch` | Unavailable replicas > 0 | Critical | Slack `#alerts` |
| `HighMemoryUsage` | Memory > 90% | Warning | Slack `#alerts` |

Prometheus retains metrics for **15 days** with a 50Gi persistent volume. Grafana dashboards persist to a 10Gi volume.
