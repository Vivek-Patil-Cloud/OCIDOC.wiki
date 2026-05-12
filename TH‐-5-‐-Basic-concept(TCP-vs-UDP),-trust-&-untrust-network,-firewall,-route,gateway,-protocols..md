# TCP vs UDP

## 1.TCP (Transmission Control Protocol)

TCP is designed for accuracy. Before any data is sent, it performs a "Three-Way Handshake" to ensure both the sender and receiver are ready.

• **How it works:** It assigns a sequence number to every packet. If a packet goes missing, the receiver asks for it again. The data is 
reassembled in the correct order once everything arrives.

•	**Best for:** Tasks where every single bit of data must be perfect.

o	Web Browsing (HTTP/HTTPS)

o	Email (SMTP/IMAP)

o	File Transfers (FTP)

## 2. UDP (User Datagram Protocol)

UDP is designed for speed and efficiency. It doesn't care if the receiver is "ready," and it doesn't check to see if the data actually arrived. It just fires the packets off as fast as possible.

•	**How it works**: It has a much smaller "header" (the extra data attached to a packet), which makes it lightweight. If a packet is lost in transit, it is simply gone—UDP does not try to resend it.

•	**Best for**: Real-time applications where a slight delay (latency) is worse than a tiny bit of missing data.

o	Live Video Streaming 

o	Online Gaming 


Feature | TCP   (Transmission Control Protocol) | UDP (User   Datagram Protocol)
-- | -- | --
Connection | Connection-oriented:   Established via a "three-way handshake." | Connectionless:   Sends data without checking if the receiver is ready.
Reliability | Guaranteed:   Retransmits lost packets and ensures they arrive in order. | Best-effort:   Does not guarantee delivery or order.
Speed | Slower due to   overhead and error checking. | Faster and   more efficient.
Use Cases | Web browsing   (HTTP), Email (SMTP), File transfer (FTP). | Video   streaming, Online gaming, VoIP (Voice over IP).

# Trust & Untrust Network

## 1. Trust Network

A Trust Network is a secure internal network where trusted resources are placed.

**Examples:**

•	Application servers 

•	Database servers 

•	Internal management systems 

•	Private communication between servers 

**Characteristics:**

•	Usually uses Private IP addresses 


•	Not directly accessible from the internet 

•	More secure 

•	Traffic is controlled internally 

**OCI Components Used:**

•	Private Subnet 

•	Security Lists / NSG 

•	Internal Routing 

**Example:**

A database server inside a private subnet:

•	Can communicate with application server 

•	Cannot be accessed directly from public internet 

## 2. Untrust Network

An Untrust Network is a network connected to the public internet or unknown external users.

**Examples:**

•	Public web servers 

•	Internet-facing applications 

•	Public Load Balancer 

**Characteristics:**

•	Uses Public IP addresses 

•	Internet traffic enters here 

•	Higher security risk 

•	Requires firewall protection 

**OCI Components Used:**

•	Public Subnet 

•	Internet Gateway 

•	Firewall Rules 

•	Security Lists / NSG 

**Example:**

**A public web server:**

•	Users access website from internet 

•	Server communicates with internal trusted servers securely



# Firewall

A firewall controls network traffic and protects resources from unauthorized access.

**In OCI, firewall security works at multiple levels:**

•	Subnet level 

•	Instance level 

•	Dedicated firewall service

**Here are the primary ways firewalls are implemented in OCI:**

**1. Security Lists (Subnet-Level)**

This is the most common form of "firewall" in OCI. A Security List provides a set of ingress (incoming) and egress (outgoing) security rules that 
apply to all resources in a specific Subnet.

•	How it works: It acts as a virtual firewall for your Virtual Cloud Network (VCN).

•	Stateful by Default: If you allow traffic in on port 80, the security list automatically allows the response back out without needing a 
specific egress rule.

**A. Ingress Rules (Inbound)**

Ingress rules control incoming traffic.

•	**Direction:** From Source → To Resource.

•	**Typical Setup**: You usually block all ingress traffic by default and only "poke holes" for specific needs.

•	**Example**: To host a website, you must create an ingress rule allowing traffic on Port 80 (HTTP) or Port 443 (HTTPS) from the source 
0.0.0.0/0 (the entire internet).

**B. Egress Rules (Outbound)**

Egress rules control outgoing traffic.


•	**Direction**: From Resource → To Destination.


•	**Typical Setup**: By default, OCI Security Lists often come with an "Allow All" egress rule (0.0.0.0/0 on all protocols), allowing your 
servers to download updates or talk to external APIs.

•	**Example**: If you want to prevent your database from talking to the public internet for security reasons, you would remove the broad egress rule and only allow traffic to your specific application server's IP.



Traffic   Type | Destination | Common   Port Examples
-- | -- | --
Ingress | Entering your   server | 22 (SSH),   3389 (RDP), 80 (HTTP)
Egress | Leaving your   server | 443   (Updates), 53 (DNS), 3306 (Database)


**C. Stateful vs. Stateless Rules**

This is a critical distinction in OCI that affects how ingress and egress work together.


Feature | Stateful   (Default) | Stateless
-- | -- | --
How it   works | When traffic   is allowed in one direction, the "response" is automatically   allowed back. | Traffic must   be explicitly allowed in both directions.
Complexity | Simple. If   you allow Ingress on Port 22, the server can talk back to you automatically. | High. You   must create an Ingress rule for the request AND an Egress rule for the   response.
Performance | Standard. | Slightly   better performance for extremely high-traffic scenarios (e.g., Load   Balancers).


## 2. Network Security Groups (NSG)

While Security Lists apply to everyone in a subnet, Network Security Groups (NSGs) allow you to apply security rules to a specific VNIC (Virtual Network Interface Card).

•	**Granular Control:** You can group instances with the same security posture (e.g., all web servers) into an NSG, even if they are in 
different subnets.

•	**Best Practice:** OCI generally recommends using NSGs over Security Lists because they separate the network architecture (subnets) from the security architecture.

## 3. OCI Network Firewall (The Service)

For advanced security, OCI offers a managed Network Firewall service. This is a much more powerful, deep-packet inspection (DPI) firewall based on Palo Alto Networks technology.

**Features:**

•	URL filtering 

•	Intrusion Prevention System (IPS) 

•	SSL decryption 


**Use Case:** 

•	Malware inspection 

•	Website blocking 

•	Advanced enterprise security 

# Route 

Route is a defined path that network traffic takes to reach a specific destination.

Without routes, our data packets are like drivers without a map—they won't know how to leave their immediate subnet.

**It helps packets travel between:**

•	Internet 

•	Subnets 

•	Gateways 


•	Other networks 

Routes are managed using a Route Table.


**What is a Route Table?**

A Route Table is a set of rules that controls traffic direction inside a VCN.

**Each rule contains:**

•	Destination CIDR block 


•	Target Gateway 


**Route tables help:**

•	Connect instances to internet 

•	Connect private subnet to NAT Gateway 

•	Connect on-premises networks 

•	Control traffic flow inside OCI 

**Without proper routes:**

•	Traffic cannot reach destination 

•	Internet access may fail 



**Default Route Table**

When VCN is created OCI automatically creates a default route table 

**Initially:**

•	It may contain no route rules 

•	Admin adds rules manually

**Types of Route Table**

**1. Public Route Table**

**Used for:**

•	Bastion server 

•	Web server 

•	Public applications 

**Typical Route:**



Destination | Target
-- | --
0.0.0.0/0 | Internet   Gateway



**This gives:**

• Incoming internet access

• Outgoing internet access


**2. Private Route Table**

**Used for:**

•	Database servers 

•	Internal applications 

**Typical Route:**


Destination | Target
-- | --
0.0.0.0/0 | NAT Gateway



**This gives:**

• Outbound internet access

• No inbound internet access


**Route Rule**

A Route Rule is an individual entry inside a route table.

**Component of Route Rule.**


Component | Meaning
-- | --
Destination   CIDR | Target   network
Target Type | Gateway type
Target   Gateway | Where traffic   goes



**Example of Route Rule**

Public Subnet Internet Access


Destination | Target
-- | --
0.0.0.0/0 | Internet   Gateway



**Meaning:**
•	Send all internet traffic to Internet Gateway. 



# Gateways

A Gateway is like a door or path that helps network traffic move from your VCN to another network or service.

**Gateways are attached to a VCN and work together with:**

•	Route Tables 

•	Route Rules 

•	Security Lists / NSGs 

They control how traffic enters or leaves the VCN.



**Why Gateways are Important in OCI:**


**A gateway helps:**

•	Access the internet 

•	Access OCI services privately 

•	Connect to on-premises networks 

•	Communicate with other VCNs 

•	Use secure private connectivity 

Without gateways, network traffic cannot move outside the VCN.



**Think like this:**

VCN → Gateway → Other Network/Internet

## Types of Gateways

## 1. Internet Gateway (IGW)

Internet Gateway allows a compute instance to use the public internet.

**Main Purpose**

•	Enable inbound and outbound internet connectivity 

•	Used for public-facing resources 

**Example**

•	Web servers 

•	Public applications 

•	Bastion hosts 

**Requirements**

**To access internet:**

1.	Instance must have public IP 

2.	Route table must contain route: 

o	Destination: 0.0.0.0/0 

o	Target: Internet Gateway 

3.	Security rules must allow traffic 

**Important Points**

•	Supports inbound + outbound traffic 

•	Used mainly with public subnets 

•	Gateway itself does not provide security 

•	Security Lists/NSGs control access 

## 2. NAT Gateway(Network Address Translation)

NAT Gateway allows private servers to access the internet without making them public.

**Main Purpose**

•	Outbound internet only 


•	No inbound internet traffic allowed 

**Example**

**Private servers needing:**

•	OS updates 

•	Package downloads 

•	API access 

**Requirements**

1.	Instance in private subnet 

2.	No public IP required 

3.	Route table route: 

o	Destination: 0.0.0.0/0 

o	Target: NAT Gateway 

**Important Points**

•	More secure than Internet Gateway 

•	Internet cannot initiate connection 

•	Commonly used in production environments 

## 3. Service Gateway

Service Gateway allows private access to OCI services.

OCI Services Accessible

**Examples:**

•	Object Storage 

•	Autonomous Database 

•	OCI APIs 

**Main Purpose**

Traffic stays inside Oracle network.

**Benefits**

•	More secure 

•	Lower latency 

•	No internet exposure 

•	No NAT required 

**Example**

A private compute instance accessing Object Storage.

**Important Points**

•	Used for OCI internal services only 

•	Traffic never goes through public internet 

•	Often used with Object Storage backups 

## 4. Dynamic Routing Gateway (DRG)



A DRG is a virtual router used to connect:

•	OCI ↔ On-premises network 

•	OCI ↔ Other cloud networks 

•	OCI ↔ Remote VCNs 

**Main Purpose**

Hybrid cloud connectivity.

**Used With**

•	IPSec VPN 

•	FastConnect 

•	Remote Peering 

**Example**

Company data center connected to OCI.

**Important Points**

•	Private communication 

•	Enterprise networking 

•	Supports dynamic routing 

## 5. Local Peering Gateway (LPG)



LPG connects two VCNs in the same OCI region.

**Main Purpose**

Private communication between VCNs.

**Example**

•	Production VCN ↔ Database VCN 

•	Shared services VCN 

**Features**

•	Private IP communication 

•	No internet used 

•	Low latency 

**Important Points**

•	Same region only 

•	CIDR blocks must not overlap 



Gateway   Type | Purpose
-- | --
Internet   Gateway | Public   internet access
NAT Gateway | Outbound   internet without public IP
Service   Gateway | Private   access to OCI services
Dynamic   Routing Gateway (DRG) | Connect   on-premises or other networks
Local Peering   Gateway (LPG) | Connect VCNs   in same region


# Protocol

In OCI networking, a protocol is a set of rules that tells devices how to communicate with each other over a network.

**Protocols decide:**

•	How data is sent 

•	How data is received 

•	Which device should receive the data 

•	Whether the connection should be reliable or fast 

Think of protocols like a language used between computers.



**Why Protocols are Important in OCI**

Protocols are used in almost every OCI networking component:

•	Security Lists 

•	Network Security Groups (NSG) 

•	Route Rules 

•	Firewalls 

•	Load Balancers 

•	Gateways 

•	VCN communication 

Without protocols, OCI resources like compute instances cannot communicate properly.

**1. Fundamental Networking Protocols**

Within an OCI Virtual Cloud Network (VCN), the most common protocols used are part of the Internet Protocol Suite (TCP/IP).

•	TCP (Transmission Control Protocol): A connection-oriented protocol that ensures reliable delivery of data. It is used for services where 
data integrity is critical, such as:

o	HTTP (80) / HTTPS (443): Web traffic.

o	SSH (22): Secure access to Linux instances.

o	RDP (3389): Remote Desktop access for Windows instances.

•	UDP (User Datagram Protocol): A connectionless protocol prioritized for speed over reliability. Common uses in OCI include:

o	DNS (53): Domain name resolution.

o	DHCP: Assigning IP addresses within the VCN.

o	Streaming/VoIP: Applications where minor data loss is acceptable for real-time performance.

•	ICMP (Internet Control Message Protocol): Unlike TCP/UDP, ICMP isn't used to carry application data. It is used for network diagnostics 
and error reporting.

o	Ping: Uses ICMP Type 8 (Echo Request) and Type 0 (Echo Reply).

o	Path MTU Discovery: Uses ICMP Type 3 Code 4 to determine the largest packet size allowed on a path.



**2. Protocol Configuration in Security Rules**

When you define a security rule in OCI, you must specify the protocol. OCI uses standard protocol numbers assigned by IANA:


Protocol   Name | Protocol   Number | Common   Usage in OCI
-- | -- | --
ICMP | 1 | Connectivity   testing (Ping)
TCP | 6 | Web   servers, Database connections (SQLNet - 1521)
UDP | 17 | DNS,   highly-available cluster heartbeats
All   Protocols | All | Total   traffic (not recommended for public subnets)



