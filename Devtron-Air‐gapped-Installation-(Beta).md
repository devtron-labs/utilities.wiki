## Pre-requisites
1. Download [clone-images.sh](https://gist.github.com/prakarsh-dt/818ac1c5c4fb29233f57bfc92fb607d4) and [devtron-images.txt.source](https://gist.github.com/prakarsh-dt/818ac1c5c4fb29233f57bfc92fb607d4) on the VM which has public internet access as well as access to your private registry
2. Please install podman on the VM from where you're executing the script commands.
3. Set the values of `SOURCE_REGISTRY_USERNAME` and  `SOURCE_REGISTRY_TOKEN` (The values of these variables are separately shared with you over the email)
4. Set the value of `TARGET_REGISTRY`, `TARGET_REGISTRY_USERNAME`, `TARGET_REGISTRY_TOKEN` as well
5. Run clone-images.sh script using `bash clone-images.sh` and wait for all images to be pushed to your target registry.
6. Download and unzip the [devtron air-gapped helm chart](https://drive.google.com/file/d/1VUDdHxvoy2WjFCOqu5Fpa5qlw6I8WrJA/view?usp=sharing) on the bastion from which you are able to access your airgapped cluster.
7. tar -xzvf devtron-operator-0.22.57.tgz
8. cd devtron-operator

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

### Use imagePullSecrets
```
helm install devtron . --create-namespace -n devtroncd --set installer.modules={cicd} --set argo-cd.enabled=true --set global.containerRegistry="$TARGET_REGISTRY" --set argo-cd.global.image.repository="${TARGET_REGISTRY}/argocd" --set argo-cd.redis.image.repository="${TARGET_REGISTRY}/redis" --set global.imagePullSecrets[0].name=regcred
```
Make sure that secret is present in devtroncd and argo namespaces as well as replace `regcred` with name of your imagePullSecret name.

Refer the standard [Devtron installation documentation](https://docs.devtron.ai/install/install-devtron-with-cicd-with-gitops#devtron-dashboard) for further steps to get the dashboard and password for admin.