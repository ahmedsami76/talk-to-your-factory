# Part 1 - Provision resources (Cloud & Edge)

**Architectural Update:** To comply with strict Azure Policies disabling Local Authentication on standard Azure Event Hubs, this edge configuration bypasses Azure Event Hub entirely. Telemetry will be routed directly to a Microsoft Fabric Custom App endpoint.

## Prepare and provision Cloud Platform


### Installation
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
     az cognitiveservices account create --name $TTYF_AZURE_OPENAI_NAME --resource-group $TTYF_RESOURCE_GROUP --location $TTYF_LOCATION --kind "OpenAI" --sku "S0" --subscription $TTYF_SUBSCRIPTION_ID
     ```
   - Deploy LLM in Azure OpenAI:
     ```bash
        az cognitiveservices account deployment create --resource-group $TTYF_RESOURCE_GROUP --name $TTYF_AZURE_OPENAI_NAME       --deployment-name $TTYF_AZURE_OPENAI_DEPLOYMENT_NAME --model-name "gpt-5.4" --model-format "OpenAI" --model-version "2026-03-05" --sku-capacity "50"       --sku-name "GlobalStandard"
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



### Create Virtual Machine in Azure


- Fill the required information and click `Review + create` > `Create`
> **Note**: `Standard_D4s_v3` is the recommended size for the Azure VM. Also make sure to increase the disk size to 64G at least to match the minimum hardware requirements for IoT Ops gateway


* You should now see the following new resources in your Azure Resource Group (names may vary depending on the variables you defined):


### Installation

* Login and execute the following commands on your Ubuntu Machine
* Retrieve the following environment variables you noted earlier in [Cloud Part](https://www.google.com/search?q=%23display-the-variables-you-created-and-keep-a-note-of-them-for-future-use) (result of `printenv` command), and paste them in the terminal (example below):
```bash
  export TTYF_SCHEMA_REGISTRY_NAMESPACE=****
  export TTYF_FACTORY_AGENT_SERVICE_PRINCIPAL=****
  export TTYF_ARC_OBJECT_ID=d****
  export TTYF_SCHEMA_REGISTRY_NAME=****
  export TTYF_AIO_MI_COMPONENTS=****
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
curl -sfL https://get.k3s.io | sh -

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
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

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


* If everything is OK, you can continue with the deployment. If not, please check the Azure IoT Operations documentation for more information.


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



### Configure the Fabric Cloud Connection
  - **Create the Kubernetes Secret** to securely store your Fabric connection string:
    ```bash
    sudo kubectl create secret generic fabric-custom-eh-secret -n azure-iot-operations \
      --from-literal=username='$ConnectionString' \
      --from-literal=password='<PASTE_YOUR_FABRIC_CONNECTION_STRING_HERE>'
    ```
  - **Define the DataflowEndpoint** by creating a `fabric-endpoint.yaml` file (replace `<YOUR_FABRIC_NAMESPACE_ENDPOINT>`):
    ```yaml
    apiVersion: connectivity.iotoperations.azure.com/v1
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
  - **Apply the endpoint:**
    ```bash
    sudo kubectl apply -f fabric-endpoint.yaml
    ```
  - **Define the Dataflow** by creating a `silver-to-cloud-dataflow.yaml` file (replace `<YOUR_FABRIC_EVENT_HUB_NAME>`):
    ```yaml
    apiVersion: connectivity.iotoperations.azure.com/v1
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
            dataDestination: <FABRIC_EVENT_HUB_NAME>
    ```
  - **Deploy the cloud connector:**
     ```bash
     sudo kubectl apply -f silver-to-cloud-dataflow.yaml
     ```
  > **Note**: if you encounter an error "WARN[0000] Unable to read /etc/rancher/k3s/k3s.yaml", execute the following command:
    ```
    sudo chmod 644 /etc/rancher/k3s/k3s.yaml
    ```
 - Deploy the data flow (enrichment: bronze to silver):
   ```bash
   sudo kubectl apply -f https://raw.githubusercontent.com/ahmedsami76/talk-to-your-factory/main/artifacts/templates/azure-iot-operations/dataflows/bronze-to-silver.yaml




*(Note: To complete this section, you must first create your Fabric Custom App endpoint as detailed in Part 2. Return here once you have your connection string).*

* Download the [Distributed State Store](https://learn.microsoft.com/en-us/azure/iot-operations/create-edge-apps/concept-about-state-store-protocol) tool
```bash
curl -O https://raw.githubusercontent.com/ahmedsami76/talk-to-your-factory/main/artifacts/templates/azure-iot-operations/dataflows/dss/dss_set

```


* Set the file as executable
```bash
chmod +x ./dss_set

```


* Download the Operators Dataset
```bash
curl -O https://raw.githubusercontent.com/ahmedsami76/talk-to-your-factory/main/artifacts/templates/azure-iot-operations/dataflows/dss/operators.json

```


* Download the Products Dataset
```bash
curl -O https://raw.githubusercontent.com/ahmedsami76/talk-to-your-factory/main/artifacts/templates/azure-iot-operations/dataflows/dss/products.json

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
sudo kubectl apply -f https://raw.githubusercontent.com/ahmedsami76/talk-to-your-factory/main/artifacts/templates/azure-iot-operations/dataflows/bronze-to-silver.yaml

```



## Deploy the MQTT Factory Data Simulator

* Login and execute the following commands on your Ubuntu Machine
* Factory Simulator
```bash
sudo kubectl apply -f https://raw.githubusercontent.com/ahmedsami76/talk-to-your-factory/main/artifacts/templates/k3s/pods/simulator/configuration.yaml
sudo kubectl apply -f https://raw.githubusercontent.com/ahmedsami76/talk-to-your-factory/main/artifacts/templates/k3s/pods/simulator/deployment.yaml

```


* Deploy MQTT Client
```bash
sudo kubectl apply -f https://raw.githubusercontent.com/ahmedsami76/talk-to-your-factory/main/artifacts/templates/k3s/pods/mqtt-client/pod.yaml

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

This section outlines the cloud setup, data transformation, and AI agent deployment within Microsoft Fabric. 

## Step 0: Create the Microsoft Fabric Workspace
Before building any data pipelines or AI agents, you need a dedicated workspace to house your factory's artifacts.

1. Open a browser and navigate to [Microsoft Fabric](https://app.fabric.microsoft.com/).
2. On the left-hand navigation menu, select **Workspaces**.
3. Click the **+ New workspace** button at the bottom of the pane.
4. In the creation pane on the right, fill out the details:
   - **Name**: Enter `Smart Factory` (or your preferred workspace name).
   - **Description**: (Optional) "Workspace for IoT operations, KQL telemetry processing, and Generative AI factory agents."
5. Click **Advanced** to open the capacity settings. 
6. Ensure your workspace is assigned to a Fabric capacity that supports real-time analytics and Copilot/AI features (e.g., a Fabric Trial, an F-SKU, or Premium capacity).
7. Click **Apply** to create the workspace.

## Step 1: Create the KQL Database (Eventhouse)
Before we can stream telemetry from the edge, we need a real-time database to receive it.

1. In your **Smart Factory** workspace, look at the bottom-left corner of your screen. Click the experience switcher and change it to **Real-Time Intelligence**.
2. Click **+ New item** on the top menu and select **Eventhouse**.
3. Name the Eventhouse **`AIO_Eventhouse`** (or similar) and click **Create**.
4. Fabric will automatically provision a KQL Database inside this Eventhouse with the same name (or you can create a new KQL Database inside it named **`AIO`**).
5. Once the database is provisioned, you will be taken to the KQL database details page. Ensure the database name matches the `AIO` target we will use in the downstream routing steps. 
6. From the AIO database page copy the **Query URI** from the **Database details** pane on the right and make note of it for later use.

*(Note: We do not need to manually write the schema for the `aio_silver` table right now. The Fabric Eventstream can automatically generate the table and schema for us when we connect the data in Step 3).*

### Create tables with reference data
- Click on `Workspaces` > `Smart Factory`
- Select the database `AIO` (type: `KQL Database`)
- Create the table for `operators` dataset
1. Click on `Get data` > `Local file` > `New table` > type `operators`
2. Upload the file [operators.csv](./artifacts/templates/fabric/reference-datasets/operators.csv) > `Next`  
![fabric-upload](./artifacts/media/fabric_operators-1.png "fabric-upload")
3. Click on `First row is column header` > `Finish`, wait for the ingestion (status "Successfully ingested") and click `Close`
![fabric-columns](./artifacts/media/fabric_operators-2.png "fabric-columns")
- Create the table for `assets` dataset
1. Click on `Get data` > `Local file` > `New table` > type `assets`
2. Upload the file [assets.csv](./artifacts/templates/fabric/reference-datasets/assets.csv) > `Next`  
![fabric-upload2](./artifacts/media/fabric_assets-1.png "fabric-upload2")
3. Click on `First row is column header` > `Finish`, wait for the ingestion (status "Successfully ingested") and click `Close`
![fabric-columns2](./artifacts/media/fabric_assets-2.png "fabric-columns2")
- Create the table for `products` dataset
1. Click on `Get data` > `Local file` > `New table` > type `products`
2. Upload the file [products.csv](./artifacts/templates/fabric/reference-datasets/products.csv) > `Next`  
![fabric-upload3](./artifacts/media/fabric_products-1.png "fabric-upload3")
3. Click on `First row is column header` > `Finish`, wait for the ingestion (status "Successfully ingested") and click `Close`
![fabric-columns3](./artifacts/media/fabric_products-2.png "fabric-columns3")
**Note**: the reference datasets will enable data enrichment in the Cloud with datasets in the Cloud (operators, assets and products manufactured).  

### Create table for silver data coming from Azure IoT Operations
- Select the query set `AIO_queryset`
- Add the following query:
    ```
    .create table aio_silver (
        Area: string,
        Cell: string,
        Downtime: double,
        EmployeeId: string,
        EnergyConsumption: double,
        Enterprise: string,
        GoodPartsCount: int64,
        IdealCycleTime: int64,
        Latitude: double,
        Line: string,
        Longitude: double,
        OperatingTime: int64,
        PlannedProductionTime: int64,
        ProductId: string,
        Shift: int64,
        ShiftHours: string,
        Site: string,
        Temperature: double,
        Timestamp: datetime,
        TotalPartsCount: int64,
        UNS: string,
        EventProcessedUtcTime: datetime,
        PartitionId: int64,
        EventEnqueuedUtcTime: datetime
    )
    ```
- Select the query portion and click `Run` to create the table `aio_silver`

### Create update function to enrich data stream with reference datasets
- Add the following query:
    ```
    .create function with(folder = 'UpdatePolicyFunctions') EnrichWithReferenceData() {
        ["aio_silver"]
        | join kind=inner ['assets'] on Cell
        | join kind=inner ['products'] on Cell
        | join kind=inner ['operators'] on EmployeeId
        | project Timestamp, Enterprise, Site, Area, Line, Cell, SerialNumber, MaintenanceStatus, MaintenanceDate, ProductId, ProductName, EmployeeId, Operator, OperatorPhone, OperatorEmail, PlannedProductionTime, OperatingTime, TotalPartsCount, GoodPartsCount, IdealCycleTime, Downtime, EnergyConsumption, Temperature, Shift, ShiftHours, UNS, Latitude, Longitude
    }
    ```
- Select the query portion and click `Run` to create the function

### Create table for gold data enriched with cloud reference datasets (directory and maintenance)
- Add the following query:
    ```
    .set aio_gold <| 
    EnrichWithReferenceData()
    ```
- Select the query portion and click `Run` to create the table `aio_gold`
- You should now see 5 tables:  
![fabric-tables](./artifacts/media/fabric-tables.png "fabric-tables")

### Disable streaming ingestion
- Select the query set `AIO_queryset`
- Add the following query:
    ```
    .alter table aio_silver policy streamingingestion disable
    ```
- Select the query portion and click `Run`

### Activate the update policy
- Add the following query:
    ```
    .alter table aio_gold policy update 
    @'[{ "IsEnabled": true, "Source": "aio_silver", "Query": "EnrichWithReferenceData()", "IsTransactional": false, "PropagateIngestionProperties": false}]'
    ```
- Select the query portion and click `Run`

### Authorize the Factory Agent to query the database
   - Retrieve the environment following variables:
     ```bash
     TTYF_FACTORY_AGENT_SP_SECRET
     TTYF_TENANT
     ```
- Add the following query:
    ```
    .add database AIO viewers ('aadapp=<TTYF_FACTORY_AGENT_SP_SECRET>;<TTYF_TENANT>') "Gen AI Factory Agent"
    ```
- Select the query portion and click `Run`

### Authorize the Factory Agent to query the table

- Add the following query:
    ```
    .add table aio_gold admins ('aadapp=<FACTORY_AGENT_SP_APPID>;<TENANT>') "Gen AI Factory Agent"
    ```
- Select the query portion and click `Run`


## Step 2: Create the Eventstream (Ingestion)
We must establish a secure endpoint in Fabric to receive the telemetry flowing from the K3s Edge VM.

1. Open a browser and navigate to [Microsoft Fabric](https://app.fabric.microsoft.com/).
2. Navigate to your **Smart Factory** workspace.
3. On the top ribbon, click **New** > **Eventstream**.
4. Name the Eventstream **`aio_silver`** and click **Create**.
5. On the Eventstream design canvas, click **Add source** and select **Custom endpoint**.
6. Give the source a recognizable name (e.g., `fabric_custom_eh`) and click **Add**.
7. **Retrieve Edge Credentials:** Click on the new Custom endpoint node to open the Details pane (You will need to publish first in order to see the Details pane).
   - Go to the **SAS Key Authentication** tab under "Event Hub". Copy the **Connection string-primary key**. (You will need this to create the Kubernetes secret on your Edge VM in Part 1).
   - Go to the **Entra ID Authentication** tab. Copy the **Event hub namespace endpoint** and the **Event hub name**. (You will need these to configure your K3s Dataflow Endpoint in Part 1).

---

## Step 3: Configure Eventstream Transformations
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

## Step 4: Route Data to the KQL Database
With the data transformed, we route it into our real-time storage layer.

1. On the Eventstream canvas, click **Add destination** and select **Eventhouse**.
2. In the configuration pane on the right, fill out the following details:
   - **Destination name**: `KQL-Silver-Dest` (or similar)
   - **Workspace**: Select your **Smart Factory** workspace.
   - **Eventhouse/KQL Database**: Select the **`AIO`** database.
   - **Destination table**: Select **`aio_silver`**.
   - **Input data format**: Select **`Json`**.
3. Drag a connection line from the **ManageFields** node to this new **Destination** node.
4. Click **Publish** at the top of the screen.

*(Note: Once data lands in `aio_silver`, your pre-configured KQL Update Policies will automatically enrich the payload and append it to the wide `aio_gold` table).*

---

## Step 5: Build the Factory Ontology (Semantic Model)
To allow an AI to understand the physical layout of the factory, we must map the flat KQL tables into an interactive ISA-95 relational graph.

### Phase 1: Create the Semantic Model
1. Look at the bottom-left corner of your Fabric screen. Click the experience switcher (it likely says "Real-Time Intelligence") and change it to **Power BI**.
2. Ensure you are in your **Smart Factory** workspace.
3. Click **+ New item** and select **Semantic model**.
4. Click the **Get Data** tile -> Under **New sources** click **View mode** -> Click **KQL Database**.
5. In the Connection settings page type the **Query URI** you got earlier from the AIO details in the Cluster text box and the name of the database in the one under it then click next.
6. In the **Choose data** page check the boxes for the following tables: 
   - **`aio_gold`** (Fact table)
   - **`assets`** (Dimension table)
   - **`operators`** (Dimension table)
   - **`products`** (Dimension table)
7. Click **Transform data** to open the Power Query.
8. On the bottom right click the down arrow on the **Create a report** button and select **Create a semantic model only**
9. Type "TTYF_sm* in the **Sematic model name** check box then click **Create**
10. **Define the Relationships (Edges):**
   - Drag the `Cell` column from the `assets` table and drop it onto the `Cell` column in the `aio_gold` table.
   - Drag the `EmployeeId` column from the `operators` table and drop it onto the `EmployeeId` column in the `aio_gold` table.
   - Drag the `ProductId` column from the `products` table and drop it onto the `ProductId` column in the `aio_gold` table.
11. **Enable AI Capabilities:** Click the three dots (...) next to your new Semantic Model in the workspace, select **Settings**, and ensure **Q&A** and **Copilot** interactions are toggled to **On**.


Here are the step-by-step instructions to build the spatial hierarchy directly into your flattened fact table and generate the ontology, utilizing the tools visible in your workspace.

### Phase 2: Create the ISA-95 Hierarchy in the Semantic Model

1. **Open the Model:** Navigate to your **Smart Factory** workspace and open your existing **Semantic model** (e.g., `AIO`).
2. **Locate the Fact Table:** On the visual modeling canvas, find your wide **`aio_gold`** table.
3. **Initialize the Hierarchy:** * Scroll down the `aio_gold` field list and hover over the **`Enterprise`** column.
* Click the three dots (**...**) next to it and select **Create hierarchy**.


4. **Rename it:** Double-click the newly created hierarchy name and rename it to **`ISA-95 Hierarchy`**.
5. **Define the Levels:** Look at the **Properties** pane on the right side of your screen. Under the Hierarchy section, add the remaining spatial columns from `aio_gold` in this exact descending order:
* `Enterprise` (Top Level)
* `Site`
* `Area`
* `Line`
* `Cell` (Bottom Level)


6. **Save:** Click **Apply Level Changes** at the bottom of the properties pane to save the structure.

### Phase 3: Generate the Ontology

Based on your interface, Microsoft Fabric has a dedicated feature to compile this relational model into an AI-readable ontology.

1. **Locate the Generation Tool:** Look at the top ribbon menu of your Semantic Model editing screen.
2. **Click Generate:** On the far right of the `Home` ribbon, click the **Generate Ontology** button.
3. **Review the Output:** This action prompts Fabric to read your newly created `ISA-95 Hierarchy`, table relationships, and column metadata to automatically generate an ontology file (often a JSON or graph definition).
4. **Publish/Save:** Follow any on-screen prompts to confirm the generation. This explicitly registers the hierarchy and relationships so that the Fabric Data Agent can traverse the factory layout logically when answering user queries.
---

## Step 6: Deploy the Generative AI Factory Agent
We will now deploy the native Fabric Data Agent, which will dynamically generate Kusto/DAX queries against our ontology based on natural language prompts.

1. In your **Smart Factory** workspace, click **+ New item** and select **Agent**.
2. **Select Data Sources:** On the left-hand **Explorer** pane, expand your `AIO` database and check the boxes for your four tables: `aio_gold`, `assets`, `operators`, and `products`.

### 6.1 Global Agent Instructions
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

### 6.2 Data Source Instructions (Table-Level Logic)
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

## Configure a **Smart Factory Real-Time Dashboard** 

### Step 1: Create the Dashboard and Connect Data

1. Open the **KQL** database, click **Real-Time Dashboard**.
2. Name it `Factory Floor Operations Monitor`.
3. Click **Data sources** on the right pane and make sure that **KQL** is listed.

---

### Step 2: Configure Cascading Parameters (ISA-95 Filters)

To make the dashboard dynamic, you want drop-downs at the top that filter the data based on your factory diagram (Enterprise -> Site -> Area -> Line).

Click **Manage > Parameters** and create these variables. Be sure to check the box for **"Add to pages as drop-down"**.

1. **Label:** `SiteFilter`
* **Variable name:** `_site`
* **Type:** Multiple selection
* **Source:** Query
* **Query:** `aio_gold | distinct Site`
* **Value column:** `Site (string)`
* **Label column:** `Site (string)`
* **Default Value:** `Select first value of query`


2. **Parameter Name:** `AreaFilter`
* **Variable name:** `_area`
* **Type:** Multiple selection
* **Source:** Query
* **Query:** `aio_gold | where Site in (_site) | distinct Area`
* **Value column:** `Area (string)`
* **Label column:** `Area (string)`
* **Default Value:** `Select first value of query`
*(This makes the Area drop-down cascade based on the selected Site).*



---

### Step 3: Build the Dashboard Tiles

Click **+ New tile** for each of the following components. Paste the KQL into the query editor, then configure the visual formatting on the right.

#### Tile 1: Real-Time Yield Gauge (Site Level)

This calculates the overall yield percentage over the last 24 hours, respecting your drop-down filters.


* **KQL Query:**

```kusto
aio_gold
| where Timestamp > ago(24h)
| where Site in (_site) or '*' in (_site)
| summarize Good = sum(GoodPartsCount), Total = sum(TotalPartsCount)
| extend Yield = round((todouble(Good) / todouble(Total)) * 100, 2)
| project Yield

```

* Click **Run**
* From the lower query results pane click **Visual** 
- **Tile name:** "Site Level"
-  **Visual Type:** `Stat` or `Gauge`
- Click **Apply changes**


#### Tile 2: Energy Consumption Trend (Time-Series)

This plots energy spikes over the last 6 hours, binned in 15-minute intervals, broken out by factory line.

* **Visual Type:** `Line chart`
* **KQL Query:**

```kusto
aio_gold
| where Timestamp > ago(6h)
| where Site in (_site) or '*' in (_site)
| where Area in (_area) or '*' in (_area)
| summarize Energy = sum(EnergyConsumption) by bin(Timestamp, 15m), Line
| render timechart 

```

#### Tile 3: Current Machine Downtime (Bar Chart)

Identifies which specific cells are currently experiencing the most downtime.

* **Visual Type:** `Bar chart`
* **KQL Query:**

```kusto
aio_gold
| where Timestamp > ago(1h)
| where Site in (_site) or '*' in (_site)
| summarize TotalDowntime = sum(Downtime) by Cell
| top 10 by TotalDowntime desc
| render barchart

```

#### Tile 4: Active Operator Roster (Table)

Leverages the human resources enrichment you did with the DSS State Store to show who is currently logged into the filtered production lines.

* **Visual Type:** `Table`
* **KQL Query:**

```kusto
aio_gold
| where Timestamp > ago(1h)
| where Site in (_site) or '*' in (_site)
| summarize LastActive = max(Timestamp) by Operator, Shift, Site, Line
| order by LastActive desc

```

#### Tile 5: Live Telemetry Feed (Data Grid)

A raw, auto-scrolling feed of the latest payloads hitting the database, perfect for debugging or immediate alert monitoring.

* **Visual Type:** `Table`
* **KQL Query:**

```kusto
aio_gold
| where Site in (_site) or '*' in (_site)
| project Timestamp, Site, Line, Cell, ProductId, Temperature, GoodPartsCount
| order by Timestamp desc
| limit 50

```

---

### Step 4: Enable Auto-Refresh (The "Real-Time" Magic)

By default, the dashboard only queries when loaded. To make it a true live monitor:

1. Click the **Manage** tab at the top.
2. Select **Auto refresh**.
3. Toggle it to **Enabled**.
4. Set the Minimum time interval to **Continuous** or **30 seconds**.
5. Save the dashboard.

This configuration gives you a highly optimized, hierarchical view of the Berlin, Austin, Buffalo, and Shanghai factories, allowing you to instantly drill down from the Enterprise level directly to a specific Cell's temperature or yield!

## Troubleshooting Tips

### Restarting the AIO Edge VM
After stopping and restarting the VM make sure to the run the following in the VM in order to restore the stream
```bash
./dss_set --key operators --file "operators.json" --address localhost
./dss_set --key operators --file "products.json" --address localhost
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