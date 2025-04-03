> This documentation is for installing Devtron in air-gapped clusters. If your cluster is NOT air-gapped, consider Installing Devtron referring this [documentation](https://docs.devtron.ai/enterprise-license) as air-gapped installations have certain limitations.

## Pre-requisites
1. Download [clone-images.sh](https://gist.githubusercontent.com/akshatsinha007/67b87fbaa3fc41f2400afcc990a22fff/raw/ad4b95d3dd51dbeec46bf3efa60965c758fa2824/clone.sh) and [devtron-images.txt.source](https://raw.githubusercontent.com/devtron-labs/charts/refs/heads/main/charts/devtron-enterprise/devtron-images.txt.source) on the VM which has public internet access as well as access to your private registry.
You can use the following commands:
```bash
wget https://gist.githubusercontent.com/akshatsinha007/67b87fbaa3fc41f2400afcc990a22fff/raw/23d86c237d1d055eccfd8b78e455283b79f5b8c3/clone-images.sh
wget https://raw.githubusercontent.com/devtron-labs/charts/refs/heads/main/charts/devtron-enterprise/devtron-images.txt.source
```
> You can also push all the images mentioned in [devtron-images.txt.source](https://raw.githubusercontent.com/devtron-labs/charts/refs/heads/main/charts/devtron-enterprise/devtron-images.txt.source) manually to your private registry if you wish to and skip to step 6. 

2. Install docker on the VM from where you're executing this script.
3. Set the value of `TARGET_REGISTRY`, `TARGET_REGISTRY_USERNAME`, `TARGET_REGISTRY_TOKEN` as well.
4. Platform Selection:
- For Linux/amd64
```bash
export PLATFORM="linux/amd64"
```

- For Linux/arm64
```bash
export PLATFORM="linux/arm64"
```

5. Make the script executable and run it:
```bash
chmod +x clone-images.sh
bash clone-images.sh
``` 
Wait for all the images to be pushed to your target registry. 

## Devtron Installation
Once all Devtron images are successfully pushed to your Container Registry, verify it once and then use the following helm commands to install Devtron.

Before starting, ensure you have created an image pull secret for your registry if authentication is required.

1. Create the namespace (if not already created)
    ```bash
    kubectl create ns devtroncd
    ```

2. Create the Docker registry secret
    ```bash
    kubectl create secret docker-registry devtron-imagepull \
      --namespace devtroncd \
      --docker-server=$TARGET_REGISTRY \
      --docker-username=$TARGET_REGISTRY_USERNAME \
      --docker-password=$TARGET_REGISTRY_TOKEN
    ```
    If you are installing Devtron with the CI/CD module or using Argo CD, create the secret in the following namespaces else, you can skip this step-:
    ```bash
    kubectl create secret docker-registry devtron-imagepull \
      --namespace devtron-cd \
      --docker-server=$TARGET_REGISTRY \
      --docker-username=$TARGET_REGISTRY_USERNAME \
      --docker-password=$TARGET_REGISTRY_TOKEN
    kubectl create secret docker-registry devtron-imagepull \
      --namespace devtron-ci \
      --docker-server=$TARGET_REGISTRY \
      --docker-username=$TARGET_REGISTRY_USERNAME \
      --docker-password=$TARGET_REGISTRY_TOKEN
    kubectl create secret docker-registry devtron-imagepull \
      --namespace argo \
      --docker-server=$TARGET_REGISTRY \
      --docker-username=$TARGET_REGISTRY_USERNAME \
      --docker-password=$TARGET_REGISTRY_TOKEN
    ```

### Get the latest Devtron Helm Chart

``` bash
helm pull devtron-enterprise --repo http://helm.devtron.ai
```
This would download the tar file of the devtron-enterprise chart, Make sure to replace the `<devtron-chart-file>` in the installation commands with this file name.

### Install Devtron without any Integration (Devtron Dashboard)

Use the below command to install Devtron without any Integrations

1. Without `imagePullSecrets`:
    ```bash
    helm install devtron <devtron-chart-file> -n devtroncd --set global.containerRegistry="$TARGET_REGISTRY" --set-string devtron.components.devtron.customOverrides.IS_AIR_GAP_ENVIRONMENT=true --set devtron.installer.modules={} --set devtron.monitoring.grafana.enabled=false --set devtron.notifier.enabled=false  --set devtron.security.enabled=false --set devtron.security.trivy.enabled=false 
    ```

2. With `imagePullSecrets`:
    ```bash
    helm install devtron <devtron-chart-file> -n devtroncd --set global.containerRegistry="$TARGET_REGISTRY" --set devtron.global.imagePullSecrets[0].name=devtron-imagepull --set-string devtron.components.devtron.customOverrides.IS_AIR_GAP_ENVIRONMENT=true --set devtron.installer.modules={} --set devtron.monitoring.grafana.enabled=false --set devtron.notifier.enabled=false  --set devtron.security.enabled=false --set devtron.security.trivy.enabled=false 
    ```

### Installing Devtron with CI/CD Mode
Use the below command to install Devtron with only the CI/CD module

1. Without `imagePullSecrets`:
    ```bash
    helm install devtron <devtron-chart-file> -n devtroncd --set global.containerRegistry="$TARGET_REGISTRY" --set-string devtron.components.devtron.customOverrides.IS_AIR_GAP_ENVIRONMENT=true --set devtron.monitoring.grafana.enabled=false --set devtron.notifier.enabled=false  --set devtron.security.enabled=false --set devtron.security.trivy.enabled=false 
    ```

2. With `imagePullSecrets`:
    ```bash
    helm install devtron <devtron-chart-file> -n devtroncd --set global.containerRegistry="$TARGET_REGISTRY" --set global.imagePullSecrets[0].name=devtron-imagepull --set-string devtron.components.devtron.customOverrides.IS_AIR_GAP_ENVIRONMENT=true
    ```

### Install Devtron with CICD Mode including Argocd

Use the below command to install Devtron with the CI/CD module and Argo CD

1. Without `imagePullSecrets`:
    ```bash
    helm install devtron <devtron-chart-file> --create-namespace -n devtroncd --set devtron.argo-cd.enabled=true --set global.containerRegistry="$TARGET_REGISTRY" --set devtron.argo-cd.global.image.repository="${TARGET_REGISTRY}/argocd" --set devtron.argo-cd.redis.image.repository="${TARGET_REGISTRY}/redis" --set-string devtron.components.devtron.customOverrides.IS_AIR_GAP_ENVIRONMENT=true --set devtron.monitoring.grafana.enabled=false --set devtron.notifier.enabled=false  --set devtron.security.enabled=false --set devtron.security.trivy.enabled=false 
    ```

2. With `imagePullSecrets`:
    ```bash
    helm install devtron <devtron-chart-file> --create-namespace -n devtroncd --set devtron.argo-cd.enabled=true --set global.containerRegistry="$TARGET_REGISTRY" --set devtron.argo-cd.global.image.repository="${TARGET_REGISTRY}/argocd" --set devtron.argo-cd.redis.image.repository="${TARGET_REGISTRY}/redis" --set global.imagePullSecrets[0].name=devtron-imagepull --set-string devtron.components.devtron.customOverrides.IS_AIR_GAP_ENVIRONMENT=true --set devtron.monitoring.grafana.enabled=false --set devtron.notifier.enabled=false  --set devtron.security.enabled=false --set devtron.security.trivy.enabled=false 
    ```

---

## Next Steps
After installation, refer [Devtron installation documentation](https://docs.devtron.ai/install/install-devtron-with-cicd-with-gitops#devtron-dashboard) for further steps, including obtaining the dashboard URL and the admin password.