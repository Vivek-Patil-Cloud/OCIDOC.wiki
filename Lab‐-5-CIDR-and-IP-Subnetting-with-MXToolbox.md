# What is CIDR?

CIDR (Classless Inter-Domain Routing) is a method to allocate IP addresses more efficiently.

CIDR replaced this with a flexible system using a Slash Notation (e.g., /24). This number indicates how many bits are dedicated to the Network portion of the address, leaving the rest for Hosts.

Instead of old class-based IPs (Class A, B, C), CIDR uses:

     ``IP Address / Prefix Length``

### Example:

•	192.168.1.0/24 

### Meaning:

•	/24 → first 24 bits = network 

•	Remaining bits = hosts

## CIDR Prefix Table 

CIDR | Subnet   Mask | Hosts
-- | -- | --
/24 | 255.255.255.0 | 256
/25 | 255.255.255.128 | 128
/26 | 255.255.255.192 | 64
/27 | 255.255.255.224 | 32
/28 | 255.255.255.240 | 16


### Formula:

Hosts = 2^(32 - prefix)

For 192.168.1.0/24 → Hosts = 2^(32−24) = 256 IPs 

For 10.0.0.0/26 → Hosts = 2^(32−26) = 64 IPs


# What is IP Subnetting?

IP Subnetting means dividing one large network into smaller sub-networks (subnets) to improve Performance, Security and IP management.

### Basic Concept

Example IP: 10.0.0.0/24

•	/24 → Subnet mask = 255.255.255.0 

•	Total IPs = 256 

•	Usable IPs = 254 

 This is one full network.

## Subnetting Example (Using MXToolbox)

[MXToolBox](https://mxtoolbox.com/subnetcalculator.aspx)

### Input:

IP: 10.0.0.0/24

If we convert /24 → /26

### Result:

Subnet | Network | Host Range | Broadcast | Usable
-- | -- | -- | -- | --
1 | 10.0.0.0 | .1 – .62 | .63 | 62
2 | 10.0.0.64 | .65 – .126 | .127 | 62
3 | 10.0.0.128 | .129 – .190 | .191 | 62
4 | 10.0.0.192 | .193 – .254 | .255 | 62

<img width="945" height="415" alt="image" src="https://github.com/user-attachments/assets/ec999e06-b991-4dd0-83c6-7b2f25ce9f85" />

### How It Works

o /24 → /26 means: 

o Borrow 2 bits 

o Subnets = 2² = 4 

o Hosts = 2⁶ − 2 = 62

# MXToolbox:

MXToolbox is a fantastic "Swiss Army Knife" for network administrators. While it is famous for Blacklist and DNS lookups, its Subnet Calculator is one of the cleanest tools for breaking down IP ranges without doing the binary math by hand.

## How to Use the MXToolbox Subnet Calculator

To get started, navigate to the Subnet Calculator under the "More" or "Network" tabs on their site.

1. Enter IP Address: Type in the base IP (e.g., 10.0.0.0).

2. Select Subnet Mask: You can choose the mask from a dropdown (e.g., 255.255.255.0) or use CIDR notation (e.g., /24).

3. Calculate: Click the button to generate a full breakdown of that network.

## Why Use MXToolbox?

MXToolbox makes subnetting easy:

•	No manual calculation 

•	Instant results 

•	Shows: 

    o	Subnets 

    o	Host ranges 

    o	Broadcast 

    o	CIDR details 
