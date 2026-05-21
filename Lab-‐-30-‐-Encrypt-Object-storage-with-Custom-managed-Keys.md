# Encrypt Object Storage with Customer Managed Keys

Encrypting Object Storage with Customer Managed Keys means protecting files and objects stored in Oracle OCI Object Storage using encryption keys 
created and controlled by the customer through OCI Vault.

Instead of using Oracle Managed Keys, the customer selects their own Vault encryption key to secure the stored objects.

**Purpose**

•	Protect stored files and objects 

•	Provide customer control over encryption keys 

•	Improve security and compliance 

•	Centralize encryption management using OCI Vault 

**Benefits**

•	Full customer control over encryption 

•	Better security and compliance 

•	Secure object protection 

•	Centralized key management 

•	Supports key rotation 



**How It Works**

```
User Uploads File
          ↓
OCI Object Storage
          ↓
File Encrypted using Customer Managed Key
          ↓
OCI Vault stores the encryption key
```

Whenever the object is accessed, OCI securely retrieves the key from Vault to decrypt the data.

# Steps to Encrypt Object Storage with Customer Managed Keys

## Step 1:

Open:

Storage → Object Storage → Buckets
 
<img width="974" height="288" alt="image" src="https://github.com/user-attachments/assets/9f94e265-abc0-4266-ab9e-76feccbebdfe" />


## Step 2:

Create a new bucket or open an existing bucket.

 
<img width="973" height="295" alt="image" src="https://github.com/user-attachments/assets/df3f3461-c921-4166-b167-d0485ad8ac6f" />


## Step 3:

Check for Encryption key and Click on Assign

 
<img width="974" height="394" alt="image" src="https://github.com/user-attachments/assets/eb18276c-ae92-484a-a834-7500bdccce1e" />


## Step 4:

Inside Assign master encryption key

**Choose:**

•	Vault 

•	Encryption Key 

But here we get policy wrror
 
<img width="975" height="472" alt="image" src="https://github.com/user-attachments/assets/030f4533-869d-4c52-be4d-36cb6c08d7c9" />


## Step 5:

**Assign policy**

Create new policy or click on the existing policy. Here we have policy for vault service. So wee add policy statement only.

Click on policy and Go to Statements

Click on Edit Policy Statements

<img width="975" height="391" alt="image" src="https://github.com/user-attachments/assets/a28fd7fd-bd83-4411-93eb-f34b4f761e10" />


**Inside Edit Policy Statements**

Click on Additional Rule and add Statement

```
Allow service objectstorage-eu-frankfurt-1 to use keys in compartment Hub_compute_and_storage_compartment
```

And click save changes

 
<img width="975" height="485" alt="image" src="https://github.com/user-attachments/assets/8bd16786-d6d5-42ca-b9c4-fafc1ffac753" />



**Policy added successfully**
  
<img width="973" height="403" alt="image" src="https://github.com/user-attachments/assets/79dce2f2-b5ec-48aa-bc11-eddbfad0cde5" />


## Step 6:

Again Inside Assign master encryption key

**Choose:**

•	Vault 

•	Encryption Key 

And click Assign

 
<img width="974" height="457" alt="image" src="https://github.com/user-attachments/assets/db1442ad-a656-4fdf-bfda-9be435f42236" />


**Our Key is Assign successfully  to Object Storage Bucket**

 
<img width="974" height="401" alt="image" src="https://github.com/user-attachments/assets/fa8f2ecd-7c9b-4c92-bc91-97765116de11" />







