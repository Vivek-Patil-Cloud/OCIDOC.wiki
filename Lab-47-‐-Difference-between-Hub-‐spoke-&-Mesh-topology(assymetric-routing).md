# Hub-Spoke vs Mesh Topology

## 1. Introduction

In Oracle Cloud Infrastructure (OCI), organizations often connect multiple Virtual Cloud Networks (VCNs) to enable communication between applications, databases, and on-premises environments. Two of the most commonly used network architectures are **Hub-Spoke Topology** and **Mesh Topology.**

The primary difference between these architectures lies in how traffic flows between networks, how routing is managed, and how security inspection is performed.

Another important networking concept associated with these topologies is **Symmetric Routing** and Asymmetric Routing, especially when **Stateful Firewalls** are used.

<img width="1000" height="800" alt="ChatGPT Image Jul 14, 2026, 06_43_46 PM" src="https://github.com/user-attachments/assets/f6649b16-6cff-472e-a5f7-286b4bae9d40" />


## 2. Hub-Spoke Topology (Symmetric Routing)

A **Hub-Spoke Topology** is a centralized network architecture where all communication between Spoke VCNs passes through a central **Hub VCN.**

Instead of connecting directly to one another, each Spoke connects only to the Hub. The Hub acts as a **transit network** and hosts shared network services.

**Shared Services in the Hub**

•	Firewall / Security Appliance 

•	DRG (Dynamic Routing Gateway) 

•	NAT Gateway 

•	Bastion Host 

•	DNS 

•	Other Shared Services 

**Workloads in the Spokes**

•	Application Servers 

•	Database Servers 

•	Business Applications 


```
                    Traffic Flow

Assume Spoke VCN-1 wants to communicate with Spoke VCN-2.

┌──────────────┐
│ Spoke VCN-1  │
│ (Step 1)     │
│ Request      │
│ Originates   │
└──────┬───────┘
       │
       ▼
┌────────────────────────┐
│ Hub VCN                │
│ (Step 2)               │
│ Traffic Reaches Hub    │
└──────┬─────────────────┘
       │
       ▼
┌───────────────────────────────┐
│ Stateful Firewall             │
│ (Step 3)                      │
│ Inspects the Traffic          │
└──────┬────────────────────────┘
       │
       ▼
┌──────────────┐
│ Spoke VCN-2  │
│ (Step 4)     │
│ Destination  │
└──────┬───────┘
       │
       ▼
┌─────────────────────────────────────────────┐
│ Step 5                                      │
│ Response Returns Through the                │
│ Same Hub and Firewall                       │
│ ✔ Symmetric Routing                         │
└─────────────────────────────────────────────┘
```

Since both the request and response follow the **same network path**, this is known as **Symmetric Routing.**

**Why is it Called Symmetric Routing?**

```
Request

Client
   │
   ▼
Hub Firewall
   │
   ▼
Server

Response

Server
   │
   ▼
Hub Firewall
   │
   ▼
Client
```

Both the request and response pass through the **same firewall**, allowing the firewall to maintain complete session information.

**Advantages**

•	Centralized security 

•	Simplified routing 

•	Easier monitoring 

•	Centralized policy enforcement 

•	Shared network services 

•	Easy to scale 

•	Easier troubleshooting 

**Disadvantages**

•	Every packet passes through the Hub. 

•	Introduces one additional network hop. 

•	Slightly higher latency. 

•	The Hub becomes a critical component and should be highly available. 

## 3. Mesh Topology (Asymmetric Routing Example)

A **Mesh Topology** is a distributed architecture where every VCN communicates directly with other VCNs.

Unlike Hub-Spoke, there is** no central Hub.** Each VCN establishes direct connectivity, reducing latency but increasing routing complexity.

**Traffic Flow**

Assume **VCN-A** wants to communicate with **VCN-C.**

**Step 1**

The request travels from

```
VCN-A
   │
   ▼
VCN-C
```

through one firewall.

**Step 2**

VCN-C sends the response.

Instead of returning through the same firewall, it chooses another available path.

```
VCN-C
   │
   ▼
Firewall-C
   │
   ▼
VCN-A
```

**Step 3**

Firewall-C has never seen the original request.

It has no session information.

Result:

```
Session Not Found
        │
        ▼
Packet Dropped
```

This is exactly what is illustrated in the architecture diagram using the **red dashed arrows** and **red ❌.**

## 4. What is Asymmetric Routing?

**Asymmetric Routing** occurs when the **forward (request) path** and the **return (response) path** between two endpoints follow **different 
network paths.**

**Example**

```
              Asymmetric Routing

                Forward Path

┌─────────────┐
│ Client      │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Firewall-A  │
│ Session     │
│ Created     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Server      │
└─────────────┘


                Return Path

┌─────────────┐
│ Server      │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Firewall-B  │
│ Session     │
│ Not Found   │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Client      │
└─────────────┘

           Result

❌ Different Firewall
❌ Session Not Found
❌ Packet Dropped
```

Since different firewalls inspect each direction of traffic, the return firewall has no knowledge of the original session.

## 5. Why Does the Firewall Drop the Packet?

Most enterprise firewalls are **Stateful Firewalls.**

A Stateful Firewall maintains a **Session Table** containing information such as:

•	Client IP 

•	Server IP 

•	Source Port 

•	Destination Port 

•	TCP Session State 

When the response packet arrives, the firewall checks its session table.

If the packet returns through another firewall, no matching session exists.

Therefore,

```
Session Not Found
        │
        ▼
Packet Dropped
```

This is why **Symmetric Routing** is essential when using Stateful Firewalls.

## 6. Can Hub-Spoke Also Have Asymmetric Routing?

**Yes.**

A common misconception is that Hub-Spoke always guarantees Symmetric Routing.

This is **not true.**

If routing tables are configured incorrectly and the return traffic bypasses the Hub Firewall, **Asymmetric Routing** can occur even in a Hub-
Spoke architecture.

Important: Asymmetric Routing is caused by routing configuration, not by the network topology itself.

##7. Hub-Spoke vs Mesh Topology


Feature | Hub-Spoke | Mesh
-- | -- | --
Architecture | Centralized | Distributed
Connectivity | Through Hub | Direct   Between VCNs
Security | Centralized   Inspection | Distributed   Inspection
Routing   Complexity | Simple | Complex
Latency | Slightly   Higher | Lower
Scalability | High | Limited as   Peerings Increase
Management | Easy | Complex
Firewall   Visibility | Full Session   Visibility | Higher Risk   of Asymmetric Routing

## 8. Important Points

**Stateful Firewalls Require Symmetric Routing**

Stateful Firewalls maintain session information.

Both request and response traffic must pass through the **same firewall.**

**Best Practices**

•	Keep forward and return traffic on the same path. 

•	Centralize security inspection through the Hub. 

•	Configure DRG and VCN route tables carefully. 

•	Validate routes using **OCI Network Path Analyzer.** 

•	Avoid alternate return paths that bypass the firewall. 



