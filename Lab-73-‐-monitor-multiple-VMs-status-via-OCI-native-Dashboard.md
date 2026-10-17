# OCI Native Dashboard Lab

## 1. Lab Overview

**Objective:** Create an **OCI Native Dashboard** to monitor **CPU Utilization** and **Memory Utilization** across multiple **OCI Compute 
instances** from a centralized dashboard.

This lab uses **OCI Monitoring metrics** to visualize resource utilization and helps administrators monitor the performance of multiple Compute 
instances from a single location.

**Services Used:**

•	OCI Compute

•	Oracle Cloud Agent

•	OCI Monitoring

•	OCI Native Dashboards

•	Identity and Access Management (IAM)

**Metrics Namespace:** oci_computeagent

**Dashboard Widgets:**

•	CPU Utilization

•	Memory Utilization

## 2. Prerequisites

Before starting this lab, ensure the following requirements are met:

•	An active **OCI tenancy** with access to the required Compute instances.

•	Required **IAM permissions** to create and view dashboards and read Monitoring metrics.

•	The target **Compute instances** are running and accessible.

•	The **Compute Instance Monitoring** plugin is **enabled and running** on each target VM.

•	**CPU and Memory metrics** are available in OCI Monitoring.



# Step 1: Verify and Configure IAM Policies

Before creating the dashboard, verify that the required **IAM policies** are configured. If any policy is missing, ask the **tenancy 
administrator** to create or update it.

## 1.1 Check Existing Policies

1.	Log in to the **OCI Console**.

2.	Navigate to **Identity & Security → Policies**.

3.	Review the policies attached to the relevant **compartment or tenancy**.

4.	Confirm that the required permissions are available to your **user group**.

## 1.2 Required IAM Policies

The following are **example policy statements**. Replace the placeholders with the appropriate group and compartment names.

### 1. Dashboard Management

Allows the group to manage dashboards while excluding dashboard deletion permissions.

```
Allow group <Group Name> to manage dashboards-family in tenancy where request.permission!='DASHBOARD_DELETE' and where request.permission!='DASHBOARD_GROUP_DELETE'
```

### 2. Read Monitoring Metrics

Allows the group to read metrics in the target compartment.

```
Allow group <Group Name> to read metrics in compartment <COMPARTMENT_NAME>
```

### 3. Read Compute Instances

Allows the group to read Compute instance information in the target compartment.

```
Allow group <Group Name> to read instances in compartment <COMPARTMENT_NAME>
```

### 4. Inspect Compartments

Allows the group to inspect compartments in the tenancy.

```
Allow group <Group Name> to inspect compartments in tenancy
```

**Note:** These are **example policies**. Validate the required permissions and policy scope against your tenancy's **IAM configuration** and 
security requirements.

# Step 2: Enable Compute Instance Monitoring

The **Compute Instance Monitoring** plugin enables supported instance-level metrics to be published to **OCI Monitoring**.

For this **native Compute metrics dashboard lab**, the **Management Agent** plugin is **not required**.

## 2.1 Verify the Compute Instance Monitoring Plugin

1.	Log in to the **OCI Console**.

2.	Navigate to **Compute → Instances**.
3.	Select the target **Compute instance→ Management →** Oracle** Cloud Agent**

4.	Locate the **Compute Instance Monitoring** plugin.

5.	Verify that the plugin is **enabled** and its status is **Running**.

6.	Repeat these steps for every Compute instance that you want to monitor.

<img width="1841" height="2084" alt="step 2" src="https://github.com/user-attachments/assets/16a0b3c9-9f27-4370-b9e7-3157b7bbac73" />


# Step 3: Create and Configure an OCI Native Dashboard

## 3.1 Create the Dashboard

**Objective:** Create a **centralized dashboard** to monitor multiple Compute instances.

1.	Log in to the **OCI Console**.

2.	Navigate to **Observability & Management → Dashboards**. 

3.	Click **Create Dashboard**.

4.	Enter the dashboard name: **Compute Fleet Performance Monitoring**.

5.	Enter the description: 

6.	Create the dashboard and open it for editing.

7.	Add **query-based widgets** to display **CPU and Memory Utilization** metrics.

<img width="1910" height="704" alt="step 3 1" src="https://github.com/user-attachments/assets/68e19c56-8ef3-4462-b6bb-f785db1fdfb0" />

<img width="1920" height="476" alt="step3 2" src="https://github.com/user-attachments/assets/539bff3f-e689-4b3f-a157-a619ff86391c" />

<img width="1920" height="878" alt="step 3 3" src="https://github.com/user-attachments/assets/f1dc1b59-2d24-4bca-86fd-0f286f78f973" />

<img width="1920" height="878" alt="step 3 4" src="https://github.com/user-attachments/assets/b9fe6afc-7e4d-41d3-85c5-e124844ce219" />

## 3.2 Configure the CPU Utilization Widget

**Objective:** Display **CPU utilization metrics** for the selected Compute instances.

Create a **query-based widget** and configure the following settings.



Setting | Value
-- | --
Widget   Name | CPU   Utilization
Description | Monitors CPU   utilization metrics over the selected time range.
Source | Monitoring
Compartment | Select the   compartment containing the target VMs.
Metric   Namespace | oci_computeagent
Metric   Query | CpuUtilization[1m].grouping(resourceDisplayName).mean()
Visualization | Line Chart
X-Axis   Data | aggregatedDatapoints.timestamp
Y-Axis   Data | aggregatedDatapoints.value
X-Axis   Title | Time
Y-Axis   Title | CPU   Utilization (%)
Series | dimensions.resourceDisplayName
Legend   Position | Bottom, if   available
Y-Axis   Scale | Linear
Y-Axis   Range | 0–100,   if the editor supports a manual range
Stacked | No, if   available


**Additional Configuration:**  Enable **Correlated Tooltips** and **Data Cursor** to make it easier to compare metric values across the timeline.

**Save or apply** the widget configuration.

<img width="1920" height="878" alt="step 3 5" src="https://github.com/user-attachments/assets/a873454b-f39d-4139-955f-18930c86c41a" />

<img width="1920" height="773" alt="step 3 6" src="https://github.com/user-attachments/assets/b1939819-5637-4780-94f1-6f57b7671216" />

<img width="1920" height="790" alt="step 3 7" src="https://github.com/user-attachments/assets/5cbbcd1a-55f0-424d-be9d-035a0e7746df" />


## 3.3 Configure the Memory Utilization Widget

**Objective:** Display **memory utilization metrics** for the selected Compute instances.

Create a second **query-based widget** and configure the following settings.



Setting | Value
-- | --
Widget   Name | Memory   Utilization
Description | Monitors   memory utilization metrics over the selected time range.
Source | Monitoring
Compartment | Select the   compartment containing the target VMs.
Metric   Namespace | oci_computeagent
Metric   Query | MemoryUtilization[1m].grouping(resourceDisplayName).mean()
Visualization | Line Chart
X-Axis   Data | aggregatedDatapoints.timestamp
Y-Axis   Data | aggregatedDatapoints.value
X-Axis   Title | Time
Y-Axis   Title | Memory   Utilization (%)
Series | dimensions.resourceDisplayName
Legend   Position | Bottom, if   available
Y-Axis   Scale | Linear
Y-Axis   Range | 0–100,   if the editor supports a manual range
Stacked | No, if   available


**Save or apply** the widget configuration.

<img width="1920" height="790" alt="step 3 8" src="https://github.com/user-attachments/assets/990dcb42-1bf8-4c8f-ad32-1bf7886a323f" />

<img width="1920" height="787" alt="step 3 9" src="https://github.com/user-attachments/assets/90401a54-11c6-4390-b191-aed256ac5c35" />


## 3.4 Save and Validate the Dashboard

1.	**Save the dashboard** and exit edit mode.

2.	Verify that both widgets are displayed: **CPU Utilization** and **Memory Utilization**.

3.	Confirm that the selected **time range** contains metric data.

4.	Verify that the widgets display data for the target **Compute instances**.

5.	Check that separate **series** appear for individual instances where supported by the metric dimensions and widget configuration.

6.	Hover over chart points or use the **Data Cursor**, if available, to inspect timestamps and utilization values.

7.	Confirm that CPU and Memory Utilization values are represented as **percentages**.

<img width="1920" height="1257" alt="step 3 10" src="https://github.com/user-attachments/assets/6c700c5f-08d4-4d6a-af73-af5d67d01fb4" />


# Step 4: Final Validation

After completing the lab, an **OCI Native Dashboard** named **Compute Fleet Performance Monitoring** should display two widgets:

1.	**CPU Utilization** – Displays CPU utilization metrics for the selected Compute instances.

2.	**Memory Utilization** – Displays memory utilization metrics for the selected Compute instances.

The dashboard provides a **centralized view** of the available resource utilization metrics over the selected time range, helping administrators 
monitor the performance of multiple Compute instances.


<img width="1920" height="1158" alt="step 3 11" src="https://github.com/user-attachments/assets/5d44887e-92b5-4c7d-8951-2d7d89724a16" />


# Step 5: Troubleshooting

Issue | Troubleshooting   Steps
-- | --
No metrics   are displayed | Verify that Compute   Instance Monitoring is enabled and running. Check the compartment,   namespace, query, and time range.
Only one   VM appears | Verify that   all target VMs are included in the selected compartment or scope and that   each VM is publishing metrics.
Legend   displays OCIDs instead of VM names | Check whether   dimensions.resourceDisplayName is available in the Series selector. If   unavailable, dimensions.resourceId may display OCIDs.
CPU widget   is blank | Verify the CpuUtilization   query, selected namespace, compartment, time range, and Series settings.
Memory   widget is blank | Verify the MemoryUtilization   query, selected namespace, compartment, time range, and Series settings.
User   cannot create or view the dashboard | Ask the tenancy   administrator to verify dashboard and Monitoring IAM permissions   and their scope.
Plugin is   not running | Check the Compute   Instance Monitoring plugin configuration and Oracle Cloud Agent   status on the target VM.


