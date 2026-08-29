# OCI Dynamic Group + Vault Access Lab

## Dynamic Group?

An **OCI Dynamic Group** is an IAM feature that allows **OCI resources to be treated as IAM principals** based on predefined matching rules.

For example, Compute Instances can be dynamically included in a Dynamic Group based on attributes such as their compartment.

This allows resources to securely access OCI services **without using a human user's credentials or API keys**.



## Why Do We Need Dynamic Groups?

Suppose a Compute Instance needs to access an OCI service such as:

•	**OCI Vault**

•	**Object Storage**

•	**Monitoring**

•	**Autonomous Database**

•	**Other OCI resources**

We should not store a user's OCI API key on the Compute Instance.

**Instead, we can use:**

```
Compute Resource
       ↓
Instance Principal
       ↓
Dynamic Group
       ↓
IAM Policy
       ↓
OCI Resource
```

This provides a more secure and manageable authentication and authorization model.



## How Does a Dynamic Group Work?

A Dynamic Group mainly works with two IAM concepts:

**Matching Rule**

Defines **which resources belong to the Dynamic Group**.

**IAM Policy**

Defines **what those resources are allowed to do**.

The overall concept is:

```
Matching Rule
      ↓
Dynamic Group Membership
      ↓
IAM Policy
      ↓
Permission
```

## Dynamic Group Matching Rules

When creating an OCI Dynamic Group, you can define matching rules using two options:

1.	**Match any rules defined below**

2.	**Match all rules defined below**

These options determine how multiple matching rules are evaluated.

### 1. Match Any Rules Defined Below

Match Any means:

If **at least one** of the defined rules matches, the resource becomes a member of the Dynamic Group.

It works like an **OR** condition.

**Example**

Suppose we define:

```
instance.compartment.id = '<COMPARTMENT_A_OCID>'

and

instance.compartment.id = '<COMPARTMENT_B_OCID>'
```

with **Match Any.**

**The logic is:**

Rule 1 OR Rule 2

**Therefore:**

```
Instance in Compartment A → Member ✅

Instance in Compartment B → Member ✅

Instance in Compartment C → Not a member ❌
```

**Simple formula**

ANY = OR

**One matching rule is enough.**

### 2. Match All Rules Defined Below

**Match All** means:

**Every defined rule must match** for the resource to become a member of the Dynamic Group.

It works like an **AND** condition.

**Example**

Suppose we define:

```
instance.compartment.id = '<COMPARTMENT_OCID>'

and:

instance.id = '<INSTANCE_OCID>'
```

with **Match All.**

**The logic is:**

Rule 1 AND Rule 2

**Therefore:**


```
Correct Compartment
       +
Correct Instance
       ↓
Dynamic Group Member ✅
```


**If either condition fails:**

```
Correct Compartment
       +
Wrong Instance
       ↓
Not a member ❌
```

**Simple formula**

ALL = AND

**Every rule must match.**



**Important Point**


The matching rule determines **membership**, not permissions.


## Dynamic Group Membership

Dynamic Group membership is **dynamic and rule-based**.

Resources are not normally added like users are manually added to a user group.

Conceptually:

```
Resource
   ↓
Does it satisfy the matching rule?
   │
   ├── Yes → Member of Dynamic Group
   │
   └── No  → Not a member
```

Therefore, when a new resource satisfies the configured rule, it can become a member automatically.


## Instance Principal

**Instance Principal** allows a Compute Instance to authenticate to OCI services using the instance's own identity.

This eliminates the need to store an OCI user's API key on the server.

Conceptually:

```
Compute Instance
       ↓
Instance Principal
       ↓
OCI IAM
       ↓
Dynamic Group
       ↓
IAM Policy
       ↓
OCI Service
```

For example, an application running on a Compute Instance can use Instance Principal authentication to call OCI APIs.

## Authentication vs Authorization

**Authentication**

Who are you?

For a Compute Instance:

**Instance Principal** provides the resource identity used for authentication.

**Authorization**

What are you allowed to do?

**IAM Policy** provides the authorization.

**Dynamic Group**

Dynamic Group helps IAM determine:

**Which resources belong to this principal/group based on the matching rule?**

Therefore:

**Instance Principal →** Authentication

**Dynamic Group →** Resource membership/identity grouping

**IAM Policy  →** Authorization



## Dynamic Group vs User Group



User Group | Dynamic Group
-- | --
Contains IAM users | Represents OCI resources
Membership is user-based | Membership is rule-based
Used for user access | Used for resource/workload access
Example: Cloud Admin users | Example: Compute Instances


**Simple way to remember:**

**User Group =** Who are the users?

**Dynamic Group =** Which OCI resources match the rule?


## Common Use Cases

Dynamic Groups are commonly used when OCI resources need to access other OCI services without storing user credentials.

**Compute → Vault**

Application retrieves secrets from OCI Vault.

```
Compute
   ↓
Dynamic Group
   ↓
IAM Policy
   ↓
Vault
```

**Compute → Object Storage**

Application uploads or downloads objects.



```
Compute
   ↓
Dynamic Group
   ↓
IAM Policy
   ↓
Object Storage
```

**Compute → Monitoring**

Application or instance performs permitted Monitoring operations.

```
Compute
   ↓
Dynamic Group
   ↓
IAM Policy
   ↓
Monitoring
```

## Principle of Least Privilege

Dynamic Groups should be combined with **least-privilege IAM policies.**

Avoid giving a Dynamic Group more access than required.

For example, if an application needs access to only one specific secret, it is better to restrict the policy to that required resource rather than 
giving broad access to all secrets.

Conceptually:

**Bad:** Dynamic Group → All Vault Secrets



**Better:** Dynamic Group → Required Secret Only

This reduces the impact if a resource or application is compromised.

```
Allow dynamic-group VaultAccessDG to read secret-bundles in compartment SECURITY-COMPARTMENT where target.secret.id = '<SECRET_OCID>'
```

### Benefits

Dynamic Groups provide several security advantages:

•	No need to store OCI user API keys on Compute Instances. 

•	Access is based on the resource's OCI identity. 

•	Permissions are centrally managed through IAM Policies. 

•	Membership can be automatically determined through rules. 

•	Supports automation and scalable workloads. 

•	Works well with the principle of least privilege. 

•	Reduces dependency on individual human users. 


## What Happens When a Resource Changes?

Because membership is rule-based, changes to a resource can affect its Dynamic Group membership.

For example:

```
Resource
   ↓
Matches Rule
   ↓
Dynamic Group Member
```
If the resource no longer satisfies the rule:

```
Resource
   ↓
Doesn't Match Rule
   ↓
Not a Dynamic Group Member
```

Therefore, Dynamic Group membership should be understood as **attribute/rule based**, rather than manually maintained membership.

## Important Terms to Remember


**Dynamic Group**


A logical IAM grouping of OCI resources based on matching rules.

**Matching Rule:**

Defines which resources qualify for membership.

**Instance Principal:**

Allows a Compute Instance to authenticate using its own OCI resource identity.

**IAM Policy:**

Defines what the Dynamic Group members are allowed to access or perform.

**Resource Principal:**

A broader concept where an OCI resource uses its own identity to make authorized API calls.



## The Core Concept

Keep these **three points** in mind:

```
Matching Rule
      ↓
Determines WHO is a member


Instance Principal
      ↓
Provides resource authentication


IAM Policy
      ↓
Determines WHAT the resource can access
```

**full flow:**

```
OCI Resource
      ↓
Instance/Resource Principal
      ↓
Dynamic Group
      ↓
IAM Policy
      ↓
OCI Service
```

# Lab 

## Lab Objective

The objective of this lab is to allow Compute Instances in a particular OCI compartment to access an OCI Vault Secret using a Dynamic Group and Instance Principal authentication, without storing OCI user API keys on the Compute Instance.

## Existing Resources

•	Compartment: amazon_compute_and_storage_compartment

•	Compute Instance: amazon-app-server

## Lab Architecture

```
Compute Instance
       |
       | Instance Principal
       v
Dynamic Group: <Group_namae>
       |
       | IAM Policy
       v
OCI Vault: <Vault_name>
       |
       v
Secret: DB_PASSWORD
```

# Step-by-Step Guide

## Step 1: Create the Vault

**Navigate to: Identity & Security → Key Management → Vaults**

•	**Select the existing compartment**: amazon_compute_and_storage_compartment

•	**Click Create Vault**.

•	**Vault Name**: DG-Test-Vault

•	Keep the remaining settings at their default values where appropriate.


<img width="1833" height="870" alt="Create the Vault" src="https://github.com/user-attachments/assets/252cbd90-e0ad-40f6-84fe-091b24fbfa45" />


The Vault is created in the same compartment as the Compute Instance for this lab.

## Step 2: Create the Master Encryption Key

**Navigate to: DG-Test-Vault → Master Encryption Keys → Create Key**

•	**Key Name**: DG-Test-Encryption-Key

•	**Protection Mode**: Software

•	**Algorithm**: AES

•	**Length**: 256 bits


<img width="1818" height="920" alt="Create the Master Encryption Key" src="https://github.com/user-attachments/assets/a268c2ba-7896-4ef2-9b52-93ff996dc766" />


**Purpose**: The master encryption key is used to encrypt the Secret stored in the Vault.

## Step 3: Create the Secret

**Navigate to: DG-Test-Vault → Secrets → Create Secret**

•	**Secret Name**: DB_PASSWORD

•	**Vault**: DG-Test-Vault

•	**Encryption Key**: DG-Test-Encryption-Key

•	**Secret Generation**: Manual secret generation

•	**Secret Value**: TestPassword@123

•	**Cross-Region Replication**: OFF

•	**Auto Rotation**: OFF for this lab

<img width="1920" height="2703" alt="Secret-Management-Oracle-Cloud-Infrastructure-08-29-2026_12_43_PM" src="https://github.com/user-attachments/assets/f8a474e4-4d3b-4d9a-9acb-aaca8f8136dd" />


<img width="1836" height="885" alt="Create the Secret" src="https://github.com/user-attachments/assets/3c5c2c47-204b-4136-aa92-7b23ab916847" />


After creating the Secret, copy and save its Secret OCID. It is required for the testing step.

## Step 4: Create the Dynamic Group

**Navigate to: Identity & Security → Dynamic Groups → Create Dynamic Group**

•	**Name**: VaultAccessDG

•	**Description**: Dynamic group for compute instances to access Vault secrets

**Matching Rule:**

```
instance.compartment.id = '<COMPARTMENT_OCID>'
```

<img width="1920" height="1748" alt="Create the Dynamic Group 1" src="https://github.com/user-attachments/assets/039184d5-7c74-4d20-b726-bd0f6c3edb85" />

<img width="1835" height="902" alt="Create the Dynamic Group 2" src="https://github.com/user-attachments/assets/6666de83-ff7b-4720-806c-39e9aa61d030" />


Replace <COMPARTMENT_OCID> with the OCID of amazon_compute_and_storage_compartment. This rule makes Compute Instances in that compartment members 
of the Dynamic Group.

## Step 5: Create the IAM Policy

**Navigate to: Identity & Security → Policies → Create Policy**

•	**Policy Compartment**: amazon_compute_and_storage_compartment

•	**Policy Name**: DG-Vault-Access-Policy

•	**Description**: Allow Dynamic Group to read Vault secrets


**Policy Statement:**

```
Allow dynamic-group VaultAccessDG to read secret-family in compartment amazon_compute_and_storage_compartment
```

<img width="1920" height="1497" alt="Create the IAM Policy" src="https://github.com/user-attachments/assets/33a965d7-453c-4947-9ee3-a1d460e028d6" />


This policy grants the Dynamic Group permission to read secrets in the specified compartment.

## Step 6: Connect to the Compute Instance

SSH into the existing Compute Instance:

```
ssh opc@<PUBLIC_IP>
```

Verify that OCI CLI is installed:

```
oci --version
```

## Step 7: Test Vault Access Using Instance Principal

The **Compute Instance** should use** Instance Principal authentication**. **No ** **OCI user API key** is required for this test.

```
oci secrets secret-bundle get --secret-id "<SECRET_OCID>" --auth instance_principal
```


<img width="945" height="326" alt="Test Vault Access Using Instance Principal 2" src="https://github.com/user-attachments/assets/73e98628-0943-406e-9d74-795ab0bef212" />



Replace <SECRET_OCID> with the OCID of the DB_PASSWORD Secret.


## Step 8: Successful Test Result

The command successfully returned a JSON response containing the secret bundle.

```
"secret-bundle-content": {
  "content": "VGVzdFBhc3N3b3JkQDEyMw==",
  "content-type": "BASE64"
}
```

<img width="950" height="343" alt="Successful Test Result 1" src="https://github.com/user-attachments/assets/94e5bfa4-b412-4c4a-b82d-bfd81d8ccdb1" />


The returned content is Base64 encoded. Decode it for verification:

```
echo 'VGVzdFBhc3N3b3JkQDEyMw==' | base64 --decode
```

**Expected result:**

```
TestPassword@123
```


<img width="746" height="204" alt="Successful Test Result 2" src="https://github.com/user-attachments/assets/807599c5-3c88-49c1-a0dc-1c610dd5c673" />



## What We Successfully Validated

•	The Compute Instance authenticated using Instance Principal.

•	The Compute Instance matched the Dynamic Group based on the compartment OCID.

•	The IAM Policy granted the Dynamic Group permission to read the Secret.

•	The Compute Instance successfully retrieved the Secret Bundle from OCI Vault.

•	The Secret content was successfully decoded and verified.

## Role of Each Component


Component | Purpose
-- | --
Compute Instance | Requests access to the Vault Secret.
Instance Principal | Provides the Compute Instance with an OCI resource   identity for authentication.
Dynamic Group | Identifies Compute Instances that match the configured   rule.
Matching Rule | Defines which Compute Instances become members of the   Dynamic Group.
IAM Policy | Defines what the Dynamic Group is allowed to access.
Vault | Securely stores the Secret.
Master Encryption Key | Encrypts the Secret stored in the Vault.
Secret | Stores the sensitive value, such as a database password.


