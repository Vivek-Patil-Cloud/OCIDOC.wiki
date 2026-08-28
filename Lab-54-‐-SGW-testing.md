# Service Gateway (SGW) testing

## 1. What is a Service Gateway?

**Service Gateway (SGW)** is an OCI gateway that allows resources in a **private subnet** to access supported **Oracle Cloud Infrastructure (OCI) 
services** without requiring a **Public IP address** or routing the traffic through the public Internet.

The most common example is **Object Storage.**

```
Private Instance
      │
      ▼
Private Subnet
      │
      ▼
Service Gateway
      │
      ▼
OCI Object Storage
```


## 2. Why do we use Service Gateway?

A private instance may need to access OCI services such as **Object Storage**, but we may not want to give the instance a public IP or send the 
traffic through the Internet.

In that situation, we use a **Service Gateway.**

**For example:**

•	Upload files to Object Storage 

•	Download objects from Object Storage 

•	Access OCI services privately 

•	Keep traffic within the **Oracle network**

## 3. How does Service Gateway work?

Suppose a private instance needs to access an Object Storage bucket.

The traffic flow is:

```
Private Instance
       │
       ▼
Private Subnet
       │
       │ Route to OCI Services
       ▼
Service Gateway
       │
       ▼
Object Storage
```

The important point is that the traffic does **need to go through the public Internet.**



## 4. Does the Private Instance need a Public IP?

**No.** The private instance can have only a **Private IP** and still access supported OCI services through the Service Gateway.

```
Private Instance

Private IP only
      │
      ▼
Service Gateway
      │
      ▼
Object Storage
```

This is one of the main benefits of using an SGW.



## 5. What Route is Required?

The Private Subnet's **Route Table** needs a route that directs traffic for the supported OCI services to the **Service Gateway.**

In OCI, the destination is typically selected using the **Service CIDR Label**, for example:

```
Destination: All <region> Services in Oracle Services Network

Target: Service Gateway
```

The exact label depends on the OCI region.

So the traffic flow becomes:

```
Private Instance
       ↓
Route Table
       ↓
OCI Services CIDR
       ↓
Service Gateway
       ↓
Object Storage
```


## 6. What is Oracle Services Network?

The **Oracle Services Network (OSN)** is the network through which OCI resources can privately access supported Oracle services.

Examples include services such as **Object Storage** and other supported OCI services.

The Service Gateway provides connectivity from your VCN to the **Oracle Services Network.**



## 7. Role of Security List / NSG

The **Route Table** determines where the traffic goes.

The **Security List / NSG** determines whether the traffic is allowed.

For example:

```
Private Instance
      │
      ├── Route Table
      │      OCI Services → Service Gateway
      │
      └── Security List / NSG
             Egress → Allow
```

Therefore, while troubleshooting Service Gateway connectivity, we should check:

**Route Table + Security List/NSG + Service Gateway**

## 8. Service Gateway vs NAT Gateway



**Service   Gateway** | **NAT   Gateway**
-- | --
Provides   access to supported OCI services | Provides   access to the public Internet
Private   Instance → OCI Service | Private   Instance → Internet
Uses Oracle   Services Network | Uses NAT for   Internet connectivity
Public IP not   required | Public IP not   required
Example:   Object Storage | Example: OS   updates / external websites



**Internet Gateway:**

```
Private/Public Resource
        ↓
Internet Gateway
        ↓
Internet
```

**Service Gateway:**

```
Private Resource
        ↓
Service Gateway
        ↓
Oracle Services Network
        ↓
OCI Service
```

So, if a private instance needs to access **Object Storage**, Service Gateway is the appropriate gateway.

**Simple answer:**

Service Gateway provides private access from a VCN to supported OCI services through the Oracle Services Network, while NAT Gateway provides 
outbound Internet access to resources in a private subnet.


# Step-by-step guide 

## Step 1 – Login to the Server

Login to the **Private Instance** through the **Bastion/Jump Host.**

From the Bastion Host, connect to the Private Instance:

```
ssh -i <private-key> opc@<private-instance-private-ip>
```

## Step 2 – Verify the Backup Files

After logging in to the **Private Instance**, verify the existing backup files.

```
ls -lrth /backup
```

**Expected Result:**

The existing backup files should be displayed with their **file name, size, and timestamp.**

<img width="954" height="243" alt="step 2" src="https://github.com/user-attachments/assets/05f4968c-03fc-4846-affc-699ae6b76a23" />


##  Step 3 – Push the Backup Files to the Bucket

Upload the backup file from the **Private Instance** to the **Object Storage bucket** using the OCI CLI.

```
oci os object put -bn <bucket_name> --file <file_path>

oci os object put -bn amazon_bucket --file /tmp/backup24aug2026.tar
```

**Expected Result:**

The backup file upload fails because the Private Instance does not currently have connectivity to **Object Storage through the Service Gateway.**

<img width="785" height="83" alt="step 3" src="https://github.com/user-attachments/assets/ae1e9a4f-5f1f-4ee5-b0d3-0fd5db01b746" />


##  Step 4 – Check the Route Table

Check the **Route Table associated with the Private Subnet** to verify whether a route to the **Oracle Services Network** through the **Service 
Gateway** is configured.

In OCI Console: **VCN → Private Subnet → Route Table → Route Rules**

**Look for a route similar to:**

```
Destination: All <Region> Services in Oracle Services Network

Target: Service Gateway
```

<img width="1836" height="870" alt="step 4" src="https://github.com/user-attachments/assets/a40c8c9f-622b-4b35-97d1-e5687a434837" />


The required **Service Gateway route is not present** in the Route Table.


##  Step 5 – Create the Service Gateway

Create a **Service Gateway** in the VCN.

In OCI Console: **VCN → Resources → Service Gateways → Create Service Gateway**

Select:

```
Name: amazon_sgw

Services: All <Region> Services in Oracle Services Network
```

Click **Create Service Gateway.**

<img width="907" height="312" alt="step 5" src="https://github.com/user-attachments/assets/a76eeceb-487b-45dc-9f88-33cf863e68bf" />


The **Service Gateway** is created successfully and its status shows **Available.**

##  Step 6 – Configure the Route Table

Configure the **Route Table associated with the Private Subnet** to use the Service Gateway.

In OCI Console: **VCN → Private Subnet → Route Table → Route Rules → Add Route Rules**

Add the following route:

```
Destination Type: Service

Destination: All <Region> Services in Oracle Services Network

Target Type: Service Gateway

Target: amazon_sgw
```

**Description:** Allow access to OCI Services through Service Gateway

<img width="1920" height="1064" alt="step 6" src="https://github.com/user-attachments/assets/9a87b9e1-2352-4d19-98b6-5e7364f96947" />

##  Step 7 – Push the Backup Files to the Bucket

After configuring the **Service Gateway** and adding the required route to the **Route Table,** upload the backup file from the **Private 
Instance** to the **Object Storage bucket** using the OCI CLI.

```
oci os object put -bn <bucket_name> --file <file_path>

oci os object put -bn amazon_bucket --file /tmp/backup24aug2026.tar
```

**Expected Result:**

The backup file is **successfully uploaded** to the Object Storage bucket.


<img width="763" height="325" alt="step 7" src="https://github.com/user-attachments/assets/9c5462c8-d65d-407c-843f-c7267773a9de" />


After configuring the **Service Gateway** and the required **Route Table rule**, the Private Instance successfully accessed Object Storage and the 
backup file was uploaded successfully.


##  Step 8 – Verify the Backup File in the Object Storage Bucket

Verify that the backup file has been successfully uploaded to the **Object Storage bucket.**

In OCI Console: **Object Storage → Buckets → Select the Bucket → Objects**

Check whether the uploaded backup file is present in the bucket.

**Expected Result:**

The backup file should be **visible in the Object Storage bucket** with the correct **file name and size.**

<img width="1838" height="851" alt="step 8" src="https://github.com/user-attachments/assets/652df362-251f-473e-9a08-23581b69e2fe" />


##  Final Result

**Before configuring the Service Gateway:**

```
Private Instance
      ↓
Object Storage
      ❌ Upload Failed
```

**After configuring the Service Gateway and Route Table:**

```
Private Instance
      ↓
Private Route Table
      ↓
Service Gateway
      ↓
Oracle Services Network
      ↓
Object Storage
      ✅ Upload Successful
```

## Question: Can multiple routes in the same Route Table cause a conflict?

**Answer:**

No, multiple routes in the same Route Table do not necessarily cause a conflict. OCI determines the appropriate route based on the **destination** and uses the **Longest Prefix Match** technique when multiple routes match the same destination.

**In our Route Table, we have:**

```
0.0.0.0/0
    → NAT Gateway (nat_gw)

10.0.0.0/25
    → DRG (hub_drg)

All PHX Services in Oracle Services Network
    → Service Gateway (amazon_sgw)
```
**Each route serves a different purpose:**


**Destination** | **Target** | **Purpose**
-- | -- | --
0.0.0.0/0 | NAT Gateway | Outbound Internet traffic
10.0.0.0/25 | DRG | Traffic to the Hub network
All PHX Services in Oracle Services Network | Service Gateway | Access to supported OCI services

### How is the traffic selected?

OCI uses the **Longest Prefix Match** technique when multiple routes match a destination. The **most specific matching route** is selected.

For example, if the Private Instance sends traffic to:

**1. Hub network — 10.0.0.10**

```
10.0.0.10
    ↓
10.0.0.0/25
    ↓
DRG (hub_drg)
```

The traffic goes through the **DRG** because 10.0.0.0/25 is a specific route.


**2. Object Storage / supported OCI Service**

```
OCI Service
    ↓
All PHX Services in Oracle Services Network
    ↓
Service Gateway (amazon_sgw)
```

The traffic goes through the **Service Gateway.**

**3. Public Internet — 8.8.8.8**

```
8.8.8.8
    ↓
0.0.0.0/0
    ↓
NAT Gateway (nat_gw)
```

The traffic goes through the **NAT Gateway.**

**Final Traffic Flow**

```
                    Route Table
                         │
        ┌────────────────┼─────────────────┐
        │                │                 │
   10.0.0.0/25       OSN Services       0.0.0.0/0
        │                │                 │
        ▼                ▼                 ▼
      DRG             SGW               NAT GW
        │                │                 │
      Hub           OCI Services        Internet
```

**Important Point**

The three routes do not conflict because they handle different types of traffic. The DRG route handles Hub traffic, the Service Gateway route handles supported OCI services, and the NAT Gateway default route handles Internet-bound traffic.


