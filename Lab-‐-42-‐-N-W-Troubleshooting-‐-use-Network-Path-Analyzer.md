# Use Network Path Analyzer 
Network Path Analyzer is an OCI networking tool used to analyze connectivity between a source and destination resource. It helps identify whether traffic is allowed or blocked and shows the network components involved in the path.

Scenario

You want to verify connectivity between:

•	Source: bastion_server 

•	Destination: Amazon_server 


Step 1: Navigate to Network Path Analyzer

1.	Log in to the OCI Console.

2.	Navigate to: Menu → Networking → Network Path Analyzer

3.	Click Create Path Analysis.

Step 2: Configure Analysis Details

Provide the following details:

•	Name – Name of the analysis.

•	Create in Compartment – Select the compartment.

•	Protocol – Select the required protocol (TCP/UDP).

Step 3: Configure Tags (Optional)

Click Add Tag and provide tag details if required.

Example:

•	Environment = Dev

•	Owner = Admin

Tags help organize and identify resources.

Step 4: Configure Source

The Source represents where the traffic originates.

Source Selection

Choose one of the following options:

Option 1: Enter IP Address – Use when the source IP is known.

* Example: 10.0.0.57

Option 2: Find OCI Resource – Select an OCI resource directly, such as:

* Compute Instance

* Load Balancer

* Network Load Balancer

Additional Configuration

•	Enter the Source IPv4 Address.

•	Enable On-Premises Endpoint only if the source is outside OCI.

•	Specify the Source Port.

Example:

•	Source IP: 10.0.0.57

•	Source Port: 22

Step 5: Configure Destination

The Destination represents the target resource.

Destination Selection

Choose one of the following options:

Option 1: Enter IP Address – Use when the destination IP is known.

* Example: 10.0.0.190

Option 2: Find OCI Resource – Select an OCI resource directly, such as:

* Compute Instance

* Load Balancer

* Database

Additional Configuration

•	Enter the Destination IPv4 Address.

•	Enable On-Premises Endpoint only if the destination is outside OCI.

•	Specify the Destination Port.

Example:

•	Destination IP: 10.0.0.190

•	Destination Port: 22

Step 6: Select Direction

Choose how the traffic path should be analyzed.

1. Bi-Directional (Recommended)

Analyzes both forward and return traffic paths.

Recommended for:

•	SSH Connectivity

•	Database Connectivity

•	Application Communication

2. Uni-Directional

Analyzes only the forward traffic path.

Recommended for:

•	Basic Reachability Testing

Step 7: Run Analysis

1.	Review the configuration.

2.	Click Run Analysis.

Network Path Analyzer validates:

•	Route Tables

•	Security Lists

•	NSGs

•	Gateways (IGW, NAT Gateway, DRG, LPG)

•	Firewall Rules

•	End-to-End Network Path




Step 8: Review Results

After the analysis completes, review the following:

•	Status – Indicates whether the destination is Reachable or Unreachable. 

•	Routing Status – Shows whether the traffic is successfully forwarded. 

•	Security Status – Shows whether the traffic is Allowed or Denied by security rules. 

Successful Result

Field | Value
-- | --
Status | Reachable
Routing   Status | Forwarded
Security   Status | Allowed


 

Failed Result

Field | Example   Value
-- | --
Status | Unreachable
Routing   Status | Dropped / No   Route Found
Security   Status | Denied

Note: Expand the Path Hop details to identify the exact component causing the connectivity issue.