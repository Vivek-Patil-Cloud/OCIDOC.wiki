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

