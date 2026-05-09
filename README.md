# 🗣️ Talk to your Factory

## Introduction

Welcome to the "Talk to your Factory" project, a fascinating open-source initiative that allows you to control and interact with industrial equipment using natural language processing (NLP), Edge, and Cloud technologies.

What's it about? The project aims to bridge the gap between humans and industrial machines by enabling people to communicate with factory equipment using simple text inputs.

See how the Smart Factory leverages Generative AI to optimize its operations!

## Technology

🏭 Real-time ingestion and processing of operational data (OT): operators, manufactured products, and machine maintenance schedules.  
🤖 Data processing: Edge and Cloud, culminating in a native Microsoft Fabric Data Agent for smarter interactions.

### Key features and benefits

- **Data Processing**: Data structure following a **Medallion Architecture**, with the goal of incrementally and progressively improving the structure and quality of data as it flows through each layer of the architecture.  
From `Bronze` (Edge: MQTT Data Simulator) ⇒ `Silver` (Edge: Azure IoT Operations) ⇒ `Gold` (Cloud: Microsoft Fabric) layer tables.
- **Enterprise Security First**: This architecture utilizes Microsoft Fabric Custom App endpoints and SASL authentication to comply with strict organizational Azure Policies that disable Local Authentication on standard Azure Event Hubs.
- **Natural Language Processing (NLP)**: A Fabric Data Agent, enhanced by Generative AI, empowers operators to ask complex questions about machine operations, staff, and production quality, as if they were speaking to a human expert in the Factory.

## Architecture

### Factory simulation

![Factory Simulation](./artifacts/media/simulation.png "Factory Simulation")

### Key components

1. [**Factory Simulator**](./artifacts/mqtt-data-simulator/README.md)  
    Simulates data coming from several factories: Berlin, Austin, Buffalo, Shanghai.  
    Factory simulator is publishing data to an Message Queuing Telemetry Transport (MQTT) broker topic based on the international standard from the International Society of Automation known as 'ISA-95' with the following format: Enterprise/Site/Area/Line/Cell.  
    Industrial machines involved in the process are 'Cells.'  

    > Messages are published following the **UNS (Unified Namespace) Architecture**.  
    The UNS is a method of organizing and structuring data in a way that makes it accessible and meaningful across an entire enterprise.  

2. [**Azure IoT Operations**](https://learn.microsoft.com/en-us/azure/iot-operations/overview-iot-operations)  
    Processes data at Edge: normalize, contextualize, enrich with Edge reference datasets (Operators and Products).

3. [**Microsoft Fabric Eventstream (Custom App)**](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/overview)  
    Secure, policy-compliant data ingestion into the Azure cloud using Entra ID and SASL connections.     
    
4. [**Microsoft Fabric Real-Time Intelligence & Power BI**](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/overview)  
    Processes data in Azure: materializes data as a KQL Table, enriches with Cloud reference datasets, and maps the flat telemetry into an interactive, relational Semantic Model (Ontology).

5. [**Fabric Data Agent (Generative AI)**](https://learn.microsoft.com/en-us/fabric/data-engineering/data-agent)  
    A native, highly governed Large Language Model (LLM) interface embedded directly within the Fabric workspace. It natively understands Text-to-SQL/DAX workloads, eliminating the need for custom Python middleware or external API key management.

### Communication flow

1. **User Prompt**: The user asks a question to the Factory Data Agent within the Microsoft Fabric workspace.
2. **Generative AI Model**: The native Fabric Agent analyzes the prompt against the attached Semantic Model (Ontology) and generates the corresponding query (KQL/DAX).  
3. **Execution**: The Agent executes the query directly against the underlying KQL database using native Entra ID authentication.
4. **Results**: The Agent formats and returns the results to the user in the chat interface.

#### Creating complex queries from natural language prompt - Example

1. **Prompt**: _"Determine the yield percentage for each Site by comparing the total units produced to the number of good units produced. Present the results in a table."_
2. **Generative AI Model**: Analyzes the prompt, traverses the ISA-95 Semantic Model relationships, and generates the required aggregations.  

    > **IMPORTANT**: No actual data from the database is transmitted to the Large Language Model; only the prompt and the database schema/instructions are shared. The LLM acts as an expert querying layer.

## Prerequisites
Microsoft Documentation: [Azure IoT Operations prerequisites](https://learn.microsoft.com/en-us/azure/iot-operations/deploy-iot-ops/howto-prepare-cluster?tabs=ubuntu)

### Hardware requirements

- **Resources**: 
    - CPU: `4 vCPU`
    - Memory: `16GB`
    - Storage: `30GB`

- **Operating System**: The solution requires a Linux-based system, specifically a VM or physical machine running `Linux Ubuntu 24.04`. This system will perform as an Edge server, handling queries directly from the production line and interfacing with other operational systems.

### Software requirements

 - [`K3s`](https://k3s.io/) Lightweight Kubernetes. Easy to install, half the memory, all in a binary of less than 100 MB.
 - [`Azure CLI`](https://learn.microsoft.com/en-us/cli/azure/) The Azure command-line interface.

### Cloud services requirements

 - Azure Subscription (with Contributor rights)
    - The solution will deploy the following resources:
        - Azure IoT Operations prerequisites
            - Resource Group
            - Storage Account
            - Schema Registry
            - 2 Managed Identities
            - 1 App Registration (Service Principal for Edge Gateway)
        - _Optional_: Virtual Machine (if you want to test the edge setup in Azure Cloud)
 - Microsoft Fabric Tenant (you can try it for free [here](https://www.microsoft.com/en-us/microsoft-fabric/getting-started?msockid=27cd43526f4e6b2a1fa857d06e486a3c))

## Solution build steps

Deploy the solution in 2 steps!

### 1. [Provision resources (Cloud & Edge)](./INSTALL-1.md)
### 2. [Configure the solution (Microsoft Fabric Ingestion, Ontology, & AI Agent)](./INSTALL-2.md)

### Additional resources
- [Uninstall the solution](./UNINSTALL.md)