# Encrypt Block Volume with Customer Managed Keys

Encrypting a Block Volume with Customer Managed Keys means protecting the OCI Block Volume using encryption keys created and controlled by the customer through Oracle OCI Vault.

Instead of using Oracle Managed Keys, the customer selects their own Vault encryption key for better control, security, and compliance.

**Purpose**

•	Protect stored block volume data 

•	Provide customer control over encryption keys 

•	Improve security and compliance 

•	Support centralized key management through OCI Vault 

**Benefits**

•	Full customer control over encryption 

•	Better security and compliance 

•	Key rotation support 

•	Centralized key management 

•	Secure storage protection 


**How It Works**

```
OCI Compute Instance
          ↓
Block Volume
          ↓
Encrypted using Customer Managed Key
          ↓
OCI Vault stores the encryption key
```

OCI securely retrieves the Vault key whenever the Block Volume is accessed.

# Steps to Encrypt Block Volume with Customer Managed Keys

## Step 1:

Open:

Block Volumes

And select an existing Block Volume.


<img width="975" height="311" alt="image" src="https://github.com/user-attachments/assets/3d440ac0-4909-4340-a6ed-f2b99c7ac783" />


## Step 2:

Inside block volume

Check for Encryption key and Click on Assign


<img width="973" height="670" alt="image" src="https://github.com/user-attachments/assets/a60b46f7-2b44-42e2-bd0a-ea4a3fe64a4c" />

 
## Step 3:

Inside Assign master encryption key

Choose vault and master encryption key

Click assign
 
<img width="974" height="450" alt="image" src="https://github.com/user-attachments/assets/7e4a2aa4-31ad-4ab1-93da-d6e0bb006410" />


**Our Key is Assign successfully to Block Volume**
 
<img width="975" height="764" alt="image" src="https://github.com/user-attachments/assets/373f9e53-066e-4ab6-854d-5d18bc8ea937" />
