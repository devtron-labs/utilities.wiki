This guide provides instructions for installing Devtron Enterprise edition or upgrading from the open-source (OSS) version to the Enterprise version using Helm.

## Pre-requisites for User:
1. Helm installed on your cluster
2. Access to the Kubernetes cluster where Devtron needs to be installed. (Please ensure that ArgoCD or Argo Workflows are not installed in this cluster as they can interfere in the Devtron installation).
3. If the cluster has restrictions on internet access please ensure that the registry domain `*.azurecr.io` shared along with credentials is whitelisted in the firewall rules.
4. Username, token, registry and [ent-values.yaml](https://raw.githubusercontent.com/devtron-labs/utilities/main/scripts/devtron-oss-to-ent/ent-values.yaml)(for fresh installation) or [ent-bom.yaml](https://raw.githubusercontent.com/devtron-labs/utilities/main/scripts/devtron-oss-to-ent/ent-bom.yaml)(for upgrade only) provided by the Devtron Team

## Setting up credentials and yaml file:

Before proceeding with the installation or upgrade, export the username and token variables and create the values.yaml or ent-bom.yaml:

```bash
export username=XXXXXXXXXXX
export token=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
export registry=XXXXXXXXXXXXXXXXX.XXXXXXXXXXXXXXXXXXXXXXXX.XXX
```

For Fresh Installation:
    ```
    vi ent-values.yaml
    ```

For Upgrade:
    ```
    vi ent-bom.yaml
    ```

## Fresh Installation of Devtron Enterprise

1. Add the Devtron Helm repository:
   ```bash
    kubectl create ns devtroncd
    helm repo add devtron https://helm.devtron.ai
    helm repo update devtron
   ```
   
2. Create ImagePullSecrets in devtroncd namespace:
   ```bash
   kubectl create secret docker-registry devtron-image-pull-enterprise \
      --namespace devtroncd \
      --docker-server=$registry \
      --docker-username=$username \
      --docker-password=$token
   ```

3. Install Devtron using Helm:
   ```bash
   helm install devtron devtron/devtron-operator -f ent-values.yaml --namespace devtroncd --set installer.modules={cicd} --set argo-cd.enabled=true --set security.enabled=true  --set notifier.enabled=true  --set security.trivy.enabled=true --set monitoring.grafana.enabled=true --set components.dashboard.registry=$registry --set components.devtron.registry=$registry --set components.kubelink.registry=$registry --set components.gitsensor.registry=$registry --set security.imageScanner.registry=$registry 
   ```
