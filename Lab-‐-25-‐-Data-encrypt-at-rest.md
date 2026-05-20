# Data Encryption at Rest

**What is Data Encryption at Rest?**

Data Encryption at Rest is a security process where data is automatically encrypted before being stored in storage systems such as:

•	Block Volumes 

•	Boot Volumes 

•	Object Storage 

•	Databases 

•	File Storage 

The main purpose is to protect stored data from unauthorized access.

In Oracle OCI, encryption at rest ensures that even if someone gains physical or unauthorized access to storage devices, the data remains 
unreadable without the encryption key.


**Main Idea of Encryption at Rest**
```
Original Data
      ↓
Encrypted using Encryption Key
      ↓
Stored Securely in Encrypted Format
```

**When authorized users access the data:**
```
Encrypted Data
      ↓
Decrypted using Encryption Key
      ↓
Readable Original Data
```

**Architecture Diagram of Data Encryption at Rest**

```
+------------------------+
| User / Application     |
| Sends Data             |
+------------------------+
            |
            | Write Data
            v
+------------------------+
| OCI Service            |
| Block Volume / DB /    |
| Object Storage         |
+------------------------+
            |
            | Request Encryption Key
            v
+------------------------+
| OCI Vault              |
| Stores Encryption Key  |
| AES / RSA Keys         |
+------------------------+
            |
            | Return Key Securely
            v
+------------------------+
| OCI Encryption Engine  |
| Encrypt Data           |
+------------------------+
            |
            | Encrypted Data
            v
+------------------------+
| Storage at Rest        |
| Data Stored Encrypted  |
+------------------------+
```

## Step-by-Step Working Explanation

### Step 1 — User/Application Sends Data

The user or application stores data into an OCI service.

**Example:**

•	Uploading files to Object Storage 

•	Writing records into Database 

•	Saving data into Block Volume 



### Step 2 — OCI Service Receives Data

OCI services prepare the data for storage.

**Examples:**

•	OCI Block Volume 

•	OCI Database 


•	OCI Object Storage 



### Step 3 — OCI Vault Provides Encryption Key

**Before storing the data**:

•	OCI requests an encryption key from OCI Vault 

**OCI Vault securely stores:**

•	AES keys 

•	RSA keys 

•	Customer-managed keys 



### Step 4 — Data Encryption Process

**OCI encryption engine encrypts the data using:**

AES-256 Encryption

The original readable data becomes unreadable encrypted data.

**Example:**

**Original Data**

```
Password123
```

**Encrypted Data**

```
X8@fL92#kP
```


### Step 5 — Encrypted Data Stored

The encrypted data is stored securely in OCI storage systems.

This stage is called:

Data at Rest.Because the data is now stored and inactive.



### Step 6 — Authorized Access

**When authorized users request the data:**

•	OCI retrieves encrypted data 

•	OCI Vault provides the key securely 

•	Data is decrypted automatically 

Users see normal readable data.



**Important Security Concept**

**Even if:**

•	storage disks are stolen 

•	unauthorized access occurs 

•	storage systems are compromised 

**The attacker only sees:**

Encrypted Unreadable Data

Without the encryption key, the data cannot be understood.


**OCI Services Supporting Encryption at Rest**

* Block Volume	

* Boot Volume	

* Object Storage	

* OCI Database	

* File Storage	

* Archive Storage	



**Types of Encryption Keys Used**

**OCI supports:**

Oracle Managed Keys

OCI manages the encryption keys automatically.



Customer Managed Keys

Customer manages keys using OCI Vault.



**Encryption Algorithms Used**

**OCI commonly uses:**

AES-256

**Because it provides:**

•	High security 

•	Fast encryption 

•	Enterprise-grade protection 



**Example 1 — Block Volume Encryption**

```
Compute Instance
       ↓
Block Volume
       ↓
Encrypted using Vault Key
       ↓
Stored Securely
```

**If someone accesses the disk directly:**

•	data remains encrypted 



**Example 2 — Database Encryption**

```
Application
      ↓
OCI Database
      ↓
Database Files Encrypted
      ↓
OCI Vault Manages Key
```


**Example 3 — Object Storage Encryption**

```
User Uploads File
        ↓
OCI Object Storage
        ↓
File Encrypted Automatically
        ↓
Stored Securely
```


**Role of OCI Vault**

**OCI Vault performs:**

•	Secure key storage 

•	Key rotation 

•	Access control 

•	Key versioning 

•	HSM protection 

Vault is the central security component for encryption management.



## Security Benefits of Encryption at Rest

**1. Protects Stored Data**

Data remains secure while stored.



**2. Prevents Unauthorized Access**

Even physical storage access cannot reveal readable data.



**3. Compliance Support**

**Helps meet:**

•	PCI-DSS 

•	HIPAA 

•	ISO standards 



**4. Better Cloud Security**

Protects enterprise workloads.



**5. Secure Backup Protection**

Backups remain encrypted as well.





# Encryption in Transit

Encryption in Transit is the process of protecting data while it is moving between systems, networks, or applications. The data is encrypted 
before transmission and decrypted only after reaching the authorized destination.

Its main purpose is to prevent attackers from reading or stealing data during network communication.

**In Oracle OCI, Encryption in Transit is commonly used for:**

•	HTTPS website communication 

•	API communication 

•	Database connections 

•	SSH access 

•	Secure cloud networking 

**OCI mainly uses:**

•	SSL/TLS protocols 

•	RSA certificates 

•	Secure encryption algorithms 



**How It Works**

```
Sender
   ↓
Data Encrypted
   ↓
Secure Network Transfer
   ↓
Data Decrypted
   ↓
Receiver
```

**Example**

**When a user opens a secure HTTPS website:**

•	Data travels in encrypted format 

•	Attackers cannot read the information during transmission 



**Benefits**

•	Protects moving data 

•	Prevents data interception 

•	Improves network security 

•	Secures communication between systems 

**Difference Between Encryption at Rest and Encryption in Transit**


Encryption   at Rest | Encryption   in Transit
-- | --
Protects   stored data | Protects   moving data
Data inside   storage | Data moving   over network
Uses storage   encryption | Uses   HTTPS/TLS
Example: Disk   encryption | Example:   Secure website traffic

