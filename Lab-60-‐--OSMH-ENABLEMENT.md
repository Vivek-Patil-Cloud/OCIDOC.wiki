# OCI OS Management Hub — Complete Theory

## 1. Overview

**OS Management Hub** is an OCI service used to centrally **monitor, manage, patch, and maintain operating systems** across OCI, supported on-
premises, and supported third-party cloud environments.

It provides a centralized console to:

* Register and manage instances 

* Manage software sources 

* Apply OS updates and patches 

* Manage Groups and Dynamic Sets 

* Control staged content delivery using Lifecycle Environments 

* Schedule update jobs 

* Monitor update activity 

* Generate security and vulnerability reports 

In a production environment, OSMH helps administrators manage OS patching consistently across a large server fleet. 

**Interview answer**

OS Management Hub is an OCI service used for centralized operating system management and patching. It allows us to manage instances, software 
sources, updates, groups, dynamic sets, lifecycle environments, jobs, and reports from a centralized console.



## 2. Software Sources

A **Software Source** is a repository containing OS packages and module streams that OSMH makes available to managed Oracle Linux instances.

Software sources control **what software content is available to an instance**. 

**Main types**

** *Vendor Software Source** — Content provided by the OS vendor. 

* **Third-Party Software Source** — Repository provided by an independent software or hardware vendor. 

* **Private Software Source** — Customer-provided repository. 

* **Custom Software Source** — User-defined repository derived from vendor sources. 

* **Versioned Custom Software Source** — Immutable versioned content used with Lifecycle Environments. 

**Example**

If production servers should receive only approved BaseOS and UEK content, we can create a **Custom Software Source** containing the required 
repositories and attach it to the target instances or group.

**Interview answer**

Software Sources define the OS packages and module content available to managed Oracle Linux instances. We can use vendor sources for standard 
repositories and custom sources when we need controlled package content.



## 3. Groups

A **Group** is a collection of instances that are managed together for standard OS management tasks. 

Groups are useful when we have a **defined set of servers** that should be managed together.

For example:

```
ol9-production-group
        |
        |-- osmh_demo_instance
        |
        |-- osmh_demo_instance_2
````

We can perform operations such as:

* Update instances 

* Schedule patching 

* Attach software sources 

* Monitor group activity 

* Generate group reports 

**Example**

If we have 20 application servers and the same security patch must be applied to all of them, we can create a Group and execute a Group-level 
update job.

**Interview answer**

I use an OSMH Group when I have a defined set of managed instances that need to be managed and patched together.



## 4. Dynamic Sets


A **Dynamic Set** is a collection of instances that is automatically maintained based on **predefined matching criteria**. 

Unlike Groups, instances are not manually maintained as members.

Conditions can include:

* Tags 

* Compartment 

* OS version 

* Architecture 

* Location 

* Status 

* Group 

* Reboot status 

* Instance name 

OSMH continuously evaluates the conditions and adds or removes instances as their attributes change. 

**Important point**

For scheduled jobs, Dynamic Set membership is evaluated **at runtime**, so the target instances can change between job creation and execution. 

**Interview answer**

I use a Dynamic Set when I want OSMH to automatically identify target instances based on defined criteria instead of manually maintaining a fixed 
list of instances.



## 5. Lifecycle Environments

A **Lifecycle Environment** is a user-defined pipeline used to deliver **versioned OS content through ordered stages**. 

A typical production workflow can be:

```
Development
     ↓
   Test
     ↓
 Production
```

You create a **versioned custom software source**, assign instances to lifecycle stages, and promote the versioned content through those stages.

OSMH supports a maximum of **five stages**, with a minimum of two stages required. 

**Example**

Suppose the monthly patch release is:

```Monthly-2026.09```

We can:

**```Development → Test → Production```**

After validating the update in Development, promote the same versioned content to Test and then Production.

**Important difference**

Lifecycle Environment is suitable when you need **controlled, staged, versioned content delivery**.

If you need more flexible package/update management, Oracle recommends using **Groups and Custom Software Sources** instead. 

**Interview answer**

Lifecycle Environments are used for controlled and staged deployment of versioned OS content, typically moving updates through stages such as 
Development, Test, and Production.



## 6. Instances

An **Instance** in OSMH is an OS installation that has registered with the service. It can be an OCI Compute instance, supported on-premises 

server, or supported third-party cloud instance. 

After registration, OSMH can collect information such as:

* Hostname 

* OS vendor/version 

* Architecture 

* Installed packages 

* Available updates 

* Available errata 

* Kernel version 

* Ksplice effective kernel version 

* System uptime 

The OSMH agent communicates with the service and reports information and job results. 

**OCI Instance**

For OCI Compute instances, OSMH uses the **Oracle Cloud Agent**.

**Non-OCI Instance**

For on-premises or third-party cloud environments, OSMH can use the **Management Agent** and optionally a **Management Station**. 

**Interview answer**

An OSMH managed instance is an operating system installation registered with OS Management Hub. Once registered, we can centrally monitor its 
inventory, updates, packages, and patching operations.



## 7. Events

**Events** track changes and activities associated with OSMH resources. 

There are two related concepts:

**OS Management Hub Events**

These are events reported inside OSMH and can help identify:

* Instance changes 

* Reboots 

* Errors 

* Management operations 

**OCI Events**

OSMH resources can also emit events to the **OCI Events service**.

These events can be used with OCI Events rules and actions to create automated workflows. 

**Example**

A scheduled job completes and generates a relevant event. An OCI Events rule can be configured to trigger an automated downstream action.

**Interview answer**

OSMH Events help us track changes and activities within the service, while OCI Events can be used to build automation based on events emitted by 
OSMH resources.



## 8. Jobs

A **Job** represents an action that OSMH performs against one or more managed instances. 

Examples include:

* Installing updates 

* Updating packages 

* Attaching software sources 

* Managing instances 

* Running scheduled update operations 

Jobs can be:

* **Immediate** — Runs the update operation **immediately after the job is created**, without waiting for a predefined maintenance window. 

* **Scheduled** — Runs the update operation at a **specified date and time**, allowing patching to be aligned with a planned maintenance 
window. 

When a job runs, OSMH dispatches the required work to the target instance.

**Real-time workflow**

```
Select Target
     ↓
Select Updates
     ↓
Create Job
     ↓
Work Request
     ↓
Execution
     ↓
Success / Failure
```
**Interview answer**

Jobs are the execution mechanism in OSMH. I can use them to apply updates or perform management operations against an instance, Group, or other supported target.

## 9. Reports

OSMH provides reports to give administrators visibility into **patch status, vulnerabilities, and instance activity**.

Important reports include:

**Security Updates Report**

Shows whether instances are up to date with security patches and provides related advisory information. 

**Bug Updates Report**

Shows the status of bug-fix updates across instances. 

**Vulnerability Report**

For Oracle Linux, it provides:

* Security advisories 

* CVEs 

* Description 

* Issue date 

* Affected packages 

**Change History**

Shows changes made to an instance, including date/time and information about the work performed. 

**Real-time use**

Before a maintenance window, an administrator can review the Security Updates Report to identify servers that require security patches.



## 10. Profiles

A **Profile** defines how an instance initially registers with OSMH. An instance registers with **one profile**, and the same profile can be used 
to register multiple instances. 

A profile can define:

* OS vendor 

* OS version 

* Architecture 

* Software sources 

* Group 

* Lifecycle Environment 

OSMH supports different profile types such as:

** *Software Source Profile** 

* **Group Profile** 

* **Lifecycle Environment Profile** 

**Important point**

Profiles are **location-specific**. An OCI profile cannot be used for a non-OCI instance and vice versa. 

**Interview answer**

A Registration Profile standardizes how an instance is onboarded into OSMH. It can define the required software sources, group, or lifecycle 
environment for the instance.



## 11. Entitlements

**Entitlements** are credentials that provide access to **restricted software content**. 

For example, some Oracle Linux content requires an appropriate support entitlement.

For Oracle Linux, a **Customer Support Identifier (CSI)** associated with an Oracle Linux Premier Support subscription can be used to unlock 
restricted software sources such as applicable Ksplice content. 

**Simple flow**
```
Subscription / Entitlement
          ↓
Add Entitlement to OSMH
          ↓
Restricted Software Source Unlocked
          ↓
Add Source to OSMH
```

**Interview answer**

Entitlements provide credentials required to access restricted OS software content. For example, an Oracle Linux support entitlement can be used to unlock applicable restricted software sources.

## 12. Management Stations

A **Management Station** is used for **on-premises or supported third-party cloud instances**.

It performs two important functions:

1. Acts as a **network proxy** between managed instances and OSMH. 

2. Acts as a **local mirror** for Oracle Linux software sources. 

**Architecture**

```
On-Premises Instances
        |
        | Local network
        ↓
Management Station
        |
        | HTTPS / TCP 443
        ↓
OS Management Hub
        |
        ↓
OCI
```

This can reduce bandwidth consumption because package transfers for patching can remain local to the data center. 

**Important**: Management Stations are not used for OCI instances. 

**Example**

If an organization has 100 Oracle Linux servers in an on-premises data center, a Management Station can mirror the required repositories locally 
and distribute package content to those servers.

**Interview answer**

A Management Station is used for on-premises or third-party cloud environments. It acts as a network proxy and local software repository mirror, 
allowing managed instances to communicate with OSMH and obtain package content efficiently.


## 13. Monitored Resources

**Monitored Resources** is associated with **Resource Discovery and Monitoring** and provides visibility into supported applications running on 
Compute instances. 

It can provide application-level monitoring information such as:

* Current state 

* CPU utilization 

* Memory utilization 

Supported applications include examples such as:

* WebLogic Server 

* Oracle HTTP Server 

* Apache HTTP Server 

* Tomcat 

* Oracle Database 

* Oracle DB Listener 

* MySQL 

Monitoring can be viewed from:

* A specific Compute instance 

* Across multiple Compute instances within a compartment 

**Interview answer**

Monitored Resources provides application-level visibility for supported applications running on Compute instances, including information such as 
application state, CPU utilization, and memory utilization.



## Quick Revision — All OSMH Components


OSMH   Component | Primary   Purpose
-- | --
Overview | Central   dashboard for OSMH environment
Software   Sources | Control   available OS packages and repositories
Groups | Manage a   defined set of instances
Dynamic   Sets | Automatically   select instances using criteria
Lifecycle   Environments | Staged   delivery of versioned OS content
Instances | Registered   and managed operating systems
Events | Track OSMH   and resource changes
Jobs | Execute OS   management operations
Reports | Analyze   patch, security, vulnerability, and activity status
Profiles | Standardize   instance registration
Entitlements | Unlock   restricted software content
Management   Stations | Proxy and   repository mirror for non-OCI environments
Monitored   Resources | Monitor   supported applications on Compute instances

# Step-by-Step Guide 

**Note:** **Groups** and **Dynamic Sets** are primarily used for centralized multi-instance management. For a single managed instance, updates can 
be performed directly at the instance level without creating a **Group** or **Dynamic Set.**

## Multi-Instance Patch Management 

This lab demonstrates centralized patch management for **multiple OSMH-managed instances**. The environment is configured to support two instance-
targeting approaches: **Group-based management** and **Dynamic Set-based management**.



### Step 1 — Run Policy Advisor from OSMH Overview

1. Open **OCI Console → Observability & Management → OS Management Hub → Overview**. 

2. Under **Page Scope**, select the required compartment: ```**amazon_compute_and_storage_compartment** ```

3. On the Overview page, locate **You might have a policy issue** and click **Run Policy Advisor**. 

4. Policy Advisor evaluates the current configuration and identifies the required **user groups, dynamic group, and IAM policies** for OSMH. 

5. We do **not** manually create these resources. Policy Advisor creates the required resources through its setup workflow. 

6. Continue through **Review Current Setup → Review Groups and Policies → Setup** and confirm the configuration when prompted. 

<img width="957" height="403" alt="go to osmh" src="https://github.com/user-attachments/assets/c77e9bf6-a415-4936-9f1f-52087979fd71" />

<img width="948" height="392" alt="osmh policy advisor " src="https://github.com/user-attachments/assets/2ba9edbf-e06f-40c8-9dcc-36c72b4658f5" />

<img width="1024" height="1536" alt="policy advisor " src="https://github.com/user-attachments/assets/0b31946e-73bd-4a6e-a003-f2778ae38a81" />


<img width="479" height="158" alt="policy setup final click " src="https://github.com/user-attachments/assets/f4947b8e-0a69-406d-a8e1-f7eed086bf94" />

### Step 2 — Verify OSMH Groups, Dynamic Group, and IAM Policy

After completing the **Policy Advisor Setup**, verify that the required IAM resources were created successfully.

**2.1 Verify User Groups**

1. Go to **Identity & Security → Domains → Groups**. 

2. Select the appropriate **Identity Domain**. 

3. Verify: 

* osmh-admins 

* osmh-operators 

4. Open **osmh-admins** and verify that your OCI user is a member. 

5. **osmh-admins** provides users with permissions to manage OSMH resources. 

6. **osmh-operators** provides users with the required operational/read access to OSMH resources. 

<img width="1823" height="1413" alt="step 2 1  Verify User Groups" src="https://github.com/user-attachments/assets/7c21812a-36d2-475d-a32c-81ee7738b60e" />


**2.2 Verify Dynamic Group**

1. Go to **Identity & Security → Domains → Dynamic Groups**. 

2. Open **osmh-instances**. 

3. Verify the matching rule for the selected compartment: 

```

ALL {instance.compartment.id='<COMPARTMENT_OCID>'}

```

4. This rule dynamically includes OCI Compute instances from the specified compartment. 

5. Instances are **not manually added** to the dynamic group; membership is determined by the matching rule. 

**Important:** Dynamic Group membership does not automatically extend to child compartments. If OSMH-managed instances are deployed in another 
child compartment, the required configuration must also be established for that compartment.


<img width="1830" height="857" alt="step 2 2  Verify Dynamic Group" src="https://github.com/user-attachments/assets/d5bc32b6-860b-43d1-9ecd-cc3a2b6d2b20" />


**2.3 Verify IAM Policy**

1. Go to **Identity & Security → Policies**. 

2. Select the appropriate compartment. 

3. Open **osmh-policies**. 

4. Verify the statements created by Policy Advisor. 

5. Confirm permissions for: 

* **osmh-admins** → manage OSMH resources 

* **osmh-operators** → required operational access 

* **osmh-instances** → OSMH managed-instance interaction 

* Required **Resource Discovery and Monitoring** permissions 

For managed OCI instances, verify the required permission based on:

```

Allow dynamic-group osmh-instances to {OSMH_MANAGED_INSTANCE_ACCESS}

```

with the appropriate compartment and conditions.


<img width="1818" height="672" alt="step 2 3 Verify IAM Policy" src="https://github.com/user-attachments/assets/90d6b289-f703-49c7-9a76-ca61ae0b0d3c" />


### Step 3 — Add Vendor Software Source

1. Go to **OS Management Hub → Software Sources**. 

2. Click **Add Vendor Software Source**. 

3. Select the required **Oracle Linux** vendor software source. 

4. Select the required **Oracle Linux 9 (x86_64)** repositories: 

* **BaseOS Base** — provides core operating-system packages and dependencies. 

* **UEK** — provides Oracle Linux Unbreakable Enterprise Kernel packages. 

* **Ksplice Userspace** — provides supported zero-downtime userspace updates. 

5. Select the required compartment. 

6. Review the configuration and click **Add**. 

7. Verify that the software source reaches **Active** status. 

<img width="1919" height="1491" alt="step 3 2" src="https://github.com/user-attachments/assets/67fdf7ef-6dee-4479-aa86-93a49b66017f" />


<img width="899" height="347" alt="step 3 verify " src="https://github.com/user-attachments/assets/3c5ed2e8-db40-4108-8f25-1dd048a6d022" />


### Step 4 — Create a Custom Software Source

A **Custom Software Source** can be used when the environment requires controlled access to a specific set of repositories rather than the 
complete vendor repository content.

1. Go to **OS Management Hub → Software Sources**. 

2. Click **Actions → Create Custom Software Source**. 

3. Enter the required **Name** and **Description**. 

4. Configure: 

* **OS:** Oracle Linux 9 

* **Architecture:** x86_64 

5. Under **Software Sources**, select: 

* **BaseOS Base** 

* **UEK** 

6. Do not select **Ksplice Userspace** for this custom source if it is not required for the workload. 

7. Review the configuration and click **Create**. 

8. Verify that the custom software source is **Active**. 

<img width="1960" height="4199" alt="step 4 " src="https://github.com/user-attachments/assets/eccbee41-8a47-4cbe-a240-0feda46e1a36" />

<img width="1834" height="717" alt="step 4 verify" src="https://github.com/user-attachments/assets/eda41ca7-543e-4105-b64c-08c6342d7d42" />


### Step 5 — Create a Custom Registration Profile

1. Go to **OS Management Hub → Profiles**. 

2. Click **Create Profile**. 

3. Enter: 

* **Name:** 

* **Description:** 

* **Select Create in compartment:** 

4. Under **Profile instance type**, select **Oracle Cloud Infrastructure**. 

5. Configure: 

* **OS vendor:** Oracle 

* **OS version:** Oracle Linux 9 

* **Architecture:** x86_64 

6. Under **Profile type**, select **Software source**. 

7. Under **Software Sources**, select the required software source. 

8. Review and click **Create**. 

**Note:** The vendor repositories do not need to be selected separately if the selected custom software source already contains the required 
repositories.

<img width="960" height="322" alt="step 5 1 " src="https://github.com/user-attachments/assets/d3dd6084-ccff-4fef-9715-4a8544738159" />

<img width="1920" height="2291" alt="step 5 2" src="https://github.com/user-attachments/assets/c57685d3-8577-493d-8d28-decce9bf35f3" />

### Step 6 — Create Two OCI Compute Instances

For this multi-instance scenario, create or use two compatible Oracle Linux 9 OCI instances.

**Instance 1**

osmh_demo_instance

**Instance 2**

osmh_demo_instance_2

For both instances, use:

* **Oracle Linux 9** 

* **x86_64** 

* Required OCI compartment 

* Required VCN/subnet configuration 

* Official Oracle Linux platform image 



### Step 7 — Enable OSMH Agent on Both Instances

1. Go to **Compute → Instances**. 

2. Open **osmh_demo_instance**. 

3. Select the **Management** tab. 

4. Under **Oracle Cloud Agent**, locate **OS Management Hub Agent**. 

5. Click **⋯ → Enable** and set the profile. 

6. Repeat the same configuration for **osmh_demo_instance_2**. 


7. Wait for the OSMH Agent plugin to become **Enabled/Running**. 

<img width="1850" height="1622" alt="step 7 Enable OSMH Agent on Both Instances" src="https://github.com/user-attachments/assets/bb8ea044-18e0-4f6b-be1f-f20a82f5c34a" />

<img width="752" height="368" alt="step 7 2 " src="https://github.com/user-attachments/assets/01e3c493-d0d0-46bc-82e4-515893c6dc99" />

<img width="1836" height="2055" alt="step 7 3 verify" src="https://github.com/user-attachments/assets/83c99a53-274e-4dd8-b768-aae4164611dc" />

### Step 8 — Verify OSMH Registration

1. Go to **Observability & Management → OS Management Hub → Instances**. 

2. Select: **amazon_compute_and_storage_compartment** 

3. Verify both instances are listed: 

* osmh_demo_instance 

* osmh_demo_instance_2 

4. Verify that both instances have **Active** status. 

<img width="958" height="369" alt="step 8 " src="https://github.com/user-attachments/assets/5234a210-dd11-405f-b3f6-40d9da6b3258" />


### Step 9 — Verify Available Updates

1. Open **OS Management Hub → Instances**. 

2. Open each registered instance. 

3. Select the **Updates** tab. 

4. Review available updates under: 

* **Security** 

* **Bug fix** 

* **Enhancement** 

* **Other** 

5. Review package information such as **Package Name, Installed Version, Available Version, Architecture, Type, Advisory, and CVE 
information**, where available. 

6. Identify the updates required according to the environment's patching requirements. 

**Note:** This step is for **update assessment and validation**. No update is applied until an update operation is explicitly initiated.

<img width="1269" height="1239" alt="step 9 " src="https://github.com/user-attachments/assets/7867f946-96af-42a7-88c4-bafe0c061662" />


## Option 1 — Group-Based Multi-Instance Management

### Step 10 — Create an OSMH Group

A **Group** is appropriate when we have a **known and controlled set of compatible instances** that need to be managed together.

1. Go to **OS Management Hub → Groups**. 

2. Select the required compartment. 

3. Click **Create Group**. 

4. Enter: 

* **Group Name:**

* **Description:**



5. Configure the applicable 

* **Location**:Oracle Cloud Infrastructure or On-premises / Third-party cloud

**Note:** Select the **Location** based on where the managed instances are hosted — **OCI** for OCI Compute instances and **On-premises / 
Third-party cloud** for supported non-OCI environments.

* **OS vendor:**

* **OS version:** 

* **Architecture:**

6. Select the required software source. 

7. Attach: 

* osmh_demo_instance 

* osmh_demo_instance_2 

8. Review the configuration. 

9. Click **Create**. 

**Verify Group Membership**

Open **ol9-production-group** and verify that both instances are listed as group members.



<img width="1287" height="3174" alt="step 10 2 " src="https://github.com/user-attachments/assets/d0ebfa3b-4b07-4fab-8038-e5b4eae7d3e1" />

<img width="1842" height="873" alt="step 10 verify" src="https://github.com/user-attachments/assets/d392e27b-c755-450b-83df-d4e2689afb03" />


### Step 11 — Create a Group Update Job

1. Open **OS Management Hub → Groups**. 

2. Open **ol9-production-group**. 

3. Go to **Scheduled Jobs**. 

4. Click **Create Update Job**. 

5. Under **Run updates on targets**, select: **Immediately or Schedule run time**

* **Immediately** — to run the update now. 

* **Schedule run time** — to run it during a planned maintenance window. 

**For this lab:** Select **Immediately** to execute the update job right away and verify the update process. 

6. Enter **Work request name:**  and **Description:**

7. Select: 

* **Security** 

* **Bug fix** 

8. Verify the target is the **Group** rather than an individual instance. 


9. Review the configuration. 

10. Click **Create**. 

A common security patch is identified for multiple Oracle Linux servers. Instead of creating separate update jobs for each instance, the 
administrator targets the **OSMH Group** and executes one centralized update job.

<img width="917" height="148" alt="step 11 1 " src="https://github.com/user-attachments/assets/4f01fbc8-ec04-465a-ba1f-44aa6cf551f1" />

<img width="1920" height="2063" alt="step 11 2" src="https://github.com/user-attachments/assets/c0457d8e-15b1-4a44-a45c-0eaae95f3015" />

### Step 12 — Validate the Group Update Job

1. Open **ol9-production-group**. 

2. Go to **work request**. 

3. Open **ol9_group_update_job**. 

4. Verify: 

* **Type:** Update 

* **Target:** Group 

* **Status:** Succeeded 

* **% Complete:** 100% 

5. Review the associated work requests. 

6. Verify the update operation completed successfully for the targeted instances. 

7. Open each instance and verify the update status from the **Updates** tab. 

<img width="1835" height="1896" alt="step 12" src="https://github.com/user-attachments/assets/b8632d21-3c20-48e4-9dd8-8f2dbdd3bbcb" />


## Option 2 — Dynamic Set-Based Multi-Instance Management

### Step 13 — Create a Dynamic Set

A **Dynamic Set** is useful when the target instances should be selected **automatically based on defined matching criteria**, instead of 
maintaining a fixed list of instances.

1. Go to **OS Management Hub → Dynamic Sets**. 

2. Select the required compartment. 

3. Click **Create Dynamic Set**. 

4. Enter: 

* **Dynamic Set Name:**

* **Description:**



5. Define the required **matching criteria**. 

Depending on the environment, criteria can include:

* **Tags** — Filters instances based on specific **defined tags** assigned to the instances. 

* **OS version** — Selects instances based on their **operating system version**. 

* **Architecture** — Filters instances based on the **CPU architecture**, such as x86_64 or ARM64. 

* **Location** — Selects instances based on where they are hosted, such as **OCI or On-premises/third-party cloud**. 

* **Status** — Filters instances based on their current **OSMH management status**, such as Active. 

* **Group** — Selects instances that are members of a specific **OSMH Group**. 

* **Reboot status** — Filters instances based on whether a **reboot is required or not required**. 

* **Name** — Selects instances based on their **instance name**. 

6. Alternatively, configure the Dynamic Set to include instances from selected compartments. 

7. Use **Preview Dynamic Set Members**. 

8. Verify that the expected OSMH managed instances are automatically selected. 

9. Review and click **Create**. 

The Dynamic Set then identifies the matching managed instances based on the configured criteria.

**Verify Dynamic Set**

Verify that the Dynamic Set preview lists the expected OSMH-managed instances that belong to the selected Group, confirming that the matching 
condition is correctly identifying the target instances


<img width="1873" height="4499" alt="step 13 2 " src="https://github.com/user-attachments/assets/e76a0846-bc81-4f4c-9f08-a78878dd15b9" />

<img width="1839" height="1511" alt="step 13  3 verify" src="https://github.com/user-attachments/assets/4990eab0-a200-45f9-984d-27fddf154189" />


### Step 14 — Create a Dynamic Set Update Job

1. Open **OS Management Hub → Dynamic Sets**. 

2. Open:

**ol9-production-dynamic-set** 

3. Click **Create Update Job**. 

4. Configure the required 

* **Work Request Name** 

* **Description**. 

5. Select the required update categories: 

* **Security** 

* **Bug fix** 

6. Under scheduling, select: 

* **Immediately** for an immediate maintenance operation, or 

* **Schedule run time** for a planned maintenance window. 

7. If required, configure a **recurring schedule**. 

8. Review the dynamically selected target instances. 

9. Click **Create**. 

<img width="1839" height="178" alt="step 14" src="https://github.com/user-attachments/assets/6a33e0ac-4b92-4cd0-9aec-c3f449c1c2c9" />

<img width="1920" height="1853" alt="step 14 1" src="https://github.com/user-attachments/assets/e024f878-154e-45cc-9444-7ce8ba012151" />



### Step 15 — Validate the Dynamic Set Update Job

1. Open the Dynamic Set details. 

2. Go to **Jobs / Scheduled Jobs**. 

3. Open **ol9_dynamic_set_update_job**. 

4. Verify the job status and completion percentage. 

5. Review the associated work requests. 

6. Verify that the update operation completed successfully for the instances selected by the Dynamic Set. 

7. Open the affected instances and verify the update status from the **Updates** tab. 


<img width="1816" height="1895" alt="step 15" src="https://github.com/user-attachments/assets/024645db-bebe-4768-a1bc-1f5d3a25c4a1" />


