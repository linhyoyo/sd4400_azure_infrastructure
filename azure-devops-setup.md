# Azure DevOps Pipeline Setup Guide

This guide will help you set up the Azure DevOps CI/CD pipeline based on the reference implementation from `nashtech-garage/azure-devops-ci-cd`.

## Prerequisites

1. **Azure DevOps Organization and Project**
   - Create an organization at https://dev.azure.com
   - Create a project within the organization

2. **Azure Resources**
   - ACR (Azure Container Registry) created and accessible
   - AKS (Azure Kubernetes Service) cluster created and accessible
   - Resource Group containing ACR and AKS

3. **Required Azure DevOps Extensions**
   - Install "Replace Tokens" extension (marketplace.visualstudio.com)
     - Search for "Replace Tokens" by Guillaume Rouchon
     - Install it for your organization

## Step-by-Step Setup

### 1. Create Service Connections

#### A. Docker Registry Service Connection (for ACR)

1. Go to **Project Settings** > **Service connections** > **New service connection**
2. Select **Docker Registry**
3. Choose **Azure Container Registry**
4. Fill in:
   - **Azure subscription**: Select your subscription
   - **Azure container registry**: Select your ACR
   - **Service connection name**: `ACR-ServiceConnection` (or update variable name in pipeline)
   - **Grant access permission to all pipelines**: (Yes - Check this box)
5. Click **Save**

#### B. Kubernetes Service Connection (for AKS)

1. Go to **Project Settings** > **Service connections** > **New service connection**
2. Select **Kubernetes**
3. Choose **Azure Subscription**
4. Fill in:
   - **Azure subscription**: Select your subscription
   - **Resource group**: Select resource group containing AKS
   - **Kubernetes cluster**: Select your AKS cluster
   - **Service connection name**: `AKS-ServiceConnection` (or update variable name in pipeline)
   - **Grant access permission to all pipelines**: (Yes - Check this box)
5. Click **Save**

#### C. Azure Resource Manager Service Connection (Optional - if needed)

1. Go to **Project Settings** > **Service connections** > **New service connection**
2. Select **Azure Resource Manager**
3. Choose **Service principal (automatic)**
4. Fill in:
   - **Scope level**: Subscription
   - **Subscription**: Select your subscription
   - **Resource group**: Leave empty or select specific resource group
   - **Service connection name**: `Azure-ServiceConnection`
   - **Grant access permission to all pipelines**: (Yes - Check this box)
5. Click **Save**

### 2. Create Environment

1. Go to **Pipelines** > **Environments**
2. Click **Create environment**
3. Fill in:
   - **Name**: `aks-dev`
   - **Resource type**: None (or Kubernetes if you want to add specific resources)
4. Click **Create**

**Note**: The environment name should match the `environment` variable in the pipeline YAML.

### 3. Attach ACR to AKS (Important!)

Ensure AKS can pull images from ACR without explicit credentials:

```bash
# Get ACR resource ID
ACR_ID=$(az acr show --name <acr-name> --resource-group <resource-group> --query "id" --output tsv)

# Attach ACR to AKS
az aks update -n <aks-cluster-name> -g <resource-group> --attach-acr $ACR_ID
```

Or manually in Azure Portal:
1. Go to your AKS cluster
2. Settings > Integrations
3. Enable "Container Registry integration"
4. Select your ACR

### 4. Update Pipeline Variables

1. Open `azure-pipelines.yml`
2. Update the following variables in the `variables` section:

```yaml
variables:
  # Update these with your actual service connection names
  azureSubscription: 'Azure-ServiceConnection'  # Your service connection name
  dockerRegistryServiceConnection: 'ACR-ServiceConnection'  # Your ACR service connection name
  kubernetesServiceConnection: 'AKS-ServiceConnection'  # Your AKS service connection name
  
  # Update with your ACR details
  acrLoginServer: 'sd4400devacr.azurecr.io'  # Your ACR login server (e.g., <acr-name>.azurecr.io)
  acrName: 'sd4400devacr'  # Your ACR name
```

### 5. Update Kubernetes Manifests with Tokens

The pipeline uses the Replace Tokens extension to replace placeholders in manifests.

**Backend Manifest** (`k8s/backend.yaml`):
- Token format: `#{variableName}#`
- Example: `#{acrLoginServer}#/#{backendImageName}#:#{tag}#`

**Frontend Manifest** (`k8s/frontend.yaml`):
- Same token format
- Example: `#{acrLoginServer}#/#{frontendImageName}#:#{tag}#`

The manifests already have these tokens in place. The Replace Tokens task will automatically replace them during the pipeline run.

### 6. Create the Pipeline

1. Go to **Pipelines** > **Pipelines**
2. Click **New pipeline**
3. Select your source:
   - **Azure Repos Git** (if repository is in Azure DevOps)
   - **GitHub** (if repository is on GitHub)
4. Select your repository: `sd4400_azure_infrastructure` (or MSA repository)
5. Choose **Existing Azure Pipelines YAML file**
6. Select path: `/azure-pipelines.yml` (or the path where your pipeline file is)
7. Review and click **Run**

### 7. Verify Pipeline Configuration

Before running, verify:

- [ ] Service connections are created and accessible
- [ ] Environment `aks-dev` is created
- [ ] ACR is attached to AKS cluster
- [ ] Pipeline variables are updated with correct values
- [ ] Kubernetes manifests have correct token placeholders
- [ ] Replace Tokens extension is installed

## Pipeline Stages Explained

### Stage 1: Build
1. **BuildBackend Job**: Builds and pushes backend Docker image to ACR
2. **BuildFrontend Job**: Builds and pushes frontend Docker image to ACR
3. **PrepareManifests Job**: Copies manifests and replaces tokens with actual values

### Stage 2: Deploy
1. Downloads prepared manifests
2. Deploys to AKS in order:
   - Namespace
   - MongoDB
   - Backend
   - Frontend
   - Ingress

## Troubleshooting

### Issue: Service Connection Not Found

**Error**: `The service connection <name> could not be found.`

**Solution**:
- Verify service connection name matches the variable in pipeline
- Check service connection exists in Project Settings > Service connections
- Ensure "Grant access permission to all pipelines" is checked

### Issue: Cannot Pull Images from ACR

**Error**: `ErrImagePull` or `ImagePullBackOff`

**Solution**:
```bash
# Attach ACR to AKS
az aks update -n <aks-name> -g <rg-name> --attach-acr <acr-name>
```

### Issue: Replace Tokens Not Working

**Error**: Manifest still has `#{token}#` placeholders

**Solution**:
- Verify Replace Tokens extension is installed
- Check token format: `#{variableName}#`
- Verify variable names match in pipeline and tokens
- Check task configuration in pipeline

### Issue: Environment Not Found

**Error**: `Environment 'aks-dev' could not be found.`

**Solution**:
- Create environment in Pipelines > Environments
- Verify environment name matches pipeline configuration
- Ensure you have permissions to use the environment

### Issue: Kubernetes Deployment Fails

**Error**: Various Kubernetes errors

**Solution**:
```bash
# Check cluster connection
az aks get-credentials --resource-group <rg-name> --name <aks-name>

# Verify namespace exists
kubectl get namespace msa-app

# Check pod status
kubectl get pods -n msa-app

# View pod logs
kubectl logs <pod-name> -n msa-app
```

## Testing the Pipeline

1. **Manual Trigger**:
   - Go to Pipelines
   - Select your pipeline
   - Click "Run pipeline"

2. **Code Trigger**:
   - Make a change to `src/` directory
   - Commit and push to `main` or `develop` branch
   - Pipeline should trigger automatically

3. **Verify Deployment**:
   ```bash
   # Get AKS credentials
   az aks get-credentials --resource-group <rg-name> --name <aks-name>
   
   # Check deployments
   kubectl get deployments -n msa-app
   kubectl get pods -n msa-app
   kubectl get svc -n msa-app
   kubectl get ingress -n msa-app
   ```

## Reference

- Azure DevOps Pipeline Documentation: https://docs.microsoft.com/en-us/azure/devops/pipelines/
- Reference Implementation: https://github.com/nashtech-garage/azure-devops-ci-cd
- Kubernetes Manifest Task: https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/deploy/kubernetes-manifest
- Replace Tokens Extension: https://marketplace.visualstudio.com/items?itemName=ColinALM.replacetokens

