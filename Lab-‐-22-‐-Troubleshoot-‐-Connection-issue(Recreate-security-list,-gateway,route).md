# Troubleshoot - Connection issue(Recreate security list, gateway,route)

## Troubleshooting Security List 

**Step-by-Step Troubleshooting****

### Step 1:

Navigate to:

**OCI Console → Networking → Virtual Cloud Networks (VCN)**

### Step 2:

**Select compartment where we create the VCN**

Then **Select the VCN**

### Step 3:

Inside VCN :

**Go to subnet and select public subnet**


Inside public subnet :

**Under Security section we will see Security list.**

**Select Security List.** In our case it is **Default Security List.**



Inside security list: (in our case **default security list**)

**Click on security rule**

**Where we see ingress rule and egress rule**


### Step 4:

**For testing we need to delete this ingress rule**


**After we delete putty connection will immediately inactive.** 

**To delete rule click on 3 dots ( … ) and remove the rule**


**Putty connection is inactive now**


### Step 5:

**Now we need to recreate the rule to establish the ssh connection.**

**Click on add rule in ingress rule**

Then add the rule

Field	Value

**Source CIDR	0.0.0.0/0**

**IP Protocol	TCP**

**Destination Port	22**




**Now try connecting again using PuTTY. Its reconnected now.**


## Troubleshooting Route Table

**Step-by-Step Troubleshooting**

### Steps:

Inside VCN

Navigate to:

**public subnet  → Route Table**



Inside **route table:** (In our case **default route table**)




**Click on route rule**

**Where we route rule**


**For testing we need to remove route rule**

**After deleting this route rule internet connectivity will stop and putty connection become inactive**

**To delete rule click on … (3 dots) and remove the rule**

**Putty connection is inactive now**


## Troubleshooting Internet Gateway

### Step 1:

Navigate to:

**HUB_NETWORK → Gateways → Internet Gateways**


### Step 2:

**For testing we need to delete the Internet Gateway**

**Click on 3 dots (…) and Terminate Internet Gateway**



**Putty connection is inactive now**



**Now we have to reconnect the server to internet.**

**So we have to create route rule but if we try to make a route rule, we cannot make it without an internet gateway. So first of all, we have to 
create an internet gateway and then add it to the route rule.**

### Step 1:

Navigate to:

**VCN → Gateways → Internet Gateway → Create Internet Gateway**

Step 2:

**Give name**

**Select compartment**

**Click Create Internet Gateway**


**Internet gateway is created successfully**

Step 3:

**Add internet gateway to route table**

Navigate to:

**VCN → Routing  → Route Tables**

**Then select route table** (in our case our **route table is default route table**)


Inside **route table**

**Click on route rule**

**Then click add route rule**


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

**After adding the Route Rule to the Route table, our internet connection has been successfully established. The server became accessible successfully through SSH using PuTTY.**