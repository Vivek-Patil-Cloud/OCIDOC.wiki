# OCI Security Zone 

## 1. What is OCI Security Zone?

**OCI Security Zone** is a **preventive security feature** in Oracle Cloud Infrastructure that helps enforce security best practices for cloud 
resources within a compartment.

A Security Zone is associated with a **Security Zone Recipe**. The recipe contains security policies. Whenever a user creates or modifies a 
resource inside the Security Zone, OCI validates the operation against those policies.

If the operation violates an enabled Security Zone policy, **OCI denies the operation**. 

**Interview Answer**

OCI Security Zone is a preventive security feature in OCI that helps enforce security best practices for resources within a compartment. It uses a 
Security Zone Recipe containing security policies. Whenever a user creates or modifies a resource, OCI validates the operation against those 
policies. If the operation violates a policy, OCI blocks the operation.



## 2. Why do we use Security Zones?

Security Zones are mainly used to **prevent insecure configurations** from being created in sensitive compartments.

For example, Security Zone policies can prevent:

* **Public subnets** 

* **Public Object Storage buckets** 

* Certain resources without required **encryption** 

* Incorrect **resource associations** 

* Certain **resource movements** 

* Some configurations that are not approved by Oracle 

Security Zone policies can apply to resources such as **Compute, Networking, Object Storage, and Database**. 

**Interview Answer**

We use Security Zones to prevent users from creating or modifying resources in a way that violates predefined security requirements. This is 
especially useful for sensitive or production workloads where we want security controls to be enforced automatically.



## 3. What are the main components of a Security Zone?

The main components are:

**1. Security Zone**

Defines the **protected scope**, normally a compartment and its applicable hierarchy.

**2. Security Zone Recipe**

Defines **which security policies are enforced**.

**3. Security Zone Policies**

Define **which resource operations are allowed or denied**.

**4. Cloud Guard**

Works with Security Zones to identify policy violations in **existing resources**. 

**Easy way to remember**

```Compartment → Security Zone → Recipe → Policies → Enforcement```



## 4. What is a Security Zone Recipe?

A **Security Zone Recipe** is a collection of **Security Zone policies**.

When we create a Security Zone, we assign a recipe to it. OCI then enforces the policies enabled in that recipe for resources in the Security 
Zone. 

**Interview Answer**

A Security Zone Recipe is a collection of Security Zone policies. We associate a recipe with a Security Zone, and OCI enforces the enabled 
policies from that recipe on the resources within the zone.

**Simple Example**

**Security Zone =** Protected area

**Recipe =** Set of security rules

**Policy =** Individual security rule



## 5. What is Maximum Security Recipe?

OCI provides a predefined Oracle-managed recipe called the **Maximum Security Recipe**.

It includes **all available Security Zone policies** and is managed by Oracle. Therefore, we **cannot modify or remove individual policies** from 
this recipe. 

**Interview Answer**

Maximum Security Recipe is the predefined Oracle-managed recipe in OCI. It includes all available Security Zone policies and provides the maximum 
security posture. Because it is Oracle-managed, we cannot modify its individual policies.



## 6. What is a Customer-managed or Custom Recipe?

A **Customer-managed Recipe** is a custom Security Zone Recipe that allows us to configure the security policy set according to the workload 
requirements.

In a custom recipe, we can **enable or disable individual Security Zone policies**. OCI provides caution that disabling policies can reduce the 
security posture. 

**Interview Answer**

If the application cannot comply with the complete Maximum Security Recipe, we can use a Customer-managed Recipe. In a custom recipe, we can 
enable or disable individual Security Zone policies according to the application and security requirements.



## 7. Oracle-managed vs Customer-managed Recipe



Oracle-managed | Customer-managed
-- | --
Uses Maximum Security Recipe | Uses a custom recipe
Managed by Oracle | Managed by customer
All available policies are enabled | Policies can be enabled or disabled
Individual policies cannot be modified | Individual policies can be customized
Provides maximum security posture | Provides requirement-based security   configuration
Suitable when workload can comply with all   policies | Useful when specific requirements need   customization


Oracle specifically states that the Maximum Security Recipe provides the maximum security posture, while custom recipes can be used when not all policies are suitable for a workload. 

## 8. What are Security Zone Policies?

Security Zone policies are **preventive security rules**.


They define which operations are allowed or denied when resources are created or modified inside a Security Zone.

Policies are grouped according to security principles such as:

* Restrict Resource Association

* Restrict Resource Movement

* Deny Public Access

* Require Encryption

* Ensure Data Durability

* Ensure Data Security

* Use Only Configurations Approved by Oracle



## 9. Some examples of Security Zone Policies

Some examples include:

**Compute and Networking**

```deny_instance_in_security_zone_in_subnet_not_in_security_zone```

This prevents a Compute Instance in a Security Zone from being placed in a Subnet that is outside the same Security Zone.

**Public Access**

```deny_public_subnets```

This prevents public subnets in a Security Zone.

**Object Storage**

```deny_public_buckets```

This prevents public Object Storage buckets in a Security Zone.

**Encryption**

Security Zone policies can require applicable resources to use required encryption controls, including customer-managed encryption keys. 


## 10. How does Security Zone actually work?

The basic workflow is:

```
User creates/modifies resource
            ↓
OCI checks the Security Zone
            ↓
OCI identifies the assigned Recipe
            ↓
OCI evaluates the enabled Policies
            ↓
      Policy violated?
        ↙          ↘
      No            Yes
       ↓             ↓
   Operation      Operation
    allowed        denied
```

OCI automatically validates applicable resource operations against the policies in the assigned recipe. 

**Interview Answer**

When a user performs a resource operation inside a Security Zone, OCI automatically validates the operation against the policies in the assigned 
recipe. If no policy is violated, the operation is allowed. If a policy is violated, OCI denies the operation.



## 11. What is the difference between IAM Policy and Security Zone Policy?

**IAM Policy**

IAM Policy controls:

**Who can perform an action?**

Example:

```Allow group SecurityAdmins to manage security-zone```

in compartment securityzone-compartment

This gives the SecurityAdmins group permission to manage the Security Zone.

**Security Zone Policy**

Security Zone Policy controls:

**Whether the requested resource operation follows the security requirements.**

Example:

```deny_instance_in_security_zone_in_subnet_not_in_security_zone```

This prevents a non-compliant Compute configuration.

**Interview Answer**

IAM Policy controls who has permission to perform an action, whereas Security Zone Policy controls whether that action is compliant with the 
security requirements of the Security Zone.

This distinction is important because IAM permission does not override a Security Zone policy violation.



## 12. What is Cloud Guard's relationship with Security Zones?

Security Zone and Cloud Guard work together, but their primary roles are different.

**Security Zone:**

**Preventive**

It prevents non-compliant operations.

**Cloud Guard:**

**Detective and responsive**

It can identify security problems and policy violations in existing resources and provide security monitoring and response capabilities. 

**Easy Interview Answer**

Security Zone is mainly preventive, while Cloud Guard is mainly used for detection and response. Security Zone blocks non-compliant operations, 
whereas Cloud Guard can identify security problems in existing resources.



## 13. Does Security Zone check existing resources?

**Yes, but there is an important distinction.**

When the Security Zone is created, it prevents future operations that violate its policies.

However, resources that existed **before the Security Zone was created** might already violate one or more Security Zone policies.

Cloud Guard works with Security Zones to identify these existing violations. 

**Interview Answer**

Security Zone prevents non-compliant operations after it is enabled. For resources that already existed before the Security Zone was created, 
Cloud Guard can identify the existing policy violations.



## 14. What happens when we create a Security Zone?

When we create a Security Zone for a compartment, OCI integrates it with Cloud Guard.

OCI automatically creates a **Security Zone target** for that compartment. We don't need to manually create a Cloud Guard target first for the 
same compartment. 

**Interview Answer**

When we create a Security Zone, OCI automatically creates the corresponding Cloud Guard Security Zone target. So we don't need to manually create 
a Cloud Guard target before creating the Security Zone.



## 15. Can one compartment have multiple Security Zones?

**No.**

A compartment can be associated with **only one Security Zone at a time**. 

However, a **subcompartment can be assigned to a different Security Zone** from its parent, depending on the hierarchy and configuration. 

**Interview Answer**

A compartment can belong to only one Security Zone at a time. However, a subcompartment can be separated and associated with a different Security 
Zone.



## 16. What happens to subcompartments?

When we create a Security Zone for a compartment, its subcompartments are initially included in that Security Zone.

If required, a subcompartment can be removed from the parent Security Zone and can have a different Security Zone. 



## 17. What IAM permissions are required?

Security Zone access is controlled through **OCI IAM policies**.

For example:

```
Allow group SecurityAdmins to manage security-zone in compartment securityzone-compartment

Allow group SecurityAdmins to manage security-recipe in compartment securityzone-compartment
```

These policies give the group administrative access to Security Zones and Recipes in the specified compartment.

Oracle also documents broader Cloud Guard permissions depending on the operations being performed. 

**Important distinction**

**IAM Policy →** Access control

**Security Zone Policy →** Security enforcement



## 18. What is cloud-guard-family?

cloud-guard-family is an **aggregate IAM resource type**.

It groups multiple Cloud Guard resource types, including:

•	security-zone 

•	security-recipe 

•	cloud-guard-targets 

•	cloud-guard-problems 

•	and other Cloud Guard resources. 

For example:

```Allow group SecurityAdmins to manage cloud-guard-family```

in compartment securityzone-compartment

can provide manage permissions across the resource types included in that aggregate.

**Very Important**

cloud-guard-family **does not provide the Security Zone's security policies**.

It is an **IAM permission aggregation**.

The actual security controls come from the **Security Zone Recipe**.



## 19. What is the difference between Security Zone Recipe and IAM Policy?

This is another good follow-up question.

**Recipe**

Defines:

**What security rules should be enforced?**

**IAM Policy**

Defines:

**Who can manage or access the Security Zone/Recipe?**

**Easy example**

```
IAM Policy

    ↓
SecurityAdmins can manage Security Zone

Security Zone Recipe
    ↓
Compute Instance cannot use a subnet outside the Security Zone
```

So, **IAM controls access**, while **Recipe controls security enforcement**.



## 20. What is the best practice: Oracle-managed or Customer-managed?

**If the workload can comply with all available Security Zone policies**, I would use the **Oracle-managed Maximum Security Recipe** because it 
provides the **maximum security posture**. If the workload has a **legitimate application requirement** that conflicts with a specific policy, I 
would use a **Customer-managed Recipe** and **disable only the required policy**. I would **avoid disabling policies unnecessarily** because it 
can **reduce the security posture**.

**Custom Recipe is not automatically more secure or less secure.** It depends on **which policies are enabled** and the **security requirements of 
the workload**.



## 21. Explain practical implementation

In my practical implementation, I first created a dedicated SecurityAdmins group and a separate compartment called securityzone-compartment. I 
then configured IAM policies to provide the required access to manage Security Zones and Security Zone Recipes.

For the main implementation, I created SecurityZone-Production using the Oracle-managed Maximum Security Recipe and reviewed the available 
Security Zone policies.

To verify the preventive enforcement, I attempted to create a Compute Instance inside the Security Zone using a Subnet outside the Security Zone. 
OCI rejected the operation with a Security Zone Violation. The applicable policy was 
deny_instance_in_security_zone_in_subnet_not_in_security_zone.

I also created a Customer-managed Security Zone Recipe, where individual policies could be enabled or disabled based on application requirements, 
and associated that recipe with the Security Zone.





## 22. Short Difference: Security Zone vs Cloud Guard


Security Zone | Cloud Guard
-- | --
Mainly preventive | Mainly detective and responsive
Blocks non-compliant operations | Detects security problems
Uses Security Zone Recipes | Uses Targets, Detector Recipes, Problems,   Recommendations, Responders
Enforces policies during resource operations | Monitors existing resources
Protects sensitive compartments | Provides security posture monitoring



## 23. Security Zone Interview Answer

**OCI Security Zone** is a **preventive security feature** in OCI that helps enforce **security best practices** for resources within a **compartment**. A Security Zone is associated with a **Security Zone Recipe**, and the recipe contains **security policies**. Whenever a user **creates or modifies a resource**, OCI validates the operation against the **enabled policies**. If the operation violates a policy, OCI **denies the operation**.

**OCI provides an Oracle-managed Maximum Security Recipe**, which includes **all available Security Zone policies** and **cannot be modified**. If we have **specific application requirements**, we can use a **Customer-managed Recipe** and **enable or disable individual policies** according to those requirements.

**IAM policies** are separate from **Security Zone policies**. **IAM controls who can manage the Security Zone**, while **Security Zone policies 
control which resource operations are allowed or denied**. Security Zones also **integrate with Cloud Guard**, which can **identify policy violations in existing resources**.


# OCI Security Zone – Complete Practical Implementation

**Implementation Approach:**

This practical implementation is performed using the **Oracle-managed Security Zone Recipe (Maximum Security Recipe)** to enforce OCI security 
best practices and verify Security Zone policy enforcement.

**Note:** The practical also includes a separate section demonstrating how a **Customer-managed Security Zone Recipe** can be created and 
associated with a Security Zone for customized security policy requirements.



### Step 1: Create the SecurityAdmins Group

**Description:**

Create a dedicated IAM group for users who are responsible for managing Security Zones and Security Zone Recipes.

1.	Open the **Navigation Menu ☰**. 

2.	Go to **Identity & Security → Domains → Groups**. 

3.	Click **Create Group**. 

4.	Enter: 

* **Name:** SecurityAdmins 

* **Description:** Group for managing Security Zones and Security Zone Recipes 

5.	Click **Create**. 

6.	Click **Add User to Group**. 

7.	Select your OCI user. 

8.	Click **Add**. 

### Step 2: Create the Security Zone Compartment

**Description:**

Create a dedicated compartment that will be protected by the Security Zone.

1.	Open the **Navigation Menu ☰**. 

2.	Go to **Identity & Security → Compartments**. 

3.	Click **Create Compartment**. 

4.	Enter: 

**Name:** securityzone-compartment 

**Description:** Compartment for resources protected by OCI Security Zone 

**Parent Compartment:** Select the required parent compartment. 

5.	Click **Create**. 

6.	Verify that the compartment is created successfully. 


<img width="1835" height="1491" alt="step 2" src="https://github.com/user-attachments/assets/10c99fa7-508a-4814-9c88-52d9e28edd2f" />

### Step 3: Configure Required IAM Policies

**Description:**

Grant the SecurityAdmins group the permissions required to manage Security Zones and Security Zone Recipes.

1.	Go to **Identity & Security → Policies**. 

2.	Select the appropriate **policy compartment**. 

3.	Click **Create Policy**. 

4.	Enter the required policy name and description. 

5.	Add the following statements: 

```
Allow group SecurityAdmins to manage security-zone in compartment securityzone-compartment


Allow group SecurityAdmins to manage security-recipe in compartment securityzone-compartment
```

6.	Click **Create**. 

**Important:**

These are **IAM policies**. They control **who can manage Security Zones and Security Zone Recipes**.

They are different from the **security policies contained inside a Security Zone Recipe**, which control which resource operations are allowed or 
denied.

**Expected Result:**

The SecurityAdmins group receives the required administrative permissions for Security Zones and Security Zone Recipes in securityzone-
compartment.



## Oracle-managed Security Zone

### Step 4: Open Security Zones

**Description:**

Open the Security Zones service to configure the Security Zone for the protected compartment.

1.	Open the **Navigation Menu ☰**. 

2.	Go to **Identity & Security → Security Zones**. 

3.	Open **Zones**. 


<img width="1900" height="546" alt="step 4" src="https://github.com/user-attachments/assets/3d8c65d2-f94f-4676-818e-ac647c9d4f47" />

### Step 5: Create and Configure the Security Zone using Oracle-managed Recipe

**Description:**

Create a Security Zone using the **Oracle-managed Recipe**, which uses the **Maximum Security Recipe**.

1.	Click **Create Security Zone**. 

2.	Under **Select Security Zone Recipe**, select: 

* **Oracle-managed** 

3.	Enter: 

* **Name:** SecurityZone-Production 

* **Description:** Security Zone for enforcing security policies and controls 

4.	Under **Create in compartment**, select: 

* securityzone-compartment 

5.	Under **After deletion**, keep: 

* **Inherit parent Security Zone (Recommended)** enabled. 

6.	Review the configuration. 

7.	Click **Create Security Zone**. 

**Expected Result:**

The SecurityZone-Production Security Zone is created successfully in securityzone-compartment using the **Oracle-managed Maximum Security 
Recipe**.


<img width="1920" height="1581" alt="step 5  " src="https://github.com/user-attachments/assets/7ecb5ac5-cb2a-430b-825b-ca071268f02e" />


### Step 6: Verify the Security Zone

**Description:**

Verify that the Security Zone was created successfully and is active.

1.	Go to **Identity & Security → Security Zones → Zones**. 

2.	Open **SecurityZone-Production**. 

3.	Verify: 

* **Security Zone Name** 

* **Compartment** 

* **Security Zone Status** 

* **Security Zone Recipe** 

4.	Confirm that the Security Zone is in an **Active** state. 

**Expected Result:**

The SecurityZone-Production Security Zone is **Active** and associated with securityzone-compartment.


<img width="1836" height="1919" alt="step 6" src="https://github.com/user-attachments/assets/bc7f83dc-7e0d-40f4-8b5c-db1acd93afbb" />

### Step 7: Review the Maximum Security Recipe

**Description:**

Review the policies included in the Oracle-managed **Maximum Security Recipe**.

1.	Open **SecurityZone-Production**. 

2.	Open the associated **Security Zone Recipe**. 

3.	Select **Maximum Security Recipe**. 

4.	Review the available Security Zone policies. 

The policies cover areas such as:

* **Encryption** 

* **Deny Public Access** 

* **Resource Association** 

* **Resource Movement** 

* **Resource Modification** 

* **Data Security** 

* **Data Durability** 

* **Approved Configurations** 

**Expected Result:**

The **Maximum Security Recipe** is active and its security policies are available for review.

**Note:** The Oracle-managed Maximum Security Recipe is predefined and its policies cannot be individually modified or removed. For requirement-
based customization, a **Customer-managed Recipe** can be created.


<img width="1836" height="2907" alt="image" src="https://github.com/user-attachments/assets/dc6dcac4-04f3-4c78-88dd-bb46eb01110a" />


## Security Zone Policy Enforcement

### Step 8: Create a Compute Instance

Description:

Verify Security Zone policy enforcement by attempting to create a Compute Instance in the Security Zone using a Subnet that is outside the 
Security Zone.

1.	Go to **Compute → Instances.** 

2.	Select the **compartment**: securityzone-compartment 

3.	Click **Create Instance.**

4.	Provide the required instance configuration: 

* Name 

* Select the required Image. 

* Select the required Shape. 

* Select the appropriate VCN. 

* Select a Subnet that is outside the Security Zone. 

5.	Review the configuration. 

6.	Click **Create.**

7.	Observe the result. 

Expected Result:

OCI rejects the operation and displays a Security Zone Violation because the Compute Instance belongs to a Security Zone while the selected Subnet 
does not belong to the same Security Zone.


<img width="956" height="369" alt="step 8" src="https://github.com/user-attachments/assets/c6efe1f8-966e-4251-8d24-8e3cd8c81086" />


### Step 9: Verify Security Zone Policy Enforcement

1.	Review the error message displayed by OCI. 

2.	Confirm that the operation was rejected with a **Security Zone Violation**. 

3.	Identify the applicable policy: 

```deny_instance_in_security_zone_in_subnet_not_in_security_zone```

4.	Verify that the policy prevents a Compute Instance in a Security Zone from being added to a Subnet that is not in the same Security Zone. 

**Expected Result:**

The Security Zone successfully prevents the non-compliant Compute configuration.


<img width="1809" height="1350" alt="step 9" src="https://github.com/user-attachments/assets/9ffeee09-0e17-486d-8df2-8639355c8eea" />


## Customer-managed Security Zone Recipe

### Step 10: Create a Custom Security Zone Recipe

**Description:**

Create a **Customer-managed Security Zone Recipe** based on the available Security Zone policies. A Custom Recipe allows individual policies to be 
enabled or disabled according to the required security configuration.

1.	Go to **Identity & Security → Security Zones → Recipes**. 

2.	Select the required compartment. 

3.	Click **Create Recipe**. 

4.	Under **Recipe information**, enter: 

* **Recipe name:** Custom-Security-Recipe 

* **Description:** Custom Security Zone Recipe with security policies configured according to application requirements. 

* **Create in compartment:** securityzone-compartment 

5.	Expand the **Policies** section. 

6.	Review the available Security Zone policies. 

7.	For this configuration, keep the following Compute-related policies enabled: 

```
deny_instance_not_in_security_zone_launch_from_boot_volume_in_security_zone

deny_instance_in_security_zone_launch_from_boot_volume_not_in_security_zone

deny_instance_in_security_zone_in_subnet_not_in_security_zone
```

8.	Keep the remaining policies disabled according to the intended custom configuration. 

9.	Click **Next**. 

10.	Review the policy summary. 

**Policy Summary**

The configured Custom Recipe contains:

* **Policies enabled:** 3 

* **Policies disabled:** 77 

* **Total policies:** 80 

11.	Review the configuration. 

12.	Click **Save**. 

**Expected Result:**

The Custom-Security-Recipe is created successfully and becomes available as a **Customer-managed Security Zone Recipe**.


<img width="953" height="265" alt="custom recipie " src="https://github.com/user-attachments/assets/a46284d2-4f37-4f09-bfb8-12cb63fdee46" />

<img width="1905" height="987" alt="custom recipie basic info" src="https://github.com/user-attachments/assets/caffb75a-1afc-4bf3-b335-8da30350b2fe" />

<img width="1898" height="996" alt="custom policies" src="https://github.com/user-attachments/assets/edeb9f6c-bdfe-409f-8ce3-c85385bcbfb5" />

<img width="1839" height="1358" alt="verification cusstom recipie" src="https://github.com/user-attachments/assets/24b07735-2d13-4beb-bdf3-9cb1a84e5c3b" />


### Step 11: Verify the Custom Security Zone Recipe

**Description:**

Verify that the Custom Recipe was created successfully and that the selected policies are configured correctly.

1.	Open **Security Zones → Recipes**. 

2.	Select **Custom-Security-Recipe**. 

3.	Verify that the status is **Active**. 

4.	Review the **Policies** section. 

5.	Confirm that the required Compute policies are enabled. 

6.	Confirm the remaining policies are disabled according to the configured custom policy set. 

**Expected Result:**

The Custom-Security-Recipe is in an **Active** state with the configured policy set.


<img width="1899" height="1225" alt="review and save" src="https://github.com/user-attachments/assets/ae899cb4-7cbf-40ec-a3bb-199d1ff55fe6" />


## Configure the Security Zone with Customer-managed Recipe

### Step 12: Update the Security Zone to use the Custom Recipe

**Description:**

Update the existing SecurityZone-Production Security Zone to use the newly created **Customer-managed Security Zone Recipe**.

1.	Go to **Identity & Security → Security Zones → Zones**. 

2.	Open **SecurityZone-Production**. 

3.	Click **Edit**. 

4.	Under **Select Security Zone Recipe**, select: 

* **Customer-managed** 

5.	Under **Security Zone Recipe compartment**, select: 

* securityzone-compartment 

6.	Under **Security Zone Recipe**, select: 

* Custom-Security-Recipe 

7.	Review the Security Zone configuration. 

8.	Click **Update/Save**. 

**Expected Result:**

The SecurityZone-Production Security Zone is successfully updated to use the **Custom-Security-Recipe**.


<img width="765" height="372" alt="image" src="https://github.com/user-attachments/assets/5c6402ed-9930-4cb2-b8b8-d99ff647b84b" />


### Step 13: Verify the Customer-managed Security Zone


**Description:**

Verify that the Security Zone is associated with the Custom Recipe and that the required compartment remains protected.

1.	Open **SecurityZone-Production**. 

2.	Verify the **Recipe** field. 

3.	Confirm that it shows:



**Custom-Security-Recipe**

4.	Verify the **Associated Compartment**: 

* securityzone-compartment 

5.	Verify the Security Zone status is **Active**. 

6.	Review the displayed policy configuration. 



**Expected Result:**



The Security Zone is **Active** and is successfully associated with the **Customer-managed Custom-Security-Recipe**.

<img width="1838" height="1482" alt="verify securoty zone custom recipie" src="https://github.com/user-attachments/assets/ec64e334-89e8-4253-8d08-00941738f7b9" />



