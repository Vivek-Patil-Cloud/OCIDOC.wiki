# 3-Tier Application Architecture 

### Overview

This lab demonstrates the implementation of a **3-Tier Application Architecture **.

The application infrastructure is divided into three separate tiers:

* **Web Tier** – Provides the public entry point through an OCI Load Balancer.

* **Application Tier** – Hosts the application servers in a private subnet.

* **Database Tier** – Hosts the database server in a separate private subnet.

Each tier is isolated using dedicated **Subnets, Route Tables, and Security Lists**.

The lab also demonstrates how to configure network routing, security rules, Load Balancer backend servers, health checks, and communication 
between the Application and Database tiers.

### Main OCI Components

* Virtual Cloud Network (VCN)

* Web Subnet

* Application Subnet

* Database Subnet

* Route Tables

* Security Lists

* Internet Gateway

* NAT Gateway

* Load Balancer

* Application Servers

* Database Server



### Architecture Overview

The application environment follows a layered architecture where each tier has a specific responsibility.

```
                         INTERNET
                            |
                            ↓
                  ┌──────────────────┐
                  │  Web Tier        │
                  │ Public Load      │
                  │ Balancer         │
                  └────────┬─────────┘
                           |
                           ↓
                  ┌──────────────────┐
                  │ Application Tier│
                  │ Private Subnet   │
                  │                  │
                  │ App Server 1     │
                  │ App Server 2     │
                  └────────┬─────────┘
                           |
                           ↓
                  ┌──────────────────┐
                  │ Database Tier   │
                  │ Private Subnet   │
                  │                  │
                  │ DB Server        │
                  └──────────────────┘
```

### Architecture Flow

The architecture follows a **Web → Application → Database** layered flow.

**Web Tier**

The **Public Load Balancer** acts as the entry point for users accessing the application.

It receives incoming HTTP requests from the Internet and forwards the requests to the backend application servers.

**Application Tier**

The Application Tier contains the backend application servers.

The servers are deployed in a **private subnet** and receive traffic from the Load Balancer.

Multiple application servers can be configured as backend servers to provide traffic distribution and availability.

**Database Tier**

The Database Tier contains the database server in a **private subnet**.

The database server accepts database connections from the Application Tier and is not directly exposed to the Internet.



### Traffic Flow

```
                         INTERNET
                            |
                            | HTTP :80
                            ↓
                  ┌──────────────────┐
                  │ Public Load      │
                  │ Balancer         │
                  └────────┬─────────┘
                           |
                           | HTTP :80
                           ↓
                 ┌─────────────────────┐
                 │ Application Tier    │
                 │                     │
                 │ App Server 1        │
                 │ App Server 2        │
                 └─────────┬───────────┘
                           |
                           | TCP :1521
                           ↓
                 ┌─────────────────────┐
                 │ Database Tier      │
                 │                     │
                 │ DB Server           │
                 └─────────────────────┘

```

<img width="1536" height="1024" alt="ChatGPT Image Sep 5, 2026, 11_55_50 AM" src="https://github.com/user-attachments/assets/de557a2d-8f70-4f1c-bf89-25db549c27b6" />



# Create Subnets with Dedicated Route Tables and Security Lists

Create separate subnets for the **Application Tier, Load Balancer Tier, and Database Tier**, with a **dedicated Route Table and Security List** associated with each subnet.
```
amazon_app_pvt_subnet
 ├── amazon_rt
 └── amazon_sl

amazon_web_subnet
 ├── amazon_web_rt
 └── amazon_web_sub_sl

amazon_db_subnet
 ├── amazon_db_rt
 └── amazon_db_sub_sl
```

<img width="1833" height="1124" alt="subnets" src="https://github.com/user-attachments/assets/ad22495a-b558-449f-9017-06c57fad6cd5" />


<img width="1836" height="1152" alt="route table" src="https://github.com/user-attachments/assets/6c3a853c-b2fc-4c15-95a8-7cdcdcf32e97" />



<img width="1833" height="1140" alt="security list" src="https://github.com/user-attachments/assets/2f65865a-7562-46aa-a912-f419f066fd18" />



# Phase 1: Step-by-step guide to Host Application in Public Server


## Step 1 — Connect to the Server

Connect to the server using **SSH**.

## Step 2 — Install Apache Web Server

```
yum install httpd -y
```

## Step 3 — Start and Enable Apache

```
systemctl start httpd

systemctl enable httpd
```

**Verify:**

```
systemctl status httpd
```

The status should show:

**Active:** active (running)


<img width="959" height="474" alt="server start and enable" src="https://github.com/user-attachments/assets/b3675e2c-87b6-4be6-ba57-414ca709992f" />


## Step 4 — Create the Website

```
 cd /var/www/html
```

```
 vi index.html
```

**Add:**

<Website code>

```:wq!``` → Save and exit.

## Step 5 — Allow HTTP Port 80 in OS Firewall
**Start firewall service**

```
systemctl start firewalld
```

**Then add port 80:**

```
firewall-cmd --permanent --add-port=80/tcp
```

or

```
firewall-cmd --permanent --add-service=http
```

```
firewall-cmd --reload
```

**Verify:**

```
firewall-cmd --list-ports/services
```


http should be listed.


<img width="959" height="239" alt="firewall " src="https://github.com/user-attachments/assets/f6167558-0f73-43a7-88ef-d8b6c5cc4323" />


## Step 6 — Verify Port 80

 ```
ss -lntp | grep :80
```

Port 80 should be in the **LISTEN** state.


<img width="958" height="101" alt="ss -lntp verification" src="https://github.com/user-attachments/assets/4a7216a7-82b7-4920-bdf8-10283bb2184d" />


## Step 7 — Verify the Website Locally

```
curl http://localhost
```

Expected output:

```Website content```

This confirms that the **web server and website are working locally.**

<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/7607d3b1-db12-48e3-bc88-f02c625c0c9e" />

## Step 8: Configure Security List

Add an inbound rule to the **Security List associated with the Bastion Server's subnet:**




Source | Protocol | Destination   Port | Description
-- | -- | -- | --
0.0.0.0/0 | TCP | 80 | Allow HTTP   traffic from the Internet

<img width="1833" height="954" alt="hub sl" src="https://github.com/user-attachments/assets/ad98d9e4-fd7f-47ab-a92c-55ec556bc46a" />



## Step 9: Verify Route Table

Ensure that the Route Table associated with the Bastion Server's subnet has a default route to the Internet Gateway:




Destination | Target   Type | Target
-- | -- | --
0.0.0.0/0 | Internet   Gateway | <Internet   Gateway>


<img width="1841" height="993" alt="hub rt" src="https://github.com/user-attachments/assets/ef524228-ebff-4785-b65d-46b2f3d2a0f6" />


## Step 10: Final Website Verification

Open a web browser and enter the Bastion Server's Public IP:

```
http://<bastion-public-ip>
```

<img width="959" height="477" alt="website verification" src="https://github.com/user-attachments/assets/182c2a2c-264c-4259-aaf8-fccb38fed691" />


# Phase 2: Step-by-step guide to Host Application in Private Server

## Server Setup

### Step 1 — Connect to the Server

Connect to the server using **SSH/Bastion**.

### Step 2 — Install Apache Web Server

```
yum install httpd -y
```

### Step 3 — Start and Enable Apache

```
systemctl start httpd

systemctl enable httpd
```

**Verify:**

```
systemctl status httpd
```

The status should show:

**Active:** active (running)


<img width="953" height="485" alt="service start and enable" src="https://github.com/user-attachments/assets/a30fe825-8931-403b-a174-5a998c4510fa" />


### Step 4 — Create the Website

```
cd /var/www/html
```

```
vi index.html
```

**Add:**

<Website code>

```:wq!``` → Save and exit.

### Step 5 — Allow HTTP Port 80 in OS Firewall

**Start firewall service**

```
systemctl start firewalld
```

**Then add port 80**

```
firewall-cmd --permanent --add-port=80/tcp
```

or

```
firewall-cmd --permanent --add-service=http
```

```
firewall-cmd --reload
```

**Verify:**

```
 firewall-cmd --list-ports/services
```

http should be listed.


<img width="672" height="143" alt="image" src="https://github.com/user-attachments/assets/8eae9dd9-9287-4b6b-b49e-a8a5faff0b2e" />


### Step 6 — Verify Port 80

```
ss -lntp | grep :80
```

<img width="945" height="113" alt="ss -lntp verification" src="https://github.com/user-attachments/assets/0c14158f-78da-488c-bba2-07fa71767c96" />


Port 80 should be in the **LISTEN** state.

### Step 7 — Verify the Website Locally

```
curl http://localhost
```

Expected output:

```Website content```

This confirms that the **web server and website are working locally.**


<img width="948" height="402" alt="Verify the Website Locally" src="https://github.com/user-attachments/assets/277af3a5-4cc7-4dae-a9c9-4a2787e7af72" />


**Note:** We are currently configuring only one server. Repeat the same steps on the second server as well to ensure that both servers have the same web server, website configuration, port 80, and OS firewall settings

## Load Balancer Setup

### Step 1: Add Details

Go to: **OCI Console → Networking → Load Balancers → Create Load Balancer**

Configure the following:

**1.Load Balancer Name**:

* Enter a suitable name for the Load Balancer. 

**2.Visibility Type**:

* Select **Public**. 

**3.Assign a Public IP Address**:

* Select **Ephemeral** or **Reserved**, based on the requirement. 

* For a fixed public IP, select **Reserved**. 

**4.Choose Networking**:

* Select the appropriate **Compartment**. 

* Select the required **VCN**. 

* Select the **Web Subnet** where the Load Balancer will be deployed. 

**5.Network Security Groups**:

* Select the appropriate NSG if NSGs are being used. 


* Otherwise, leave this option unconfigured. 

**6.Bandwidth**:

* Select the required **Minimum Bandwidth**. 

* Select the required **Maximum Bandwidth** according to expected traffic. 

**7.Security**:

* Enable **Web Application Firewall (WAF)** if application-layer protection is required. 

* Otherwise, leave it disabled. 

**8.Acceleration**:

* Enable **Acceleration** if required for the application. 

Click **Next**.


<img width="2050" height="3142" alt="image" src="https://github.com/user-attachments/assets/411563eb-0bc5-492a-883e-a89626eb6c61" />


### Step 2: Choose Backends

**Load Balancing Policy**

Select the appropriate policy based on the application requirement:

**1. Weighted Round Robin** — distributes traffic according to assigned weights. 


**2. IP Hash** — directs requests from the same client to the same backend. 


**3. Least Connections** — sends traffic to the backend with the fewest active connections. 


For a standard web application, **Weighted Round Robin** can be selected.

**Select Backend Servers**

* Select the **Backend Compartment**. 



* Select the required backend instances. 

* Add the required backend servers to the backend set. 

* Verify that the selected backend servers are added successfully.

**Specify Health Check Policy**

Configure the health check for the backend servers:

* **Protocol:** Select TCP 

* **Port:** 80 

* **Interval:** Configure the required interval. 

* **Timeout:** Configure the required timeout. 

* **Number of Retries:** Configure the required retry count.



**Backend Set**

* Enter a suitable **Backend Set Name**.

**Max Connections**

* Enable and configure this option if the application requires a maximum connection limit. Otherwise, leave it disabled.

**Security List**

Select the appropriate option:

* **Manually configure security list rules**, 

or 

* **Automatically add security list rules** 

For controlled environments, manually configuring the required rules provides better control.

**Session Persistence**

Select the appropriate option:

* **Disable session persistence** when requests can be handled by any backend. 

* Enable cookie-based persistence when the application requires client sessions to remain on the same backend. 

Click **Next**.


<img width="2050" height="3007" alt="image" src="https://github.com/user-attachments/assets/30d58f02-6e56-46c2-a42c-307fe683be50" />

<img width="768" height="373" alt="load balancer 2 1" src="https://github.com/user-attachments/assets/367fdf85-3355-406a-bce2-d3b82ec621f3" />


### Step 3: Configure Listener

Configure the listener:

**1.Listener Name**

* Enter a suitable listener name. 

**2.Traffic Type** 

* Select **HTTP**. 

**3.Port** 

* Enter **80**. 

**SSL/TLS**

If HTTPS is required:

* Select **HTTPS** as the traffic type. 

* Configure the required SSL certificate and TLS settings. 

If HTTP is being used:

* Keep SSL/TLS configuration disabled. 

Click **Next**.

<img width="2050" height="1603" alt="image" src="https://github.com/user-attachments/assets/8ad13911-eb0d-47ca-b939-2c05230b576b" />


### Step 4: Manage Logging

**Error Logs**

* Enable **Error Logging**. 

* Select an existing **Log Group** or create a new Log Group. 

* Enter a suitable **Log Name**. 

•Configure the required log retention period. 

**Access Logs**

* Enable **Access Logging**. 

* Select an existing **Log Group** or create a new Log Group. 

* Enter a suitable **Log Name**. 

* Configure the required log retention period. 

**Request ID**

* Enable **Request ID**. 

* Configure the request ID header name if required. 

Click **Next**.

<img width="2050" height="2081" alt="image" src="https://github.com/user-attachments/assets/99bd78e4-042b-400c-9a10-df30313a636a" />


### Step 5: Review and Create

Review the Load Balancer configuration, including:

* Load Balancer details 

* Web Subnet 

* Backend Set and Backend Servers 

* Health Check 

* Listener 

* Logging configuration 

If all configurations are correct, click **Submit / Create Load Balancer.**


<img width="1920" height="4796" alt="Load-balancer-Oracle-review and create" src="https://github.com/user-attachments/assets/3267fd63-ce20-4506-848a-db46573ed122" />


### Step 6: Verify Load Balancer

**After the Load Balancer is created:**

1.Verify the Load Balancer status is **Active**. 

2.Verify the assigned **IP address**. 

3.Open **Backend Sets**. 

4.Verify all required backend servers are listed. 

5.Verify the backend port. 

6.Check the **health status** of each backend. 


7.Open **Listeners** and verify the listener status. 

8.Verify the listener is listening on the expected port. 

<img width="1833" height="1913" alt="Load-balancer-verification" src="https://github.com/user-attachments/assets/c9656010-6a17-4d5c-a084-2e7d819f31b8" />


**Note:** The Load Balancer is currently showing a Critical backend health status. Therefore, the required network configuration, including Security Lists and Route Tables, must be completed to allow traffic between the Load Balancer and the backend servers.

## OCI Network Configuration

After creating the Load Balancer, configure the **Security Lists and Route Tables** associated with the Web, App, and DB subnets.


### Step 1: Configure Web Subnet

**Subnet:** Web Subnet (10.0.1.128/27)

**Purpose:** Hosts the public Load Balancer.

**1.1 Configure Web Security List — Ingress**

Add the following rule:



Source CIDR | Protocol | Destination Port | Description
-- | -- | -- | --
0.0.0.0/0 | TCP | 80 | Allow HTTP traffic from the Internet to the Load   Balancer

**1.2 Configure Web Security List — Egress**

Destination CIDR | Protocol | Destination Port | Description
-- | -- | -- | --
0.0.0.0/0 | All | All | Allow outbound traffic from the Load Balancer

**1.3 Configure Web Route Table**

Add:

Destination CIDR | Target Type | Target | Description
-- | -- | -- | --
0.0.0.0/0 | Internet Gateway | Internet Gateway | Allow Internet connectivity for the public Load   Balancer

<img width="1838" height="1593" alt="web subnet sl" src="https://github.com/user-attachments/assets/47009394-90a2-48ce-918a-9c4999c0f3f4" />

<img width="1835" height="911" alt="web subnet rt rule" src="https://github.com/user-attachments/assets/664ecf7d-fcdd-4c62-b122-65555eabccf0" />


### Step 2: Configure App Subnet

**Subnet:** App Subnet (10.0.1.0/25)

**Purpose:** Hosts the backend application/web servers.

**2.1 Configure App Security List — Ingress**

Add:


Source CIDR | Protocol | Destination Port | Description
-- | -- | -- | --
10.0.1.128/27 | TCP | 80 | Allow HTTP traffic from the Web Subnet/Load   Balancer to the backend servers


**If SSH administration is required, also add:**



Source CIDR | Protocol | Destination Port | Description
-- | -- | -- | --
YOUR_PUBLIC_IP/32 | TCP | 22 | Allow SSH access for server administration

**2.2 Configure App Security List — Egress**

Add:

Destination CIDR | Protocol | Destination Port | Description
-- | -- | -- | --
10.0.1.160/27 | TCP | 1521 | Allow the application servers to connect to the   database servers
0.0.0.0/0 | All | All | Allow outbound Internet traffic through the NAT   Gateway

**2.3 Configure App Route Table**

If the application servers require outbound Internet access, add:


Destination CIDR | Target Type | Target | Description
-- | -- | -- | --
0.0.0.0/0 | NAT Gateway | NAT Gateway | Allow private application servers to access the   Internet for updates and package downloads


<img width="1838" height="1868" alt="amazon sl" src="https://github.com/user-attachments/assets/9636bb9d-2baa-4d52-92fd-92edaa7ad5ae" />


### Step 3: Configure DB Subnet

**Subnet:** DB Subnet (10.0.1.160/27)

**Purpose:** Hosts the database server.

**3.1 Configure DB Security List — Ingress**

Add:

Source CIDR | Protocol | Destination Port | Description
-- | -- | -- | --
10.0.1.0/25 | TCP | 1521 | Allow database connections only from the App   Subnet

**3.2 Configure DB Security List — Egress**



Destination CIDR | Protocol | Destination Port | Description
-- | -- | -- | --
0.0.0.0/0 | All | All | Allow outbound traffic from the database server


**3.3 Configure DB Route Table**

Do **not** add an Internet Gateway or NAT Gateway default route if the database does not require Internet access.

The VCN's local route will allow communication between the App and DB subnets.


<img width="1835" height="1583" alt="db subnet sl" src="https://github.com/user-attachments/assets/365620ce-905a-4f71-8df5-6053e0c8e4ef" />


## Verify Load Balancer Connectivity

After completing the Load Balancer and network configuration, verify that the application is accessible through the Load Balancer.

1.Open the **Load Balancer** in the OCI Console. 

2.Copy the **Public IP Address** assigned to the Load Balancer. 

3.Open a web browser and enter the Load Balancer Public IP using HTTP: 

```
http://<Load-Balancer-Public-IP>
```

4.Verify that the application website is displayed successfully. 

5.Refresh the page multiple times to verify that traffic is being distributed across the configured backend servers. 

6.Confirm that the backend servers are showing **Healthy** status in the Load Balancer backend set. 

**Expected Result:**

The application website should be accessible through the Load Balancer Public IP, confirming that the Load Balancer, networking, listener, and backend connectivity are working correctly.



<img width="1841" height="1916" alt="Load-balancer-healthy verification" src="https://github.com/user-attachments/assets/44952758-ad2c-4a77-aa6a-ac0952d8e138" />

<img width="954" height="476" alt="website verification" src="https://github.com/user-attachments/assets/c58dd5c0-a91b-40c9-85ee-de18d731c574" />

