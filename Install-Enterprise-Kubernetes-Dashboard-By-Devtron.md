## Pre-requisites
1. Download [clone-images.sh](https://raw.githubusercontent.com/devtron-labs/utilities/main/scripts/devtron-installation-utlities/kubernetes-dashboard/clone-images.sh) and [[devtron-images-ea-ent.txt.source](https://raw.githubusercontent.com/devtron-labs/utilities/main/scripts/devtron-installation-utlities/kubernetes-dashboard/devtron-images-ea-ent.txt.source)](https://raw.githubusercontent.com/devtron-labs/utilities/main/scripts/devtron-installation-utlities/kubernetes-dashboard/devtron-images-ea-ent.txt.source) on the VM which has public internet access as well as access to your private registry.
You can use the following commands:
```bash
wget https://raw.githubusercontent.com/devtron-labs/utilities/main/scripts/devtron-installation-utlities/kubernetes-dashboard/clone-images.sh
wget https://raw.githubusercontent.com/devtron-labs/utilities/main/scripts/devtron-installation-utlities/kubernetes-dashboard/devtron-images-ea-ent.txt.source
```
> You can also push all the images mentioned in [devtron-images-ea-ent.txt.source](https://raw.githubusercontent.com/devtron-labs/utilities/main/scripts/devtron-installation-utlities/kubernetes-dashboard/devtron-images-ea-ent.txt.source) manually to your private registry if you wish to and skip to step 6. 

2. Install podman on the VM from where you're executing this script.
3. Set the values of `SOURCE_REGISTRY_USERNAME` and  `SOURCE_REGISTRY_TOKEN` (The values of these variables are separately shared with you over the email by Devtron team)
4. Set the value of `TARGET_REGISTRY`, `TARGET_REGISTRY_USERNAME`, `TARGET_REGISTRY_TOKEN` as well.
5. Make the script executable and run it:
```bash
chmod +x clone-images.sh
bash clone-images.sh
``` 
Wait for all the images to be pushed to your target registry. 

6. Download and unzip the [devtron air-gapped helm chart](https://drive.google.com/file/d/1JgAMN8bmrzb_082nZX68qIC9YUIzMdPU/view?usp=sharing) on the bastion from which you are able to access your airgapped cluster.
```
tar -xzvf devtron-operator-0.22.58.tgz
cd devtron-operator
```


## Devtron Installation
Once all Devtron images are successfully pushed to your Container Registry, verify it once and then use the following helm commands to install Devtron from the Devtron air-gapped chart downloaded in Step-6 above. Make sure to run the helm install commands from within the `devtron-operator` directory.

### Create devtroncd namespace and imagePull Secret
```
kubectl create namespace devtroncd
kubectl create secret docker-registry devtron-image-pull-enterprise --namespace devtroncd --docker-server=$TARGET_REGISTRY_URL --docker-username=$TARGET_REGISTRY_USERNAME --docker-password=$TARGET_REGISTRY_TOKEN
```

### Install 
```
sed -i 's/devtroninc.azurecr.io/<TARGET_REGISTRY_URL>/g'  values.yaml
helm install devtron . -n devtroncd --set global.containerRegistry="TARGET_REGISTRY_URL" 
```
Make sure to replace the `TARGET_REGISTRY_URL` with the actual registry URL.

Refer the standard [Devtron installation documentation](https://docs.devtron.ai/install/install-devtron-with-cicd-with-gitops#devtron-dashboard) for further steps to get the dashboard and password for admin.