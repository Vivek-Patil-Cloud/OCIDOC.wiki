# Troubleshoot - Connection issue(Recreate security list, gateway,route)

## Troubleshooting Security List 

**Step-by-Step Troubleshooting****

### Step 1:

Navigate to:

**OCI Console → Networking → Virtual Cloud Networks (VCN)**

<img width="973" height="396" alt="image" src="https://github.com/user-attachments/assets/31876695-395a-4b76-bb35-840f6284f339" />


### Step 2:

**Select compartment where we create the VCN**

Then **Select the VCN**

<img width="974" height="327" alt="image" src="https://github.com/user-attachments/assets/9d4bd6ae-7fbd-4919-a785-894575277ae9" />


### Step 3:

Inside VCN :

**Go to subnet and select public subnet**

<img width="975" height="393" alt="image" src="https://github.com/user-attachments/assets/da26933e-a9dd-4361-bc74-cf12485f22de" />


Inside public subnet :

**Under Security section we will see Security list.**

**Select Security List.** In our case it is **Default Security List.**

<img width="974" height="351" alt="image" src="https://github.com/user-attachments/assets/b23a0f1d-b155-440c-8c37-ffbbcb016db8" />


Inside security list: (in our case **default security list**)

**Click on security rule**

**Where we see ingress rule and egress rule**

<img width="974" height="628" alt="image" src="https://github.com/user-attachments/assets/12cd817b-50cb-436b-8a8e-64156b18491b" />


### Step 4:

**For testing we need to delete this ingress rule**

<img width="975" height="40" alt="image" src="https://github.com/user-attachments/assets/fe4bcb67-49e3-4f4f-b424-eef55f00fe0c" />


**After we delete putty connection will immediately inactive.** 

**To delete rule click on 3 dots ( … ) and remove the rule**

<img width="975" height="303" alt="image" src="https://github.com/user-attachments/assets/995f7e7d-547f-4e8d-892b-b67afa5e1f62" />

<img width="975" height="363" alt="image" src="https://github.com/user-attachments/assets/0ffe532d-4e31-4ff8-a055-2dbcbfb710d0" />

**Putty connection is inactive now**

<img width="975" height="557" alt="image" src="https://github.com/user-attachments/assets/a6bca747-9039-4ca4-8081-d508c8818c7b" />


### Step 5:

**Now we need to recreate the rule to establish the ssh connection.**

**Click on add rule in ingress rule**

<img width="975" height="134" alt="image" src="https://github.com/user-attachments/assets/1b049557-08fc-47fd-8971-a1e51753b143" />


**Then add the rule**


Field | Value
-- | --
Source CIDR | 0.0.0.0/0
IP Protocol | TCP
Destination   Port | 22

<img width="975" height="379" alt="image" src="https://github.com/user-attachments/assets/a3898204-5527-4b72-a31e-837525e56533" />


**Now try connecting again using PuTTY. Its reconnected now.**

<img width="975" height="562" alt="image" src="https://github.com/user-attachments/assets/58063b49-5cc7-47b0-ab7b-5e111ef608e9" />



## Troubleshooting Route Table

**Step-by-Step Troubleshooting**

### Steps:

Inside VCN

Navigate to:

**public subnet  → Route Table**

<img width="974" height="716" alt="image" src="https://github.com/user-attachments/assets/4089f059-4548-41dc-b966-c1ff47621bab" />


Inside **route table:** (In our case **default route table**)

**Click on route rule**

**Where we see route rule**

<img width="974" height="383" alt="image" src="https://github.com/user-attachments/assets/08436ee1-76e6-461a-b7ea-ffdea4b3d1af" />


**For testing we need to remove route rule**

<img width="975" height="76" alt="image" src="https://github.com/user-attachments/assets/9aef1708-b0a7-4609-add9-1da1a3150f08" />


**After deleting this route rule internet connectivity will stop and putty connection become inactive**

**To delete rule click on … (3 dots) and remove the rule**

<img width="974" height="378" alt="image" src="https://github.com/user-attachments/assets/40a4b1ad-d4f7-4d64-b97a-6e1d0ca5a979" />

<img width="920" height="332" alt="image" src="https://github.com/user-attachments/assets/6d9e6346-cad6-4057-b94b-124a22936195" />


**Putty connection is inactive now**

<img width="975" height="557" alt="image" src="https://github.com/user-attachments/assets/446c5e4d-c860-4b7a-ac53-9dfe9b8f4480" />


## Troubleshooting Internet Gateway

### Step 1:

Navigate to:

**HUB_NETWORK → Gateways → Internet Gateways**

<img width="974" height="797" alt="image" src="https://github.com/user-attachments/assets/2ee02799-b6bb-45c4-b836-6377c8c993a2" />


### Step 2:

**For testing we need to delete the Internet Gateway**

**Click on 3 dots (…) and Terminate Internet Gateway**

<img width="973" height="263" alt="image" src="https://github.com/user-attachments/assets/517073cb-c4b0-4030-b957-953300fbc1d4" />

<img width="929" height="338" alt="image" src="https://github.com/user-attachments/assets/39ef53e7-a990-4f04-9b3b-74d6e908d381" />



**Putty connection is inactive now**

<img width="975" height="557" alt="image" src="https://github.com/user-attachments/assets/e14ae64b-87ce-482b-93c1-dfb0a89a2bbc" />


## Reconnecting to Internet by recreatingn Route Table and Internet Gateway

**Now we have to reconnect the server to internet.**

**So we have to create route rule but if we try to make a route rule, we cannot make it without an internet gateway. So first of all, we have to 
create an internet gateway and then add it to the route rule.**

### Step 1:

Navigate to:

**VCN → Gateways → Internet Gateway → Create Internet Gateway**

<img width="975" height="685" alt="image" src="https://github.com/user-attachments/assets/dcf540f7-b536-4878-8e9a-516efc573ec3" />


### Step 2:

**Give name**

**Select compartment**

**Click Create Internet Gateway**

<img width="974" height="365" alt="image" src="https://github.com/user-attachments/assets/9bd46f92-ffee-43f2-99f3-564448d3e422" />


**Internet gateway is created successfully**

<img width="975" height="256" alt="image" src="https://github.com/user-attachments/assets/13a56791-ba12-4f98-bd76-11ed13d65269" />


### Step 3:

**Add internet gateway to route table**

Navigate to:

**VCN → Routing  → Route Tables**

**Then select route table** (in our case our **route table is default route table**)

<img width="974" height="516" alt="image" src="https://github.com/user-attachments/assets/39f57152-bbff-406f-9544-36827cf4c6c9" />


Inside **route table**

**Click on route rule**

**Then click add route rule**

<img width="975" height="335" alt="image" src="https://github.com/user-attachments/assets/25b86ae1-688f-41bc-bf86-e0577efc251f" />


Add:

**Select target type**

• Dynamic Routing Gateway

• Internet Gateway (we select this)

• Local Peering Gateway

• NAT Gateway

• Private IP

• Service Gateway


**Destination CIDR Block**

**Target Internet Gateway Compartment**

**Target Internet Gateway**

**Description**

**Click add route rule**


<img width="974" height="567" alt="image" src="https://github.com/user-attachments/assets/c12b5b08-be24-4070-aa94-3a2e3a1e9fc8" />




**After adding the Route Rule to the Route table, our internet connection has been successfully established. The server became accessible successfully through SSH using PuTTY.**



<img width="975" height="564" alt="image" src="https://github.com/user-attachments/assets/762c0735-4143-4e63-8e70-42a84b36c96e" />
