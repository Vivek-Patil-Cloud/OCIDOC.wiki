# Stateful vs Stateless Security List — Theory

## 1. What is a Stateful Security Rule?

A **Stateful rule** keeps track of the **connection state**.

If an incoming connection is allowed by a stateful rule, the **return traffic for that established connection is automatically allowed**.


**In OCI Security Lists:**

```
Stateless = No → Stateful Rule
```

**SSH Example**

Suppose we create:


Source   CIDR | 0.0.0.0/0
-- | --
Protocol | TCP
Destination   Port | 22
Stateless | No

When we connect:

```
Laptop
   |
   | SSH Request → TCP/22
   ↓
Security List
   |
   | ALLOW
   ↓
OCI Linux Instance
   |
   | Return Traffic
   ↓
Laptop
```

We don't need to create a separate rule specifically for the **return traffic** because the rule is stateful.

**Key Point**

**Stateful** = Connection tracking + Return traffic is automatically allowed.


## 2. What is a Stateless Security Rule?

A **Stateless rule does not track the state of the connection**.

Therefore, traffic in each direction must be **explicitly permitted using appropriate rules**.

**In OCI Security Lists:**

```
Stateless = Yes → Stateless Rule
```

**SSH Example**

Suppose we create:


Source   CIDR | 0.0.0.0/0
-- | --
Protocol | TCP
Destination   Port | 22
Stateless | Yes


The SSH request is:

```
Laptop
   |
   | SSH Request → TCP/22
   ↓
OCI Linux Instance
```

The request may be allowed by the **Ingress rule**.

However, the response travels back using the SSH server's **source port 22** and the client's **ephemeral destination port**.

```
OCI Linux Instance
   |
   | TCP Response
   | Source Port: 22
   | Destination Port: Ephemeral
   ↓
Laptop
```

Therefore, the appropriate **return-traffic rule** must also be configured.

**Key Point**

**Stateless** = No connection tracking + Traffic in each direction must be explicitly allowed.

## 3. Stateful vs Stateless

Feature | Stateful | Stateless
-- | -- | --
Connection   Tracking | Yes | No
Return   Traffic | Automatically   allowed | Must be   explicitly allowed
Rules   Required | Usually   simpler | Usually more   rules required
Configuration | Easier | More complex
Traffic   Control | Connection-aware | Direction-specific


## 4. SSH Example

Assume our Linux server has:



Private IP | 10.0.1.10
-- | --
SSH   Port | 22


### Stateful

**Rule:**

Ingress


Source   CIDR | 0.0.0.0/0
-- | --
Protocol | TCP
Destination   Port | 22
Stateless | No


**Traffic:**

```
Client
   |
   | TCP
   | Destination Port: 22
   ↓
Server
   |
   | Return Traffic
   ↓
Client

     ↳ Automatically permitted
```

### Stateless

**Rule:**

Ingress


Source   CIDR | 0.0.0.0/0
-- | --
Protocol | TCP
Destination   Port | 22
Stateless | Yes


**Traffic:**

```
Client
   |
   | TCP
   | Destination Port: 22
   ↓
Server
   |
   | Return Traffic
   | Source Port: 22
   | Destination Port: Ephemeral
   ↓
Client

     ↳ Appropriate return rule required
```

Therefore, Stateless rules require **explicit rules for the required traffic in both directions**.

## 5. Why is Stateful commonly used?

Stateful rules are simpler because we don't have to manually manage return traffic for every established connection.

For example, when an administrator connects to a Linux server using:

```
ssh opc@<public-ip>
```

the SSH connection has traffic flowing in both directions.

With a **Stateful SSH rule**, OCI tracks the connection and automatically permits the corresponding return traffic.


## 6. Why use Stateless Rules?

Stateless rules can be useful when you want **explicit control over traffic in each direction**.

They allow administrators to define inbound and outbound traffic independently using separate rules.

This provides more granular control over network traffic.


## 7. Important Interview Point

**Question:** What is the main difference between Stateful and Stateless Security Rules?

**Answer:**

A **Stateful security rule** tracks the connection state and automatically allows return traffic for an established connection. A **Stateless 
security rule** does not track connection state, so the required traffic in each direction must be explicitly permitted using appropriate rules.

## 8. One-line Revision

**Stateful  →** Connection tracking → Return traffic automatically allowed



**Stateless →** No connection tracking → Both directions explicitly allowed


# Lab — Stateful vs Stateless Security List Using SSH

## Lab Objective

In this lab, we will use the existing **Bastion Server** and **Target Server** to understand the difference between **Stateful and Stateless 
Security List rules** using SSH traffic.

**Architecture**

```
Bastion Server
10.0.0.x
     |
     | SSH / TCP 22
     ↓
Target Server
10.0.1.x
```

## Part 1 — Stateful SSH

### Step 1: Check the Target Server Security List

Go to: **OCI Console → Networking → VCN → amazon_sl → Security Rules → Ingress Rules**

Find the SSH rule:


Parameter | Value
-- | --
Source   CIDR | 10.0.0.0/25
Protocol | TCP
Source   Port | All
Destination   Port | 22
Stateless | No


**Stateless** = **No** means the rule is **Stateful**.


<img width="1839" height="1155" alt="amazon sl verify" src="https://github.com/user-attachments/assets/caeb9272-645d-41d8-8689-67f403d1a7f9" />


### Step 2: Check the Bastion Security List

Go to: **hub_publicsub_sl → Security Rules → Egress Rules**

Find the SSH rule:

Parameter | Value
-- | --
Destination   CIDR | 10.0.1.0/25
Protocol | TCP
Source   Port | All
Destination   Port | 22
Stateless | No


<img width="768" height="382" alt="bastion egress rule" src="https://github.com/user-attachments/assets/4bcabbd2-c2a6-49fc-9577-07751be914a1" />


This rule is also Stateful.


### Step 3: Test SSH

From the Bastion Server, run:

```
ssh opc@<TARGET_PRIVATE_IP>
```

**Expected Result:**

SSH Login Successful

This confirms that the **Stateful SSH connectivity** is working.

After verification, exit from the Target Server:

```
exit
```


<img width="572" height="219" alt="ssh server verify" src="https://github.com/user-attachments/assets/959fc2d6-9419-4d57-94a1-05af828b3504" />


## Part 2 — Stateless SSH

Now we will change the two relevant SSH rules from **Stateful to Stateless**.

### Step 4: Change Target Server SSH Rule

Go to: **amazon_sl → Ingress Rules → TCP/22 Rule → Edit**

Change from:

```Stateless: No```

to:

```Stateless: Yes```

Keep all other values unchanged.

Click **Save Changes.**

<img width="755" height="380" alt="pvt sub sl ingress" src="https://github.com/user-attachments/assets/dc0166b0-a4cb-4814-80c3-46abecf57769" />

### Step 5: Change Bastion SSH Rule

Go to: **hub_publicsub_sl → Egress Rules → TCP/22 Rule → Edit**

Change from:

```Stateless: No```

to:

```Stateless: Yes```


Keep all other values unchanged.

Click **Save Changes.**

<img width="768" height="382" alt="bastion egress rule" src="https://github.com/user-attachments/assets/06af248b-50e6-4b6b-8136-9d6ae7cd9ed6" />


## Part 3 — Test Stateless SSH

### Step 6: Test SSH with Stateless Rules

After changing both SSH rules to **Stateless**, initiate a **new SSH connection** from the Bastion Server to the Target Server.

From the Bastion Server:

```
ssh opc@<TARGET_PRIVATE_IP>
```

**Expected Result**

In an **isolated Stateless configuration**, if the return traffic is not allowed, the SSH connection will fail.


**We see:**

```Connection timed out```


<img width="576" height="115" alt="ssh not working verify " src="https://github.com/user-attachments/assets/3739ab76-b63d-48f3-aacd-45df90e8b042" />


**Why does it fail?**

The initial SSH request is:

```
Bastion → Target

TCP Destination Port: 22
```

The Target Server receives the request on **port 22**.

However, the response does **not** come back to port 22 on the Bastion.

The SSH client normally uses an **ephemeral port** on the Bastion.

So the return traffic looks like:

```
Target → Bastion

Source Port      : 22

Destination Port : Ephemeral Port
```

A Stateless rule does not automatically understand that this response belongs to the SSH connection.

Therefore, the return traffic must be explicitly allowed.

## Part 4 — Configure Return Traffic

### Step 7: Add Return Traffic Rule on the Target Server

Go to: **amazon_sl → Security Rules → Egress Rules → Add Egress Rules**

Configure:


Parameter | Value
-- | --
Destination   CIDR | 10.0.0.0/25
Protocol | TCP
Source   Port Range | 22
Destination   Port Range | 1024-65535
Stateless | Yes


Click **Add Egress Rules**.


<img width="1920" height="1144" alt="Add Return Traffic Rule on the Target Server" src="https://github.com/user-attachments/assets/75ab02a7-9709-4cd6-88ed-a188dd3cd3f5" />


### Step 8: Add Corresponding Return Rule on the Bastion Side

Go to: **hub_publicsub_sl → Security Rules → Ingress Rules → Add Ingress Rules**

Configure:


Parameter | Value
-- | --
Source   CIDR | 10.0.1.0/25
Protocol | TCP
Source   Port Range | 22
Destination   Port Range | 1024-65535
Stateless | Yes

Click **Add Ingress Rules**.


<img width="1920" height="993" alt="Add Corresponding Return Rule on the Bastion Side" src="https://github.com/user-attachments/assets/902ab09d-7cf9-484e-baf0-1e13be63b5e7" />


### Why are we using Port 22 and 1024–65535?

The Target Server runs the **SSH service on TCP Port 22**.

When the Bastion Server initiates an SSH connection, its SSH client uses a temporary **ephemeral source port**.

Therefore, the traffic is:

**SSH Request:**

```
Bastion → Target

Source Port: Ephemeral

Destination Port: 22
```
**SSH Response:**

```
Target → Bastion

Source Port: 22

Destination Port: Ephemeral
```


We allow the client ephemeral port range. The client uses an ephemeral source port, commonly within the 1024–65535 range. The exact ephemeral port range depends on the operating system and its configuration.:

**1024–65535**

Therefore:

```
Target Server
Source Port: 22
      |
      | TCP Return Traffic
      ↓
Bastion Server


Destination Port: 1024–65535
```

**Easy way to remember**

**Port 22** = SSH Server Port

**1024–65535** = Client Ephemeral Port Range

**Why did we allow 1024–65535?**

**Answer**:

Because the SSH client uses a temporary ephemeral source port, while the SSH server listens on port 22. For the lab, we allowed 1024–65535 to cover the client ephemeral port range. In production, I would verify the actual ephemeral port range configured on the client OS and allow only the required range.


## Part 5 — Test Stateless SSH Again

### Step 9: Initiate a New SSH Connection

From the Bastion Server:

```
ssh opc@<TARGET_PRIVATE_IP>
```

**Expected Result**

SSH Login Successful

Now the SSH connection works because the traffic in **both directions** has been explicitly permitted.


<img width="603" height="257" alt="Initiate a New SSH Connection" src="https://github.com/user-attachments/assets/1cfb240c-87bc-42d0-9385-9e724b124b4f" />
