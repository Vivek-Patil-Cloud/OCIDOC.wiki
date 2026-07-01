# Cloud Service health Dashboard

OCI Cloud Service Health Dashboard is a service status portal that displays real-time health, outages, incidents, and maintenance information for OCI services and regions.


**It helps users check whether OCI services are:**

•	Working normally 

•	Facing performance issues 

•	Under maintenance 

•	Experiencing outages 

**Core Features & Capabilities:**

•	**Real-Time Status Indicators**: Typically use color-coded icons (e.g., Green Checkmark for "Healthy," Yellow for "Performance Degradation," and Red for "Service Outage"). 

•	**Historical Logs:** Access to past incident data (often up to 12 months) for post-mortem analysis and SLA (Service Level Agreement) credit claims.

•	**Granular Details**: Information on which specific sub-service is affected (e.g., "OCI Identity" vs. "OCI Compute") and the specific region (e.g., "Mumbai" or "London").

•	**Timelines**: A chronological record of updates from initial detection to investigation, mitigation, and final resolution.

**Why It Is Important**

The dashboard helps administrators:

•	Identify OCI service outages quickly 

•	Verify if an issue is from OCI or local configuration 

•	Monitor planned maintenance activities 

•	Track incidents affecting regions or services 

•	Reduce troubleshooting time 

 


**What Information It Shows**

**1. Service Status**

Shows whether OCI services are healthy or not.

Examples:

•	Compute 

•	Object Storage 

•	Networking 

•	Database 

•	Load Balancer 

**Possible statuses:**

•	Available / Healthy → Service working properly 

•	Degraded Performance → Service slow or partially affected 

•	Partial Outage → Some functionality unavailable 

•	Major Outage → Service down 

**2. Region Status**

Shows health of OCI regions.

Examples:

•	Mumbai region 

•	Ashburn region 

•	London region 

You can check if a particular region is facing issues.

Example:

If your instance in Mumbai is unreachable, you can verify whether the Mumbai region has any outage.

**3. Incident Reports**

Displays details about:

•	Current incidents 

•	Past incidents 

•	Root cause summaries 

•	Resolution updates 

**4. Planned Maintenance**

Shows scheduled maintenance activities such as:

•	Infrastructure upgrades 


•	Network maintenance 

•	Hardware replacement 

This helps avoid confusion during temporary interruptions.



**OCI Health Status Levels**

Status | Meaning
-- | --
Available | Service   operating normally
Informational | General   notification
Degraded   Performance | Service is   slow or partially affected
Partial   Outage | Some   users/features impacted
Major   Outage | Service   unavailable
Maintenance | Planned   work in progress


## Accessing the Cloud Service health Dashboard

**Click on the Announcement**

<img width="1918" height="418" alt="image" src="https://github.com/user-attachments/assets/af7d7541-6eba-4df8-95ea-d43b4624ff2b" />


**Select View health dashboard**

<img width="1918" height="664" alt="image" src="https://github.com/user-attachments/assets/c19cb1f9-5f5b-4f31-9b9e-1e17a1fdef78" />

**After selecting, we will see Status Dashboard**

<img width="909" height="439" alt="image" src="https://github.com/user-attachments/assets/13517721-4487-46e2-9f69-03de7ecca7d5" />

Possible status indicators:

Status | Meaning
-- | --
Green | Service is healthy
Yellow | Partial issue/degradation
Red | Major outage/problem
Blue | Maintenance activity


**After opening the Status Dashboard click on History for Viewing Historical Incidents**

<img width="1818" height="877" alt="image" src="https://github.com/user-attachments/assets/d7944ac3-246f-4f61-9709-699698e1132a" />


**It will show us the Previous Events happening in OCI.**

**Click on View More to see the Events.**

<img width="1920" height="1377" alt="image" src="https://github.com/user-attachments/assets/8c44db43-3437-4b47-b23b-2f9dcb033539" />


**After we will see the following details:**

•**Incident title**: A short description of the location, affected services, and reference number for the event.

•**Incident Status**: The current mitigation status of the event. Options are Investigating, Identified, Monitoring, and Resolved.

•**Incident Description**: Informative messages from the Oracle Cloud Infrastructure team about the event and action being taken to resolve the event.

•**Customer Impact**: Details about the effects that customers might see in their services as a result of the event.

•**Reference Number**: A unique reference number identifying the event and to track the Incident and to communicate with Oracle Support.

•**Start Time**: (Included if known) The date and time that the event first occurred, shown in UTC format. For example: Wed, 04 Mar 2026 10:10:00 UTC

•**End Time**: (Included if known) The date and time that the event was resolved, shown in UTC format. For example: Thu, 05 Mar 2026 04:04:00 UTC


<img width="931" height="398" alt="image" src="https://github.com/user-attachments/assets/d26ad588-9e41-483a-b41a-688b81dbf021" />


## How to Raise Support Ticket:

### Prerequisite

Your tenancy should have:

Support entitlement/subscription

Proper IAM permissions

Usually required policy:

       Allow group <group-name> to manage support-family in tenancy




### Step 1: Login to OCI Console

Navigate to Menu → Governance & Administration → Support Center

<img width="1864" height="592" alt="image" src="https://github.com/user-attachments/assets/8110c358-88ef-4aa5-806f-aeb78e25de84" />


### Step 2: Create Support Request

Click:

•	Create Request

OR 

•	Create Technical Support Request

<img width="1918" height="784" alt="image" src="https://github.com/user-attachments/assets/a9e30d71-e073-46b5-9621-bd3e07b2f038" />


### Step 3: Select Problem Type

Choose appropriate category:


Option | Use For
-- | --
Technical Issue | OCI service problem
Billing Issue | Payment/cost problem
Account Access | Login issue
Service Limit | Increase quota
Security Issue | Security-related problem


### Step 4: Fill Ticket Details

Provide:


Field | Example
-- | --
Subject | Unable to delete VCN
Service | Networking / Compute
Severity | Critical / Major / Minor
Region | Mumbai / Ashburn
Description | Full issue explanation


### Step 5: Select Severity Level


Usually options are:

Severity | Meaning
-- | --
Critical | Production completely down
Major | Important feature affected
Minor | Small issue/workaround available
Informational | General question


### Step 6: Add Detailed Description

Include:

•	What happened 

•	Error message 

•	Resource name/OCID 

•	Troubleshooting steps already done 

•	Screenshots 

**Good description example:**

Unable to delete VCN in Mumbai region.

Deleted all gateways, subnets, route tables, and security lists but still getting dependency error.

### Step 7: Attach Screenshot (Optional but Recommended)

Upload:

•	Error screenshot 

•	Logs 

•	Command output 

This helps Oracle engineers troubleshoot faster.

### Step 8: Submit Ticket

Click:

•	Submit 

**After submission:**

•	Ticket number generated 

•	Email notification received 

**Where to Check Existing Tickets**

Go to:

•	Support Center → Requests 

**There you can:**

•	Track status 

•	Reply to Oracle engineer 

•	Upload more files 

•	Close request 

**Important Tips**

**Before Raising Ticket**

**Always check:**

1.	IAM permissions 

2.	OCI Health Dashboard 

3.	Region status 

4.	Resource dependencies 

**Include These Important Details**

**Best practice:**

•	Region name 

•	Exact error 

•	Time issue started 

•	OCID/resource name 

•	Steps already tried 




