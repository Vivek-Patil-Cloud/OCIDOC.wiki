# OCI Bucket Deletion and Dependency Resolution

## Errors Observed

### 1.	Bucket Deletion Failure 

o	The bucket deletion operation failed and the bucket could not be removed through the OCI Console. 

### 2.	KMS Error While Accessing Bucket Details 

o	KMS/Vault-related errors were observed when opening the Bucket Details page. 

o	This indicated that the bucket might still have a dependency on a deleted Vault or Encryption Key. 

### 3.	BucketNotFound Error in OCI CLI

BucketNotFound:

The bucket 'Test_bucket' does not exist in namespace 'froqh6dvllfq'

o	A mismatch was observed between the OCI Console and OCI CLI responses during validation. 



## Troubleshooting Steps Performed

**1.	Attempted to delete the bucket from the OCI Console.**

**2.	Reviewed the error message returned during the deletion attempt.**

**3.	Opened Bucket Details and observed KMS-related errors.**

**4.	Verified that the bucket did not contain any objects.**

**5.	Checked for active Pre-Authenticated Requests (PARs).**

**6.	Investigated the bucket encryption configuration.**

**7.	Identified that the bucket was using a Customer Managed Encryption Key (CMK).**

**8.	Verified the associated Vault and Encryption Key resources.**

**9.	Confirmed that the Vault and Key had already been deleted.**

**10.	Accessed OCI Cloud Shell for further troubleshooting.**

**11.	Retrieved and verified the Object Storage namespace.**

**12.	Executed OCI CLI commands to validate the bucket status.**

**13.	Analyzed the BucketNotFound and KMS-related errors.**

**14.	Compared OCI Console behavior with OCI CLI output.**

**15.	Verified IAM permissions required for bucket management operations.**


**16.	Checked the compartment for any remaining resource dependencies.**

**17.	Performed multiple bucket deletion attempts through both the OCI Console and OCI Cloud Shell.**

**18.	Revalidated the bucket status after each troubleshooting step.**

**19.	Successfully deleted the bucket.**

**20.	Performed final validation to confirm that the compartment had been restored to its original state.**


## Root Cause

The bucket was configured with a Customer Managed Encryption Key (CMK). The associated Vault and Encryption Key were deleted before being detached from the bucket. As a result, a KMS dependency issue was created, which caused bucket operations and deletion attempts to fail. After validating the dependencies and performing troubleshooting through both the OCI Console and OCI CLI, the bucket was successfully deleted.

--------------------------------------------------------------------------------------------------------------------------------------------------

# Terraform Error and Troubleshooting


## Error Observed

```
Error: Module is incompatible with count, for_each, and depends_on

The module at module.dev_instance is a legacy module which contains its own local provider configurations, and so calls to it may not use the count, for_each, or depends_on arguments.
```

 
<img width="975" height="362" alt="image" src="https://github.com/user-attachments/assets/92386daf-04fd-4547-985b-14f398cd8c70" />



## How the Issue Was Identified

**While running the following command:**

```terraform init```


```terraform init```ialization failed and displayed the above error.

**The error message indicated that:**

•	The issue was in the dev_instance module. 

•	The module was being treated as a Legacy Module. 


•	The for_each meta-argument was not supported for this module. 

From the error message, it was clear that the problem was related to the module configuration rather than the Terraform syntax.

**What is a Legacy Module?**

A **Legacy Module** is a module that contains its own provider configuration.


## Troubleshooting Steps Performed

### Step 1 – Reviewed the Error Message


The complete error message was read carefully to understand the exact cause instead of making random changes.

The message clearly stated that the module contained its own provider configuration.

### Step 2 – Checked the Child Module

The terraform_compute_template module was inspected.

The following files were reviewed:
	
•	main.tf 
	
•	provider.tf 
	
•	variable.tf 

During the review, it was found that the child module still contained a local provider "oci" block.

### Step 3 – Verified the Root Module


The Root Module (dev) was checked.

It was confirmed that the provider configuration was already present in:

dev/provider.tf

This meant that the provider configuration existed in both the Root Module and the Child Module.

### Step 4 – Removed the Duplicate Provider Configuration

The provider "oci" block was removed from the Child Module (terraform_compute_template).

The provider configuration was retained only in the Root Module.

### Step 5 – Refreshed the Workspace

After removing the provider block, the editor was refreshed so that the latest changes were reflected correctly.

### Step 6 – Reinitialized Terraform

Terraform was initialized again using:

```terraform init```

This time, the initialization completed successfully without any errors.

## Root Cause

The child module contained its own provider "oci" configuration.

Terraform treated the module as a **Legacy Module.**

**Since the module was called using:**

```
for_each = var.inst_var
```

**Terraform rejected the configuration because Legacy Modules do not support:**

•	for_each 

•	count 

•	depends_on 

## Resolution

**The issue was resolved by:**

•	Removing the provider "oci" block from the Child Module. 

•	Keeping the provider configuration only in the Root Module. 

•	Refreshing the editor. 

•	Running ```terraform init``` again. 


After these changes, Terraform successfully initialized the module and accepted the for_each meta-argument.

## How to Avoid This Issue

**To avoid this issue in future Terraform projects:**


•	Always define the provider configuration only in the Root Module. 

•	Do not create a provider.tf file inside reusable child modules. 

•	Let child modules inherit the provider configuration from the Root Module. 


•	Before using for_each, count, or depends_on with a module, ensure that the child 

•	module does not contain its own provider configuration. 

•	Follow Terraform module best practices to keep modules reusable and maintainable. 

**Key Learning**

•	Provider configuration should always be maintained in the Root Module. 

•	Child modules should only contain resource definitions, variables, and outputs. 

•	Removing the provider block from the child module converts it into a reusable module. 

•	Reusable modules fully support for_each, count, and depends_on. 

##  How did you troubleshoot this issue?

**Answer:**

While running ```terraform init```, I received an error stating that the module was incompatible with ```for_each```. I first analyzed the error message, which indicated that the module was being treated as a Legacy Module. I then reviewed the child module and found that it contained its own provider "oci" block. After verifying that the Root Module already had the provider configuration, I removed the duplicate provider block from the child module, refreshed the workspace, and re-ran ```terraform init```. The initialization completed successfully, confirming that the issue had been resolved. This also follows Terraform's best practice of defining the provider only in the Root Module and allowing child modules to inherit it.


