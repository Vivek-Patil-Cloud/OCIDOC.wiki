# Step 1: Create an Azure Resource Group

**Objective:** To create a resource group in Microsoft Azure for organizing and managing the resources required for Azure-to-OCI connectivity 
using ExpressRoute and FastConnect.

## Steps:

1.	Sign in to the **Microsoft Azure Portal**.

2.	Navigate to **Resource Manager → Resource groups**.

3.	Click **+ Create** to create a new resource group.

4.  Under the **Basics** tab, configure the following details:


Parameter | Value
-- | --
Subscription | Azure   subscription 1
Resource   group name | azure_oci_rg
Region | West US 3


5.	Click **Review + create** to validate the configuration.

<img width="1920" height="878" alt="step 1 - create rg" src="https://github.com/user-attachments/assets/88e21119-cf4b-437b-91e8-6152a4c2e416" />

<img width="1920" height="878" alt="step 1 1" src="https://github.com/user-attachments/assets/000d559b-be55-4429-89f3-20ae5f68d736" />

<img width="1920" height="878" alt="step 1 2" src="https://github.com/user-attachments/assets/6adb68fc-174a-41ba-9c44-1f2a8c1e882f" />

# Step 2: Create an Azure Virtual Network (VNet)

**Objective:** To create an Azure Virtual Network (VNet) that provides a private networking environment for Azure resources and enables 
connectivity with Oracle Cloud Infrastructure (OCI) through ExpressRoute and FastConnect.

## **2.1 Configure the Basic Settings**

1.	Navigate to **Virtual networks**.

2.	Click **+ Create**.

3.	Under the **Basics** tab, configure the following parameters.




Parameter | Value
-- | --
Subscription | Azure   subscription 1
Resource   group | azure_oci_rg
Virtual   network name | azure_oci_vnet
Region | West US 3

4.	Click **Next** to proceed to the **Security** tab.

## **2.2 Configure Security Settings**

In the **Security** tab, review the available security services.

Security   Service | Configuration
-- | --
Virtual   network encryption | Disabled
Azure   Bastion | Disabled
Azure   Firewall | Disabled
Azure DDoS   Network Protection | Disabled


These services were left disabled for this connectivity setup.

Click **Next** to proceed to **Address space**.

## **2.3 Configure the VNet Address Space**

1.	Open the **Address space** tab.

2.	Configure the IPv4 address space as follows.



Parameter | Value
-- | --
IPv4   address space | 172.16.0.0/16

This address space provides 65,536 IPv4 addresses for the VNet.

## **2.4 Create the Subnets**

Two subnets were configured within the VNet.

**Subnet 1: Default Subnet**


Parameter | Value
-- | --
Subnet   name | default
Subnet   CIDR | 172.16.0.0/24
Address   range | 172.16.0.0 –   172.16.0.255


**Subnet 2: Gateway Subnet**

1.	Click **+ Add a subnet**.

2.	Set the subnet purpose to **Virtual Network Gateway**.

3.	Configure the subnet as follows.


Parameter | Value
-- | --
Subnet   name | GatewaySubnet
Starting   address | 172.16.1.0
Subnet   size | /24
Address   range | 172.16.1.0 –   172.16.1.255


4.	Click **Add** to save the subnet.

## **2.5 Review and Validate the Configuration**

1.	Open **Review + create**.

2.	Verify the **subscription, resource group, VNet name, region, address space, and subnet configuration**.

3.	Click **Create**.

**Networking note:** Before configuring routing, verify that the **Azure VNet CIDR** does not overlap with the **OCI VCN CIDR**. Also, Azure normally reserves the first four and last IPv4 addresses in each subnet, so those addresses are not assignable to resources.


<img width="1920" height="878" alt="step 2 - create virtual network" src="https://github.com/user-attachments/assets/e90f09ab-0dce-4444-a29b-21f7f40e1cb4" />

<img width="960" height="636" alt="step 2 1" src="https://github.com/user-attachments/assets/4ec188e8-c7b9-43b8-b07f-4cf7103be8ab" />

<img width="960" height="814" alt="step 2 3" src="https://github.com/user-attachments/assets/d4f88149-70ba-497b-8b20-f7060eaf7479" />

<img width="960" height="797" alt="step 2 4" src="https://github.com/user-attachments/assets/e7fcb92d-3a37-43a1-ba88-04b1aec000ae" />

<img width="1520" height="823" alt="step 2 4 1" src="https://github.com/user-attachments/assets/cbb75cd3-9384-4fa2-8ce0-10f60119f7f0" />

<img width="960" height="670" alt="step 2 5" src="https://github.com/user-attachments/assets/1353e650-2bd3-4d0f-99c8-aea0fec44ba3" />

<img width="1920" height="878" alt="step 2 6 final validation" src="https://github.com/user-attachments/assets/949319d7-3925-4e92-ada8-ab46aba184d0" />


# Step 3: Create an Azure ExpressRoute Virtual Network Gateway

**Objective:** To create an ExpressRoute virtual network gateway in Azure for connectivity between the Azure Virtual Network and OCI through ExpressRoute and FastConnect.

## **Steps:**

1.	Search for **ExpressRoute gateways** in the Azure Portal and click **Create**.

2.	Under the **Basics** tab, configure the following parameters:




Parameter | Value
-- | --
Subscription | Azure   subscription 1
Resource   group | azure_oci_rg
Name | azure_er_gw
Region | West US 3
Gateway   type | ExpressRoute
SKU | Standard
Virtual   network | azure_oci_vnet
Subnet | GatewaySubnet   (172.16.1.0/24)

3.	Verify that **ExpressRoute** is selected as the gateway type and the correct **VNet** and **gateway subnet** are selected.

4.	Click **Review + create** and wait for Azure to display **Validation passed**.

5.	Review the configuration and click **Create** to start deployment.

6.	Monitor the deployment notification and wait for the deployment to complete. This may take approximately **45 minutes or longer**.

7.	Navigate to **ExpressRoute gateways**, open **azure_er_gw**, and verify that the gateway has been successfully provisioned.

<img width="960" height="713" alt="step 3" src="https://github.com/user-attachments/assets/42e7bcac-ae47-4d8a-9dab-7e473b3ef598" />

<img width="960" height="517" alt="step 3 1" src="https://github.com/user-attachments/assets/30d1dd3a-8699-4448-b281-37e6fac60837" />


# Step 4: Create an Azure ExpressRoute Circuit

**Objective:** To create an ExpressRoute circuit for private connectivity between Azure and OCI using Oracle Cloud FastConnect.

## **Steps:**

1.	In the Azure Portal, search for **ExpressRoute circuits** and click **+ Create**.

2.	Under the **Configuration** tab, enter the following details:


Parameter | Value
-- | --
Subscription | Azure   subscription 1
Resource   group | azure_oci_rg
Region | West US 3
Circuit   name | azure_oci_er
Port type | Provider
Resiliency | Standard   Resiliency
Peering   location | Phoenix
Provider | Oracle Cloud   FastConnect
Bandwidth | 1 Gbps
SKU | Local

3.	Click **Review + create**, verify the configuration, and ensure validation passes.


4.	Click **Create** and wait for the deployment to complete.

5.	Navigate to **Hybrid connectivity → ExpressRoute circuits** and refresh the list to verify the circuit.

After creating the **Azure ExpressRoute Circuit**, copy the generated **Service Key** from the circuit overview page.


The **Service Key** is required when configuring the **OCI FastConnect Virtual Circuit**. It is used to associate the OCI FastConnect connection with the Azure ExpressRoute circuit.

**Important Note:** Keep the **Service Key** available, as it is required during the OCI FastConnect configuration process.


<img width="1920" height="878" alt="step 4" src="https://github.com/user-attachments/assets/64aa34ff-3e24-4118-81eb-71f4a7921b0d" />

<img width="960" height="1244" alt="step 4 1" src="https://github.com/user-attachments/assets/08f94223-2fa3-456e-9240-19cecec42111" />

<img width="960" height="847" alt="step 4 2" src="https://github.com/user-attachments/assets/092a38e8-3435-4517-823f-af5b3b04359a" />

<img width="960" height="502" alt="step 4 3" src="https://github.com/user-attachments/assets/723bb40f-1efe-4c7d-90fe-db6fb5415c9a" />

<img width="960" height="439" alt="new sc exprss route circuit" src="https://github.com/user-attachments/assets/f9e1ae7a-b708-4d4f-a52e-f991d27d4ee7" />


# Step 5: Create an Azure Virtual Machine

**Objective:** To create an Azure Linux VM for testing private connectivity between Azure and OCI.

## **5.1 Create Virtual Machine**

1.	Open **Azure Portal → Virtual machines**.

2.	Click **Create → Virtual machine**.

## **5.2 Configure Basic Settings**


Parameter | Value
-- | --
Subscription | Azure   subscription 1
Resource   group | azure_oci_rg
VM name | azure-test-server
Region | West US 3
Availability   zone | Zone 2
Security   type | Trusted   launch
Image | Oracle Linux   8.10 (LVM) – x64 Gen2
Size | Standard   D2ls_v7 (2 vCPUs, 4 GiB RAM)
Username | azureuser
Authentication | SSH public   key


## **5.3 Configure Disks**

•	Keep the default **OS disk settings**.

•	No additional **data disk** is required for this lab.

## **5.4 Configure Networking**




Parameter | Value
-- | --
Virtual   network | azure_oci_vnet
Subnet | default –   172.16.0.0/24
Public IP | azure-test-server-ip
NIC   network security group | Basic
Inbound   ports | None
Load   balancing | None


## **5.5 Management and Monitoring**

•	Keep default **management settings**.

•	**Auto-shutdown** is optional for cost control.

•	Enable **boot diagnostics** with managed storage.

•	Other **monitoring settings** are optional.

## **5.6 Review and Create**

1.	Click **Review + create**.

2.	Verify the configuration and **estimated cost**.

3.	After validation passes, click **Create**.

4.	Wait for deployment and select **Go to resource**.

## **5.7 Verify the VM**

•	Confirm the VM status is **Running**.

•	Note its **private IP address** for connectivity testing.




<img width="1920" height="878" alt="step 5" src="https://github.com/user-attachments/assets/399b8623-5f9c-4270-a707-31e0a17f96cb" />

<img width="960" height="1536" alt="step 5 1" src="https://github.com/user-attachments/assets/a8cd6f3f-4d01-46f0-9ee8-870aead76ab9" />

<img width="1920" height="878" alt="step 5 2" src="https://github.com/user-attachments/assets/51ea2473-ae1e-4ca9-b512-8df922de8a3d" />

<img width="960" height="1181" alt="step 5 3" src="https://github.com/user-attachments/assets/244198a6-41b0-46e1-9967-7a0fa1eee7fc" />

<img width="960" height="716" alt="step 5 4" src="https://github.com/user-attachments/assets/1cc2f829-5888-44e2-a446-c9ca7076a843" />

<img width="960" height="587" alt="step 5 5" src="https://github.com/user-attachments/assets/e861a914-d712-4011-8c11-78ee62afdc75" />

<img width="1920" height="878" alt="step 5 6" src="https://github.com/user-attachments/assets/1019ec77-10cc-431a-b693-3854c4997da7" />

<img width="1920" height="878" alt="step 5 7" src="https://github.com/user-attachments/assets/6471677a-f9f4-4b2a-84a7-6db34aea8d90" />

<img width="1920" height="878" alt="step 5 8" src="https://github.com/user-attachments/assets/0d82825c-d681-4415-b4d4-09e72749a25a" />

# Step 6: Configure Oracle Cloud Infrastructure (OCI) FastConnect

**Objective:** To configure OCI FastConnect with Microsoft Azure ExpressRoute and establish a private network connection between Azure and OCI.

## **Step 6.1: Open FastConnect**

1.	Log in to the **OCI Console**.

2.	Open **Networking → FastConnect**.

3.	Click **Create FastConnect**.

## **Step 6.2: Select the Connection Type**

Configure the following options:



Parameter | Selected   value
-- | --
Connection   type | FastConnect   partner
Redundancy   level | Single   virtual circuit


Click **Next**.

## **Step 6.3: Configure the Virtual Circuit**

Enter the following details:

Parameter | Value
-- | --
Name | oci_azure_fs
Compartment | Hub_Network_Compartment
Partner | Microsoft   Azure: ExpressRoute
Virtual   circuit type | Private   virtual circuit
Traffic | All traffic
Dynamic   routing gateway compartment | Hub_Network_Compartment
Dynamic   routing gateway | hub_drg
Provisioned   bandwidth | 1 Gbps
Partner   service key | Paste the   Azure ExpressRoute service key


## **Step 6.4: Configure BGP IP Addresses**

Enter the **BGP peering IP addresses** as shown below:



Parameter | IP address
-- | --
Customer   primary BGP IPv4 address | 192.168.0.2/30
Oracle   primary BGP IPv4 address | 192.168.0.1/30
Customer   secondary BGP IPv4 address | 192.168.0.6/30
Oracle   secondary BGP IPv4 address | 192.168.0.5/30

## **Step 6.5: Review and Create**

1.	Verify the **virtual circuit name, partner, DRG, bandwidth, service key, and BGP IP addresses**.

2.	Click **Create**.

3.	Wait for OCI to **provision the virtual circuit**.

## **Step 6.6: Verify FastConnect Status**

After creation, open the **oci_azure_fs virtual circuit** and check its status.

Parameter | Expected   status
-- | --
Lifecycle   state | Provisioned
IPv4 BGP   state | Up
IPv4   redundancy | Configuration   match



<img width="1920" height="713" alt="step 6" src="https://github.com/user-attachments/assets/14c173ee-678c-4cea-898a-0367c9cb9b0b" />

<img width="1920" height="878" alt="step 6 1" src="https://github.com/user-attachments/assets/3410a081-b6b1-4519-9e33-b1e9bf8268a0" />

<img width="960" height="716" alt="step 6 2" src="https://github.com/user-attachments/assets/75fc236b-7031-4e53-bd31-27e664798540" />

<img width="958" height="1461" alt="step 6 3" src="https://github.com/user-attachments/assets/b14870df-9669-4cf0-ad3e-f9723a11233a" />

<img width="1920" height="2759" alt="new step 6 4" src="https://github.com/user-attachments/assets/42e884af-f1ed-47ab-ac77-2480223fed43" />

<img width="1842" height="770" alt="step 6 5" src="https://github.com/user-attachments/assets/7a7be718-b95b-4684-8ed2-5a95f104905f" />

<img width="1835" height="1005" alt="step 6 6" src="https://github.com/user-attachments/assets/8e9a7460-8fd8-4ed9-9ddb-32de891e529b" />

# Step 7: Configure Azure ExpressRoute Connection

**Objective:** To connect the Azure Virtual Network to the Azure ExpressRoute circuit associated with OCI FastConnect.

## **Step 7.1: Open ExpressRoute Circuit Connections**

1.	Navigate to **ExpressRoute circuits**.

2.	Open the ExpressRoute circuit named **azure_oci_er**.

3.	Under **Settings**, select **Connections**.

4.	Click **Add** to create a new connection.

## **Step 7.2: Configure Basic Settings**

Enter the following details:


Parameter | Value
-- | --
Subscription | Azure   subscription 1
Resource   group | azure_oci_rg
Connection   type | ExpressRoute


Click **Next: Settings**.

## **Step 7.3: Configure Connection Settings**

Configure the following options:

Parameter | Value
-- | --
Resiliency | Standard   Resiliency
Virtual   network gateway | azure_er_gw
Connection   name | azure_oci_connection
ExpressRoute   circuit | azure_oci_er
Redeem   authorization | No
Routing   weight | 0
FastPath | Disabled


Click **Next: Monitoring**.

## **Step 7.4: Configure Monitoring**

•	Leave **Enable Connection Monitor** unchecked for this lab.

•	Click **Next: Tags**.

## **Step 7.5: Configure Tags**

Tags are optional. Leave the **Name** and **Value** fields blank if you do not need tags.

Click **Next: Review + create**.

## **Step 7.6: Review and Create**

1.	Review the **subscription, resource group, gateway, connection name, and ExpressRoute circuit**.

2.	Confirm that validation passes.

3.	Click **Create**.

4.	Wait for the deployment to complete.

## **Step 7.7: Verify the Connection**

Navigate to **ExpressRoute circuit → azure_oci_er → Connections**.

Verify the connection status.


Parameter | Expected   result
-- | --
Connection   name | azure_oci_connection
Connection   type | ExpressRoute
Peer | azure_er_gw
Status | Succeeded

<img width="1920" height="878" alt="step 7" src="https://github.com/user-attachments/assets/f4c84b47-a835-4421-a2a6-235782b1cbdf" />

<img width="1920" height="878" alt="step 7 1" src="https://github.com/user-attachments/assets/65e37cd5-7ea5-4460-bc8b-c693b0e8d328" />

<img width="960" height="851" alt="step 7 2" src="https://github.com/user-attachments/assets/07fb923d-8ef0-41dd-9e23-f86c212886d6" />

<img width="1920" height="878" alt="step 7 3" src="https://github.com/user-attachments/assets/4da2a96d-af07-497e-bc27-6b961c750c01" />

<img width="1920" height="878" alt="step 7 4" src="https://github.com/user-attachments/assets/491aadf9-2f39-403a-8b96-97f03357faad" />

<img width="960" height="829" alt="step 7 5" src="https://github.com/user-attachments/assets/61546704-fa14-428a-966f-913120963f15" />

<img width="1920" height="878" alt="step 7 6" src="https://github.com/user-attachments/assets/823bd03a-1897-4ce9-8327-2dca0930b7f1" />



# Step 8: Configure Security Rules and Routing for Azure–OCI Connectivity

**Objective:** To allow ICMP traffic and configure routing for private connectivity testing between Azure and OCI.

## **Step 8.1: Configure Azure NSG Rule**

1.	Navigate to **Network Security Groups → azure-test-server-nsg → Inbound security rules → Add**.

2.	Configure the rule:


Parameter | Value
-- | --
Source   CIDR | 10.0.0.0/25
Protocol | ICMPv4
Action | Allow
Priority | 350
Name | ICMP


3.	Click **Add** and verify that the rule is created.

## **Step 8.2: Configure OCI Security List**

1.	Navigate to **Networking → Virtual Cloud Networks → Hub_vcn → hub_publicsub_sl**.

2.	Under **Security Rules**, click **Add Ingress Rules** and configure:




Parameter | Value
-- | --
Source   CIDR | 172.16.0.0/24
Protocol | ICMP
Type and   Code | All
Stateless | No


3.	Save the rule.

## **Step 8.3: Configure OCI Route Table**

1.	Open **Hub_vcn → Route Tables → hub_publicsub_rt → Route Rules**.

2.	Verify or add the following route:


Parameter | Value
-- | --
Destination   CIDR | 172.16.0.0/24
Target   Type | Dynamic   Routing Gateway
Target | hub_drg
Route Type | Static


3.	Save the changes if required.

<img width="1920" height="878" alt="step 8" src="https://github.com/user-attachments/assets/17916bc6-6ff3-45dd-9826-521fa021b178" />


<img width="436" height="777" alt="step 8 1" src="https://github.com/user-attachments/assets/2cf53614-be64-4a65-b3c9-95f9e8aa9ec9" />

<img width="1920" height="878" alt="step 8 2" src="https://github.com/user-attachments/assets/21b37371-4e93-49bc-b4fb-1e327737d9d1" />

<img width="1839" height="1287" alt="image" src="https://github.com/user-attachments/assets/00a3f4e7-3a2f-4241-9576-58422a6e0a89" />

<img width="1842" height="1154" alt="step 8 4" src="https://github.com/user-attachments/assets/b87347e7-a80a-4353-b0ef-a401d385f7c2" />



# Step 9: Verify Azure and OCI Routing Configuration

After configuring **Azure ExpressRoute** and **OCI FastConnect**, we verify the **routing information** on both cloud platforms.

## 9.1 Azure ExpressRoute Route Table


The **Azure ExpressRoute Primary and Secondary Route Tables** display the network prefixes learned through **private peering**.

The route tables include the **destination network**, **next-hop IP address**, **LocPrf**, **Weight**, and **AS Path**.

These details help verify that Azure is learning the expected **OCI network routes** through ExpressRoute.

## 9.2 OCI DRG Route Table

In OCI, we verify the **DRG Route Table** associated with **VCN attachments** and review its **route rules**.

The route rules display the **destination network**, **next-hop attachment type**, **attachment name**, and **route status**.

The route **172.16.0.0/16** is shown as an **Active dynamic route** through the **FastConnect virtual circuit attachment oci_azure_fs**.

**Conclusion**

Verifying the **routing information** on Azure and OCI helps confirm that the expected **network prefixes** are being learned and that the 
relevant **DRG route** is active before performing **end-to-end connectivity tests**.

<img width="1920" height="878" alt="azure rt path" src="https://github.com/user-attachments/assets/7c13ee21-9d7a-4914-806a-adc36dc6da73" />

<img width="1920" height="878" alt="azure rt" src="https://github.com/user-attachments/assets/14ffd235-897d-44d0-8120-9819279d5f24" />

<img width="1920" height="878" alt="azure rt secondary" src="https://github.com/user-attachments/assets/9d3fd354-479e-474d-914d-c995d779e59f" />

<img width="1836" height="1015" alt="hub drg rt" src="https://github.com/user-attachments/assets/d8ae278d-aea8-478e-a1bd-a78ecba4f4d3" />

<img width="1839" height="641" alt="hub drg rt 2" src="https://github.com/user-attachments/assets/cdaebbb1-5a89-496b-a23b-5c3602f25bb8" />

<img width="1539" height="1185" alt="hub drg rt 3" src="https://github.com/user-attachments/assets/c0d4bb2b-88a5-4890-91e7-32b113d646c3" />

# Step 10: Verify End-to-End Co
<img width="1836" height="1015" alt="hub drg rt" src="https://github.com/user-attachments/assets/468631f7-5ecf-4092-8bc0-218bc7d790bb" />
nnectivity Between Azure and OCI

**Objective:** To verify private network connectivity between Microsoft Azure and Oracle Cloud Infrastructure (OCI) using **ICMP ping tests and Telnet**.

## 10.1 Azure-to-OCI Connectivity Testing

1.	Open the **Azure Portal**.

2.	Navigate to **Virtual Machines → azure-test-server → Connect**.

3.	Select **SSH using Azure CLI**.

4.	Click **Connect** to open the terminal.


**Test 1: Ping Connectivity**

Execute the following command to test connectivity to the OCI Compute Instance.

```
ping 10.0.0.70
```

**Expected Result:** The Azure VM should receive ping replies from the OCI Compute Instance if ICMP traffic is allowed.

**Test 2: Telnet Connectivity**


To test TCP connectivity, execute:

```
telnet 10.0.0.70 22
```

This command tests whether TCP port 22 (SSH) is reachable on the OCI Compute Instance.

**Expected Result:** If the port is reachable and the service is listening, Telnet should establish a connection.

If the connection fails, verify the OCI security list, NSG (if configured), route tables, and whether the SSH service is listening on the target 
instance.


## 10.2 OCI-to-Azure Connectivity Testing

1.	Connect to the **OCI instance** or the configured **bastion server**.

2.	Open the terminal.

**Test 1: Ping Connectivity**

Execute the following command to test connectivity to the Azure Virtual Machine.

```
ping 172.16.0.4
```

**Expected Result:** The OCI server should receive ping replies from the Azure VM if ICMP traffic is allowed.

**Test 2: Telnet Connectivity**

To test TCP connectivity, execute:

```
telnet 172.16.0.4 22
```

This command tests whether TCP port 22 (SSH) is reachable on the Azure VM.

**Expected Result:** If the port is reachable and the SSH service is listening, Telnet should establish a connection.

If the connection fails, verify the Azure NSG, OS firewall, route tables, and SSH service status.

**Conclusion:** Ping is used to test ICMP reachability, while Telnet is used to test TCP connectivity to a specific port.

Successful tests in both directions help verify that the required network paths and security rules are configured correctly.

**Note:** Telnet testing on port 22 checks TCP reachability; it does not verify successful SSH authentication. If Telnet is unavailable on either 
server, install it if permitted or use an alternative such as nc -vz <IP_ADDRESS> 22.


<img width="960" height="952" alt="step 9" src="https://github.com/user-attachments/assets/484a801d-e79e-4ecf-b8e2-b795ae94006f" />

<img width="643" height="400" alt="step 9 1" src="https://github.com/user-attachments/assets/7ec03cf5-1ede-4190-9521-61d9036565d4" />

<img width="1279" height="298" alt="step 9 2" src="https://github.com/user-attachments/assets/df52f90a-9e4e-4e6e-95f2-f7d24904086c" />

<img width="1920" height="394" alt="telnet verification" src="https://github.com/user-attachments/assets/4162f9f9-566b-44f2-a29f-04431e7bb156" />

<img width="811" height="379" alt="step 9 3" src="https://github.com/user-attachments/assets/64936e17-d1be-40b9-92b6-1bcd8473340c" />

<img width="817" height="235" alt="telnet verification oci" src="https://github.com/user-attachments/assets/8d9061dc-3fc2-46d8-845a-af615f3488ff" />


<details>
<summary><strong>1. What Is OCI FastConnect?</strong></summary>

### Definition

**OCI FastConnect** is a networking service that provides dedicated, private connectivity between an organization's network and Oracle Cloud Infrastructure (OCI).

It allows organizations to connect their on-premises data centers, office networks, or supported cloud environments to OCI without relying on the public internet for the private connectivity path.

### Why Do We Use FastConnect?

- **Private Connectivity:** Provides a private network connection to OCI.
- **Consistent Performance:** Offers more predictable network performance than internet-based connectivity.
- **High Bandwidth:** Supports high-bandwidth connections based on the selected configuration.
- **Hybrid Cloud Connectivity:** Connects on-premises infrastructure with cloud resources.
- **Enterprise Connectivity:** Supports business applications that require reliable network connectivity.

### Key Components of FastConnect

| Component | Description |
|---|---|
| Virtual Circuit | A logical connection that provides connectivity between OCI and the connected network. |
| DRG (Dynamic Routing Gateway) | Connects a VCN to external networks through supported attachments. |
| BGP | Exchanges routing information between connected networks. |
| FastConnect Location | A physical connectivity location used in supported FastConnect connection models. |

### Types of FastConnect Connectivity

OCI FastConnect supports different connection models, depending on the connectivity requirements.

- **Colocation with Oracle:** Connects through a supported colocation facility.
- **Oracle Partner:** Uses an Oracle FastConnect partner to establish connectivity.
- **Third-Party Provider:** Uses a supported connectivity provider to reach OCI.

The available connection options depend on the provider, location, and connectivity model.

### Benefits of FastConnect

- Avoids dependence on the public internet for the private connectivity path.
- Provides predictable network performance.
- Supports private access to cloud resources.
- Enables hybrid cloud and enterprise network architectures.

</details>

<details>
<summary><strong>2. What Is BGP (Border Gateway Protocol)?</strong></summary>

### Definition

**BGP (Border Gateway Protocol)** is a routing protocol used to exchange network reachability information between different autonomous systems (ASes).

It helps routers learn which network prefixes are reachable through other networks and determine an appropriate path for sending traffic.

### Why Do We Use BGP?

- **Dynamic Routing:** Exchanges routing information automatically between BGP peers.
- **Route Advertisement:** Advertises network prefixes to neighboring routers.
- **Route Learning:** Learns network prefixes advertised by other networks.
- **Scalability:** Supports routing across large and complex networks.
- **Path Selection:** Uses routing attributes and policies to select routes.

### How Does BGP Work?

1. Two routers are configured as BGP peers.
2. They establish a BGP session over an IP connection.
3. Each peer advertises its available network prefixes.
4. The other peer learns those routes.
5. Routers use their routing tables and policies to forward traffic toward reachable networks.

### Types of BGP

| Type | Description |
|---|---|
| eBGP (External BGP) | Exchanges routing information between different autonomous systems. |
| iBGP (Internal BGP) | Exchanges routing information between BGP routers within the same autonomous system. |

### Important BGP Terms

| Term | Description |
|---|---|
| BGP Peer | A router that establishes a BGP session with another router. |
| ASN (Autonomous System Number) | Identifies an autonomous system for routing purposes. |
| Route Advertisement | Sharing a network prefix with a BGP peer. |
| Prefix | A network address and its prefix length, such as `10.0.0.0/16`. |
| BGP Session | The established communication session between BGP peers. |
| AS Path | An attribute that records the autonomous systems a route has traversed. |

</details>

<details>
<summary><strong>3. How BGP Is Used with OCI FastConnect</strong></summary>

OCI FastConnect commonly uses BGP to exchange routing information between OCI and the connected network.

For example, an organization may connect its data center to an OCI VCN through FastConnect.

- The customer network advertises its permitted network prefixes to OCI.
- OCI advertises its permitted network prefixes to the customer network.
- Both sides learn the routes received from their BGP peers.
- Traffic can flow between the networks when routing, connectivity, and security configurations are correct.

**Important Note:** FastConnect provides the connectivity path, while BGP exchanges routing information. Both are important, but neither replaces the required network security rules.

</details>

<details>
<summary><strong>4. Difference Between FastConnect and BGP</strong></summary>

| OCI FastConnect | BGP |
|---|---|
| A cloud networking service. | A routing protocol. |
| Provides private connectivity to OCI. | Exchanges network reachability information. |
| Requires a supported connectivity model and appropriate configuration. | Requires correctly configured peers and routing parameters. |
| Focuses on connectivity between networks. | Focuses on exchanging and selecting routes. |

**In Simple Words:** FastConnect provides the private connection, and BGP helps the connected networks learn how to reach each other's network prefixes.

</details>

<details>
<summary><strong>5. FastConnect and BGP Troubleshooting Basics</strong></summary>

When troubleshooting FastConnect connectivity, an administrator should check the following:

- **Connection Status:** Verify the status of the FastConnect connection and virtual circuit.
- **BGP Status:** Confirm whether the required BGP session is established.
- **BGP Configuration:** Verify peer IP addresses and ASN configuration.
- **Route Advertisement:** Check whether the expected network prefixes are being advertised and learned.
- **Route Tables:** Verify that the required routes exist on both sides.
- **Security Rules:** Check applicable security lists, NSGs, firewalls, and network access rules.
- **Connectivity Testing:** Test communication between the source and destination after verifying the configuration.

**Note:** A BGP session being Up confirms that the BGP session is established. It does not, by itself, guarantee that every application or destination is reachable.

</details>


<details>
<summary><strong>Interview Explanation</strong></summary>

<details>
<summary><strong>1. What Is OCI FastConnect?</strong></summary>

OCI FastConnect is a networking service that provides a private connection between our network and Oracle Cloud Infrastructure.

We use FastConnect when we need reliable and predictable connectivity between our on-premises data center or another supported cloud environment and OCI.

In simple words, FastConnect provides private network connectivity to OCI.

</details>

<details>
<summary><strong>2. What Is BGP?</strong></summary>

BGP stands for Border Gateway Protocol. It is a routing protocol used to exchange routing information between different networks.

It helps networks learn which network prefixes are reachable through their BGP peers.

In simple words, BGP helps connected networks learn how to reach each other.

</details>

<details>
<summary><strong>3. Why Do We Use BGP with FastConnect?</strong></summary>

We use BGP with FastConnect to exchange routing information between OCI and the connected network.

For example, OCI has its own VCN network, and the customer network has its own network. BGP helps both sides advertise and learn the required network prefixes.

Once the routes are available and security rules are configured correctly, resources in both networks can communicate.

So, FastConnect provides private connectivity, and BGP exchanges routing information.

</details>

<details>
<summary><strong>4. What Is the Difference Between FastConnect and BGP?</strong></summary>

FastConnect and BGP have different roles.

FastConnect is the service that provides private connectivity to OCI.

BGP is the routing protocol that exchanges network information between connected networks.

In simple words, FastConnect provides the private connection, while BGP helps the connected networks learn each other's routes.

</details>

<details>
<summary><strong>5. How Do You Troubleshoot FastConnect?</strong></summary>

First, I check the FastConnect virtual circuit status to confirm that the connection is provisioned.

Next, I check the BGP status to verify whether the BGP session is Up.

If BGP is Up but connectivity is not working, I check the advertised routes and route tables on both sides.

Then, I verify the DRG attachments, security lists, NSGs, and firewall rules.

Finally, I test connectivity using ping or another suitable network connectivity tool.

This helps me identify whether the issue is related to connectivity, routing, or security configuration.

</details>

</details>
