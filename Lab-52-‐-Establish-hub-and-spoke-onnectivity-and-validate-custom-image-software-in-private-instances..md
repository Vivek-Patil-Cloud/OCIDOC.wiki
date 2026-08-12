# Dynamic Routing Gateway (DRG) 

A **Dynamic Routing Gateway (DRG)** is a virtual router in Oracle Cloud Infrastructure (OCI) that provides a centralized connectivity point between Virtual Cloud Networks (VCNs), on-premises networks, and other supported network environments.

In a Hub-and-Spoke architecture, the DRG acts as the central connectivity point through which traffic can be routed between the Hub VCN and multiple Spoke VCNs.

The DRG uses **DRG Route Tables** to determine how traffic is forwarded between its attachments. VCN Route Tables determine when traffic should be sent to the DRG.

**Key benefits:**

•	Centralized network connectivity 

•	Private communication between connected networks 

•	Scalable Hub-and-Spoke architecture 

•	Centralized routing management 

## DRG Attachment 

A **DRG Attachment** connects a VCN to a Dynamic Routing Gateway. Once a VCN is attached to a DRG, the VCN can use the DRG as a routing point for communication with other networks connected to the same DRG.

Each VCN requires a separate attachment to connect it to the DRG.

Hub VCN   →   DRG Attachment   →   DRG

Spoke VCN →   DRG Attachment   →   DRG

A DRG can have multiple VCN attachments, allowing multiple VCNs to communicate through a centralized routing architecture.

## DRG Routing 

A **DRG Route Table** contains routes that determine the next hop for traffic received by the DRG. Routes can be static or dynamically learned through configured route distributions and attachments.

The overall traffic path can be represented as:

```
Source VCN
    ↓
VCN Route Table
    ↓
DRG Attachment
    ↓
DRG Route Table
    ↓
Destination VCN Attachment
    ↓
Destination VCN
```

For successful two-way communication, the required routing and security rules must be available for **both forward and return traffic paths.**


# Step-By-Step Guide

## Phase 1 – Establish Hub and Spoke Connectivity

### Step 1 – Verify Existing Hub and Spoke VCNs

Verify the existing Hub and Spoke VCNs in the OCI Console.

**Hub VCN**

•	**VCN CIDR:** 10.0.0.0/24 

•	**Public Subnet** 10.0.0.0/25 

•	**Private Subnet:** 10.0.0.128/25 

**Spoke VCN**

•	**VCN CIDR:** 10.0.1.0/24 

•	**Private Subnet:** 10.0.1.0/25 

### Step 2 – Create a Dynamic Routing Gateway (DRG)

Navigate to:

**OCI Console → Networking → Dynamic Routing Gateways → Create DRG**

Create the DRG.

**DRG Name:** hub_drg

Verify that the DRG is in the **Available** state.

<img width="1836" height="712" alt="DRG" src="https://github.com/user-attachments/assets/623e6e0d-7a40-47d4-ad9a-e3394fc63f0a" />


### Step 3 – Attach the Hub VCN to the DRG

Navigate to:

**Hub VCN → Resources → Gateway → DRG Attachments → Create DRG Attachment**

Select the **DRG** and create the attachment.

Verify that the attachment state is **Attached.**

### Step 4 – Attach the Spoke VCN to the DRG

Navigate to:

**amazon_vcn→ Resources → Gateway → DRG Attachments → Create DRG Attachment**

Select the **same DRG** and create the attachment.

Verify that the attachment state is **Attached.**

### Step 5 – Verify Hub and Spoke Connectivity Using Network Visualizer

Navigate to:

**OCI Console → Network Visualizer**

Under **Showing Resources in**, select: **Root compartment (ocivivek)**

Enable: **Include child compartments**

Verify the **Hub VCN, Spoke VCN, DRG, and their attachments** in the network topology.

<img width="1895" height="775" alt="Network-visualizer drg" src="https://github.com/user-attachments/assets/4958d0e6-c9b0-42b1-94af-189ba5a87370" />


### Step 6 – Configure the Hub Security List

Navigate to the Security List associated with the **Hub Public Subnet.**

Add an **Egress Rule:**

**Protocol:** ICMP

**Destination CIDR:** 10.0.1.0/25

### Step 7 – Configure the Hub Route Table

Navigate to the Route Table associated with the **Hub Public Subnet.**

Add:

**Destination CIDR:** 10.0.1.0/25

**Target Type:** Dynamic Routing Gateway

**Target:** hub_drg

### Step 8 – Configure the Spoke Security List

Navigate to the Security List associated with the **Spoke Private Subnet.**

Add an **Ingress Rule:**

**Protocol:** ICMP

**Source CIDR:** 10.0.0.0/25

### Step 9 – Configure the Spoke Route Table

Navigate to the Route Table associated with the *Spoke Private Subnet.**

Add:

**Destination CIDR:** 10.0.0.0/25

**Target Type:** Dynamic Routing Gateway

**Target:** hub_drg

This provides the return path from the Spoke private subnet to the Hub subnet.

### Step 10 – Validate Hub-to-Spoke Connectivity

Log in to the Bastion Server located in the Hub Public Subnet.

Run:

```
ping <private_server_ip_add>
```

Verify that the ping is successful.


## Phase 2 – SSH Connectivity and Custom Image Validation

### Step 1 – Configure SSH Key on the Private Instance

When creating the private instance, add the required **SSH public key** under the **SSH Keys** section.

Verify that the instance is created with the required public key.

### Step 2 – Configure SSH Key on the Bastion Server

Copy the corresponding SSH private key from the local laptop to the Bastion Server.

**Store the key under:**

```
~/.ssh/<key_name>.pem
```

```
vi ~/.ssh/<key_name>.pem
```

Paste the private key and Save it.

**Set the appropriate permissions:**

```
chmod 600 ~/.ssh/<key_name>.pem
```

Verify that the key exists:

```
ls -l ~/.ssh/<key_name>.pem
```

<img width="965" height="513" alt="Screenshot 2026-08-12 124947" src="https://github.com/user-attachments/assets/1f1db584-c577-4691-a162-9e3a260446f2" />


### Step 3 – Configure SSH Security Rules

In the **Spoke Security List**, add an SSH ingress rule:

**Protocol:** TCP

**Source CIDR:** 10.0.0.0/25

**Destination Port:** 22

Ensure that the required outbound SSH traffic is allowed from the Hub side.

### Step 4 – SSH from Bastion Server to the Private Instance

From the Bastion Server, connect to the Spoke private instance:

```
ssh -i ~/.ssh/<key_name>.pem opc@<app_server_ip_add>
```

Use the appropriate username for the custom image.

Verify that the SSH connection is successful.


<img width="1143" height="419" alt="Screenshot 2026-08-12 125446" src="https://github.com/user-attachments/assets/2d4bbec4-4c22-4fe3-8f7d-ac60ad7efd4f" />


### Step 5 – Validate the Custom Image Software

After logging in to the private instance, verify that the required software included in the custom image is available.

```
systemctl status <service-name>
```
or 
```
rpm -q <software_name>
```



Verify that the expected software is installed and functioning correctly.



<img width="936" height="564" alt="Screenshot 2026-08-12 130131" src="https://github.com/user-attachments/assets/5a1775bd-6d00-4169-9540-36740e13c39e" />
