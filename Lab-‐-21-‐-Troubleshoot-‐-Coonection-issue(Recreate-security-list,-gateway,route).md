# Troubleshoot - Coonection issue(Recreate security list, gateway,route)

In OCI, connection problems usually happen because of incorrect networking configuration.

**The most common causes are:**

•	Wrong Security List 

•	Missing or incorrect Gateway 

•	Wrong Route Table / Route Rule 

•	Incorrect subnet configuration 

•	Instance firewall blocking traffic 

**This troubleshooting process helps restore connectivity by recreating:**

1.	Security List 

2.	Gateway 

3.	Route Table / Route Rules 


**What is a Connection Issue in OCI?**

A connection issue means:

•	Instance cannot access internet 

•	SSH connection fails 

•	Ping not working 

•	Website hosted on VM not opening 

•	Private subnet cannot communicate 

•	Outbound internet traffic blocked 

**Example:**

•	You created a VM instance but cannot SSH using PuTTY/OpenSSH. 

•	Web server on port 80/443 is inaccessible.

**Symptoms of Network Connection Problems**



Problem | Possible Cause
-- | --
SSH timeout | Port 22 blocked
Website not opening | Port 80/443 blocked
No internet in VM | Missing IGW or route
Private VM cannot update   packages | NAT Gateway missing
Ping fails | ICMP blocked


**Scenario: Troubleshooting SSH Connection Issue in OCI**

A Linux compute instance was created in Oracle Cloud Infrastructure, but the server was not accessible through PuTTY using SSH.

While attempting to connect to the instance, the connection request failed due to network configuration issues within the Virtual Cloud Network (VCN). The troubleshooting activity was performed to identify and resolve the connectivity problem.


<img width="975" height="162" alt="image" src="https://github.com/user-attachments/assets/bb5997e3-b14a-45dc-bdfb-2c237156722e" />


<img width="975" height="556" alt="image" src="https://github.com/user-attachments/assets/cdd974a2-f056-4e57-b3cb-15787070eacf" />

**Troubleshooting Approach**

**Follow this order:**

1.	Check VCN 

2.	Verify Subnet 

3.	Check Security List 

4.	Verify Route Table 

5.	Verify Gateway 

6.	Test Connectivity 

7.	Recreate faulty component if needed

## Troubleshooting Security List

### Step 1: Open Networking

**Go to:**


**OCI Console → Networking → Virtual Cloud Networks (VCN)**

**Select your VCN.**




<img width="975" height="333" alt="image" src="https://github.com/user-attachments/assets/e7ce6f24-8998-4661-83a2-5fe0ddd7960a" />

### Step 2: Open Security Lists

**Inside VCN:**

**•	Click Security Lists**

**•	Select existing Security List**

**A: Verify Ingress Rules**

**Required Rules Example**

Source CIDR | Protocol | Port
-- | -- | --
0.0.0.0/0 | TCP | 22 (SSH)
0.0.0.0/0 | TCP | 80 (HTTP)
0.0.0.0/0 | TCP | 443 (HTTPS)

**B: Verify Egress Rules**

**Usually allow all outbound traffic:**


Destination | Protocol
-- | --
0.0.0.0/0 | All


### Step 3: Recreate Security List

Sometimes rules become incorrect or corrupted.

**Steps:**

**Create New Security List**

**Go to:**

**•	VCN → Security Lists**

**•	Click Create Security List**

<img width="975" height="356" alt="image" src="https://github.com/user-attachments/assets/35d8afab-8ed1-4c09-a89b-000b1757e74d" />

**Provide:**

**•	Name**

**•	Select compartment**

**Allow rule for  ingress**

**Click Another ingress rule**

**Then give:**

**•	Source type**

**•	Source CIDR**

**•	IP Protocol**

**•	Source Port Range**

**•	Destination Port range**

**•	Description**

**Allow rule for egress**

**Click on Another Egress Rule**

**Then give:**

**•	Destination type**

**•	Destination CIDR**

**•	IP Protocol**

**•	Description**

**Then click create security list** 

<img width="975" height="1134" alt="image" src="https://github.com/user-attachments/assets/ac1d595a-027b-4f14-8406-c86dd7bb3651" />



<img width="975" height="376" alt="image" src="https://github.com/user-attachments/assets/4c5b6b17-fcdd-4cc9-8167-b4b45e9fcf30" />

### Step 4 : Attach New Security List to Subnet

**Go to:**

**•	Subnets**

**•	Select subnet**

<img width="973" height="374" alt="image" src="https://github.com/user-attachments/assets/ff86f8de-703d-47cf-87f5-8352362a29ff" />

**•	Add Security List**

<img width="973" height="306" alt="image" src="https://github.com/user-attachments/assets/94936a1e-24cf-425b-bcef-ffd17a0018eb" />



**•	Replace old security list with new one** 

<img width="973" height="371" alt="image" src="https://github.com/user-attachments/assets/ffe7e81c-4cf8-4efc-b13d-609339d87f39" />



<img width="975" height="390" alt="image" src="https://github.com/user-attachments/assets/94c524e7-ef89-4c1f-a91f-f63334f3c058" />



## Troubleshooting Gateway

Internet Gateway Check

## Step 1:

Go to:

VCN → Internet Gateways

**Verify:**

**•	Gateway exists**

**•	Status = Available**

**•	Enabled = Yes**



### Step 2: Recreate Internet Gateway

**Steps**

Delete Old Gateway (Optional)

Only if faulty and unused.

**Create New Gateway**

**Go to:**

**•	VCN → Gateways → Internet Gateways**

**•	Click Create Internet Gateway**



<img width="974" height="388" alt="image" src="https://github.com/user-attachments/assets/b6635239-dba3-4bc7-9ca6-baa3ff220651" />



**Provide:**

**•	Name**

**•	Select compartment**



**Click Create.**

<img width="973" height="373" alt="image" src="https://github.com/user-attachments/assets/f628fd5b-4f60-4919-b3d2-c29c68bbfd37" />

<img width="975" height="243" alt="image" src="https://github.com/user-attachments/assets/7e82777d-6b4f-4800-b0a5-4ca514f64bdd" />

## Troubleshooting Route Table

### Step 1:Verify Route Rules

**Go to:**

**VCN → Route Tables**

**Open route table attached to subnet.**



**Required Public Route Rule**

Destination CIDR | Target
-- | --
0.0.0.0/0 | Internet Gateway


**For Private Subnet**


Destination CIDR | Target
-- | --
0.0.0.0/0 | NAT Gateway




### Step 2: Recreate Route Table

**Steps**

**Create New Route Table**

**Go to:**

**•	VCN → Route Tables**

**•	Click Create Route Table**



<img width="974" height="349" alt="image" src="https://github.com/user-attachments/assets/d7bdf114-0df6-463b-8164-c4d93d7243a9" />


**Provide:**

**•	Name**

**•	Select Compartment**

**Click Another Route Rule**

**Select target type **

**•	Dynamic Routing Gateway**

**•	Internet Gateway (we select this)**

**•	Local Peering Gateway**

**•	NAT Gateway**

**•	Private IP**

**•	Service Gateway**

**Destination CIDR Block**

**Target Internet Gateway Compartment**

**Target Internet Gateway**

**Description **

**Click Create**

<img width="975" height="1134" alt="image" src="https://github.com/user-attachments/assets/e23ef372-f7ed-48ca-80e8-61519321c9cf" />

<img width="975" height="401" alt="image" src="https://github.com/user-attachments/assets/fff042b9-fb57-4c93-b415-8240629cefd5" />

### Step 3 : Attach Route Table to Subnet

**Go to:**

**•	Subnet**

**•	Edit**

<img width="974" height="351" alt="image" src="https://github.com/user-attachments/assets/8820ab35-5ff5-4cbf-838a-fdc17db21394" />

**•	Select new Route Table**

**•	Save changes**

<img width="974" height="460" alt="image" src="https://github.com/user-attachments/assets/8283de09-3e3d-4ee4-a545-7bda3aaf3966" />

**After correcting the networking configurations, the compute instance became accessible successfully through SSH using PuTTY. The connectivity issue was resolved by recreating and properly configuring the Security List, Gateway, and Route Table components in OCI.**

<img width="975" height="550" alt="image" src="https://github.com/user-attachments/assets/93f8cdef-5c28-430f-8be6-fd196b42f5c3" />
