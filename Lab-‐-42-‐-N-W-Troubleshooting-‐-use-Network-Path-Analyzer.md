# Use Network Path Analyzer 
Network Path Analyzer is an OCI networking tool used to analyze connectivity between a source and destination resource. It helps identify whether traffic is allowed or blocked and shows the network components involved in the path.

# Scenario

**You want to verify connectivity between:**

•	**Source:** bastion_server 

•	**Destination:** Amazon_server 


## Step 1: Navigate to Network Path Analyzer

**1.	Log in to the OCI Console.**

**2.	Navigate to: Menu → Networking → Network Path Analyzer**

<img width="974" height="359" alt="image" src="https://github.com/user-attachments/assets/ccc942b8-d190-45d0-b875-0241c895c8a3" />


**3.	Click Create Path Analysis.**

<img width="974" height="385" alt="image" src="https://github.com/user-attachments/assets/615ae9fb-3093-4bff-adcb-4d652a57c301" />


## Step 2: Configure Analysis Details

**Provide the following details:**

•	**Name** – Name of the analysis.

•	**Create in Compartment** – Select the compartment.

•	**Protocol** – Select the required protocol (TCP/UDP).

<img width="975" height="332" alt="image" src="https://github.com/user-attachments/assets/d5a1eca6-ff6d-4a18-bd8d-b2eb7fb9d9e4" />


## Step 3: Configure Tags (Optional)

**Click Add Tag and provide tag details if required.**

**Example:**

•	**Environment** = Dev

•	**Owner** = Admin

<img width="975" height="184" alt="image" src="https://github.com/user-attachments/assets/b357a41c-b53e-4b1d-b5e5-6f280ce0d1d8" />


Tags help organize and identify resources.

## Step 4: Configure Source

**The Source represents where the traffic originates.**

**Source Selection**

**Choose one of the following options:**

**Option 1:** **Enter IP Address** – Use when the source IP is known.

* Example: 10.0.0.57

<img width="973" height="451" alt="image" src="https://github.com/user-attachments/assets/dd68dae3-4d62-405f-81c8-995bc10278b0" />


**Option 2:** **Find OCI Resource** – Select an OCI resource directly, such as:

* Compute Instance

* Load Balancer

* Network Load Balancer

**Additional Configuration**

•	Enter the Source IPv4 Address.

•	Enable On-Premises Endpoint only if the source is outside OCI.

•	Specify the Source Port.

Example:

•	Source IP: 10.0.0.57

•	Source Port: 22

## Step 5: Configure Destination

**The Destination represents the target resource.**

**Destination Selection**

**Choose one of the following options:**

**Option 1: Enter IP Address** – Use when the destination IP is known.

* Example: 10.0.0.190

<img width="974" height="494" alt="image" src="https://github.com/user-attachments/assets/62a0a100-3ed7-4404-bf34-509c6c932f07" />


**Option 2: Find OCI Resource** – Select an OCI resource directly, such as:

* Compute Instance

* Load Balancer

* Database

**Additional Configuration**

•	Enter the Destination IPv4 Address.

•	Enable On-Premises Endpoint only if the destination is outside OCI.

•	Specify the Destination Port.

Example:

•	Destination IP: 10.0.0.190

•	Destination Port: 22

## Step 6: Select Direction

**Choose how the traffic path should be analyzed.**

**1. Bi-Directional (Recommended)**

Analyzes both forward and return traffic paths.

**Recommended for:**

•	SSH Connectivity

•	Database Connectivity

•	Application Communication

<img width="974" height="216" alt="image" src="https://github.com/user-attachments/assets/fdf367c3-a5ba-4d23-a844-681d04f19cae" />


**2. Uni-Directional**

Analyzes only the forward traffic path.

**Recommended for:**

•	Basic Reachability Testing

## Step 7: Run Analysis

**1.	Review the configuration.**

**2.	Click Run Analysis.**

**Network Path Analyzer validates:**

•	Route Tables

•	Security Lists

•	NSGs

•	Gateways (IGW, NAT Gateway, DRG, LPG)

•	Firewall Rules

•	End-to-End Network Path




## Step 8: Review Results

**After the analysis completes, review the following:**

•	**Status**– Indicates whether the destination is Reachable or Unreachable. 

•	**Routing Status** – Shows whether the traffic is successfully forwarded. 

•	**Security Status** – Shows whether the traffic is Allowed or Denied by security rules. 

**Successful Result**

Field | Value
-- | --
Status | Reachable
Routing   Status | Forwarded
Security   Status | Allowed

<img width="974" height="266" alt="image" src="https://github.com/user-attachments/assets/c36c3aa4-51e4-4197-99ba-890a7c995fbb" />


<img width="1920" height="4348" alt="image" src="https://github.com/user-attachments/assets/29bdc974-2077-4ebb-abf4-538ddd9870c2" />




 

**Failed Result**

Field | Example   Value
-- | --
Status | Unreachable
Routing   Status | Dropped / No   Route Found
Security   Status | Denied

<img width="975" height="272" alt="image" src="https://github.com/user-attachments/assets/e196fad5-a252-44fb-85ce-312cc66cd90f" />


<img width="1920" height="2687" alt="image" src="https://github.com/user-attachments/assets/6a1a5bb2-8a18-46b1-8278-c627c73203fa" />





**Note: Expand the Path Hop details to identify the exact component causing the connectivity issue.**