# Custom Route Table in OCI

****What is a Route Table?****

A Route Table is a set of routing rules that determines where network traffic should be directed. Each route rule contains:

•	Destination CIDR Block (where the traffic is going) 

•	Target (gateway or next hop that should receive the traffic) 

OCI uses these rules to forward traffic to the correct destination.



**What is a Custom Route Table?**

A Custom Route Table helps us decide where network traffic should go by creating our own routing rules for specific subnets or resources in OCI.Default Route Table vs Custom Route Table



Default   Route Table | Custom   Route Table
-- | --
Created   automatically with the VCN | Created   manually by the user
Basic routing   configuration | Advanced and   customized routing
Same routing   can be applied to multiple subnets | Different   routing for different subnets
Limited   flexibility | Full control   over traffic flow


**Why do we create Custom Route Tables in OCI instead of using the Default Route Table?**

****Answer:****

A Custom Route Table in OCI is a user-defined route table that allows administrators to control network traffic by creating specific routing rules 
and associating them with subnets or resources based on business and security requirements.





****Example****

****Suppose we have a VCN with two subnets:****

****1. Public Subnet (Web Server)****

****Route Rule:****

Destination: 0.0.0.0/0

Target: Internet Gateway

This allows the web server to communicate with the internet.

****2. Private Subnet (Database Server)****

****Route Rule:****

Destination: 0.0.0.0/0

Target: NAT Gateway

This allows outbound internet access for updates and patches while preventing direct inbound internet access.



****Common Route Targets****




Target | Purpose
-- | --
Internet   Gateway | Public   internet access
to | Outbound   internet access for private subnets
Service   Gateway | Access OCI   services privately (Object Storage, etc.)
DRG (Dynamic   Routing Gateway) | Connectivity   to on-premises networks or other VCNs
Private IP | Route traffic   through a firewall or network appliance


****Why Use Custom Route Tables?****

•	Network segmentation 

•	Better security control 

•	Different routing policies for different subnets 

•	Traffic steering through firewalls 

•	Hybrid cloud connectivity through DRG 

•	Separate routing for public and private workloads 



#  Steps to Create a Custom Route Table

## 1.	Navigate to Networking → Virtual Cloud Networks (VCN) → Select VCN → Select Routing → Click Create Route Table. 

 
<img width="974" height="380" alt="image" src="https://github.com/user-attachments/assets/95c17114-2693-4c6e-8475-deba0ef6b9da" />


****Inside Create Route Table****
Give name
Select compartment
Click on create

 
<img width="975" height="377" alt="image" src="https://github.com/user-attachments/assets/013b2bad-a184-421d-bfcb-30755c24ba87" />




 
## 2.	To add rule in route table, click on custom newly created route table
 
<img width="975" height="453" alt="image" src="https://github.com/user-attachments/assets/673d6b04-5022-488e-83ee-81f3fa57f3ce" />

****Click on Route Rule then add Route Rules****

•	Select target type

•	Destination CIDR Block: 0.0.0.0/0

•	Select Target Internet Gateway compartment

•	Target Type: NAT Gateway

****Click Add Route Rules****
 



<img width="975" height="375" alt="image" src="https://github.com/user-attachments/assets/7a8e94ba-93bf-4d04-87d5-5027cf5f863d" />


<img width="975" height="388" alt="image" src="https://github.com/user-attachments/assets/a05ade4e-6d21-4c19-812f-8d4970ab194b" />




 
## 3. To attach the Route Table to subnet-

****Go to the subnet, select public subnet and attach the newly created custom route table.****
 

<img width="975" height="407" alt="image" src="https://github.com/user-attachments/assets/0a308887-9a2c-43a9-a875-63be2096ec55" />



****Click on Edit****
 

<img width="974" height="297" alt="image" src="https://github.com/user-attachments/assets/3ea15929-7f8a-45b6-977a-5dc53338a5e3" />



****Select Custom Route Table and Click Save Changes****
 

<img width="974" height="465" alt="image" src="https://github.com/user-attachments/assets/972b59d1-d829-4b15-a830-36ddb8deed8a" />



****Our Custom Route Table successfully attached to public subnet****


<img width="974" height="657" alt="image" src="https://github.com/user-attachments/assets/7006e30b-be69-4e9f-85d3-c694fddc8f06" />

