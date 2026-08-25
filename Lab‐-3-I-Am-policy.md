# IAM Policy:

An IAM Policy is a set of instructions that grants specific Groups permission to work with specific resources within specific Compartments. It is the "bridge" that connects the Who (Group) to the What (Verb/Resource) and the Where (Compartment).


## Statement:

Policy Statement is the actual line of code or text that grants permission. Every policy you create consists of one or more statements.
OCI enforces a limit of 500 statements along any single compartment path.

Example: 
```
Allow group [group name] to [verb] [resource-type] in compartment [compartment name] where [condition] (Where is optional)
```

**Allow group [group name]:**

Specifies the team of users who are receiving the permissions.

**Verb:**

A Verb is a keyword used in a Policy to define the level of power a group has. There are four main verbs:

•	Inspect: Can see that a resource exists.

•	Read: Can see the resource and its details.

•	Use: Can work with the resource (e.g., turn a server on).

•	Manage: Full control (e.g., create or delete the resource)

Verb | Access   Level | Capabilities
-- | -- | --
Inspect | Minimal | Ability to   list resources. You can see that a resource exists, but you cannot see   its detailed metadata or content 
Read | Limited | Includes Inspect   + the ability to see actual metadata and the resource itself. 
Use | Functional | Includes Read   + the ability to work with existing resources. You can start/stop an   instance or attach a volume, but you typically cannot create new ones or   delete them.
Manage | Administrative | Includes Use   + full control. This allows you to Create, Update, and Delete resources. This   is the highest level of access.

**[resource-type]:**


Identifies the specific cloud service (like servers or databases) the group can access.

**in compartment [compartment name]:**

Sets the logical boundary or folder where the group's power is limited.

**where [condition]:**

Adds an extra security rule that must be true for the access to be granted.

## Steps-by-step guide to create policy

### 1.Open the Navigation Menu(top-left corner ☰) and Navigate to Identity: Go to Identity & Security > Identity > Policies.

<img width="1912" height="784" alt="image" src="https://github.com/user-attachments/assets/cfb088c6-a8b6-40f7-9a81-9f7ddd089b57" />

### 2.Select the Scope: On the left side, choose the Compartment where you want the policy to reside.

       Note: If you want it to apply to the whole Tenancy, select the Root compartment.

### 3.Click "Create Policy"

<img width="1846" height="640" alt="image" src="https://github.com/user-attachments/assets/a6ef64a9-91ff-4bfe-91ee-958dfb1797c9" />

### 4.Enter Basic Information:

   Name: Give it a unique, descriptive name (e.g., Dev_Instance_Management).

   Description: Briefly explain what this policy does.

### 5.Build the Policy Statements:

    Policy Builder: You can use the "Show manual editor" toggle to type the statement directly, or use the guided drop-downs.

<img width="1918" height="757" alt="image" src="https://github.com/user-attachments/assets/f0121307-fa6a-46dd-ab1a-b0cb3eb2a503" />

### 6.Add Tags (Optional): Recommended for tracking and automation

### 7.Click Create


<img width="959" height="445" alt="image" src="https://github.com/user-attachments/assets/0771c29e-3a30-4c43-9dac-ed465c785c0e" />


