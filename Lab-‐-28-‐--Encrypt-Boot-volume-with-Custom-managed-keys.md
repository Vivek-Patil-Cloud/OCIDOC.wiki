# Encrypt Boot volume with Custom managed keys

A Boot Volume in Oracle OCI is the primary storage disk attached to a Compute Instance. 

**It contains:**

•	Operating System 

•	System files 

•	Installed applications 

•	Boot data 

To improve security, OCI allows Boot Volumes to be encrypted using encryption keys stored in OCI Vault.

**When Vault-based encryption is used:**

•	OCI stores the encryption key securely inside OCI Vault 

•	The Boot Volume data is encrypted at rest 
•	OCI securely retrieves the key whenever the Compute Instance starts 

This helps protect sensitive system data from unauthorized access.


**Why Encrypt Boot Volume using OCI Vault?**

•	Improve data security 

•	Protect operating system files 

•	Centralized encryption key management 

•	Better access control using IAM policies 

•	Support key rotation and auditing 

•	Meet enterprise security requirements 



**How It Works**

```
Compute Instance
        ↓
Boot Volume
        ↓
Encrypted using Vault Key
        ↓
OCI Vault securely stores the key
```

**Whenever the instance boots:**

•	OCI accesses the encryption key from Vault 

•	Boot Volume is decrypted securely 

•	Instance starts normally 



# Steps to Encrypt Boot Volume using OCI Vault Key

## Step 1:

Open the required Compute Instance

And Go to:

Storage

And select  Boot Volume 

<img width="974" height="384" alt="image" src="https://github.com/user-attachments/assets/76909760-754e-4369-867e-99eb049f9db6" />

## Step 2:

Inside boot volume

Check Encryption Key and click on Assign



<img width="973" height="859" alt="image" src="https://github.com/user-attachments/assets/f7b2756d-58af-4262-a23d-71dcb763a872" />



 

## Step 3:

**Assign Master Encryption Key:**

Select Vault

And Master Encryption Key

 
<img width="1527" height="615" alt="image" src="https://github.com/user-attachments/assets/d4cba30a-3961-46d0-bf31-d667503b9aed" />


Here we get policy error. We need to assign policy for this service.

## Step 4:

**Assign policy:**

Go to identity & security → policies

Select compartment

Click on create policy

 
<img width="975" height="295" alt="image" src="https://github.com/user-attachments/assets/21fb40b2-e71f-475c-8440-c923a964efdf" />


**Then give:**

Name

Description 

Choose compartment

Write policy

```
allow service blockstorage to use keys in compartment Hub_compute_and_storage_compartment
```

and click create



 
<img width="974" height="755" alt="image" src="https://github.com/user-attachments/assets/a16322d2-272a-442a-a6c8-59d0e4ec85b3" />

## Step 5:

After Assigning policy we will be able to assign encryption key to boot volume.

Again Assign Master Encryption Key:

Select Vault And Master Encryption Key

Click Assign

 
<img width="975" height="453" alt="image" src="https://github.com/user-attachments/assets/fcc0f9c7-3913-4a0a-8489-b38bbe7e727a" />


**Our Key is Assign successfully to Boot Volume**
 
<img width="974" height="883" alt="image" src="https://github.com/user-attachments/assets/6fba8485-c5d1-42a4-a811-07afd40e61dd" />

