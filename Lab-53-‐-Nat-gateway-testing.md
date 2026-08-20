# NAT Gateway 

### What is NAT Gateway?
**NAT Gateway (Network Address Translation Gateway)** is a managed OCI gateway that provides **outbound Internet connectivity to resources in a private subnet without assigning public IP addresses to those resources.**

For example:

```
Private VM
10.0.1.10
  ↓
  ↓   Outbound Traffic
  ↓
NAT Gateway
  ↓
  ↓
Internet
```

The private VM can access the Internet, but it does not need a public IP.

### Why do we use NAT Gateway?

Resources in a **private subnet** are normally **not directly** exposed to the **Interne**t.

However, those resources may still need **outbound Internet access** for activities such as:

•	**Downloading OS packages**

**•	Installing software**

**•	Getting security updates**

**•	Accessing external repositories**

**•	Connecting to external APIs**

Instead of assigning a public IP to the private server, we use a **NAT Gateway.**

### How does NAT Gateway work?

Suppose a private VM has:

```
Private IP: 10.0.1.10
Public IP: None
```

The VM sends a request to the **Internet**.

**The traffic flow is:**

```
Private VM
10.0.1.10
   ↓
   ↓ Outbound Request
   ↓
Private Subnet Route Table
0.0.0.0/0 → NAT Gateway
   ↓
   ↓
NAT Gateway
   ↓
   ↓ Address Translation
   ↓
Internet
```

The **NAT Gateway** performs **Network Address Translation** and sends the request to the **Internet**.

When the response comes back, the **NAT Gateway** translates the response and sends it back to the appropriate private VM.


### What route is required?

The **private subnet's route table** must have a default route pointing to the **NAT Gateway**:

```
Destination: 0.0.0.0/0
Target: NAT Gateway
```

**This tells the VCN:**

For traffic destined outside the **VCN**, send the **traffic through** the **NAT Gateway**.

Without this **route**, simply creating a **NAT Gateway** will not provide **Internet connectivity** to the **private subnet.**

### Role of Security List / NSG

The **Route Table** and **Security List/NSG** have different responsibilities.

**Route Table:**

Determines where the traffic should go.

**Security List / NSG:**

Determines whether the traffic is allowed or denied.

For example:

```
Private VM
    |
    +---- Route Table
    |       0.0.0.0/0 → NAT Gateway
    |
    +---- Security List / NSG
            Egress → Allow
```

Therefore, while troubleshooting NAT connectivity, we should check both:

**Routing + Security Rules**

### NAT Gateway vs Internet Gateway



**NAT Gateway** | **Internet Gateway**
-- | --
Used for private resources | Used for public Internet connectivity
Provides outbound Internet access | Provides Internet connectivity for public   resources
Private VM does not need a public IP | Public resources generally use public IPs
Private Subnet → NAT Gateway → Internet | Public Subnet → Internet Gateway → Internet

**Internet Gateway** is used for **public Internet connectivity**, whereas **NAT Gateway** provides **outbound Internet access** to resources in a **private subnet** without **assigning public Ips** to those resources.

### NAT Gateway Testing — What We Need to Prove

The main objective is to prove:

```
Private VM
   ↓
   ↓ No Public IP
   ↓
Private Subnet
   ↓
   ↓ 0.0.0.0/0
   ↓
NAT Gateway
   ↓
   ↓
Internet
```

**We will verify that:**

1.	The VM is in a **Private Subnet.**

2.	The VM does **not have a Public IP.**

3.	The Private Subnet's Route Table has:

**0.0.0.0/0 → NAT Gateway** 

4.	Security List/NSG allows the required outbound traffic. 

5.	The VM can successfully access the Internet. 

For example, from the private VM we can test:

```
Ping google.com

```

If the request succeeds while the VM has **no public IP**, that demonstrates that the **NAT Gateway** is providing **outbound Internet connectivity.**

## What is NAT Gateway and how does it work?

**Answer** 

**NAT Gateway** is a **managed OCI gateway** that provides **outbound Internet access** to resources in a **private subnet** without assigning **public IP addresses** to those resources. We configure a **default route, 0.0.0.0/0**, pointing to the **NAT Gateway** in the private subnet's **route table**. When a private resource sends traffic to the Internet, the **NAT Gateway performs address translation** and forwards the traffic. It is mainly used for **outbound connectivity** such as **downloading packages, software updates, and accessing external APIs**, while keeping the **private resources from being directly exposed to the Internet.**

# Steps for Nat gateway testing

## Step 1: Login to the Private Instance

Since the instance is in a **private subnet** and does not have a **public IP**, we cannot connect to it directly from the Internet.

We will connect through a **Bastion/Jump Host.**

**First, login to the Bastion Host. From the Bastion Host, connect to the Private Instance.**

```
ssh -i <private-key> opc@<private-instance-private-ip>
```


## Step 2: Test Internet Connectivity

After logging into the **Private Instance**, test the current Internet connectivity.

```
ping google.com
```

<img width="974" height="564" alt="step 2" src="https://github.com/user-attachments/assets/b7525189-695a-4c11-9f66-e14d174ee692" />

The ping request is **not successful**, and no response is received from google.com

## Step 3: Check the Route Table

Since the ping test failed, check whether a **default route (0.0.0.0/0)** is configured. 

Now we will check the **Route Table associated with the Private Subnet.**

**In OCI Console:**

**VCN → Private Subnet → Route Table**

Check the **Route Rules.**

Look for the default route:

```
Destination: 0.0.0.0/0
Target: - 
```

<img width="1816" height="929" alt="step 3" src="https://github.com/user-attachments/assets/d9491e51-f629-4609-854b-c25545ca889b" />


If there is no **0.0.0.0/0 route**, the **Private Instance** does not have a route to the **Internet**.

## Step 4: Check the Security List / NSG

Now we will verify whether the **Security List or NSG** associated with the Private Subnet allows outbound traffic.

**In OCI Console:**

**VCN → Private Subnet → Security**

Under **Egress Rules**, verify whether there is a rule allowing outbound traffic.

For example:

```
Destination: 0.0.0.0/0
Protocol: All
Action: Allow
```


<img width="1600" height="1200" alt="step 4" src="https://github.com/user-attachments/assets/d7233804-42dd-40f9-9c27-743ee1a719ae" />


If specific rules are configured, make sure ICMP is allowed for the ping test.


## Step 5: Create the NAT Gateway

Now that we have checked the current connectivity, **Route Table**, and **Security List/NSG,** we will create the NAT Gateway.

**In OCI Console:**

**VCN → Resources → NAT Gateways → Create NAT Gateway**

Click **Create NAT Gateway.**


<img width="1500" height="893" alt="step 5" src="https://github.com/user-attachments/assets/0a21c58b-87bf-4ef7-b2d9-9a6f3a159918" />

<img width="897" height="307" alt="step 5 2" src="https://github.com/user-attachments/assets/c514671c-f82f-4b45-84b2-abbca382663c" />


The **NAT Gateway** should be created successfully.


## Step 6: Configure the Route Table

Now we need to tell the **Private Subnet** to send Internet-bound traffic through the **NAT Gateway.**

Go to:

**VCN → Private Subnet → Route Table → Route Rules → Add Route Rules**

Add the following rule:

```
Destination Type: CIDR
Destination CIDR Block: 0.0.0.0/0
Target Type: NAT Gateway
Target: nat_gw
```

Click **Add Route Rules.**

<img width="1600" height="1071" alt="step 6" src="https://github.com/user-attachments/assets/cddf9325-02c5-471c-9c7b-c05dc4b460be" />

<img width="1600" height="951" alt="step 6 2" src="https://github.com/user-attachments/assets/8d74c6f9-f3ab-4162-831b-8e037e67ed2d" />

**Expected Route**

```
0.0.0.0/0 → NAT Gateway
```

## Step 7: Verify Internet Connectivity

After adding the **NAT Gateway** and the **0.0.0.0/0 route**, test the Internet connectivity again from the Private Instance:

```
ping google.com
```

<img width="900" height="367" alt="step 7 " src="https://github.com/user-attachments/assets/90103cc2-4332-4101-bb45-fe82710f7ce5" />


The ping is now **successful**, and we receive replies from google.com

## Step 8: Install a Package to Verify Outbound Connectivity

To further verify that the **Private Instance** has outbound Internet connectivity through the **NAT Gateway**, install the nmap package.

Run:

```
yum install nmap -y
```

<img width="1100" height="550" alt="step 8 " src="https://github.com/user-attachments/assets/5430d3e2-200a-4aec-93a1-5cad7ccf3848" />


**Verify the Installation**

```
nmap --version
```

<img width="1000" height="250" alt="step 8 2 " src="https://github.com/user-attachments/assets/df24a0a6-052a-4c40-880b-6cf60eb1dfbf" />



### Final Flow

```
Private Instance
     ↓
     ↓    Before NAT
     ↓
Ping Failed ❌
     ↓
     ↓
Create NAT Gateway
     ↓
     ↓
0.0.0.0/0 → NAT Gateway
     ↓
     ↓    
Ping Success ✅
     ↓
     ↓
yum install nmap
     ↓
     ↓
Package Installation Success ✅
```


### Question: How does OCI resolve conflicting routes?

**Answer:**

OCI uses the **Longest Prefix Match** technique to resolve conflicting routes. When multiple route rules match the same destination, OCI selects the **most specific route**, meaning the route with the longest prefix.


For example, in our Route Table:

```
10.0.0.0/25 → hub_drg
0.0.0.0/0   → nat_gw
```

If the destination is **10.0.0.10**, both routes technically match. However, **10.0.0.0/25** is more specific than **0.0.0.0/0**, so OCI sends the traffic through the **DRG.**

For Internet traffic such as **8.8.8.8**, the specific **10.0.0.0/25** route does not match, so OCI uses the default route:

```
8.8.8.8 → 0.0.0.0/0 → NAT Gateway
```

**In short more specific route wins.**

Example:

```
/25  >  /16  >  /8  >  /0
```


**Example of route selection using Longest Prefix Match in OCI Route Table.**

<img width="917" height="338" alt="Screenshot 2026-08-20 135819" src="https://github.com/user-attachments/assets/7d4f0b34-b5bb-4a18-aff1-694bce0baa93" />

