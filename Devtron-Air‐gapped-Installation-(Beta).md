

## Pre-requisites
1. Please install podman and yq on the VM from where you're executing the installation commands.
2. Download and unzip the [devtron air-gapped helm chart](https://drive.google.com/file/d/1VUDdHxvoy2WjFCOqu5Fpa5qlw6I8WrJA/view?usp=sharing)
3. tar -xzvf devtron-operator-0.22.57.tgz
4. cd devtron-operator
5. Download [clone-images.sh](https://gist.github.com/prakarsh-dt/818ac1c5c4fb29233f57bfc92fb607d4) in the devtron-operator directory and set the values of `SOURCE_REGISTRY_USERNAME` and  `SOURCE_REGISTRY_TOKEN` (The values of these variables are separately shared with you over the email)
6. Set the value of `TARGET_REGISTRY`, `TARGET_REGISTRY_USERNAME`, `TARGET_REGISTRY_TOKEN` (This registry should be accessible from the VM where you are running the cloning script and the K8s cluster where you’re installing Devtron)

## Devtron Installation
Once clone-images.sh executes successfully, you should have all the images pushed to your Container Registry. Verify it once and then use the following helm commands to install Devtron from the Devtron air-gapped chart which is also shared over the email. Make sure to run the helm install commands from within the devtron-operator directory.

### Install with CICD module only
```
helm install devtron . --create-namespace -n devtroncd --set installer.modules={cicd} --set global.containerRegistry="$TARGET_REGISTRY" 
```
### Install with Argo CD
```
helm install devtron . --create-namespace -n devtroncd --set installer.modules={cicd} --set argo-cd.enabled=true --set global.containerRegistry="$TARGET_REGISTRY" --set argo-cd.global.image.repository="${TARGET_REGISTRY}/argocd" --set argo-cd.redis.image.repository="${TARGET_REGISTRY}/redis"
```

Refer the standard [Devtron installation documentation](https://docs.devtron.ai/install/install-devtron-with-cicd-with-gitops#devtron-dashboard) for further steps to get the dashboard and password for admin.
