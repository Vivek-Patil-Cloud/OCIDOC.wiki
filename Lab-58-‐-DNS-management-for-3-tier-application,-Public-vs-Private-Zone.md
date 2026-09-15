# DNS Management for 3-Tier Application 

##  1. What is DNS?

DNS (Domain Name System) is a naming system that translates human-readable domain names into IP addresses.

**For example:**

```
tickettool.vivekpatil.co.in
              ↓
        161.153.80.198
```

Instead of remembering an IP address, users can access the application using a meaningful domain name.

In a 3-tier application, DNS is commonly used to provide the public hostname that points to the **OCI Public Load Balancer**, while the 
Web/Application and Database tiers remain in private subnets.

## 2. What is a DNS Zone?

A **DNS Zone** is a portion of the DNS namespace that is managed by a DNS service.

**For example:**

```
vivekpatil.co.in
```

can be a DNS zone containing records such as:

```
tickettool.vivekpatil.co.in

www.vivekpatil.co.in

mail.vivekpatil.co.in
```

A DNS zone contains different DNS records that define how domain names should be resolved.

## 3. Public and Private DNS Zones

DNS can be used for both **public Internet-facing resources** and **private internal resources**.

### 3.1 Public DNS Zone

A **Public DNS Zone** contains DNS records that can be resolved over the Internet.

**Example:**

```
tickettool.vivekpatil.co.in
              ↓
          A Record
              ↓
        161.153.80.198
              ↓
     OCI Public Load Balancer
```

**Public DNS is commonly used for:**

* Websites

* Public APIs

* Internet-facing applications

* Public Load Balancers

* Other public services

The Public DNS Zone can be managed by different DNS providers such as **GoDaddy, OCI DNS, AWS Route 53, Azure DNS, or Google Cloud DNS**.

**Example from our lab**

In our lab, **GoDaddy DNS** is used to manage the public DNS record:

```
Name    : tickettool

Type    : A

Value   : 161.153.80.198
```

The IP address belongs to the **OCI Public Load Balancer**.

Therefore:

```
DNS Provider     → GoDaddy

Cloud Provider   → OCI
```

The important point is that the **DNS provider and cloud provider can be different**.

If OCI DNS is used as the DNS provider, the domain's nameservers need to be delegated to OCI DNS.

### 3.2 Private DNS Zone

A **Private DNS Zone** is used for DNS records that should be resolved only inside a private network, such as an OCI VCN.

Example:

```
db.internal.vivekpatil.co.in
              ↓
           10.0.2.10
```

Here, 10.0.2.10 can be the private IP address of the Database Server.

Private DNS is mainly useful for communication between internal resources such as:

Web → Application → Database

**Why use Private DNS?**

* Avoid hardcoding private IP addresses

* Use meaningful hostnames for internal resources

* Simplify application configuration

* Keep internal DNS information private

* Make infrastructure changes easier to manage


For example, instead of configuring:

```
10.0.2.10
```

the application can use:

```
db.internal.vivekpatil.co.in
```

## 4. Public DNS vs Private DNS


Feature | Public DNS | Private   DNS
-- | -- | --
Visibility | Internet | Private   network
Resolution | Public DNS   queries | Internal DNS   queries
Typical Use | Websites,   Public APIs | Web/App/DB   communication
Example | tickettool.example.com | db.internal.example.com
IP Address | Public IP | Private IP
Internet   Resolution | Yes | No
Main Purpose | Public   application access | Internal   resource resolution


**Easy to Remember**

**Public DNS** = Internet-facing DNS resolution

**Private DNS** = Internal/private DNS resolution

## 5. DNS Records

DNS records define how a hostname should be resolved.

**Common DNS records include:**

Record | Purpose
-- | --
**A** | Maps hostname   to IPv4 address
**AAAA** | Maps hostname   to IPv6 address
**CNAME** | Creates an   alias to another hostname
**MX** | Defines mail   servers
**TXT** | Stores   text-based information
**NS** | Defines   authoritative nameservers
**PTR** | Used for   reverse DNS lookup


## 6. A Record

An **A (Address) Record** maps a hostname to an IPv4 address.

Example:

```
tickettool.vivekpatil.co.in
              ↓
        161.153.80.198
```

In our lab:

```
Name    : tickettool

Type    : A

Value   : 161.153.80.198
```

The IP address belongs to the **OCI Public Load Balancer**.

**Request Flow**

```
User
 ↓
tickettool.vivekpatil.co.in
 ↓
A Record
 ↓
161.153.80.198
 ↓
OCI Public Load Balancer
 ↓
Private Web/App Tier
```

## 7. CNAME Record

**CNAME (Canonical Name)** creates an alias from one hostname to another hostname.

Example:

```
ticketingtool.example.com
              ↓
           CNAME
              ↓
tickettool.vivekpatil.co.in
              ↓
           A Record
              ↓
        161.153.80.198
```

A CNAME points to a **hostname**, not directly to an IP address.



## 8. OCI DNS

**OCI DNS** is Oracle Cloud Infrastructure's managed DNS service.

It can be used to manage DNS requirements within OCI, including:

* Public DNS Zones

* Private DNS Zones

* DNS Records

* Private Views

* DNS Resolvers

* Traffic Management Steering Policies

* HTTP Redirects

* TSIG Keys

OCI DNS can therefore support both **public DNS management** and **private/internal DNS resolution**.

**For example:**

```
OCI DNS
   │
   ├── Public DNS
   │
   └── Private DNS
```

**Important:** OCI DNS is the DNS service provided by OCI. Public DNS and Private DNS describe **where/how the DNS records are resolved**, not 
separate cloud providers.



## 9. OCI Private DNS and Private View

OCI **Private DNS** is used for **internal DNS resolution** within a VCN.

A **Private DNS** Zone stores DNS records for internal resources such as application and database servers.

A **Private View** is a collection of **Private DNS Zones** used by the OCI DNS Resolver.

**Example:**

```
internal.example.com

dev.example.com
```

Private Views help organize and manage multiple private DNS namespaces.

**Private Zone**

<img width="1836" height="837" alt="image" src="https://github.com/user-attachments/assets/4e53a8cf-5c87-4bb9-bd64-78ae3c972ab6" />

**Private View**

<img width="1836" height="1090" alt="image" src="https://github.com/user-attachments/assets/f316d71f-66c7-479e-bb5d-446e467c6499" />


## 10. OCI Private DNS Resolver

An **OCI Private DNS Resolver** handles DNS requests from resources inside an OCI VCN.

It helps private resources resolve internal hostnames and can also **forward DNS queries to external DNS servers** when required.


<img width="1527" height="1155" alt="image" src="https://github.com/user-attachments/assets/37798119-b014-40b2-9ecc-dfbef0ff0132" />


### Internal DNS Resolution

**Internal DNS Resolution** is used when a resource inside the VCN needs to resolve a **private/internal hostname**.

For example:

```
Application Server
       ↓
DNS Query
       ↓
db.internal.vivekpatil.co.in
       ↓
OCI Private DNS Resolver
       ↓
Private DNS Zone
       ↓
10.0.2.10
       ↓
Database Server
```

Here, the Application Server uses the hostname instead of directly using the Database Server's private IP address.

**For example:**

```
Application → db.internal.vivekpatil.co.in
```


The DNS resolver returns:

```
db.internal.vivekpatil.co.in → 10.0.2.10
```

**Easy to Remember:**

**Internal DNS Resolution** = Resolving private/internal hostnames

### External DNS Resolution

**External DNS Resolution** is used when a resource inside the VCN needs to resolve a **public/external hostname**.

**For example:**

```
Application Server
       ↓
DNS Query
       ↓
api.example.com
       ↓
OCI DNS Resolver
       ↓
External DNS Server
       ↓
Public IP Address
```

If the requested DNS name is not available in the private DNS environment, the DNS query can be **forwarded to an external DNS server**.

**For example:**

```
Application → www.example.com
                    ↓
             External DNS
                    ↓
               Public IP
```

**Easy to Remember:**

**External DNS Resolution** = Resolving public/external hostnames

### Internal vs External Resolution

The same **OCI DNS Resolver** can be involved in both situations:

 ```
                   OCI DNS Resolver
                           │
              ┌────────────┴────────────┐
              ↓                         ↓
       Internal Resolution       External Resolution
              ↓                         ↓
      Private DNS Zone          External DNS Server
              ↓                         ↓
        Private IP                Public IP
```

So, **Internal and External DNS Resolution are not the same as Public and Private DNS Zones**.

* **Public/Private Zone** → defines where DNS records are managed and who can resolve them. 

* **Internal/External Resolution** → describes where the DNS query is resolved and where the resolver gets the answer from. 


**Easy Final Concept**

**Private DNS Zone** = Stores private DNS records

**OCI Private DNS Resolver** = Handles DNS queries

**Internal Resolution** = Resolves private hostnames

**External Resolution** = Resolves external/public hostnames


## 11. DNS Resolution in a 3-Tier Application

Consider the following internal communication:

```
Web/Application Server
          │
          │ DNS Query
          │ db.internal.example.com
          ▼
   OCI DNS Resolver
          │
          ▼
   Private DNS Zone
          │
          ▼
       10.0.2.10
          │
          ▼
    Database Server
```

The Web/Application server does not need to use the database's IP address directly.

It can use:

```
db.internal.example.com
```

This makes the application configuration easier to maintain.

If the database's private IP changes, only the DNS record needs to be updated.

## 12. DNS in a 3-Tier Architecture


A typical DNS flow for our 3-tier application is:

```
                         Internet
                            │
                            ▼
             tickettool.vivekpatil.co.in
                            │
                            ▼
                       Public DNS
                        A Record
                            │
                            ▼
                  OCI Public Load Balancer
                            │
                            ▼
                   Private Web/App Tier
                            │
                            ▼
                    OCI DNS Resolver
                            │
                            ▼
                    Private DNS Zone
                            │
                            ▼
                 db.internal.example.com
                            │
                            ▼
                     Private DB Tier
```

**External Traffic**

```
Internet
   ↓
Public DNS
   ↓
Public Load Balancer
   ↓
Private Web/App Tier
```

**Internal DNS Resolution**

```
Web/App Tier
   ↓
OCI DNS Resolver
   ↓
Private DNS Zone
   ↓
Database Server
```

**The important security principle is:**

Only the required application endpoint is exposed publicly. The Web/Application and Database tiers can remain private.


## 13. Traffic Management Steering Policies

OCI DNS **Traffic Management Steering Policies** allow DNS responses to be controlled based on predefined rules.

**They can be used for:**

* Load balancing

* Failover

* Geographic traffic distribution

* Disaster recovery

* Routing traffic between multiple endpoints


**Example:**

```
     app.example.com
                     │
                     ▼
             Steering Policy
                /         \
               /           \
          Region 1       Region 2
          Endpoint       Endpoint
```

If one endpoint becomes unavailable, DNS-based traffic steering can direct users to another endpoint according to the configured policy.

## 14. HTTP Redirects

HTTP redirects allow requests for one URL or hostname to be redirected to another destination.

**Example:**

```
http://example.com
        ↓
https://example.com
```

**Another example:**

```
old.example.com
        ↓
new.example.com
```

**HTTP redirects are useful for:**

* Redirecting HTTP to HTTPS

* Domain migration

* Application migration

* Redirecting old URLs to new URLs



## 15. TSIG Keys


**TSIG (Transaction Signature)** provides authentication for DNS transactions using a shared secret key.

It can be used to secure DNS communication and is commonly associated with scenarios such as **secure DNS zone transfers**.

The main purpose is to ensure that DNS transactions are coming from an authorized source.



## 16. Complete DNS Flow
The complete concept can be remembered as:

```
                         INTERNET
                            │
                            ▼
             tickettool.vivekpatil.co.in
                            │
                            ▼
                       PUBLIC DNS
                        A RECORD
                            │
                            ▼
                  OCI PUBLIC LOAD BALANCER
                            │
                            ▼
                   PRIVATE WEB / APP TIER
                            │
                            │ DNS Query
                            ▼
                   OCI DNS RESOLVER
                            │
                            ▼
                   PRIVATE DNS ZONE
                            │
                            ▼
                db.internal.example.com
                            │
                            ▼
                      PRIVATE DB TIER
```
## 17. Key Interview Points

**What is DNS?**

DNS translates human-readable domain names into IP addresses.

**What is a Public DNS Zone?**

A Public DNS Zone contains DNS records that are resolvable over the Internet.

**What is a Private DNS Zone?**

A Private DNS Zone contains DNS records intended for internal/private DNS resolution.

**What is an A Record?**

An A Record maps a hostname to an IPv4 address.

**What is a CNAME?**

A CNAME creates an alias from one hostname to another hostname.

**Can the DNS Provider and Cloud Provider be different?**

Yes.

For example:

DNS Provider     → GoDaddy

Cloud Provider   → OCI

**Why use Private DNS?**

Private DNS allows internal resources to communicate using hostnames instead of hardcoded private IP addresses.

**What is OCI DNS?**

OCI DNS is Oracle's managed DNS service used to manage public and private DNS requirements.

**What is a Private View?**

A Private View is a collection of private DNS zones associated with a VCN's DNS resolver.

**What is OCI DNS Resolver?**

It handles DNS queries within a VCN and can resolve private DNS zones and forward DNS queries when required.

**What is Internal DNS Resolution?**

Internal DNS Resolution is used to resolve **private/internal hostnames** within a private network such as an OCI VCN.

**For example:**

db.internal.vivekpatil.co.in → 10.0.2.10

**What is External DNS Resolution?**

External DNS Resolution is used when a resource inside a private network needs to resolve an **external/public hostname**. The DNS query can be 
forwarded to an external DNS server.

**For example:**

www.example.com → Public IP

**What is the difference between Internal and External DNS Resolution?**

**Internal DNS Resolution** resolves private/internal hostnames using private DNS information, while **External DNS Resolution** resolves 
public/external hostnames through external DNS servers.



**What is DNS Traffic Management?**

It controls DNS responses to support use cases such as load balancing, failover, geographic routing, and disaster recovery.



## Interview Summary

DNS converts domain names into IP addresses.  Public DNS is used for the Internet-facing application endpoint, typically pointing to a public Load Balancer, while Private DNS is used for internal communication between private Web, Application, and Database tiers. OCI DNS provides managed DNS capabilities such as Public and Private Zones, Private Views, DNS Resolvers, Traffic Steering, HTTP Redirects, and TSIG-based DNS authentication.


# Lab 

## Step 1: Verify the OCI Load Balancer

1.	Log in to the **OCI Console**. 

2.	Navigate to: **Navigation Menu → Networking → Load Balancers → Load Balancers** 

3.	Open your existing **Public Load Balancer**. 

4.	**Verify:**

* State: Active 

* Visibility: Public 

* Public IP Address: 161.153.80.198 

* Backend Set is configured 

* Backend server is Healthy 


<img width="1841" height="1833" alt="verify load balancer" src="https://github.com/user-attachments/assets/aaf3266d-c048-417b-9def-7b9ebc78a112" />


## Step 2: Verify the Website Using the Load Balancer IP

Open a browser and access:

```
http://161.153.80.198/
```

Verify that the **website is accessible**.

If the website loads successfully, the **Load Balancer → Private Web Instance** path is working.


<img width="959" height="467" alt="Verify the Website Using the Load Balancer IP" src="https://github.com/user-attachments/assets/20ba3c2b-5d1f-4aa5-a1a3-460d6e95c617" />


## Step 3: Open GoDaddy DNS Management

1.	Log in to **GoDaddy**. 

2.	Open your **domain**. 

3.	Navigate to: **Domain → DNS → DNS Records** 

4.	Click **Add New Record**. 

**Enter the following:**

Field | Value
-- | --
Type | A
Name | tickettool
Value | 161.153.80.198
TTL | 30 minutes


Click **Save**.


<img width="1920" height="1808" alt="Open GoDaddy DNS Management" src="https://github.com/user-attachments/assets/e7de7147-6620-4320-a7b2-7c07e82e7081" />




## Step 4: Verify the DNS Record

After saving, verify that the record appears in **GoDaddy DNS**:


Type | Name | Value
-- | -- | --
A | tickettool | 161.153.80.198


The complete hostname is:


```
tickettool.vivekpatil.co.in
```


<img width="686" height="224" alt="Open GoDaddy DNS Management 2" src="https://github.com/user-attachments/assets/2304200f-5ce0-44cd-946d-184d6fa85276" />


## Step 5: Test DNS Resolution

1.	Open **Command Prompt** on your local system or **SSH into the private web/application instance**. 

2.	Run: 

```
nslookup tickettool.vivekpatil.co.in
```

3.	Verify that the domain resolves to the **OCI Load Balancer public IP**: 

```
Name: tickettool.vivekpatil.co.in

Address: 161.153.80.198
```

4.	You can also verify the DNS resolution using: 

```
ping tickettool.vivekpatil.co.in
```

**Note:** Ping may fail if **ICMP traffic** is not allowed. A successful **nslookup** is sufficient to confirm **DNS resolution**.
This confirms that **tickettool.vivekpatil.co.in** is correctly resolving to the **public OCI Load Balancer**.


<img width="959" height="311" alt="Test DNS Resolution" src="https://github.com/user-attachments/assets/e4da97ee-1183-4194-a690-995fb5858da8" />



## Step 6: Test the Website Using the Domain

Open a browser and enter:

http://tickettool.vivekpatil.co.in/

The request flow should be:

```
User
↓
tickettool.vivekpatil.co.in
↓
GoDaddy DNS
↓
A Record
↓
161.153.80.198
↓
OCI Public Load Balancer
↓
Backend Set
↓
Private Web/Application Instance
↓
Website
```

If the website opens successfully, the **DNS configuration** and **application connectivity** are working correctly.


<img width="959" height="478" alt="Test the Website Using the Domain" src="https://github.com/user-attachments/assets/50dfb124-a41e-4d6a-9db0-53580a891b4d" />


## Step 7: Create a CNAME Record in GoDaddy

Enter the following values:


Field | Value
-- | --
Type | CNAME
Name | ticketingtool
Value | tickettool.vivekpatil.co.in
TTL | 30 minutes


Click **Save**.

The configuration will be:

```
ticketingtool.vivekpatil.co.in
  │
  │ CNAME
  ▼
tickettool.vivekpatil.co.in
  │
  │ A Record
  ▼
161.153.80.198
  │
  ▼
OCI Public Load Balancer
```

<img width="692" height="176" alt="Create a CNAME Record in GoDaddy" src="https://github.com/user-attachments/assets/db48cc8e-68e3-4e4a-b484-80fbc6332b05" />


## Step 8: Verify the CNAME

Run:

```
nslookup -type=CNAME ticketingtool.vivekpatil.co.in
```

Verify that:

```
ticketingtool.vivekpatil.co.in → tickettool.vivekpatil.co.in
```

You can also run:

```
nslookup ticketingtool.vivekpatil.co.in
```

The hostname should ultimately resolve to:

```
161.153.80.198
```


<img width="587" height="364" alt="verify cname" src="https://github.com/user-attachments/assets/d248f49b-78ae-430d-8ad4-ac79d45c2a59" />


## Step 9: Test in Browser

Open:

```
http://ticketingtool.vivekpatil.co.in/
```

The website should load through the same **OCI Public Load Balancer**.


<img width="959" height="470" alt="test cname in browser" src="https://github.com/user-attachments/assets/919603b5-fad5-438a-b0ec-939b6a9928a0" />
