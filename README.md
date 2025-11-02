# Azure Infrastructure for CI/CD Pipeline

This repository contains Terraform configurations to provision Azure resources for the AKS CI/CD pipeline.

## Resources Provisioned

- **Virtual Network**: Azure VNet with subnets
- **ACR**: Azure Container Registry for Docker images
- **AKS**: Azure Kubernetes Service cluster

## Prerequisites

1. Azure CLI installed and configured
2. Terraform >= 1.3.0
3. kubectl installed
4. Azure subscription with appropriate permissions

## Setup Instructions

1. Login to Azure:
   ```bash
   az login
   ```

2. Set your subscription:
   ```bash
   az account set --subscription "<subscription-id>"
   ```

3. Update `terraform.tfvars` with your values

4. Initialize Terraform:
   ```bash
   terraform init
   ```

5. Review the plan:
   ```bash
   terraform plan
   ```

6. Apply the configuration:
   ```bash
   terraform apply
   ```

## Outputs

After applying, Terraform will output:
- Resource Group name
- Virtual Network ID
- ACR login server
- AKS cluster name and credentials
- Kubernetes config command

## Next Steps

1. Configure Azure DevOps pipeline for CI/CD
   - See `azure-devops-setup.md` for detailed setup instructions
   - Use `AZURE_DEVOPS_CHECKLIST.md` to verify configuration
2. Set up Prometheus and Grafana for monitoring
   - See `monitoring-setup.md` for instructions
3. Deploy applications to AKS
   - Pipeline will handle deployment automatically

## Azure DevOps Pipeline

The pipeline (`azure-pipelines.yml`) is based on the reference implementation from:
- https://github.com/nashtech-garage/azure-devops-ci-cd

### Key Features:
- Builds backend and frontend Docker images
- Pushes images to ACR
- Deploys to AKS using Kubernetes manifests
- Uses Replace Tokens extension for variable substitution

