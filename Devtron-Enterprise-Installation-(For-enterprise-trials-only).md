This guide provides instructions for installing Devtron Enterprise edition or upgrading from the open-source (OSS) version to the Enterprise version using Helm.

## Pre-requisites for User:
1. Helm installed on your cluster
2. Access to the Kubernetes cluster where Devtron needs to be installed. (Please ensure that ArgoCD or Argo Workflows are not installed in this cluster as they can interfere in the Devtron installation).
3. If the cluster has restrictions on internet access please ensure that the registry domain shared along with credentials is whitelisted in the firewall rules.
4. Username, token, registry and [ent-values.yaml](https://github.com/devtron-labs/utilities/tree/main/scripts/devtron-oss-to-ent/ent-values.yaml)(for fresh installation) or [ent-bom.yaml](scripts/devtron-oss-to-ent/ent-bom.yaml)(for upgrade only) provided by the Devtron Team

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

### If Air-gapped Cluster 
If the cluster is air-gapped or if whitelisting is not possible, Refer [this document](https://github.com/devtron-labs/utilities/wiki/Devtron-Air%E2%80%90gapped-Installation-(Beta)) for the air-gapped installations.


## Running the script to convert Devtron OSS to enterprise version
Run the following script to convert your cluster from OSS to enterprise:

```bash
curl -O https://raw.githubusercontent.com/devtron-labs/utilities/main/scripts/devtron-oss-to-ent/devtron-enterprise.sh && bash devtron-enterprise.sh 
```


>>> **PS:** The credentials provided for evaluation or trial purposes will expire once the evaluation or trial period concludes. Please make sure to revert your stack to the OSS version or purchase an enterprise subscription before the trial ends. Continuing to use Devtron enterprise beyond the evaluation period without a valid license may result in a licensing violation.

