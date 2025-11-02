# Azure DevOps Setup Checklist

Use this checklist to ensure all components are properly configured before running the pipeline.

## Pre-Setup Requirements

- [ ] Azure DevOps organization created
- [ ] Azure DevOps project created
- [ ] ACR (Azure Container Registry) created and accessible
- [ ] AKS (Azure Kubernetes Service) cluster created
- [ ] ACR attached to AKS cluster
- [ ] Resource Group containing ACR and AKS

## Azure DevOps Configuration

### Extensions
- [ ] Replace Tokens extension installed
  - Go to Organization Settings > Extensions
  - Browse Marketplace > Search "Replace Tokens"
  - Install extension

### Service Connections
- [ ] Docker Registry service connection created for ACR
  - Name: `ACR-ServiceConnection` (or update in pipeline)
  - Type: Docker Registry > Azure Container Registry
  - Access granted to all pipelines: (Yes)

- [ ] Kubernetes service connection created for AKS
  - Name: `AKS-ServiceConnection` (or update in pipeline)
  - Type: Kubernetes > Azure Subscription
  - Access granted to all pipelines: (Yes)

- [ ] Azure Resource Manager service connection (if needed)
  - Name: `Azure-ServiceConnection` (or update in pipeline)
  - Type: Azure Resource Manager
  - Access granted to all pipelines: (Yes)

### Environments
- [ ] Environment `aks-dev` created
  - Go to Pipelines > Environments
  - Create new environment: `aks-dev`

## Pipeline Configuration

### Variables Check
Update `azure-pipelines.yml` with your values:

- [ ] `azureSubscription`: Your Azure Resource Manager service connection name
- [ ] `dockerRegistryServiceConnection`: Your ACR service connection name
- [ ] `kubernetesServiceConnection`: Your AKS service connection name
- [ ] `acrLoginServer`: Your ACR login server (e.g., `sd4400devacr.azurecr.io`)
- [ ] `acrName`: Your ACR name (e.g., `sd4400devacr`)

### Kubernetes Manifests
- [ ] `k8s/backend.yaml` has token placeholders: `#{acrLoginServer}#/#{backendImageName}#:#{tag}#`
- [ ] `k8s/frontend.yaml` has token placeholders: `#{acrLoginServer}#/#{frontendImageName}#:#{tag}#`
- [ ] `k8s/namespace.yaml` exists
- [ ] `k8s/mongodb.yaml` exists
- [ ] `k8s/ingress.yaml` exists

## Repository Setup

- [ ] Repository contains `azure-pipelines.yml`
- [ ] Repository contains `k8s/` folder with all manifests
- [ ] Repository contains `src/backend/Dockerfile`
- [ ] Repository contains `src/frontend/Dockerfile`
- [ ] Pipeline file path is correct in Azure DevOps

## AKS Configuration

- [ ] AKS cluster is running
- [ ] kubectl can connect to AKS:
  ```bash
  az aks get-credentials --resource-group <rg-name> --name <aks-name>
  kubectl get nodes
  ```
- [ ] ACR is attached to AKS:
  ```bash
  az aks update -n <aks-name> -g <rg-name> --attach-acr <acr-name>
  ```
- [ ] Ingress controller installed (if using ingress):
  ```bash
  kubectl get pods -n ingress-nginx
  ```

## First Pipeline Run

### Before Running
- [ ] All checklist items above are completed
- [ ] Service connections tested manually (if possible)
- [ ] ACR is accessible and can be logged into

### Running the Pipeline
- [ ] Pipeline created in Azure DevOps
- [ ] Pipeline YAML file selected correctly
- [ ] Run pipeline manually first to test
- [ ] Monitor build logs for errors
- [ ] Verify images are pushed to ACR
- [ ] Verify deployment succeeds in AKS

### After First Run
- [ ] Check ACR for new images:
  ```bash
  az acr repository list --name <acr-name>
  az acr repository show-tags --name <acr-name> --repository backend
  az acr repository show-tags --name <acr-name> --repository frontend
  ```
- [ ] Check AKS deployments:
  ```bash
  kubectl get all -n msa-app
  kubectl get pods -n msa-app
  ```
- [ ] Verify application is accessible

## Troubleshooting References

If issues occur, refer to:
- [ ] `azure-devops-setup.md` for detailed troubleshooting
- [ ] Azure DevOps pipeline logs
- [ ] Kubernetes pod logs: `kubectl logs <pod-name> -n msa-app`
- [ ] ACR logs (if available)

## Common Issues Quick Fixes

### Service Connection Issues
```bash
# Test ACR connection
az acr login --name <acr-name>

# Test AKS connection
az aks get-credentials --resource-group <rg-name> --name <aks-name>
kubectl get nodes
```

### Image Pull Issues
```bash
# Verify ACR attachment
az aks show -n <aks-name> -g <rg-name> --query "servicePrincipalProfile"

# Re-attach ACR
az aks update -n <aks-name> -g <rg-name> --attach-acr <acr-name>
```

### Deployment Issues
```bash
# Check pod status
kubectl describe pod <pod-name> -n msa-app

# Check events
kubectl get events -n msa-app --sort-by='.lastTimestamp'
```

---

**Once all items are checked, you're ready to run the pipeline!**

