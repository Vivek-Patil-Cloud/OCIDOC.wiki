# Tags 

## What are Tags in OCI?

In Oracle Oracle Cloud Infrastructure, Tags are metadata labels that you attach to OCI resources to organize, manage, track, automate, and control 
cloud resources.

**A tag works like a label or identifier added to resources such as:**

•	Compute Instances 

•	Block Volumes 

•	Object Storage Buckets 

•	VCNs 

•	Load Balancers 

•	Databases 

•	Kubernetes Clusters 

•	Compartments 

## Why Tags are Important

**In real-time cloud environments, companies may have:**

•	Hundreds of servers 

•	Multiple teams 

•	Multiple environments 

•	Multiple projects 

**Without tags, it becomes difficult to:**

•	Identify resources 

•	Track costs 

•	Apply governance 

•	Automate operations 

Tags solve this problem.

**Example**

**Suppose a company has:**



Team | Environment | Resources
-- | -- | --
Dev Team | Development | 20 Compute   VMs
QA Team | Testing | 10 Databases
Production   Team | Production | 50 Servers

**Without tags:**

•	Difficult to know which resource belongs to whom. 

**With tags:**

•	Every resource can have labels like: 

o	Department=DevOps 

o	Environment=Production 

o	Project=BankingApp 

**Now OCI can easily:**

•	Filter resources 

•	Generate cost reports 

•	Apply policies 

•	Automate tasks 

## OCI Tag Architecture Flow

```
User Creates Resource

        |
        v
Apply Tags
        |
        v
OCI Stores Metadata
        |
        +------------------+
        |                  |
        v                  v
Cost Tracking         Resource Search
        |
        v
IAM Policies / Automation
```

## Types of Tags in OCI

**OCI provides mainly 2 types of tags:**


Type | Description
-- | --
Defined Tags | Predefined   and controlled tags
Free-form   Tags | Simple   key-value tags without strict control


### 1. Free-form Tags

**Free-form tags are simple:**

Key : Value

No namespace required.

**Example**

Project : BankingApp

Owner : Vivek

Environment : Dev

**Characteristics**



Feature | Details
-- | --
Easy to   create | Yes
Namespace   required | No
Governance | Weak
IAM control | No
Standardization | No
Good for   small environments | Yes

**Use Case**

**Small startup company:**

•	Few resources 

•	Small team 

•	No strict governance 

**They simply add:**

Team : Testing

**Advantages**

•	Very easy 

•	Quick implementation 

•	No setup needed 

**Disadvantages**

•	Typing mistakes possible 

•	No standardization 

•	Duplicate tags possible 

**Example:**

Env : Prod

Environment : Production

environment : production

All are treated differently.

### 2. Defined Tags

**Defined tags are:**

•	Pre-created 

•	Structured 

•	Controlled 

•	Governed by administrators 

**They use:**

Namespace.Key = Value

Defined Tag Architecture

**Structure:**

Tag Namespace → Tag Key → Tag Value

**Example:**

Operations.Environment = Production

**Where:**

Component | Meaning
-- | --
Operations | Namespace
Environment | Key
Production | Value


**Components of Defined Tags**

**A) Tag Namespace**


Namespace is a container for tag keys. It groups related tags together.

**Example**

**Company departments:**

Department | Namespace
-- | --
Finance Team | Finance
Security Team | Security
DevOps Team | DevOps

**Purpose**

**Namespaces help:**

•	Organize tags 

•	Avoid conflicts 

•	Improve governance 



**Example Without Namespace**

Environment=Prod

Another team may create:

Environment=Production

Confusion occurs.



**Example With Namespace**

DevOps.Environment=Prod

Finance.Environment=Budgeting

Now everything is organized.

**B) Tag Key**

The actual attribute name.


**Example**

**Inside DevOps namespace:**

Environment

Project

Owner



**C) Tag Value**

Actual assigned value.


**Example**

Environment = Production


**Defined Tags Features**

Feature | Supported
-- | --
Namespace | Yes
Governance | Strong
IAM Control | Yes
Cost Tracking | Yes
Standardization | Yes
Tag Defaults | Yes
Required Tags | Yes


**Cost Tracking Using Tags**

One of the biggest uses of tags.

**Example**

Company wants monthly billing by department.

**Tags:**

Finance.Department=Finance

DevOps.Department=IT

**OCI Cost Analysis can generate:**



Department | Monthly Cost
-- | --
Finance | ₹20,000
IT | ₹50,000


# Steps to Create Tag

## PART 1 — Create Tag Namespace

### Step 1:

Go to:

Menu → Governance & Administration → Tenancy Management → Tag Namespaces

<img width="974" height="341" alt="image" src="https://github.com/user-attachments/assets/ca9c4292-2258-428b-adde-5d4679b1e32b" />


### Step 2: 

Click Create Namespace

<img width="975" height="323" alt="image" src="https://github.com/user-attachments/assets/55dab0f0-b4e3-40fa-9809-23812b80f0e2" />


### Step 3:

 Enter Details

Select compartment

Namespace name

Description

Click create

<img width="975" height="381" alt="image" src="https://github.com/user-attachments/assets/df886c8e-d712-472f-a8b8-86025f8f89a2" />


 

## PART 2 — Create Tag Key Definition

### Step 1: 

Open Namespace
 
<img width="974" height="299" alt="image" src="https://github.com/user-attachments/assets/d833d07e-4583-4d4b-aba5-4881ba2b024e" />


### Step 2:

Click Create Tag Key Definition
 
<img width="974" height="640" alt="image" src="https://github.com/user-attachments/assets/d086dacd-242b-4745-8101-379ba7dde8bf" />


### Step 3:

Enter Tag Key Details

Name:

Description:

Always turn on **Cost tracking:**  Cost-tracking tags are passed to the billing system to allow you to filter your bill and view usage by tag.

Tag value

•	**Static Value:** A tag value type where the user manually types in a custom string to set the value for the tag key.

•	**A List of Values:** A tag value type where the user must select from a predefined drop-down list of specific options (such as prod, uat, 
test, or dev) to set the value for the tag key.

Click Create 


<img width="974" height="559" alt="image" src="https://github.com/user-attachments/assets/b723a329-cfd9-47ac-b794-f6968616b147" />

<img width="975" height="681" alt="image" src="https://github.com/user-attachments/assets/42dad48c-0f1c-41b0-a3d0-73cb962d972b" />

 


 

## PART 3 — Apply Defined Tags to Resource

### Step1:

Open Resource

Compute → Instances

Open instance.


Click Tags

 
<img width="973" height="391" alt="image" src="https://github.com/user-attachments/assets/a5967172-7028-480b-be1d-ec27a0098645" />



### Step 2: 

Under Tags

Click add 

 
<img width="974" height="401" alt="image" src="https://github.com/user-attachments/assets/57fefc21-cdc2-457e-8232-ffaf0d302bc9" />


### Step3:

Add Defined Tag

Select Namespace

Select Key 


Select Value

Click Add Tag

 
<img width="975" height="458" alt="image" src="https://github.com/user-attachments/assets/67c2981c-2921-41f8-b838-53423beb46a5" />

<img width="975" height="459" alt="image" src="https://github.com/user-attachments/assets/78ee3d51-3b28-46a7-a2fa-c9251cbc5084" />


 
