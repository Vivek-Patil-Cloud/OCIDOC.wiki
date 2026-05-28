# N/w troubleshooting - Unable to Ping server (Hint - icmp).

In Oracle Cloud Infrastructure, when a server is not reachable using ping, the issue is usually related to:

•	ICMP traffic blocked 

•	Security rules missing 

•	Route issue 

•	OS firewall blocking traffic 

**Ping works using:**

ICMP Protocol

**So OCI must allow ICMP traffic at**:

1.	Security List / NSG level 

2.	Operating System level 

## Why We Usually Avoid Default Security List 

**because:**

•	It is shared by multiple resources 

•	Changes affect all instances in subnet 

•	Less secure 

•	Difficult to manage in production 

•	Not following security best practices 

## We create custom Security Lists for:

•	Better security

•	Separate rules for each application

•	Easy troubleshooting

•	Controlled access

•	Production environment standards

**Example:**

•	Web Server → Allow HTTP/HTTPS 

•	Bastion Server → Allow SSH only 

•	Database Server → Allow only DB ports 

**This follows:**

Least Privilege Principle

**Meaning:**

Allow only required traffic

# Steps to Create Security List

## Step 1:

**Go to VCN**

**Select VCN**

**Go to security**

**Click create Security List**

<img width="974" height="351" alt="image" src="https://github.com/user-attachments/assets/e0e2af98-477c-4b53-906c-297417aa06c2" />

 

## Step 2:

**Under create security list**

**Give name**

**Select compartment**

**Click create**

 
<img width="973" height="378" alt="image" src="https://github.com/user-attachments/assets/c688b238-5344-40b2-a031-7c359cc10cff" />



## Step 3:

**Attach security list to public subnet**

**Go to subnet**

**Select public subnet**

 
<img width="974" height="399" alt="image" src="https://github.com/user-attachments/assets/306e6aa1-cf05-4b9c-9ab5-4c027e3cc074" />


## Step 4:

**Inside public subnet**

**Go to security**

**Click on Add security list**

**Choose security list compartment and security list**

**Click add**

<img width="975" height="377" alt="image" src="https://github.com/user-attachments/assets/01eb77bc-da42-4be3-ae8d-246ea445e889" />

 

**We have to remove default security list.Because the public subnet will be confused between two security list, which one to use?**
 
<img width="974" height="401" alt="image" src="https://github.com/user-attachments/assets/994ed29d-e5f7-4150-b74c-efa3d75271f2" />

<img width="975" height="351" alt="image" src="https://github.com/user-attachments/assets/389fc33a-a0f7-4388-81df-1a89101f2d64" />


**After removing the default rule, we lost SSH connection.**
 
<img width="619" height="592" alt="image" src="https://github.com/user-attachments/assets/f3e690a6-60b4-471d-8bc7-a8d4f0eb7821" />


**To establish the ssh connection we have to add the rule in security list**

**Go to security list**

**Click on add ingress rule** 

 
<img width="974" height="376" alt="image" src="https://github.com/user-attachments/assets/d77eff6f-315c-4d14-92f9-c3169cae1f58" />


**Under Add Ingress Rule**

**Give Source CIDR**

**IP Protocol**

**Destination Port**

**Click add ingress rule**

 
<img width="975" height="368" alt="image" src="https://github.com/user-attachments/assets/707f1e3b-5353-497a-83da-369ccd0efa42" />


**Our SSH connection establish successfully**

 
<img width="620" height="589" alt="image" src="https://github.com/user-attachments/assets/22bb5e34-e790-42ec-9854-ee1abfcf6f2e" />




# Troubleshooting ping server 

**Here our ping is not working**

 
<img width="938" height="635" alt="image" src="https://github.com/user-attachments/assets/869791da-8a6b-4c33-a99a-e34ebf8464ea" />




## Steps:

**Add egress rule in security list**

**Go to security list**

**Click on Add egress rule**

**Give destination CIDR**

**IP Protocol**

**Click add egress rule**

 
<img width="975" height="373" alt="image" src="https://github.com/user-attachments/assets/03c664ae-18d1-4e9c-bd00-22b24bba41ef" />


**Ping is working now**

 
<img width="973" height="617" alt="image" src="https://github.com/user-attachments/assets/5af4e467-0792-4a3f-83f5-a118933600a1" />




## Server to Server Ping

**We have to ping Bastion_test_server from Bastion_Server. But it’s not pinging.**

 
<img width="764" height="507" alt="image" src="https://github.com/user-attachments/assets/7bd89680-55cd-42f5-84ec-10985895e43a" />



**So, we have to add ingress and egress rule in security list for pinging the Bastion_test_server from Bastion_Server.**

**Here:**

**Source: Bastion_Server**

**Destination: Bastion_test_server**



**We have to add source private ip in ingress rule**

<img width="975" height="372" alt="image" src="https://github.com/user-attachments/assets/f96f15b6-f1d6-49f8-b1ed-f59d7b1ca9d7" />



**We have to add destination private ip in egress rule.**

 
<img width="975" height="370" alt="image" src="https://github.com/user-attachments/assets/0741551e-2c5e-488a-a820-2eed44822d78" />



**Our Bastion_test_server pinging successfully**

 
<img width="975" height="596" alt="image" src="https://github.com/user-attachments/assets/f11f9bc4-a3be-4691-a77e-e679774a41c2" />



