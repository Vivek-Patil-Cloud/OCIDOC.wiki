# Remote Peering Connection (RPC):

**Remote Peering Connection (RPC)** is an OCI networking component that enables **private network connectivity between Dynamic Routing Gateways (DRGs) located in different OCI Regions**.

RPC is primarily used to establish **inter-region communication** between VCNs through their respective DRGs. It allows private traffic to travel between networks in different regions without requiring communication over the public Internet.

**How RPC Works**

RPC works by connecting two DRGs located in different OCI Regions.

```mermaid
flowchart LR

    VCN1["☁️ VCN"]
    DRG1["🔷 DRG"]
    RPC1["🔗 RPC"]

    NETWORK["🌐 OCI Regional /<br/><b>Inter-Region Network</b>"]

    RPC2["🔗 RPC"]
    DRG2["🔷 DRG"]
    VCN2["☁️ VCN"]

    VCN1 --> DRG1
    DRG1 --> RPC1
    RPC1 --> NETWORK
    NETWORK --> RPC2
    RPC2 --> DRG2
    DRG2 --> VCN2

    style VCN1 fill:#DBEAFE,stroke:#2563EB,stroke-width:2px
    style DRG1 fill:#DDD6FE,stroke:#7C3AED,stroke-width:2px
    style RPC1 fill:#C4B5FD,stroke:#6D28D9,stroke-width:3px

    style NETWORK fill:#DCFCE7,stroke:#16A34A,stroke-width:4px,color:#166534

    style RPC2 fill:#FED7AA,stroke:#EA580C,stroke-width:3px
    style DRG2 fill:#FFEDD5,stroke:#F97316,stroke-width:2px
    style VCN2 fill:#FFEDD5,stroke:#EA580C,stroke-width:2px
```


**The basic communication flow is:****

1.	A VCN is attached to a **DRG**. 

2.	An **RPC** is created on each DRG. 

3.	The two RPCs are connected using the required remote peering information. 

4.	Once the RPC connection reaches the **PEERED** state, the DRGs can exchange traffic. 

5.	Appropriate **route rules** are required to direct traffic toward the remote network through the DRG. 

6.	Security controls such as **Security Lists or NSGs** must allow the required traffic. 


**Key Characteristics of RPC**

•	RPC provides **private inter-region connectivity**. 

•	RPC connects **DRG-to-DRG**, rather than directly connecting VCN-to-VCN. 

•	RPC is used when networks are located in **different OCI Regions**. 

•	Communication can use **private IP addresses**. 

•	The RPC connection must be in the **PEERED** state for connectivity. 

•	Proper **routing configuration** is required for traffic to reach the remote network. 

•	Security Lists and NSGs can control which traffic is permitted. 

•	RPC is commonly used for **Disaster Recovery, business continuity, multi-region architectures, and inter-region application 
connectivity**. 

## RPC vs Local VCN Peering


Feature | Local   Peering | Remote   Peering
-- | -- | --
Connectivity | Within the   same Region | Between   different Regions
Main   Component | DRG / local   peering | DRG / RPC
Purpose | Regional VCN   connectivity | Inter-region   connectivity
Private   Communication | Yes | Yes
Common Use   Case | Hub-and-Spoke   networking | DR,   Multi-Region architecture

# OCI Disaster Recovery – Primary Hub VCN to DR Hub VCN Connectivity

## 1. Objective

Design and implement a Disaster Recovery environment in a separate OCI Region and establish **private inter-region connectivity between the 
existing Primary Hub VCN and the newly created DR Hub VCN using DRG and Remote Peering Connection (RPC).**

The connectivity will be: ```Primary Hub VCN → Primary DRG → RPC → DR DRG → DR Hub VCN```


## 2. Existing Primary Hub VCN

**Primary Region:** ```US West (Phoenix)```

Parameter | Details
-- | --
Compartment | Hub_Network_Compartment
VCN Name | Hub_vcn
CIDR Block | 10.0.0.0/24
Subnet | Public Subnet   – 10.0.0.0/25
Route Table | hub_publicsub_rt
Security List | hub_publicsub_sl
Internet   Gateway | Hub_igw
DRG | hub_drg

The existing Primary Hub VCN is attached to the **hub_drg**, which will be used for inter-region connectivity. 

## 3. DR Region Planning

**DR Region:** ```US East (Ashburn)```

The DR environment will be deployed in a separate OCI Region to provide geographic separation from the Primary environment.

**DR Hub VCN**


Parameter | Planned   Details
-- | --
Compartment | Hub_Network_Compartment
VCN Name | dr_hub_vcn
CIDR Block | 10.0.2.0/24
Subnet | dr_hub_pubsub   – 10.0.2.0/25
Route Table | dr_hub_rt
Security List | dr_hub_publicsub_sl
Internet   Gateway | dr_hub_igw
DRG | dr_hub_drg

The DR Hub CIDR **10.0.2.0/24** does not overlap with the Primary Hub CIDR **10.0.0.0/24**. 


## 4. Implementation Phase

### 4.1 Subscribe to the DR Region

**Objective**

Enable ```US East (Ashburn)``` so that OCI resources can be created in the DR environment.

**Steps**

1. Log in to the **OCI Console**. 

1. From the top-right corner, open the **Region selector**. 

1. Select **Manage Regions**. 

1. Search for ```US East (Ashburn).```

1. Click **Subscribe**. 

1. Wait until the region subscription is completed. 

1. Open the Region selector again. 

1. Select ```US East (Ashburn).```

1. Verify that the region is accessible. 

<img width="1622" height="469" alt="step 4 1-region selection" src="https://github.com/user-attachments/assets/fe79d181-6ab0-4a15-a19d-916edc5aec6b" />

<img width="899" height="354" alt="step 4 1 2" src="https://github.com/user-attachments/assets/5d2586dd-2493-45ad-9d10-a4b0096765b5" />

<img width="1622" height="469" alt="step 4 1 3" src="https://github.com/user-attachments/assets/d7375190-e5b2-4e8a-8d80-c751c099a043" />

**Validation**

* US East (Ashburn) is available in the Region selector. 

* Networking services are accessible. 

* Required compartment is available. 



## 4.2 Create DR Hub VCN

**Objective**

Create the DR Hub VCN with its required subnet, route table, security list and Internet Gateway.

**Step 1 — Create DR Hub VCN**

1. Switch to ```US East (Ashburn).``` 

1. Go to **Networking → Virtual Cloud Networks**. 

1. Select compartment **Hub_Network_Compartment**. 

1. Click **Create VCN**. 

1. Enter: 

* **Name:** ```dr_hub_vcn```

* **IPv4 CIDR Block:** ```10.0.2.0/24```

6. Create the VCN. 

<img width="1893" height="821" alt="step 4 2 1" src="https://github.com/user-attachments/assets/a1115c81-10c7-48e1-a59a-ff67820656b0" />


**Step 2 — Create DR Hub Route Table**


1.	Open ```dr_hub_vcn.``` 


2.	Go to **Resources → Route Tables**. 

3.	Click **Create Route Table**. 

4.	Enter: 

* **Name:** ```dr_hub_rt``` 

5.	Create the route table. 

<img width="1823" height="946" alt="step 4 2 2" src="https://github.com/user-attachments/assets/e1b263c9-75f1-4d5c-8ba4-464bc28d0e6c" />


Initially, the route table can remain empty because inter-region routing will be configured later. 

**Step 3 — Create DR Hub Security List**

1.	Open ```dr_hub_vcn.``` 

2.	Go to **Resources → Security Lists**. 

3.	Click **Create Security List**. 

4.	Enter: 

* **Name:** ```dr_hub_sl``` 

5.	Configure the required ingress and egress rules. 


<img width="1827" height="953" alt="step 4 2 3" src="https://github.com/user-attachments/assets/d2538815-8510-4bcf-b61d-bfd951e01192" />


**Step 4 — Create DR Hub Public Subnet**

Create the following subnet:



Parameter | Value
-- | --
Subnet Name | dr_hub_pubsub
CIDR Block | 10.0.2.0/25
Route Table | dr_hub_rt
Security List | dr_hub_sl
Subnet Type | Regional

<img width="1826" height="915" alt="step 4 2 4" src="https://github.com/user-attachments/assets/fe8d4180-3e89-4a98-a4a5-e20924d9bf71" />


**Step 5 — Create Internet Gateway**

1.	Open ```dr_hub_vcn.``` 

2.	Go to **Gateways**. 

3.	Click **Create Internet Gateway**. 

4.	Enter: 

* **Name:** ```dr_hub_igw``` 

5.	Ensure the gateway is enabled. 

6.	Create it. 


<img width="890" height="290" alt="step 4 2 5" src="https://github.com/user-attachments/assets/2569fe04-fbfa-4976-a38d-ec58ab8c5e8b" />

**Step 6 — Add Internet Gateway Route**

Open: **dr_hub_vcn → Route Tables → dr_hub_rt**

Add:


Destination   CIDR | Target   Type | Target
-- | -- | --
0.0.0.0/0 | Internet   Gateway | dr_hub_igw


<img width="1827" height="889" alt="step 4 2 6" src="https://github.com/user-attachments/assets/1b2812d2-fc39-4c6b-bbb6-f503bbfc72be" />


## 4.3 Create DRG

**Objective**

Create a DRG in the DR Region that will be used to connect the **DR Hub VCN** and establish inter-region connectivity with the Primary DRG.

**Configuration**



Parameter | Value
-- | --
Region | US East   (Ashburn)
Compartment | Hub_Network_Compartment
DRG Name | dr_hub_drg


**Steps**

1.	Ensure OCI Console is set to ```US East (Ashburn).``` 

2.	Go to **Networking → Dynamic Routing Gateways**. 

3.	Select **Hub_Network_Compartment**. 

4.	Click **Create Dynamic Routing Gateway**. 

5.	Enter: 

* **Name:** ```dr_hub_drg``` 

6.	Click **Create Dynamic Routing Gateway**. 

7.	Wait until the DRG state becomes **Available**. 


<img width="1838" height="730" alt="step 4 4 1" src="https://github.com/user-attachments/assets/47b4f991-f9f5-4037-893b-f71266abcd9c" />

## 4.4 Attach DR Hub VCN to DRG

The DR Hub VCN will be attached to ```dr_hub_drg.```


Parameter | Value
-- | --
VCN | dr_hub_vcn
DRG | dr_hub_drg
Attachment   Name | dr_hub_drg_attachment


**Steps**

1.	Go to **Networking → Virtual Cloud Networks**. 

2.	Open ```dr_hub_vcn.``` 

3.	Go to **Resources → DRG Attachments**and click **Create DRG Attachment**. 

4. 	Select **DRG:** ```dr_hub_drg.```

5.	Enter: 

* **Attachment Name:** ```dr_hub_vcn_attachment``` 

6.	Click **Create**. 

7.	Wait until the attachment state becomes **Attached**. 

<img width="1823" height="951" alt="step 4 4 2" src="https://github.com/user-attachments/assets/935ab20e-4a08-4397-b2e0-58507b247dd8" />


## 4.5 Create Remote Peering Connections

### 4.5.1 Create RPC on Primary DRG

**Region: ```**US West (Phoenix)```

**Steps**

1.	Navigate to **Networking → Dynamic Routing Gateways**. 

2.	Open the existing DRG: ```hub_drg``` 

3.	Navigate to **DRG Attachments**. 

4.	Under **RPC Attachments**, click **Create Remote Peering Connection**. 

5.	Enter: 



Parameter | Value
-- | --
Name | primary_to_dr_rpc
Compartment | Hub_Network_Compartment
DRG | hub_drg


6.	Click **Create**. 

7.	Verify that the RPC state is **Available**. 


<img width="910" height="270" alt="step 4 7 1" src="https://github.com/user-attachments/assets/58a1d78a-5ff2-4b26-8e8c-75708ffb0902" />


### 4.5.2 Create RPC on DR DRG

Switch to: ```US East (Ashburn)```

**Steps**

1.	Navigate to **Networking → Dynamic Routing Gateways**. 

2.	Open: ```dr_hub_drg``` 

3.	Navigate to **DRG Attachments**. 

4.	Under **RPC Attachments**, click **Create Remote Peering Connection**. 

5.	Enter: 



Parameter | Value
-- | --
Name | dr_to_primary_rpc
Compartment | Hub_Network_Compartment
DRG | dr_hub_drg


6.	Click **Create**. 

7.	Verify that the RPC state is **Available**. 


<img width="908" height="301" alt="step 4 7 2" src="https://github.com/user-attachments/assets/8dabb3f5-5de0-4fbc-b850-5cbde496f15f" />


### 4.5.3 Establish RPC Connection

After creating RPCs on both DRGs, connect them.

**Step 1 — Copy DR RPC OCID**

1.	Switch to ```US East (Ashburn).``` 

2.	Navigate to:  **Networking → Dynamic Routing Gateways → dr_hub_drg → DRG Attachments → RPC Attachments**

3.	Open: ```dr_to_primary_rpc``` 

4.	Copy its **OCID**. 

<img width="1836" height="736" alt="step 4 7 3 1" src="https://github.com/user-attachments/assets/c73f432c-93b4-4509-8f11-f3ba3b0506b7" />


**Step 2 — Establish Connection from Primary**

Switch to ```US West (Phoenix)```

1.	Navigate to: **Networking → Dynamic Routing Gateways → hub_drg** 

2.	Go to **DRG Attachments → RPC Attachments**. 

3.	Select: ```primary_to_dr_rpc``` 

4.	Click **Establish Connection**. 

5.	Select: 

* **Region:** ```US East (Ashburn)``` 

* **Remote Peering Connection OCID:** ```OCID of dr_to_primary_rpc``` 

6.	Click **Establish Connection**. 

<img width="1836" height="712" alt="step 4 7 3 2" src="https://github.com/user-attachments/assets/b9c68241-1796-4481-9c13-e177ddd98f16" />

<img width="1536" height="727" alt="step 4 7 3 2 2" src="https://github.com/user-attachments/assets/1dbf9564-be63-442e-b3f1-5a67a5864897" />


**Step 3 — Verify RPC Status on both side**

Expected status:


Region | DRG | RPC | Status
-- | -- | -- | --
US West   (Phoenix) | hub_drg | primary_to_dr_rpc | PEERED
US East   (Ashburn) | dr_hub_drg | dr_to_primary_rpc | PEERED


RPC provides private inter-region connectivity between the two DRGs. 

<img width="1816" height="827" alt="step 4 7 3 3 1" src="https://github.com/user-attachments/assets/a2b3f92c-40c7-4b36-b5d5-4dbe169238b5" />

<img width="1806" height="817" alt="step 4 7 3 3 2" src="https://github.com/user-attachments/assets/bee70de9-cf49-4a7a-9a9b-6abced00190c" />

## 4.6 Configure Inter-Region Route Tables and Security Lists

After the RPC reaches **PEERED**, configure routing and security rules between:

**Primary Hub VCN 10.0.0.0/24 ↔ DR Hub VCN 10.0.2.0/24** 

### 4.6.1 Configure Primary Hub VCN

**Region:** ```US West (Phoenix)```

**Route Table**

```hub_publicsub_rt```

Add:


Parameter | Value
-- | --
Destination   CIDR | 10.0.2.0/24
Target Type | Dynamic   Routing Gateway
Target | hub_drg
Description | Route traffic   from Primary Hub VCN to DR Hub VCN through DRG

<img width="1839" height="1028" alt="step 4 8 1 1" src="https://github.com/user-attachments/assets/cf97c414-f950-4dba-90e8-3830345d4b45" />


**Security List**

```hub_publicsub_sl```

Add ingress rules:



Source   CIDR | Protocol | Port
-- | -- | --
10.0.2.0/25 | ICMP | All
10.0.2.0/25 | TCP | 22

<img width="1841" height="1107" alt="step 4 8 1 2" src="https://github.com/user-attachments/assets/5a216e21-5d0a-4d24-a2f5-795f19f1d4d8" />


### 4.6.2 Configure DR Hub VCN

**Region:** ```US East (Ashburn)```

**Route Table**

```dr_hub_rt```

Add:



Parameter | Value
-- | --
Destination   CIDR | 10.0.0.0/24
Target Type | Dynamic   Routing Gateway
Target | dr_hub_drg
Description | Route traffic   from DR Hub VCN to Primary Hub VCN through DRG

<img width="1839" height="1082" alt="step 4 8 2 1" src="https://github.com/user-attachments/assets/49d2c0a6-2c2c-40d8-90be-8860c4c515a9" />

**Security List**

```dr_hub_publicsub_sl```

Add ingress rules:


Source   CIDR | Protocol | Port
-- | -- | --
10.0.0.0/25 | ICMP | All
10.0.0.0/25 | TCP | 22


The resulting connectivity path is:

**Primary Hub VCN → hub_drg → primary_to_dr_rpc → dr_to_primary_rpc → dr_hub_drg → DR Hub VCN**. 


<img width="1841" height="1125" alt="step 4 8 2 2" src="https://github.com/user-attachments/assets/a9d927c4-aa42-48da-8e9c-5e73cb061fb8" />


## 4.7 Test Primary Hub to DR Hub Connectivity

After completing RPC peering, route table configuration and security list configuration, test connectivity between the Primary Hub server and DR 
Hub server.

### 4.7.1 Ping Test

From the **Primary Hub Bastion Server**:

```
ping <DR_Hub_Bastion_Private_IP>
```

**Expected Result**

The DR Hub Bastion should respond successfully to ICMP requests.

<img width="470" height="278" alt="step 4 9 1" src="https://github.com/user-attachments/assets/6e985152-9773-479e-b88e-53444e63d52d" />

**Validation**

This confirms network-level private connectivity between the **Primary Hub VCN and DR Hub VCN**.





### 4.7.2 SSH Test

From the **Primary Hub Bastion Server**:

```
ssh -i <keypath> opc@<DR_Hub_Bastion_Private_IP>
```


**Expected Result**

SSH connection should be established successfully.

<img width="499" height="167" alt="step 4 9 2" src="https://github.com/user-attachments/assets/7111c55f-2e71-4d02-a898-9f925e688cdb" />


**This validates**

•	Inter-region routing through DRG and RPC 

•	TCP port 22 connectivity 

•	Security List configuration 

•	Private IP communication 

•	Primary Hub ↔ DR Hub connectivity 


   ## Final Architecture

```mermaid
flowchart TB

    %% ==============================
    %% PRIMARY REGION
    %% ==============================
    subgraph P["☁️ PRIMARY REGION<br/>US West — Phoenix"]

        direction TB

        PH["🏢 PRIMARY HUB VCN<br/><b>Hub_vcn</b><br/>10.0.0.0/24"]

        PS["🌐 Public Subnet<br/>10.0.0.0/25"]

        PB["🖥️ Primary Hub Bastion"]

        PDRG["🔷 PRIMARY DRG<br/><b>hub_drg</b>"]

        PRPC["🔗 PRIMARY RPC<br/><b>primary_to_dr_rpc</b><br/>● PEERED"]

        PH --> PS
        PS --> PB
        PH --> PDRG
        PDRG --> PRPC

    end


    %% ==============================
    %% INTER-REGION
    %% ==============================

    PRPC --> RPC["🔐 OCI INTER-REGION<br/><b>PRIVATE CONNECTIVITY</b>"]


    %% ==============================
    %% DR REGION
    %% ==============================
    subgraph D["☁️ DR REGION<br/>US East — Ashburn"]

        direction TB

        DRPC["🔗 DR RPC<br/><b>dr_to_primary_rpc</b><br/>● PEERED"]

        DDRG["🔶 DR DRG<br/><b>dr_hub_drg</b>"]

        DH["🏢 DR HUB VCN<br/><b>dr_hub_vcn</b><br/>10.0.2.0/24"]

        DS["🌐 Public Subnet<br/>10.0.2.0/25"]

        DB["🖥️ DR Hub Bastion"]

        DRPC --> DDRG
        DDRG --> DH
        DH --> DS
        DS --> DB

    end


    RPC --> DRPC


    %% ==============================
    %% ROUTING
    %% ==============================

    PDRG -. "10.0.2.0/24" .-> RPC
    RPC -. "10.0.0.0/24" .-> DDRG


    %% ==============================
    %% PRIMARY STYLING
    %% ==============================

    style P fill:#EFF6FF,stroke:#2563EB,stroke-width:3px,color:#1E3A8A

    style PH fill:#DBEAFE,stroke:#2563EB,stroke-width:2px
    style PS fill:#E0F2FE,stroke:#0284C7,stroke-width:2px
    style PB fill:#BFDBFE,stroke:#2563EB,stroke-width:2px
    style PDRG fill:#DDD6FE,stroke:#7C3AED,stroke-width:3px
    style PRPC fill:#C4B5FD,stroke:#6D28D9,stroke-width:3px


    %% ==============================
    %% CONNECTIVITY STYLING
    %% ==============================

    style RPC fill:#DCFCE7,stroke:#16A34A,stroke-width:4px,color:#166534


    %% ==============================
    %% DR STYLING
    %% ==============================

    style D fill:#FFF7ED,stroke:#EA580C,stroke-width:3px,color:#9A3412

    style DRPC fill:#FED7AA,stroke:#EA580C,stroke-width:3px
    style DDRG fill:#FFEDD5,stroke:#F97316,stroke-width:3px
    style DH fill:#FFEDD5,stroke:#EA580C,stroke-width:2px
    style DS fill:#FFEDD5,stroke:#F97316,stroke-width:2px
    style DB fill:#FDBA74,stroke:#EA580C,stroke-width:2px
```


