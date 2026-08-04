# OCI Spoke Network Architecture Planning Document

## 1. Objective

The objective of this phase is to design a Structured, Scalable, and Future-Ready Network Architecture for the Application Environment. This involves efficient IP Address Planning, Resource Allocation, and an Organized Network Design that accommodates future scalability.

**Key Objectives**

•	Design a scalable network architecture.

•	Plan an efficient IP addressing scheme.

•	Avoid CIDR overlap with existing networks.

•	Reserve address space for future expansion.

•	Define a consistent resource naming convention.

## 2. Business Requirement

This phase encompasses the planning and execution of the following OCI Network Resources:



Resource | Requirement | Status
-- | -- | --
VCN | 256 IP   Addresses | Create
Application   Subnet | Support   for 60 Compute Instances |   | Create
 
Route   Table | 1   (Blank) | Create
Security   List | 1 (SSH   Only) | Create
Reserve   Subnet-1 | Future   Use (30 IPs) | Planning   Only
Reserve   Subnet-2 | Future   Use (15-20 IPs) | Planning   Only

## 3. Existing Network

The currently active **Hub** Environment utilizes the following CIDR Block:


Network | CIDR
-- | --
Hub VCN | 10.0.0.0/24

## 4. VCN Planning

The following CIDR block has been allocated for the Application VCN.


Resource | CIDR | Total   IPs | Status
-- | -- | -- | --
Application   VCN | 10.0.1.0/24 | 256 | Create

## 5. Network Address Planning (IP Subnetting)

The subnetting of the VCN's 256 IPs and the strategy for future expansion are structured as follows:

Resource | CIDR | Total   IPs | IP Range | Status
-- | -- | -- | -- | --
Application   VCN | 10.0.1.0/24 | 256 | .0 to   .255 | Create
Application   Subnet | 10.0.1.0/25 | 128 | .0 to   .127 | Create
Reserve   Subnet-1 | 10.0.1.128/26 | 64 | .128 to   .191 | Planning
Reserve   Subnet-2 | 10.0.1.192/27 | 32 | .192 to   .223 | Planning
Future   Buffer Space | 10.0.1.224/27 | 32 | .224 to   .255 | Unallocated


## 6. Resource Naming Convention


Resource | Planned   Name
-- | --
VCN | amazon_vcn
Application   Subnet | amazon_pvt_subnet
Route   Table | amazon_rt
Security   List | amazon_sl

## 7. Route Table Planning (amazon_rt)

A dedicated Route Table will be created for the Application Subnet. Based on the current requirements, this Route Table will initially remain blank (no routing rules).

**Current Configuration**

•	No Route Rules

•	No Internet Gateway / NAT Gateway / DRG / Service Gateway

**Future Route Planning**

If external or cross-network connectivity requirements arise in the future, the following route rules can be appended:

•	**NAT Gateway**: To provide secure outbound internet access for private resources.

•	**Private Connectivity (DRG / LPG)**: To establish private connectivity with the Hub VCN or On-Premises Network.

## 8. Security List Planning (amazon_sl)

For the security of the Application Subnet, internal communication and external Jump Server access will be strictly regulated using the following rules:

**Ingress Rules (Incoming Traffic)**



Source | Protocol | Port | Purpose
-- | -- | -- | --
10.0.0.0/24 (Hub   Network) | TCP | 22 | Secure   SSH Access (Allows SSH access from the Hub Network.)
10.0.1.0/24   (Internal VCN) | ALL | ALL | Internal   VCN Communication (Inter-app connectivity within the VCN)


**Egress Rules (Outgoing Traffic)**



Destination | Protocol | Port | Purpose
-- | -- | -- | --
0.0.0.0/0 | All | All | Outbound   Access (Internet access for downloading server updates and software   patches)


## 9. Future Planning

•	**Reserved Subnets:** Two additional subnet ranges have been mapped out in advance to completely mitigate the risk of future IP overlap.

•	**Scalable Security & Routing:** The architecture ensures that adjustments to Route Tables and Security Rules can be easily implemented as the application scales.

•	**CIDR Overlap Prevention:** The overall layout natively supports current deployments and future expansions seamlessly without causing architectural conflicts.


<img width="1378" height="1142" alt="ChatGPT Image Jul 22, 2026, 11_44_52 AM" src="https://github.com/user-attachments/assets/409feb17-7335-4e9f-91d4-9af32b60f8ff" />


# Step-by-Step Execution

## Part 1: Create VCN and Save as Resource Manager Stack

### Step 1:

Navigate to **Networking → Virtual Cloud Networks.** 

Click **Create VCN.** 

### Step 2:

Enter the planned VCN configuration. Instead of clicking **Create VCN**, click **Save as Stack.** 

**Configuration**



Parameter | Value
-- | --
VCN Name | amazon_vcn
Compartment | amazon_network_compartment
IPv4 CIDR Block | 10.0.1.0/24
DNS Hostnames | Disabled
IPv6 | Disabled
Tags | Env = dev


<img width="1920" height="1920" alt="vcn" src="https://github.com/user-attachments/assets/171c6321-06c9-424e-9e0f-631845b893bd" />



### Step 3:

Provide the Stack Name, Description, and Compartment. 

Click **Save** to create the Resource Manager Stack. 


<img width="1535" height="1017" alt="vcn 2" src="https://github.com/user-attachments/assets/6147eeaa-ad90-4ff8-a15b-d0f7093fe4b7" />


### Step 4:

Once the stack is created, open the **Resource Manager → Stacks → Stack details** and download the **Terraform configuration.** 



<img width="1919" height="1016" alt="vcn 3" src="https://github.com/user-attachments/assets/cbc6a949-d6d8-4025-b8b8-68ab3ccb41ee" />


## Part 2: Create and Configure the Terraform Network and Root Modules

### Step 1: Create the Project Directory

Create a project directory named **network_codes.**

### Step 2: Create the Template Module Folder and Configure the Files

Inside the **network_codes** directory, create a folder named **terraform_network_template.**

**Create and configure the following files inside the folder:**

```
terraform_network_template/
├── vcn.tf
├── variable.tf
└── privkey.pem
```

**vcn.tf** – Configure the OCI VCN resource and replace all hardcoded values with input variables. 

```
resource "oci_core_vcn" "generated_oci_core_vcn" {
        cidr_blocks     = [var.vcn_cidr]
        compartment_id  = var.compartment_ocid
        defined_tags    = var.defined_tags
        display_name    = var.vcn_name
        dns_label       = var.dns_label
        is_ipv6enabled  = var.is_ipv6enabled
}

```

**variable.tf** – Declare all required input variables for the VCN module. 

```
variable "compartment_ocid" {
  description = "OCI Compartment OCID"
  type        = string
}

variable "vcn_name" {
  description = "VCN Display Name"
  type        = string
}

variable "vcn_cidr" {
  description = "VCN CIDR Block"
  type        = string
}

variable "is_ipv6enabled" {
  description = "Enable IPv6"
  type        = bool
}

variable "dns_label" {
  description = "VCN DNS Label"
  type        = string
}

variable "defined_tags" {
  description = "Defined Tags"
  type        = map(string)
}
```

**privkey.pem** – Store the OCI API private key required for authentication. 

### Step 3: Create the Root Module Folder and Configure the Files

Inside the **network_codes** directory, create another folder named **network**.

**Create and configure the following files:**

```
vcn/
├── amazon_network.tf
├── provider.tf
├── variable.tf
└── terraform.tfvars
```

**provider.tf** – Configure the OCI Terraform provider. 

**amazon_network.tf** – Call the reusable **terraform_network_template** module and pass the required variables. 

```
module "network" {
    source = "../terraform_network_template"

    compartment_ocid = var.compartment_ocid
    vcn_name         = var.vcn_name
    vcn_cidr         = var.vcn_cidr
    dns_label        = var.dns_label
    is_ipv6enabled   = var.is_ipv6enabled
    defined_tags     = var.defined_tags
}
```

**variable.tf** – Declare all variables used by the root module. 

```
variable "compartment_ocid" {
  description = "OCI Compartment OCID"
  type        = string
}

variable "vcn_name" {
  description = "VCN Display Name"
  type        = string
}

variable "vcn_cidr" {
  description = "VCN CIDR Block"
  type        = string
}

variable "dns_label" {
  description = "VCN DNS Label"
  type        = string
}

variable "is_ipv6enabled" {
  description = "Enable IPv6"
  type        = bool
}

variable "defined_tags" {
  description = "Defined Tags"
  type        = map(string)
}
```

**terraform.tfvars** – Provide the values for all declared variables. 

```
compartment_ocid    = "ocid1.compartment.oc1..aaaaaaaauv6spmn4kmqfalc5z3aucease2b3rjidlg3o3ruemvr7evncnylq"

vcn_name            = "amazon_vcn"

vcn_cidr            = "10.0.1.0/24"

dns_label           = "amazonvcn"

is_ipv6enabled      = false

defined_tags        = {
    "Amz_tag.Env" = "dev"
    }
```

### Step 4: Verify the Project Structure

After completing the configuration, the project structure should look like this:

```
network_codes/
│
├── terraform_network_template/
│   ├── vcn.tf
│   ├── privkey.pem
│   └── variable.tf
│
└── network/
    ├── amazon_network.tf
    ├── provider.tf
    ├── terraform.tfvars
    └── variable.tf
```

<img width="800" height="600" alt="Screenshot 2026-07-22 112053" src="https://github.com/user-attachments/assets/156cafc7-e777-4dd7-91d3-627344fa6bbb" />


### Step 5: Open the Integrated Terminal

Right-click the **network** folder and select **Open in Integrated Terminal.**

Step 6: Initialize Terraform

Initialize the Terraform working directory.

```
terraform init
```

### Step 7: Review the Execution Plan

Review the execution plan before creating the resources.

```
terraform plan
```

Verify that Terraform plans to create the **VCN** with the expected configuration.

### Step 8: Create the VCN

Apply the Terraform configuration.

```
terraform apply
```

When prompted, type:

```
Yes
```

Terraform will create the Virtual Cloud Network (VCN) in the specified OCI compartment.

### Step 9 : Verify the VCN

After the apply operation completes successfully:

•	Navigate to **OCI Console → Networking → Virtual Cloud Networks.**

•	Verify that the **amazon_vcn** has been created successfully in the **amazon_network_compartment.** 


<img width="908" height="353" alt="Screenshot 2026-07-21 121057" src="https://github.com/user-attachments/assets/12442e58-9f78-4db9-8a20-608de05f3343" />


## Part 3: Extend the Terraform Network and Root Modules

### Step 1: Create Additional Resource Files in the Template Module

Open the existing **terraform_network_template** folder.

**Create and configure the following files.**

```
terraform_network_template/
├── security_list.tf
├── route_table.tf
└── subnet.tf
```

**security_list.tf** – Configure the OCI Security List resource. 

```
resource "oci_core_security_list" "amazon_security_list" {

  compartment_id = var.compartment_ocid
  vcn_id         = oci_core_vcn.generated_oci_core_vcn.id
  display_name   = var.security_list_name
  defined_tags   = var.defined_tags

  # ----------------------------------------------------------
  # Dynamic Ingress Rules
  # ----------------------------------------------------------

  dynamic "ingress_security_rules" {

    for_each = var.ingress_rules

    content {

      protocol    = ingress_security_rules.value.protocol
      source       = ingress_security_rules.value.source
      source_type  = ingress_security_rules.value.source_type

      tcp_options {

        min = ingress_security_rules.value.min_port
        max = ingress_security_rules.value.max_port

      }

    }

  }

  # ----------------------------------------------------------
  # Dynamic Egress Rules
  # ----------------------------------------------------------

  dynamic "egress_security_rules" {

    for_each = var.egress_rules

    content {

      protocol         = egress_security_rules.value.protocol
      destination      = egress_security_rules.value.destination
      destination_type = egress_security_rules.value.destination_type

    }

  }

}
```

**Note:** **Dynamic blocks** are used to create multiple **ingress** and **egress security rules** from Terraform variables. This improves module reusability and avoids hardcoding individual security rules.

**route_table.tf** – Configure the OCI Route Table resource. 

```
resource "oci_core_route_table" "amazon_route_table" {

  compartment_id = var.compartment_ocid

  vcn_id = oci_core_vcn.generated_oci_core_vcn.id

  display_name = var.route_table_name

  defined_tags = var.defined_tags

}
```

**subnet.tf** – Configure the OCI Private Subnet resource. 

```
resource "oci_core_subnet" "amazon_private_subnet" {

  for_each                  = var.subnets

  compartment_id            = var.compartment_ocid

  vcn_id                     = oci_core_vcn.generated_oci_core_vcn.id

  display_name               = each.value.display_name

  cidr_block                 = each.value.cidr_block

  dns_label                  = each.value.dns_label

  prohibit_public_ip_on_vnic = each.value.prohibit_public_ip_on_vnic

  route_table_id             = oci_core_route_table.amazon_route_table.id

  security_list_ids          = [
                 oci_core_security_list.amazon_security_list.id
  ]

  defined_tags               = var.defined_tags

}
```

**Note:** The existing **vcn.tf, variable.tf,** and **privkey.pem** files remain unchanged.

### Step 2: Update the Template Module Variables

Update the existing **terraform_network_template/variable.tf** file.

The existing VCN variables remain unchanged.

**Add the following variables.**

The existing VCN variables remain unchanged. Add the following Security List, Route Table, and Subnet variables to the existing variable.tf file.

```
// Newly Added Variables

variable "security_list_name" {
  description = "Security List Name"
  type        = string
}

variable "route_table_name" {
  description = "Route Table Name"
  type        = string
}

variable "ingress_rules" {
  description = "List of ingress security rules"

  type = list(object({
    protocol    = string
    source       = string
    source_type  = string
    min_port     = number
    max_port     = number
  }))
}

variable "egress_rules" {
  description = "List of egress security rules"

  type = list(object({
    protocol         = string
    destination      = string
    destination_type = string
  }))
}

variable "subnets" {
  description = "Subnet Configuration"
type = map(object({

    display_name               = string
    cidr_block                 = string
    dns_label                  = string
    prohibit_public_ip_on_vnic = bool

  }))
}
```

### Step 3: Update the Root Module

Inside the existing **network** directory, update the following files.

```
network/
├── amazon_network.tf
├── variable.tf
└── terraform.tfvars
```

**Note:** The existing **provider.tf** file remains unchanged.

### Step 4: Update amazon_network.tf

Update the reusable **terraform_network_template** module.

The following variables were added to support the **Security List, Route Table, and Private Subnet resources.**

```
// Newly Added Variables

security_list_name = var.security_list_name
route_table_name   = var.route_table_name

ingress_rules = var.ingress_rules
egress_rules  = var.egress_rules

subnets            = var.subnets
```

### Step 5: Update the Root Module Variables

Update the existing **network/variable.tf** file.

The existing VCN variables remain unchanged.

**Add the following variables.**

The existing VCN variables remain unchanged. Add the following Security List, Route Table, and Subnet variables to the existing variable.tf file.

```
// Newly Added Variables

variable "security_list_name" {
  description = "Security List Name"
  type        = string
}

variable "route_table_name" {
  description = "Route Table Name"
  type        = string
}

variable "ingress_rules" {
  description = "List of ingress security rules"

  type = list(object({
    protocol    = string
    source       = string
    source_type  = string
    min_port     = number
    max_port     = number
  }))
}

variable "egress_rules" {
  description = "List of egress security rules"

  type = list(object({
    protocol         = string
    destination      = string
    destination_type = string
  }))
}

variable "subnets" {
  description = "Subnet Configuration"
type = map(object({

    display_name               = string
    cidr_block                 = string
    dns_label                  = string
    prohibit_public_ip_on_vnic = bool

  }))
}
```

### Step 6: Update terraform.tfvars

Update the existing **terraform.tfvars** file.

The existing VCN configuration remains unchanged.

**Add the following configuration values.**

```
// Newly Added Configuration

route_table_name = "amazon_rt"

security_list_name = "amazon_sl"

ingress_rules = [
  {
    protocol    = "6"
    source      = "10.0.0.0/24"
    source_type = "CIDR_BLOCK"
    min_port    = 22
    max_port    = 22
  },
  {
    protocol    = "6"
    source      = "10.0.1.0/24"
    source_type = "CIDR_BLOCK"
    min_port    = 22
    max_port    = 22
  }
]

egress_rules = [
  {
    protocol         = "all"
    destination      = "0.0.0.0/0"
    destination_type = "CIDR_BLOCK"
  }
]

subnets = {
  app = {
    display_name               = "amazon_pvt_subnet"
    cidr_block                 = "10.0.1.0/25"
    dns_label                  = "amazonpvt"
    prohibit_public_ip_on_vnic = true
  }
}
```

### Step 7: Verify the Updated Project Structure

After completing the configuration, the project structure should look like this.

```
network_codes/
│
├── terraform_network_template/
│   ├── vcn.tf
│   ├── security_list.tf
│   ├── route_table.tf
│   ├── subnet.tf
│   ├── variable.tf
│   └── privkey.pem
│
└── network/
    ├── amazon_network.tf
    ├── provider.tf
    ├── terraform.tfvars
    └── variable.tf
```


<img width="800" height="600" alt="Screenshot 2026-07-22 112654" src="https://github.com/user-attachments/assets/ab25357e-1df8-439f-9113-fea239a632e4" />


### Step 8: Open the Integrated Terminal

Right-click the **network** folder and select **Open in Integrated Terminal.**


### Step 9: Initialize Terraform

Since new Terraform resources and variables have been added to the existing project, initialize the working directory again.

```
terraform init
```


Terraform downloads the required providers and initializes the updated module configuration after adding the Security List, Route Table, and Subnet resources.

### Step 10: Review the Execution Plan

Review the execution plan before creating the remaining networking resources.

```
terraform plan
```

Verify that Terraform plans to create the following resources:

•	Security List 

•	Route Table 

•	Private Subnet 

The existing **VCN** should not be recreated.

### Step 11: Create the Remaining Network Resources

Apply the Terraform configuration.

```
terraform apply
```

When prompted, type:

```
Yes
```

Terraform will create the Security List, Route Table, and Private Subnet, and associate them with the existing **amazon_vcn.**

### Step 12: Verify the Network Resources

After the apply operation completes successfully:

•	Navigate to **OCI Console → Networking → Virtual Cloud Networks.**

•	Open **amazon_vcn.**

•	Verify that the following resources have been created successfully. 



Resource | Name
-- | --
Security List | amazon_sl
Route Table | amazon_rt
Private   Subnet | amazon_pvt_subnet

**Also verify that:**

•	The **Security List** contains the configured **SSH ingress rules.**

•	The **Route Table** is associated with the **Private Subnet.** 

•	The **Private Subnet** is associated with the **Security List.** 

•	**Public IP assignment** is disabled for the **Private Subnet.** 

<img width="1833" height="819" alt="subnet" src="https://github.com/user-attachments/assets/e3b81fcb-9f5a-4d7c-ab47-3a0e75ed6dfa" />

<img width="1833" height="1303" alt="subnet 2" src="https://github.com/user-attachments/assets/9431222f-0077-4845-bc6c-1fbbf9326c60" />

<img width="1828" height="1013" alt="route" src="https://github.com/user-attachments/assets/a267a823-cbcf-4b8b-b4af-3005cd84ef07" />

<img width="1841" height="996" alt="sl" src="https://github.com/user-attachments/assets/7f3c4098-dd0c-4fc7-a337-c06ec2294cfa" />

<img width="1833" height="1638" alt="sl rules" src="https://github.com/user-attachments/assets/763b2d41-85e1-47d9-ab56-5b7ad26ca832" />
