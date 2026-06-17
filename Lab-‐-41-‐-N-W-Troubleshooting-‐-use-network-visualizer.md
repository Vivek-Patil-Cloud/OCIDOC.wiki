# N/W Troubleshooting - use network visualizer

## Network Visualizer

Network Visualizer is an OCI networking tool used to view, analyze, and troubleshoot the network topology of your OCI environment graphically. It 
helps administrators understand how VCNs, subnets, gateways, route tables, security rules, and other networking components are connected.

**Use Cases**

•	Visualize the complete network architecture. 

•	Verify connectivity between resources. 

•	Identify routing issues. 

•	Troubleshoot network communication problems. 

•	Understand relationships between VCNs, DRGs, LPGs, FastConnect, VPN, and gateways. 

## Steps to Access Network Visualizer

### 1.	Sign in to the OCI Console. 

### 2.	Navigate to Networking. 

### 3.	Select Network Visualizer. 

<img width="975" height="325" alt="image" src="https://github.com/user-attachments/assets/87ea88a2-4341-4b47-b350-b35ffe218c1a" />


 

### 4.	Choose the required Compartment. 

<img width="974" height="389" alt="image" src="https://github.com/user-attachments/assets/6ae7fc3a-973a-47bc-a4f9-8b87b1471a57" />


 


### 5.	The visual topology of your network resources will be displayed. 

 
<img width="975" height="381" alt="image" src="https://github.com/user-attachments/assets/12ce14b3-dda8-4bdf-a7cc-9fd18a38658b" />

<img width="975" height="999" alt="image" src="https://github.com/user-attachments/assets/b73b9553-197f-4ede-8be4-ef937d374e38" />


 

**Components Visible in Network Visualizer**

•	VCNs 

•	Public and Private Subnets 

•	Internet Gateway (IGW) 

•	NAT Gateway 

•	Service Gateway 

•	Dynamic Routing Gateway (DRG) 

•	Local Peering Gateway (LPG) 

•	Route Tables 

•	Security Lists 

•	FastConnect 

•	IPSec VPN Connections 

•	Compute Instances (if supported in the selected view) 

## How to Use for Troubleshooting

### 1. Verify Connectivity Between VCNs

•	Open Network Visualizer. 

•	Confirm that the VCNs are connected through DRG or LPG. 

•	Verify route table associations. 

### 2. Validate Internet Connectivity

•	Check whether: 

o	Internet Gateway exists. 

o	Route Table has 0.0.0.0/0 → IGW. 

o	Security Rules allow traffic. 

### 3. Validate Private Instance Connectivity

•	Confirm: 

o	NAT Gateway or Service Gateway is attached (if required). 

o	Route Table points to the correct gateway. 

o	Subnet association is correct. 

### 4. Check Hub-and-Spoke Architecture


•	Verify: 

o	DRG connections. 

o	Attached VCNs. 

o	Routing paths between Hub and Spoke VCNs. 

**Benefits**

•	Graphical representation of OCI networking. 

•	Faster troubleshooting. 

•	Easier understanding of complex network designs. 

•	Helps identify missing routes, gateways, and connections. 

**Limitation**

Network Visualizer shows the network topology and relationships, but it does not perform packet-level path validation. For detailed path analysis 
and reachability testing, OCI provides a separate tool called Path Analyzer.


