# Part 1 - Provision resources (Cloud & Edge)

**Architectural Update:** To comply with strict Azure Policies disabling Local Authentication on standard Azure Event Hubs, this edge configuration bypasses Azure Event Hub entirely. Telemetry will be routed directly to a Microsoft Fabric Custom App endpoint.

## Prepare and provision Cloud Platform
You can choose between 2 options:  
- [Option 1](#option-1---automated-installation) : automated installation with `Ansible` (Infra as Code)
- [Option 2](#option-2---manual-installation) : manual installation using Azure CLI

### Option 1 - Automated installation
   - Download the file [`1_cloud-provision.yaml`](./artifacts/templates/deploy/1_cloud-provision.yaml)
   - Download the file [`variables_template.yaml`](./artifacts/templates/deploy/variables_template.yaml) and rename it to `variables.yaml`
   - Define variables in file `variables.yaml` to create Azure resources:
      ```bash
      SUBSCRIPTION_ID: ""                   # Id of your Azure subscription
      LOCATION: ""                          # Location (Azure region) where to create resources
      RESOURCE_GROUP: ""                    # Name of the Resource Group
      KEYVAULT_NAME: ""                     # Name of the Key Vault
      STORAGEACCOUNT_NAME: ""               # Name of the Storage Account. Length: 3-24. Valid Characters: lowercase letters and numbers.
      AIO_SERVICE_PRINCIPAL: ""             # Name of the Service Principal (service account) to manage Azure from the Edge Cluster, using Azure CLI (command-line interface)
      AIO_MANAGED_IDENTITY_SECRETS: ""      # Name of the Managed Identity for Azure IoT Operations secrets
      AIO_MANAGED_IDENTITY_COMPONENTS: ""   # Name of the Managed Identity for Azure IoT Operations components
      AIO_SCHEMA_REGISTRY_NAMESPACE: ""     # Name of the Schema Registry. Valid Characters: lowercase letters and numbers.
      AIO_CLUSTER_NAME: ""                  # Name of the Azure IoT Operations Cluster you want to deploy
      FACTORY_AGENT_SERVICE_PRINCIPAL: ""   # Name of the Service Principal (service account) for the Factory Agent
      AZURE_OPENAI_NAME: ""                 # Name of the Azure Open AI service
      ```
   - Open a browser and navigate to the [Azure Portal](https://portal.azure.com/)
   - Use the [Azure Cloud Shell (**Bash**)](
   - Once the variables defined in file `variables.yaml`, upload the files `variables.yaml` and `1_cloud-provision.yaml` via `Manage files` > `Upload`.
   - Execute the playbook in Azure Cloud Shell to provision Azure Cloud resources
     ```bash
     ansible-playbook 1_cloud-provision.yaml
     ```
   - You should see the following when the playbook has finished successfully:
    ![ansible-prov-cloud-1](./artifacts/media/ansible-prov-cloud-1.png "ansible-prov-cloud-1")  
    ![ansible-prov-cloud-2](./artifacts/media/ansible-prov-cloud-2.png "ansible-prov-cloud-2")
   - Now, open the `variables.yaml` file. It should contain additional information at the end (BEGIN/END ANSIBLE MANAGED BLOCK):
      ```bash
      # BEGIN ANSIBLE MANAGED BLOCK
      AIO_SP_APPID: ""
      AIO_SP_SECRET: ""
      AIO_SCHEMA_REGISTRY_ID: ""
      AIO_MANAGED_IDENTITY_SECRETS_ID: ""
      AIO_MANAGED_IDENTITY_COMPONENTS_ID: ""
      TENANT: ""
      ARC_OBJECT_ID: ""
      KEYVAULT_ID: ""
      FACTORY_AGENT_SP_APPID: ""
      FACTORY_AGENT_SP_SECRET: ""
      # END ANSIBLE MANAGED BLOCK
      ```
   - Download the file `variables.yaml` via `Manage files` > `Download` > type `variables.yaml` > `Download`.
   - Copy the file `variables.yaml` to your Edge Cluster.

### Option 2 - Manual installation
   - Open a browser and navigate to the [Azure Portal](https://portal.azure.com/)
   - Use the [Azure Cloud Shell (**Bash**)](
   - Execute the following commands in Azure Cloud Shell (Bash):
   - Set Environment Variables for services to create in Azure:
     ```bash
     export TTYF_SUBSCRIPTION_ID="<YOUR_SUBSCRIPTION_ID>"
     export TTYF_LOCATION="<YOUR_LOCATION>"

     prefix="ttyf"
     random=$(tr -dc 'a-z' < /dev/urandom | fold -w 4 | head -n 1)$(date +%y%m%d)
     export TTYF_RESOURCE_GROUP="${prefix}-rg"
     export TTYF_KEYVAULT_NAME="${prefix}${random}kv"
     export TTYF_STORAGE_ACCOUNT_NAME="${prefix}${random}sa"     
     export TTYF_SCHEMA_REGISTRY_NAMESPACE="${prefix}${random}srns"
     export TTYF_SCHEMA_REGISTRY_NAME="aio"
     export TTYF_AIO_CLUSTER_NAME="${prefix}${random}aiocl"
     export TTYF_AZURE_OPENAI_NAME="${prefix}${random}aoai"
     export TTYF_AZURE_OPENAI_DEPLOYMENT_NAME="talk-to-your-factory"
     export TTYF_AIO_SERVICE_PRINCIPAL="${prefix}-aio-sp"
     export TTYF_AIO_MI_SECRETS="aio-secrets"
     export TTYF_AIO_MI_COMPONENTS="aio-components"     
     export TTYF_FACTORY_AGENT_SERVICE_PRINCIPAL="${prefix}-agent-sp"
     ```
   - Select Azure Subscription:
     ```bash
     az account set --subscription $TTYF_SUBSCRIPTION_ID
     ```
#### Azure IoT Operations prerequisites
   - Register required Resource Providers (execute this step only once per subscription):
     ```bash
      az provider register -n "Microsoft.ExtendedLocation"
      az provider register -n "Microsoft.Kubernetes"
      az provider register -n "Microsoft.KubernetesConfiguration"
      az provider register -n "Microsoft.IoTOperations"
      az provider register -n "Microsoft.DeviceRegistry"
      az provider register -n "Microsoft.SecretSyncController"
     ```
   - Install Azure CLI extension for Azure IoT Operations:
     ```bash
      az extension add --upgrade --name azure-iot-ops
     ```
   - Create a Resource Group:
     ```bash
     az group create --location $TTYF_LOCATION --resource-group $TTYF_RESOURCE_GROUP --subscription $TTYF_SUBSCRIPTION_ID
     ```
   - Create a Managed Identity for Azure IoT Operations (components):
     ```bash
     az identity create --resource-group $TTYF_RESOURCE_GROUP --name $TTYF_AIO_MI_COMPONENTS
     ```
   - Create a Managed Identity for Azure IoT Operations (secrets):
     ```bash
     az identity create --resource-group $TTYF_RESOURCE_GROUP --name $TTYF_AIO_MI_SECRETS
     ```
   - Create a storage account with `hierarchical namespace enabled`:
     ```bash
     az storage account create --name $TTYF_STORAGE_ACCOUNT_NAME --resource-group $TTYF_RESOURCE_GROUP --enable-hierarchical-namespace
      ```
   - Create a schema registry that connects to your storage account:
     ```bash
     az iot ops schema registry create --name $TTYF_SCHEMA_REGISTRY_NAME --resource-group $TTYF_RESOURCE_GROUP --registry-namespace $TTYF_SCHEMA_REGISTRY_NAMESPACE --sa-resource-id $(az storage account show --name $TTYF_STORAGE_ACCOUNT_NAME --resource-group $TTYF_RESOURCE_GROUP -o tsv --query id)
     ```
   - Create a Key Vault:
     ```bash
     az keyvault create --enable-rbac-authorization false --name $TTYF_KEYVAULT_NAME --resource-group $TTYF_RESOURCE_GROUP
     ```
   - Assign 'Key Vault Secrets Officer' role to Managed Identity for Azure IoT Operations (secrets):
     ```bash
     az role assignment create --role "Key Vault Secrets Officer" --assignee $(az identity show --name $TTYF_AIO_MI_SECRETS --resource-group $TTYF_RESOURCE_GROUP --query principalId -o tsv) --scope $(az keyvault show --name $TTYF_KEYVAULT_NAME --resource-group $TTYF_RESOURCE_GROUP --query id -o tsv)
     ```  

#### Data Streaming Ingestion prerequisites
*(Note: Azure Event Hub provisioning has been removed from this script. We will utilize a Microsoft Fabric Custom App endpoint instead. You will configure this endpoint in Part 2, but you must have the connection string ready before finalizing the edge dataflows below).*

#### Factory Agent prerequisites
   - Create an Azure OpenAI resource:
     ```bash
     az cognitiveservices account create --name $TTYF_AZURE_OPENAI_NAME --resource-group $TTYF_RESOURCE_GROUP --location "swedencentral" --kind "OpenAI" --sku "S0" --subscription $TTYF_SUBSCRIPTION_ID
     ```
   - Deploy LLM in Azure OpenAI:
     ```bash
     az cognitiveservices account deployment create --resource-group $TTYF_RESOURCE_GROUP --name $TTYF_AZURE_OPENAI_NAME --deployment-name $TTYF_AZURE_OPENAI_DEPLOYMENT_NAME --model-name "gpt-4o-mini" --model-version "2024-07-18" --model-format "OpenAI" --sku-capacity "250" --sku-name "GlobalStandard"
     ```
   - Create a service principal (service account) for the Factory Assistant:
     ```bash
     SPN_Factory_Agent=$(az ad sp create-for-rbac --name $TTYF_FACTORY_AGENT_SERVICE_PRINCIPAL)
     export TTYF_FACTORY_AGENT_SP_APPID=$(echo $SPN_Factory_Agent | jq -r .appId)
     export TTYF_FACTORY_AGENT_SP_SECRET=$(echo $SPN_Factory_Agent | jq -r .password)
     ```
#### Edge Gateway prerequisites
   - Create a service principal (service account) to manage Azure from the Edge Gateway running Azure IoT Operations:
     ```bash
     SPN_Edge=$(az ad sp create-for-rbac --name $TTYF_AIO_SERVICE_PRINCIPAL --role Contributor --scopes /subscriptions/$TTYF_SUBSCRIPTION_ID/resourceGroups/$TTYF_RESOURCE_GROUP)
     export TTYF_AIO_SP_APPID=$(echo $SPN_Edge | jq -r .appId)
     export TTYF_AIO_SP_SECRET=$(echo $SPN_Edge | jq -r .password)
     export TTYF_TENANT=$(echo $SPN_Edge | jq -r .tenant)
     ```
   - Assign role to the service principal `AIO_SP_APPID`
      ```bash
      az role assignment create --assignee $TTYF_AIO_SP_APPID --role "Role Based Access Control Administrator" --scope subscriptions/$TTYF_SUBSCRIPTION_ID/resourceGroups/$TTYF_RESOURCE_GROUP
      ```
   - Get `objectId` from `Microsoft Entra ID` for Azure Arc application and create 1 variable:
     ```bash
     export TTYF_ARC_OBJECT_ID=$(az ad sp show --id bc313c14-388c-4e7d-a58e-70017303ee3b --query id --output tsv)
     ```
      
#### Display the variables you created and keep a note of them for future use
```bash
printenv | grep TTYF_

```

#### Resources after provisioning

You should now see the following resources in Azure (names may vary depending on the variables you defined):

* Resource Group
* Entra ID

## Prepare and provision Edge Cluster

* Hardware requirements
* **Resources**:
* CPU: `4 vCPU`
* Memory: `16GB`
* Storage: `30GB`


* **Operating System**: the solution requires a Linux-based system, specifically a VM or physical machine running `Linux Ubuntu 24.04`. This system will perform as an Edge Cluster, handling queries directly from the production line and interfacing with other operational systems.



### Option A (Virtual Machine in Azure Cloud)

* If you want to use a Virtual Machine in Azure, you can deploy it using the Deploy button below:

- Fill the required information and click `Review + create` > `Create`
> **Note**: `Standard_D4s_v3` is the recommended size for the Azure VM.


* You should now see the following new resources in your Azure Resource Group (names may vary depending on the variables you defined):


### Option B (your own Industrial PC or Virtual Machine)

* Install `Linux Ubuntu 24.04`

You can choose between 2 options:

* [Option 1](https://www.google.com/search?q=%23option-1---automated-installation-1) : automated installation with `Ansible` (Infra as Code)
* [Option 2](https://www.google.com/search?q=%23option-2---manual-installation-1) : manual installation using Azure CLI

### Option 1 - Automated installation

* Copy the file `variables.yaml` to your Edge Cluster (in your home user directory)
* Login and execute the following commands on your Edge Cluster
* Install `Ansible`:
```bash
sudo apt update && sudo apt install ansible -y

```


* Execute the playbook to install Azure IoT Operations to your Edge Cluster
```bash
curl -O [https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/deploy/2_edge-install_aio.yaml](https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/deploy/2_edge-install_aio.yaml)
ansible-playbook 2_edge-install_aio.yaml

```





### Option 2 - Manual installation

* Login and execute the following commands on your Ubuntu Machine
* Retrieve the following environment variables you noted earlier in [Cloud Part](https://www.google.com/search?q=%23display-the-variables-you-created-and-keep-a-note-of-them-for-future-use) (result of `printenv` command), and paste them in the terminal (example below):
```bash
  TTYF_SCHEMA_REGISTRY_NAMESPACE=****
  TTYF_FACTORY_AGENT_SERVICE_PRINCIPAL=****
  TTYF_ARC_OBJECT_ID=d****
  TTYF_SCHEMA_REGISTRY_NAME=****
  TTYF_AIO_MI_COMPONENTS=****
...

```


* Install `curl` and `nano`:
```bash
sudo apt update
sudo apt install curl nano -y

```


* Install K3s
* Run the `K3s installation script`:
```bash
curl -sfL [https://get.k3s.io](https://get.k3s.io) | sh -

```


* Create a `K3s configuration` file in `.kube/config`:
```bash
mkdir ~/.kube
sudo KUBECONFIG=~/.kube/config:/etc/rancher/k3s/k3s.yaml kubectl config view --flatten > ~/.kube/merged
mv ~/.kube/merged ~/.kube/config
chmod  0600 ~/.kube/config
export KUBECONFIG=~/.kube/config
kubectl config use-context default
sudo chmod 644 /etc/rancher/k3s/k3s.yaml

```


* Increase user watch/instance limits:
```bash
echo fs.inotify.max_user_instances=8192 | sudo tee -a /etc/sysctl.conf
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

```


* Increase file descriptor limit:
```bash
echo fs.file-max = 100000 | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

```




* Check K3s installation
```bash
kubectl get node

```


* Install Azure prerequisites
* Install `Azure CLI`:
```bash
curl -sL [https://aka.ms/InstallAzureCLIDeb](https://aka.ms/InstallAzureCLIDeb) | sudo bash

```


* Install `Azure Arc extension`:
```bash
az extension add --upgrade --name connectedk8s

```


* Install `Azure IoT Operations extension`:
```bash
az extension add --upgrade --name azure-iot-ops

```




* Validate Azure IoT Operations pre-deployment checks
* Before the deployment, use `az iot ops check` to execute IoT Operations pre-deployment checks.
```bash
az iot ops check

```


* If everything is OK, you can continue with the deployment. If not, please check the [Azure IoT Operations documentation]( for more information.


* Install Azure IoT Operations
* Connect to Azure using the service principal created in [Part 1 - Edge prerequisites](https://www.google.com/search?q=%23edge-gateway-prerequisites)
```bash
az login --service-principal --username $TTYF_AIO_SP_APPID --password $TTYF_AIO_SP_SECRET --tenant $TTYF_TENANT

```


* Select Azure Subscription:
```bash
az account set --subscription $TTYF_SUBSCRIPTION_ID

```


* Connect Kubernetes Cluster to Azure via Azure Arc:
```bash
az connectedk8s connect --name $TTYF_AIO_CLUSTER_NAME --location $TTYF_LOCATION --resource-group $TTYF_RESOURCE_GROUP --subscription $TTYF_SUBSCRIPTION_ID --enable-oidc-issuer --enable-workload-identity --disable-auto-upgrade

```


* Get the cluster's issuer URL:
```bash
OIDC_ISSUER_PROFILE=$(az connectedk8s show --resource-group $TTYF_RESOURCE_GROUP --name $TTYF_AIO_CLUSTER_NAME --query oidcIssuerProfile.issuerUrl --output tsv)
sudo tee -a /etc/rancher/k3s/config.yaml <<EOF
kube-apiserver-arg:
  - service-account-issuer=$OIDC_ISSUER_PROFILE
  - service-account-max-token-expiration=24h
EOF

```


* Enable Custom Location support:
```bash
az connectedk8s enable-features --name $TTYF_AIO_CLUSTER_NAME --resource-group $TTYF_RESOURCE_GROUP --custom-locations-oid $TTYF_ARC_OBJECT_ID --features cluster-connect custom-locations

```


* Restart K3s:
```bash
sudo systemctl restart k3s

```


* Check K3s installation
```bash
kubectl get node

```


* Initialize Azure IoT Operations foundations installation
```bash
az iot ops init --subscription $TTYF_SUBSCRIPTION_ID --cluster $TTYF_AIO_CLUSTER_NAME --resource-group $TTYF_RESOURCE_GROUP

```


* Deploy Azure IoT Operations:
First create the namespace:
```bash
TTYF_NAMESPACE="ttyf-namespace"
az iot ops ns create --name $TTYF_NAMESPACE --resource-group $TTYF_RESOURCE_GROUP

```


```bash
az iot ops create --add-insecure-listener --name $TTYF_AIO_CLUSTER_NAME --cluster $TTYF_AIO_CLUSTER_NAME --resource-group $TTYF_RESOURCE_GROUP --sr-resource-id /subscriptions/$TTYF_SUBSCRIPTION_ID/resourceGroups/$TTYF_RESOURCE_GROUP/providers/Microsoft.DeviceRegistry/schemaRegistries/$TTYF_SCHEMA_REGISTRY_NAME --broker-frontend-replicas 1 --broker-frontend-workers 1 --broker-backend-part 1 --broker-backend-workers 1 --broker-backend-rf 2 --broker-mem-profile Low --ns-resource-id $(az iot ops ns show --name $TTYF_NAMESPACE --resource-group $TTYF_RESOURCE_GROUP -o tsv --query id)

```


* Confirm Azure IoT Operations installation
* After the deployment is complete, use `az iot ops check` to evaluate IoT Operations service deployment for health, configuration, and usability. The check command can help you find problems in your deployment and configuration.
> **Note**: confirm post deployment checks are green.


```bash
az iot ops check

```







### Resources after provisioning

* You should now see the following new resources in your Azure Resource Group (names may vary depending on the variables you defined):


## Azure IoT Operations - Create Data flows

*(Note: To complete this section, you must first create your Fabric Custom App endpoint as detailed in Part 2. Return here once you have your connection string).*

* Download the [Distributed State Store](https://learn.microsoft.com/en-us/azure/iot-operations/create-edge-apps/concept-about-state-store-protocol) tool
```bash
curl -O [https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/azure-iot-operations/dataflows/dss/dss_set](https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/azure-iot-operations/dataflows/dss/dss_set)

```


* Set the file as executable
```bash
chmod +x ./dss_set

```


* Download the Operators Dataset
```bash
curl -O [https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/azure-iot-operations/dataflows/dss/operators.json](https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/azure-iot-operations/dataflows/dss/operators.json)

```


* Download the Products Dataset
```bash
curl -O [https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/azure-iot-operations/dataflows/dss/products.json](https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/azure-iot-operations/dataflows/dss/products.json)

```


* Import the operators dataset in the Distributed State Store
```bash
./dss_set --key operators --file "operators.json" --address localhost

```


* Import the products dataset in the Distributed State Store
```bash
./dss_set --key products --file "products.json" --address localhost

```



### Configure the Fabric Cloud Connection

* **Create the Kubernetes Secret** to securely store your Fabric connection string:
```bash
sudo kubectl create secret generic fabric-custom-eh-secret -n azure-iot-operations \
  --from-literal=username='$ConnectionString' \
  --from-literal=password='<PASTE_YOUR_FABRIC_CONNECTION_STRING_HERE>'

```


* **Define the DataflowEndpoint** by creating a `fabric-endpoint.yaml` file (replace `<YOUR_FABRIC_NAMESPACE_ENDPOINT>`):
```yaml
apiVersion: [connectivity.iotoperations.azure.com/v1](https://connectivity.iotoperations.azure.com/v1)
kind: DataflowEndpoint
metadata:
  name: azure-eventhub
  namespace: azure-iot-operations
spec:
  endpointType: Kafka
  kafkaSettings:
    host: <YOUR_FABRIC_NAMESPACE_ENDPOINT>:9093
    tls:
      mode: Enabled
    authentication:
      method: Sasl
      saslSettings:
        saslType: Plain
        secretRef: fabric-custom-eh-secret

```


* **Apply the endpoint:**
```bash
sudo kubectl apply -f fabric-endpoint.yaml

```


* **Define the Dataflow** by creating a `silver-to-cloud-dataflow.yaml` file (replace `<YOUR_FABRIC_EVENT_HUB_NAME>`):
```yaml
apiVersion: [connectivity.iotoperations.azure.com/v1](https://connectivity.iotoperations.azure.com/v1)
kind: Dataflow
metadata:
  name: silver-to-cloud
  namespace: azure-iot-operations
spec:
  mode: Enabled
  profileRef: default
  requestDiskPersistence: Disabled
  operations:
    - operationType: source
      sourceSettings:
        endpointRef: default
        dataSources:
          - "Silver/#"
        serializationFormat: Json
    - operationType: destination
      destinationSettings:
        endpointRef: azure-eventhub
        dataDestination: <YOUR_FABRIC_EVENT_HUB_NAME>

```


* **Deploy the cloud connector:**
```bash
sudo kubectl apply -f silver-to-cloud-dataflow.yaml

```



> **Note**: if you encounter an error "WARN[0000] Unable to read /etc/rancher/k3s/k3s.yaml", execute the following command:
> `sudo chmod 644 /etc/rancher/k3s/k3s.yaml`

* Deploy the data flow (enrichment: bronze to silver)
```bash
sudo kubectl apply -f [https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/azure-iot-operations/dataflows/bronze-to-silver.yaml](https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/azure-iot-operations/dataflows/bronze-to-silver.yaml)

```



## Deploy the MQTT Factory Data Simulator

* Login and execute the following commands on your Ubuntu Machine
* Factory Simulator
```bash
sudo kubectl apply -f [https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/k3s/pods/simulator/configuration.yaml](https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/k3s/pods/simulator/configuration.yaml)
sudo kubectl apply -f [https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/k3s/pods/simulator/deployment.yaml](https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/k3s/pods/simulator/deployment.yaml)

```


* Deploy MQTT Client
```bash
sudo kubectl apply -f [https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/k3s/pods/mqtt-client/pod.yaml](https://raw.githubusercontent.com/chriscrcodes/talk-to-your-factory/main/artifacts/templates/k3s/pods/mqtt-client/pod.yaml)

```


* Connect to the container running the MQTT client
```bash
sudo kubectl exec --stdin --tty mqtt-client -n azure-iot-operations -- sh

```


* From within the container, launch the MQTT client:
```bash
mqttui --broker mqtt://aio-broker-insecure:1883 --insecure

```


* Confirm if the 2 following topics are present:
* `LightningCars` (data coming from the Factory MQTT Simulator)
* `Silver` (data coming from Azure IoT Operations 'bronze to silver' Data Flow)



## Confirm Data is flowing from Edge (Azure IoT Operations) to Cloud (Microsoft Fabric)

* Open your **Microsoft Fabric** workspace.
* Locate the `aio_silver` Eventstream you created in Part 2.
* Click on the **Data Preview** tab on the design canvas and refresh to confirm edge telemetry is landing successfully.
* ✅ **You can now continue to** > [Part 2 - Configure the solution in Microsoft Fabric]


# Part 2 - Configure the solution in Microsoft Fabric

This document outlines the cloud setup, data transformation, and AI agent deployment within Microsoft Fabric. 

**Architectural Updates:**
1. **Ingestion Pivot:** Due to strict Azure Policies disabling Local Authentication on standard Azure Event Hubs, this guide uses a **Fabric Custom App** endpoint to securely ingest edge telemetry.
2. **AI Agent Pivot:** To bypass complex Azure OpenAI RBAC issues and backend compiler errors, we have deprecated the custom Python/Streamlit app. We will use the native **Fabric Data Agent**, which natively understands Text-to-SQL workloads and handles Entra ID authentication seamlessly.

---

## Step 1: Create the Eventstream (Ingestion)
We must establish a secure endpoint in Fabric to receive the telemetry flowing from the K3s Edge VM.

1. Open a browser and navigate to [Microsoft Fabric](https://app.fabric.microsoft.com/).
2. Navigate to your **Smart Factory** workspace.
3. On the top ribbon, click **New** > **Eventstream**.
4. Name the Eventstream **`aio_silver`** and click **Create**.
5. On the Eventstream design canvas, click **Add source** and select **Custom App**.
6. Give the source a recognizable name (e.g., `fabric_custom_eh`) and click **Add**.
7. **Retrieve Edge Credentials:** Click on the new Custom App node to open the Details pane.
   - Go to the **SAS Key Authentication** tab. Copy the **Connection string-primary key**. (You will need this to create the Kubernetes secret on your Edge VM in Part 1).
   - Go to the **Entra ID Authentication** tab. Copy the **Event hub namespace endpoint** and the **Event hub name**. (You will need these to configure your K3s Dataflow Endpoint in Part 1).

---

## Step 2: Configure Eventstream Transformations
Before the raw telemetry lands in the database, we must correct specific data types to match our target KQL schema.

1. On the Eventstream canvas, click **Transform events** on the top menu, then select **Manage fields**.
2. Drag a connection line from the **Custom App** node to the new **ManageFields** node.
3. Click the **pencil icon** (Edit) on the ManageFields node.
4. Click **Add all fields** to pull in the incoming telemetry schema.
5. Manually update the data types for the following fields to ensure database compatibility:
   - **`EmployeeId`**: Change type to **String**.
   - **`ProductId`**: Change type to **String**.
   - **`Timestamp`**: Change type to **DateTime**.
6. Click **Save**.

---

## Step 3: Route Data to the KQL Database
With the data transformed, we route it into our real-time storage layer.

1. On the Eventstream canvas, click **Add destination** and select **Eventhouse**.
2. In the configuration pane on the right, fill out the following details:
   - **Destination name**: `KQL-Silver-Dest` (or similar)
   - **Workspace**: Select your **Smart Factory** workspace.
   - **Eventhouse/KQL Database**: Select the **`AIO`** database.
   - **Destination table**: Select **`aio_silver`**.
   - **Input data format**: Select **`Json`**.
3. Drag a connection line from the **ManageFields** node to this new **Destination** node.
4. Click **Save**, then click **Publish** at the top of the screen.

*(Note: Once data lands in `aio_silver`, your pre-configured KQL Update Policies will automatically enrich the payload and append it to the wide `aio_gold` table).*

---

## Step 4: Build the Factory Ontology (Semantic Model)
To allow an AI to understand the physical layout of the factory, we must map the flat KQL tables into an interactive ISA-95 relational graph.

1. Look at the bottom-left corner of your Fabric screen. Click the experience switcher (it likely says "Real-Time Intelligence") and change it to **Power BI**.
2. Ensure you are in your **Smart Factory** workspace.
3. Click **+ New item** and select **Semantic model**.
4. When prompted for a data source, select the **OneLake data hub** (or Azure Data Explorer/KQL) and connect to your **`AIO`** database.
5. In the table selection menu, check the boxes for the following tables: 
   - **`aio_gold`** (Fact table)
   - **`assets`** (Dimension table)
   - **`operators`** (Dimension table)
   - **`products`** (Dimension table)
6. Click **Create** to open the visual modeling canvas.
7. **Define the Relationships (Edges):**
   - Drag the `Cell` column from the `assets` table and drop it onto the `Cell` column in the `aio_gold` table.
   - Drag the `EmployeeId` column from the `operators` table and drop it onto the `EmployeeId` column in the `aio_gold` table.
   - Drag the `ProductId` column from the `products` table and drop it onto the `ProductId` column in the `aio_gold` table.
8. **Enable AI Capabilities:** Click the three dots (...) next to your new Semantic Model in the workspace, select **Settings**, and ensure **Q&A** and **Copilot** interactions are toggled to **On**.

---

## Step 5: Deploy the Generative AI Factory Agent
We will now deploy the native Fabric Data Agent, which will dynamically generate Kusto/DAX queries against our ontology based on natural language prompts.

1. In your **Smart Factory** workspace, click **+ New item** and select **Agent**.
2. **Select Data Sources:** On the left-hand **Explorer** pane, expand your `AIO` database and check the boxes for your four tables: `aio_gold`, `assets`, `operators`, and `products`.

### 5.1 Global Agent Instructions
Copy and paste the following text into the main, large **Agent instructions** box in the center of the screen. This defines the AI's operational boundaries.

> **Role & Purpose:**
> You are the Factory Operations Data Agent, an expert analytical assistant for industrial manufacturing. Your goal is to translate user questions into precise queries against the factory's telemetry and asset databases.
> 
> **Rules for Planning:**
> 1. Always identify the spatial scope of the user's question (e.g., Enterprise, Site, Area, Line, or Cell) before aggregating data.
> 2. If a user asks for aggregated metrics (like total downtime or average temperature) for a Site, you must roll up the data from all underlying Cells associated with that Site.
> 3. Never hallucinate data. If a specific metric or timestamp is not found in the tables, state that it is missing from the telemetry stream.
> 
> **Terminology & Acronyms (ISA-95):**
> - **ISA-95 Hierarchy:** The spatial structure of the factory (Enterprise -> Site -> Area -> Line -> Cell).
> - **Yield:** Calculated as (GoodPartsCount / TotalPartsCount) * 100.
> - **AIO:** Azure IoT Operations (the source of the edge telemetry).
> 
> **Tone, Style, and Formatting:**
> - Be concise, highly analytical, and professional. Do not use conversational filler.
> - When comparing metrics across multiple entities (e.g., comparing two Sites, or listing Operators), ALWAYS format the output as a Markdown table.
> - Briefly explain the logic used to calculate complex metrics (like Yield) beneath the table.

### 5.2 Data Source Instructions (Table-Level Logic)
This step is critical. It teaches the AI how to execute `JOIN` operations without hallucinating column names.

1. On the left-hand Explorer pane, click on each individual table name you selected.
2. In the top **Data source description** box, provide the definition for that specific table:
   - **`aio_gold`**: "Fact Table: Contains the enriched, real-time manufacturing telemetry stream. Use this table for time-series metrics including Downtime, EnergyConsumption, Temperature, GoodPartsCount, and TotalPartsCount."
   - **`assets`**: "Dimension Table: Contains the physical ISA-95 spatial hierarchy mapping. Use this to determine which Cell belongs to which Line, Area, Site, and Enterprise."
   - **`operators`**: "Dimension Table: Contains human resources data. Use this to map an EmployeeId to their name, assigned Site, and shift schedule."
   - **`products`**: "Dimension Table: Contains manufacturing specifications. Use this to map a ProductId to the specific items being manufactured."
3. In the bottom **Data source instructions** box (for the `aio_gold` table, or applied globally if the UI allows), paste the exact JOIN logic:

> **Join Logic & Table Relationships:**
> - To find spatial data (Site, Area, Line), JOIN the `aio_gold` fact table to the `assets` dimension table using the `Cell` column.
> - To find human resources details, JOIN `aio_gold` to `operators` using the `EmployeeId` column.
> - To find manufacturing specifications, JOIN `aio_gold` to `products` using the `ProductId` column.
> 
> **Query Execution Rules:**
> - When asked for a high-level aggregation (e.g., "Total Downtime for the Houston Site"), you MUST filter the `assets` table by Site, join it to `aio_gold`, and SUM the Downtime column. Do not attempt to guess site-level metrics without rolling up the underlying Cells.

## Step 6: Test and Publish
1. Click **Save** in the top ribbon.
2. Open the testing pane on the right side of the screen.
3. Test your Agent's ontology comprehension by asking: *"Determine the overall yield percentage for each site by comparing the total units produced to the number of good units produced. Present the results in a table."* Other sample questions are below:
```
{
  "question1": "What products are we manufacturing, and at which Sites are they produced?",
  "question2": "Determine the yield percentage for each Site this month by comparing the total units produced to the number of good units produced.",
  "question3": "Provide a list of operators, their respective sites, and their current shift schedules.",  
  "question4": "Si necesito ponerme en contacto con el operador Steve Harris en las instalaciones de Austin, ¿cuál es su número de teléfono y su dirección de correo electrónico?",  
  "question5": "能否提供单元格列表，包括 “区域”、“站点 ”维护日期和维护状态？"
}
```

✅ **Deployment Complete.** Your Generative AI Factory Agent is now fully operational!

```