# Step 1: Create the VCN

**1.	Open the OCI Console, open the navigation menu, and go to Networking > Virtual Cloud Networks.**


**2.	Ensure you are in the correct Compartment.**

**3.	Click Create VCN.**

 
<img width="974" height="376" alt="image" src="https://github.com/user-attachments/assets/ab336e0c-30f4-42b3-b619-096bbd3ba0ef" />


**4.	Fill in the details:**


* Name: Hub_vcn

* Create in Compartment: (Select your preferred compartment)

* IPv4 CIDR Block: 10.0.0.0/24

**5.	Scroll to the bottom and click Create VCN.**


<img width="974" height="373" alt="image" src="https://github.com/user-attachments/assets/29f25649-0dbd-4f91-a457-6541285e6b3b" />


 
# Step 2: Create the Gateways (The Doors)

**A Hub VCN needs to communicate with the outside world and other internal networks. Let's create the necessary gateways.**

**Inside newly created Hub_VCN details page, Click on Gateways**

**1. Internet Gateway (IGW) - For direct public internet traffic**

•	Internet Gateways > Create Internet Gateway.

<img width="973" height="805" alt="image" src="https://github.com/user-attachments/assets/1a3389a6-3036-4c32-b099-8bc84e3ddfde" />
 


•	Name it Hub_igw and click Create.

 
<img width="974" height="374" alt="image" src="https://github.com/user-attachments/assets/cf79d7af-c709-4622-b846-20ee8404cf6c" />


# Step 3: Create Custom Route Tables

**Instead of using the single Default Route Table for everything, we want discrete control over how traffic moves through our subnets.**

**Under Resources in your VCN page, click Routing > Create Route Table:**
 
<img width="974" height="399" alt="image" src="https://github.com/user-attachments/assets/7c82e664-7c49-4ecf-bef8-e4ae4001d370" />


<img width="975" height="379" alt="image" src="https://github.com/user-attachments/assets/de2ff9c4-5a53-4a88-be29-aa9765b6db3b" />


**Public Subnet Route Table (hub_publicsub_rt)**

**Go to Route Rules. Click on Add Route Rules**

<img width="973" height="354" alt="image" src="https://github.com/user-attachments/assets/c5662fd1-6083-4f13-8505-c10e6795bf70" />


**Add the following rules:**

•	**Target Type:** Internet Gateway

•	**Destination CIDR:** 0.0.0.0/0

•	**Target:** Hub_igw

**Click Add Route Rules**

<img width="975" height="375" alt="image" src="https://github.com/user-attachments/assets/64c24502-3644-451b-bc55-936361a18550" />


# Step 4: Create Security Lists

**Let's define basic guardrails for traffic. Click Security Lists > Create Security List:**
 
<img width="973" height="396" alt="image" src="https://github.com/user-attachments/assets/4260cc15-d6c0-43f0-a486-0f7e2d528015" />

<img width="975" height="374" alt="image" src="https://github.com/user-attachments/assets/8df0c272-b38d-46be-b64f-43d165231c10" />

 

**Inside Security List (hub_sl)**

**Security Rules > Add Ingress Rules**

•	**Ingress Rule:** Allow Port 22 (SSH) ,IP Protocol TCP

•	**Ingress Rule:** Allow Protocol ICMP

 
<img width="975" height="469" alt="image" src="https://github.com/user-attachments/assets/b6bffe4e-90db-4391-85c2-5b38e1630784" />

<img width="975" height="292" alt="image" src="https://github.com/user-attachments/assets/b8deec92-d503-445f-bba7-e1e60587e0c2" />


 
**Security Rules > Add Egress Rules**

•	**Egress Rule:** Allow all traffic (0.0.0.0/0) out.

 
 
<img width="975" height="331" alt="image" src="https://github.com/user-attachments/assets/0d91e785-c4b3-4f0e-8b92-e0b9bc89cd88" />

<img width="975" height="243" alt="image" src="https://github.com/user-attachments/assets/8b4308ba-a312-4878-a926-a66c1c0fa39f" />




# Step 5: Create the Subnets

**Now that the foundational routing and security boundaries are built, let's create the actual subnets.**

**Click Subnets > Create Subnet:**
 
<img width="974" height="365" alt="image" src="https://github.com/user-attachments/assets/1d73251d-6b0b-49f6-9048-85efbd956e13" />


**1. Hub Public Subnet**

•	**Name**: Hub_public_subnet


•	**Subnet Type:** Regional

•	**CIDR Block:** 10.0.0.0/25

•	**Access Type:** Public Subnet (Crucial: Do not miss this selection!)

•	**Route Table:** Select hub_publicsub_rt

•	**Security List:** Select hub_sl

<img width="944" height="1348" alt="image" src="https://github.com/user-attachments/assets/cf6deb5b-4224-4649-948b-fa04eb8b239e" />

 

**2. Hub Private Subnet**

•	**Name:** Hub_private_subnet 

•	**Subnet Type:** Regional 

•	**CIDR Block:** 10.0.0.128/25 

•	**Access Type:** Private Subnet 

•	**Route Table:** 

o	If you do not have a NAT Gateway, use hub_publicsub_rt (for lab purposes only). 

o	If you have a NAT Gateway, create a separate route table (hub_privatesub_rt) and route 0.0.0.0/0 to the NAT Gateway. 

•	**Security List:** hub_sl

<img width="944" height="1350" alt="image" src="https://github.com/user-attachments/assets/05c2abef-19b4-4e37-9fa3-e87066370c1a" />


 
**Both Public and Private Subnets are ready.**
 
<img width="975" height="404" alt="image" src="https://github.com/user-attachments/assets/afe0748b-c34e-4210-b005-1dd832457f7e" />



# Step 6: Associate Route Tables with Subnets


**Public Subnet**

**1.	Open Hub_public_subnet.**

**2.	Click Edit.**


 
<img width="974" height="378" alt="image" src="https://github.com/user-attachments/assets/1e1d39f2-8934-431b-a1cc-b2e3567efeb7" />



**3.	Under Route Table, select hub_publicsub_rt.**

**4.	Click Save Changes.**

 
<img width="975" height="475" alt="image" src="https://github.com/user-attachments/assets/6ee6ceb0-3f3c-4ca9-8449-bd77a80e9206" />


**Private Subnet**


**1.	Open Hub_private_subnet.**

**2.	Click Edit.**

<img width="974" height="369" alt="image" src="https://github.com/user-attachments/assets/b790e715-b0d7-4c42-93c4-536681afcb7a" />


 

**3.	Under Route Table, select:**

* hub_publicsub_rt (if using only an Internet Gateway for the lab), or 

* hub_privatesub_rt (if using a NAT Gateway). 

**4.	Click Save Changes.**

<img width="974" height="467" alt="image" src="https://github.com/user-attachments/assets/5569877a-4814-495a-acfb-0ce86f1589e6" />

 

# Step 7: Associate Security Lists with Subnets

**Public Subnet**

**1.	Open Hub_public_subnet.**

**2.	Go to Security > Click on Add Security List**

 
<img width="974" height="306" alt="image" src="https://github.com/user-attachments/assets/2f47694f-16de-4a32-ac97-77a33f97ee07" />


**3.	Under Security Lists, select hub_sl.**

**4.	Click Save Changes.**

<img width="975" height="369" alt="image" src="https://github.com/user-attachments/assets/875eb157-b007-4df2-839e-4e131ea00edb" />


 
**Private Subnet**

**1.	Open Hub_private_subnet.**

**2.	Go to Security > Click on Add Security List**

 
<img width="974" height="303" alt="image" src="https://github.com/user-attachments/assets/73df8472-c6b8-4320-8bd2-648f94fc5422" />



**3.	Under Security Lists, select hub_sl.**

**4.	Click Save Changes.**
 
<img width="975" height="369" alt="image" src="https://github.com/user-attachments/assets/9305baa9-21e8-44dd-8ae2-a1b07502f3af" />



# Step 8: Verify the Configuration

**Public Subnet (Hub_public_subnet)**

•	**CIDR Block:** 10.0.0.0/25 

•	**Route Table:** hub_publicsub_rt 

•	**Security List:** hub_sl 

•	**Access Type:** Public 

 
<img width="975" height="697" alt="image" src="https://github.com/user-attachments/assets/782b548f-a9ad-4f8f-bb34-36a532504e32" />



**Private Subnet (Hub_private_subnet)**

•	**CIDR Block:** 10.0.0.128/25 

•	**Route Table:** hub_publicsub_rt (or hub_privatesub_rt) 

•	**Security List:** hub_sl 

•	**Access Type:** Private 
 

<img width="975" height="697" alt="image" src="https://github.com/user-attachments/assets/10482181-b83e-4fdf-9ba0-e2fa9e5099a0" />


# Step 9: Create Instance using Hub_vcn
 
<img width="974" height="1185" alt="image" src="https://github.com/user-attachments/assets/d65ab82b-90f9-49cd-9eed-6d2bea16fd93" />


# Step 10: Verify Instance Connectivity Using PuTTY
 
<img width="975" height="565" alt="image" src="https://github.com/user-attachments/assets/f08b360b-80fa-484e-ba51-6d87af7e7463" />


**Verify network connectivity using ping**
 
<img width="975" height="564" alt="image" src="https://github.com/user-attachments/assets/45e8725f-c13d-40c1-b3ed-f03ad651d304" />
