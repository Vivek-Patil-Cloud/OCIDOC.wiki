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


