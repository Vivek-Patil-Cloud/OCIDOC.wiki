# OCI Cloud Advisor 

## 1. What is Cloud Advisor?

**OCI Cloud Advisor is an OCI service that analyzes resources in an OCI tenancy and provides recommendations** to improve **cost, performance, and 
high availability**.

It reviews resource usage and configuration and identifies opportunities for optimization.



## 2. Why do we use Cloud Advisor?

We use Cloud Advisor to:

* **Reduce unnecessary cloud costs** 

* **Improve resource performance** 

* **Improve high availability** 

* Identify **underutilized resources** 

* Optimize OCI resource utilization 


## 3. How does Cloud Advisor analyze resources?

Cloud Advisor analyzes the **configuration and usage of OCI resources** and identifies optimization opportunities.

The general flow is:

```Analyze Resources → Identify Opportunity → Generate Recommendation → Review → Implement → Verify```

As an administrator, I first review the recommendation and affected resource before making any change.



## 4. What are the three main recommendation categories?

Cloud Advisor mainly provides recommendations in three categories:

**Cost Management**

Helps identify opportunities to **reduce cloud costs**.

**Performance**

Helps identify resources that can be **optimized for better performance**.

**High Availability**

Helps identify configuration changes that can **improve fault tolerance and availability**.



## 5. What are some examples of Cloud Advisor recommendations?

Examples include:

•	**Rightsize compute instances** 

•	**Delete unattached block volumes** 

•	**Enable performance auto-tuning for detached boot volumes** 

•	**Enable object lifecycle management** 

•	**Improve fault tolerance** 

•	**Enable monitoring on compute instances** 

The available recommendations depend on the resources and configuration in the tenancy.


## 6. What is the difference between Pending and Implemented status?

**Pending** means Cloud Advisor has identified a recommendation that has not yet been remediated.

**Implemented** means the recommended change has been applied and Cloud Advisor has recognized the remediation.

The status may not always change immediately after a manual change because Cloud Advisor may need to refresh its recommendation data.



## 7. What is Fix-it / Implement selected?

For supported recommendations, Cloud Advisor provides an **Implement selected** option.

I select the affected resource and click **Implement selected**.

This starts the **Fix-it flow**, where I can review and confirm the recommended change.

So, **Fix-it is the implementation flow**, while **Implement selected** is the Console option used to start that flow.



## 8. What is the difference between Fix-it and Manual implementation?

There are two ways to implement a recommendation:

**Fix-it implementation:**

```Select Resource → Implement selected → Review → Confirm → Monitor → Verify```

Cloud Advisor performs the supported configuration change.

**Manual implementation:**

If **Implement selected** is not available, I go to the respective OCI service and manually apply the recommended configuration.

After manual implementation, I verify the resource and Cloud Advisor status.



## 9. What is a Work Request?

A **Work Request** is used to track the progress of an asynchronous OCI operation.

After implementing a supported recommendation, I check the associated Work Request, if one is created.

Typical status flow:

```Accepted → In Progress → Succeeded```

If it fails, I check the Work Request error details to understand the reason.



## 10. How do you validate a recommendation after implementation?

After implementation, I perform three main checks:

1.	**Check the Work Request status**, if applicable. 

2.	**Verify the resource configuration** from the respective OCI service. 

3.	**Return to Cloud Advisor and check the recommendation status.** 

This confirms that the recommended configuration has actually been applied.



## 11. Practical Example – Detached Boot Volume Auto-Tune

In my OCI environment, Cloud Advisor generated the recommendation:

```Enable performance auto-tuning for detached boot volumes```

First, I opened the recommendation and reviewed the **affected resources**.

I selected:

```amazon_app_server_backup (Boot Volume)```

Before implementation, I verified:

•	**State:** Available 

•	**Detached volume auto-tune:** Off 

The Implement selected option was available.

I selected the boot volume and clicked **Implement selected**. This started the **Fix-it flow**.

I reviewed and confirmed the recommended change.

After the implementation, I went to the Boot Volume details and verified:

```Detached volume auto-tune: On```

Finally, I returned to **Cloud Advisor** and checked the recommendation status.



# Practical Lab 

## Prerequisite – IAM Policies

**Cloud Advisor requires appropriate IAM permissions** to view recommendations and resource details. First, check whether the required policies 
already exist. If not, add the required policies.

**1. optimizer-api-family**

For general Cloud Advisor access:

```
Allow group <group_name> to manage optimizer-api-family in tenancy
```

A policy granting access to **optimizer-api-family automatically includes access to optimizer-resource-metadata**.

The same permission can also be granted at compartment level:

```
Allow group <group_name> to manage optimizer-api-family in compartment <compartment_name>
```


**2. optimizer-resource-action**



If an existing policy uses **optimizer-resource-action**:

```
Allow group <group_name> to manage optimizer-resource-action in compartment <compartment_name>
```

then an additional policy is required to view **resource metadata**:

```
Allow group <group_name> to manage optimizer-resource-metadata in compartment <compartment_name>
```

Resource metadata can also be granted at tenancy level:

```
Allow group <group_name> to manage optimizer-resource-metadata in tenancy
```

**Important:** Always check the existing policies first. If ```optimizer-api-family``` access is already granted, a separate ```optimizer-
resource-metadata``` policy is generally not required. These policy examples are based on **Oracle Cloud Advisor official documentation**.


## Steps-by step Guide 

### Step 1: Open Cloud Advisor

Go to OCI Console: **Navigation Menu → Governance & Administration → Cloud Advisor → Recommendations**


<img width="959" height="396" alt="step 1" src="https://github.com/user-attachments/assets/f4b689ff-a0ad-4e53-87a9-1017d5f151cd" />


### Step 2: Check the Recommendations

Review each recommendation based on these columns:

* **Recommendation type** – The recommended action identified by Cloud Advisor. 

* **Count** – Number of resources affected by the recommendation. 

* **Service** – OCI service associated with the recommendation. 

* **Category** – Recommendation category, such as **Cost Management, Performance, or High Availability**. 

* **Estimated monthly savings** – Estimated monthly cost savings from implementing the recommendation, when applicable. 

* **% of monthly bill** – Estimated savings as a percentage of the monthly bill. 

* **Importance** – Importance level of the recommendation. 

* **Status** – Current status of the recommendation, such as **Pending** or **Implemented**.

Recommendations in Cloud Advisor mainly fall into these categories:

1.	**Cost Management** 

2.	**Performance**

3.	**High Availability** 

Identify a **suitable Pending recommendation** for remediation.



**For this implementation, the selected recommendation is:**

**```Enable performance auto-tuning for detached boot volumes```**

* **Service:** Block Storage

* **Category:** Performance

Click the **Recommendation type** to open its details.


<img width="1846" height="1653" alt="step 2 " src="https://github.com/user-attachments/assets/1cccbc9a-87a5-4cf2-8fc0-c9fadfdac2b0" />


### Step 3: Open the Recommendation and Review Affected Resources

Click the **Enable performance auto-tuning for detached boot volumes** recommendation to open its details page.


Review the recommendation details and open the **Resource recommendations** section.

Review the affected boot volumes and their current status.

For this implementation, I select:

**```amazon_app_server_backup (Boot Volume)```**

Before proceeding, verify that the selected resource is **Available** and is the correct boot volume.


<img width="1835" height="1080" alt="step 3" src="https://github.com/user-attachments/assets/a7e7d4ef-197c-4389-9bee-4ba26bca4e94" />


Then proceed to the next step to verify its current configuration and implementation options

### Step 4: Verify the Boot Volume Configuration

Navigate to: **Navigation Menu → Storage → Block Storage → Boot Volumes**

Locate and open:

**```amazon_app_server_backup (Boot Volume)```**

**Verify the current configuration:**

* **State:** Available 

* **Size:** 50 GB 

* **Default Performance:** 10 VPU/GB 

* **Auto-tuned Performance:** — 

* **Cross-region Replication:** Off 

* **Detached Volume Auto-tune:** Currently not enabled 

This confirms the **existing configuration before implementing the Cloud Advisor recommendation**.

The important setting for our selected Cloud Advisor recommendation is:

**```Detached volume auto-tune: Off```**

Therefore, this boot volume currently matches the condition identified by the Cloud Advisor recommendation **Enable performance auto-tuning for 
detached boot volumes**.


<img width="1839" height="2019" alt="step  4" src="https://github.com/user-attachments/assets/5a8d9884-e174-42d6-8636-2502ee6273bb" />


Now we can proceed to the next step and **enable Detached volume auto-tune**.



### Step 5: Implement the Recommendation

In the **Resource recommendations** section:

1.	Select **amazon_app_server_backup (Boot Volume)**. 

2.	Click **Implement selected**. 

3.	Cloud Advisor will open the implementation/confirmation screen. 

4.	Review the resource shown: 

* **Resource:** amazon_app_server_backup (Boot Volume) 

* **Volume type:** Boot 

* **Region:** US West (Phoenix) 

5.	Confirm that this is the correct resource. 

6.	Proceed with **Implement/Confirm**. 

**Do not use Postpone selected or Dismiss selected**, because our objective is to remediate this recommendation.

<img width="889" height="283" alt="step 5 1 " src="https://github.com/user-attachments/assets/a23f3874-354e-40a2-8485-b64b183835aa" />

<img width="770" height="370" alt="step 5 2 " src="https://github.com/user-attachments/assets/04b9808a-feea-43b5-947d-a7b36be69b30" />


### Step 6: Check the Implementation Status

After clicking **Implement**, check the implementation status displayed by Cloud Advisor.

If a **Work Request** is created, open it and verify its status.

Expected status flow:

**```Accepted → In Progress → Succeeded```**

* If the status is **Succeeded**, the remediation has been completed successfully. 

* If it is **In Progress**, wait until it completes. 

* If it is **Failed**, open the Work Request details and check the error message.

<img width="919" height="292" alt="step 6 " src="https://github.com/user-attachments/assets/d8e29cc2-6133-4b42-8f1c-b692a226cd5e" />


### Step 7: Verify the Boot Volume Configuration

After the implementation is completed successfully, verify the actual boot volume configuration.

Navigate to: **Navigation Menu → Storage → Block Storage → Boot Volumes**

Open:

**amazon_app_server_backup (Boot Volume)**

Under **Auto-tuned performance policies** 

verify:

* **Detached volume auto-tune:** **On** 

* **Performance based auto-tune:** **Off** — no change required 

Also confirm that the boot volume is still **Available**.

If **Detached volume auto-tune = On**, the Cloud Advisor recommendation has been successfully applied to the resource.

<img width="1813" height="1407" alt="step 7" src="https://github.com/user-attachments/assets/a38d41f0-575d-41aa-b50b-2248894f3ebf" />


### Step 8: Verify the Recommendation Status in Cloud Advisor

Return to:

**Recommendations**

Open:

**Enable performance auto-tuning for detached boot volumes**

Go to **Resource recommendations** and check:

**amazon_app_server_backup (Boot Volume)**

Verify the **Status** of the resource.

If the implementation was successful, the recommendation should eventually move from **Pending** to **Implemented**.

If it still shows **Pending** immediately after implementation, this does not necessarily mean the remediation failed. Cloud Advisor may need to 
refresh its recommendation data before the status changes.


<img width="1822" height="975" alt="step 8" src="https://github.com/user-attachments/assets/30c7ac58-05fe-4a76-984c-9db3367a3e15" />


After this verification, we can record the **final result** of the implementation.

### Step 9 : Record the Remediation Result

Record the completed Cloud Advisor remediation for operational documentation.



Item | Details
-- | --
Recommendation | Enable performance auto-tuning for detached boot   volumes
Service | Block Storage
Resource | amazon_app_server_backup (Boot Volume)
Previous Setting | Detached volume auto-tune: Off
New Setting | Detached volume auto-tune: On
Implementation | Cloud Advisor – Implement selected
Validation | Boot Volume configuration verified
Recommendation Status | Implemented / Pending refresh

This completes the **Cloud Advisor recommendation implementation and validation** process.


## Interview Answer: How have you used Cloud Advisor?

**I have used OCI Cloud Advisor to identify optimization opportunities for OCI resources.** First, I review the **available recommendations** and 
check the **recommendation type, affected resources, importance, status, and expected benefit**. Then I verify the **current configuration** of 
the affected resource. If the **Implement selected** option is available, I select the resource and start the **Fix-it flow**. I review and 
confirm the **recommended change** and monitor the **Work Request**, if applicable. After implementation, I verify the **resource configuration** 
and check the **Cloud Advisor recommendation status**.

**For example, I worked on the ‘Enable performance auto-tuning for detached boot volumes’ recommendation.** I selected the **affected boot volume**, verified that **Detached volume auto-tune was Off**, used **Implement selected**, confirmed the **recommended change**, and then verified that **Detached volume auto-tune was enabled**.