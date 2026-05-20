# What is vault?

OCI Vault is a secure service used to store, encrypt, and manage sensitive information for OCI resources like Compute instances and applications.

**It is mainly used for:**

•	Encrypting data 

•	Managing keys securely 

•	Rotating keys 

•	Protecting passwords, tokens, and certificates


## Why Vault is Important in OCI

In cloud environments, data security is very important. 

**OCI Vault helps organizations:**

•	Protect sensitive data 

•	Meet security compliance requirements 

•	Control access to encryption keys 

•	Reduce risk of data theft



## Advantages of Vault in OCI Compute

•	Improved security 

•	Centralized secret management 

•	Safe encryption 

•	Supports compliance requirements 

•	Prevents hardcoded passwords 

•	Easy key rotation 

•	Better control over sensitive data 





## Components of OCI Vault

### 1. Vault

A Vault is the main secure container used to store:

•	Encryption keys 

•	Secrets 

•	Certificates 

It acts like a secure locker inside OCI.

**Main Purpose**

•	Centralized security management 

•	Protect sensitive information 

•	Store encryption resources securely

**Types of Vaults**

**Default Vault**

•	Shared infrastructure 

•	Lower cost 

•	Suitable for normal workloads 

**Virtual Private Vault**

•	Dedicated HSM partition 

•	Higher security 

•	Used for enterprise workloads 

### 2. Master Encryption Key (MEK)

The Master Encryption Key is the primary key used to protect other keys and secrets.

Purpose

•	Encrypt data encryption keys 

•	Centralized encryption control 

•	Stronger security architecture 

It is one of the most important security components inside Vault.


### 3. Data Encryption Key (DEK)

A Data Encryption Key is used to encrypt actual application or storage data.

**Working**

•	DEK encrypts the data 

•	MEK encrypts the DEK 

This process is called Envelope Encryption

**Benefit**

•	Faster encryption 

•	Better performance 

•	Improved security 

### 4. Secrets

Secrets are sensitive values stored securely inside Vault.

**Examples**

•	Database passwords 

•	API keys 

•	SSH keys 

•	Tokens 

•	Certificates 

**Purpose**

•	Avoid hardcoding passwords in applications 

•	Securely manage confidential information 

Applications can retrieve secrets securely during runtime.

### 5. Key Versions

Each encryption key can have multiple versions.

**Purpose**

•	Key rotation (replacing new key with older one)

•	Security improvement 

•	Compliance requirements 

Older encrypted data can still work while new data uses the latest key version.



## Keys in vault

In Oracle OCI Vault, encryption keys are mainly divided into two types:

1.	Symmetric Keys 

2.	Asymmetric Keys 

Both are used for security and encryption, but their working process is different.



### 1. Symmetric Key



A Symmetric Key uses the same key for encryption and the same key for decryption.

**Example**

•	You lock a box using one key 

•	The same key opens the box 

That is symmetric encryption.


**OCI mainly uses:**

•	AES (Advanced Encryption Standard) 

AES-256 is widely used because it provides stronger security.



### 2. Asymmetric Key


An Asymmetric Key uses one key for encryption and another key for decryption 

These are called:

•	Public Key 

•	Private Key



Key | Purpose
-- | --
Public Key | Encrypt data
Private Key | Decrypt data


**Example**

•	A mailbox has a slot open to everyone 

•	Anyone can put letters inside 

•	But only the owner has the private key to open it 

That is asymmetric encryption.

OCI Vault Asymmetric Algorithms

**OCI supports:**

•	RSA keys 

•	ECDSA keys





**Difference between symmetric and asymmetric keys**


Symmetric   Key | Asymmetric   Key
-- | --
Uses one key | Uses two keys
Same key   encrypts and decrypts | Public key   encrypts, private key decrypts
Faster   encryption | Slower   encryption
Less secure   during key sharing | More secure
Best for   large data encryption | Best for   authentication and secure communication
Uses AES   algorithm | Uses RSA   algorithm
Low CPU usage | High CPU   usage
Does not   support digital signatures | Supports   digital signatures

## OCI Vault Architecture

```
+----------------------+
| OCI Compute Instance |
| Application Running  |
+----------------------+
           |
           | Request Secret
           v
+----------------------+
| OCI Vault            |
| Stores Secret        |
| DB Password/API Key  |
+----------------------+
           |
           | Encrypted Response
           v
+----------------------+
| Database/API Service |
+----------------------+
```



## Oracle Managed Keys and Customer Managed Keys

**Oracle Managed Keys**

Oracle Managed Keys are encryption keys automatically managed by Oracle OCI. OCI handles key creation, storage, security, and rotation. They are easy to use and require less management, but customers have limited control over the keys.

**Customer Managed Keys**

Customer Managed Keys are encryption keys created and controlled by the customer using OCI Vault. Customers manage key access, rotation, and security policies. They provide higher control and security but require more management effort.

## Steps to Create Vault in OCI

### Step 1 — Open OCI Vault Service

Menu → Identity & Security → Key management → Vault

<img width="975" height="363" alt="image" src="https://github.com/user-attachments/assets/22954668-6211-4ae0-9d22-b05a8c2c5696" />

 

### Step 2 — Select Compartment

•	Choose the required Compartment. Make sure you select the correct compartment where the Vault will be created 

Click “Create Vault”

<img width="974" height="315" alt="image" src="https://github.com/user-attachments/assets/f6f16019-3273-43c3-83d8-5845bb8cc8f5" />

 
### Step 3 — Enter Vault Details

Fill the required information.

Vault Name

 And click create vault
 

<img width="975" height="366" alt="image" src="https://github.com/user-attachments/assets/3d27381a-d7cd-461c-adf1-a7ff0ea20cd0" />

<img width="975" height="384" alt="image" src="https://github.com/user-attachments/assets/862d2f18-ab28-4e1f-a898-a2d0299323f1" />


### Step 4 — Create Encryption Key

Inside the Vault:

Go to Master Encryption Keys

Click Create Key


<img width="974" height="316" alt="image" src="https://github.com/user-attachments/assets/2f7c0987-6db8-4006-9a57-1cc7fe57f44a" />



### Step 5 — Enter Key Details

Provide:

•	Protection Mode (HSM or Software)

•	Name

Key Shape: Algorithm (AES or RSA)

Key Shape: Length (128 bits, 192 bits, 256 bits)

Click “Create Key”


<img width="975" height="374" alt="image" src="https://github.com/user-attachments/assets/58c3be20-4c3d-4bd0-8b83-700a63b84aea" />

<img width="975" height="395" alt="image" src="https://github.com/user-attachments/assets/e07568d8-bafd-4ef3-a67d-989c56c45076" />


 
**1. HSM Protection Mode**

HSM stands for Hardware Security Module In this mode, encryption keys are stored inside dedicated hardware security devices instead of normal software memory.

OCI uses FIPS 140-2 Level 3 certified HSMs to provide very high security.

**2. Software Protection Mode**

In Software Protection Mode, encryption keys are protected using software-based security instead of dedicated hardware devices.
The keys are stored securely within OCI software systems.


**Main Difference**

HSM   Protection Mode | Software   Protection Mode
-- | --
Hardware-based   security | Software-based   security
Higher   security | Lower   security
Uses   dedicated HSM devices | Uses OCI   software protection
Best for   sensitive workloads | Best for   normal workloads
More   expensive | More   cost-effective
Compliance-friendly | Limited   compliance support


