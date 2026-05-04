#  What is Object Storage?

**Object Storage is used to store unstructured data like**:

•	Backups 


•	Images & videos 

•	Logs 

•	Large files 

It works using buckets (like folders) where objects (files) are stored.

## Prerequisites: IAM Policies

**Before you can create a bucket, your user group needs the correct permissions. Policies in OCI are written at the compartment or tenancy level.** 

•	**To manage everything (Full Control):**

        Allow group <Group_Name> to manage object-family in compartment <Compartment_Name>

•	**To just upload and view (Restricted):**


        Allow group <Group_Name> to use object-family in compartment <Compartment_Name>



# Step-by-Step: Create Bucket
 
## Step 1: Login to OCI Console

•	**Go to → Storage → Object Storage & Archive Storage → Buckets**

<img width="973" height="444" alt="image" src="https://github.com/user-attachments/assets/0c682dc1-23aa-4cd7-b34d-bebbff60b8ad" />

•	**Create Bucket**

•	**Select Compartment**

o	Choose your working compartment (important)

•	**Click Create Bucket** 



<img width="973" height="402" alt="image" src="https://github.com/user-attachments/assets/11537758-cfb6-4983-abf5-7534b947131d" />


**Fill details:**


•	**Bucket Name**  

•	**Bucket Scope**: Namespace (recommended) and Region

o	Namespace: Every OCI tenancy has a unique, system-generated "Namespace" that spans all compartments. You’ll need this name if you ever use 
the API or CLI.  

•	**Storage Tier: Standard and Archive** 

o	Choose Standard (recommended for practice) 

1. **Standard Storage (Hot Storage)**

This is the default tier designed for data you need to access frequently and immediately.

•	**Access Time**: Instant. There is no delay when you click download or read a file.

•	**Best Use Cases:**

1.	Hosting website images or videos.

2.	Active log files for real-time monitoring.

3.	Data being processed by big data or analytics applications.

•	**Cost:** Higher storage cost per GB, but generally lower or no costs for data retrieval.

2. **Archive Storage (Cold Storage)**

This is a budget-friendly tier designed for data that is rarely accessed and needs to be kept for long periods (compliance, backups, etc.).

•	**Access Time**: Not instant. Before you can download a file, you must "Restore" it. This process can take anywhere from minutes to hours 
depending on the object size.

•	**Best Use Cases:**

1.	Offsite backups or disaster recovery data.

2.	Regulatory data that must be kept for several years but is almost never viewed.

3.	Raw "historical" data that isn't needed for daily operations.

•	**Cost**: Very low storage cost per GB. However, you are often charged for "restoring" the data, and there is usually a minimum retention 
period (e.g., 90 days). If you delete the data before that time, you might still be charged for the full 90 days.

•	**Enable auto-tiering**

•	**Encryption**: 

o	Oracle-managed key (default) 

•	**Click Create**


<img width="974" height="973" alt="image" src="https://github.com/user-attachments/assets/b2f2c904-f120-4e65-97b0-648a90050f22" />

## Step 2.  Upload Object (File)

Steps:

1.	**Open your bucket** 

2.	**Click Upload**

<img width="973" height="396" alt="image" src="https://github.com/user-attachments/assets/a03f00d2-923c-48e2-bcdd-c0f0d8b71e4d" />


3.	**Select file** 

4.	**Click Upload Object** 

5.	**And Click next**

<img width="975" height="414" alt="image" src="https://github.com/user-attachments/assets/38649f38-082a-4106-abda-fe9742bb9efc" />

6.  **Then click upload Objects**

<img width="975" height="367" alt="image" src="https://github.com/user-attachments/assets/3e74d0b4-f540-43df-873c-1c7f6a4fe487" />

## Step 3: Create Pre-Authenticated Request (PAR)

**A PAR allows users to access or upload objects without having OCI credentials. It is a time-limited, secure URL.  Used to share private objects securely without login.**

**Steps:**

1.	**Open Bucket** 

2.	**Go to Management**

3.	**Go to Pre-Authenticated Requests** 

4.	**Click Create Pre-Authenticated Request** 

<img width="975" height="399" alt="image" src="https://github.com/user-attachments/assets/d2ddb50b-4754-4f13-95d4-d09b52ba8dce" />

**Fill details:**

•	**Name** 

•	**Pre-authenticated request target**: 

1.	**Bucket (all objects)** : This option creates a request that grants access to every object currently stored within the entire bucket

2.	**Object (specific file)** : This option creates a request that applies strictly to one specific individual file or object.

3.	**Objects with prefix** : This option creates a request that applies to all objects whose names begin with a specific string or folder path.


•	**Access type:** 

1.	**Permit object reads**: This allows the user to view or download objects, but they cannot upload new files or modify existing ones.

2.	**Permit object writes**: This allows the user to upload new objects to the bucket, but they cannot see or download what is already there.

3.	**Permit object reads and writes**: This provides full access to both download existing data and upload new data using the same request URL.

•	E**xpiration date → must set** 

**Click Create pre-authenticated request**


<img width="973" height="392" alt="image" src="https://github.com/user-attachments/assets/5ace862c-1283-4111-b0c0-4b6122bd2d8e" />

**After clicking on Create Pre-Authenticated Request, a tab will appear on the screen containing a Pre-Authenticated Request URL address. You need to copy and save that URL because it will not be shown again.**

<img width="975" height="465" alt="image" src="https://github.com/user-attachments/assets/62219d40-ab78-40f6-aafb-5eca67673956" />

J**ust share this URL with the person you want to give access to for that particular object. They only need to copy that address and paste it into Google to open the object. They can execute read/write actions depending on the access type given to them.**


<img width="975" height="483" alt="image" src="https://github.com/user-attachments/assets/7789cda8-a3ae-4ec0-9509-23d879e2a879" />

## Step 4: Create Lifecycle Rule

**Lifecycle management helps you reduce costs by automating the movement or deletion of data. Automate storage cost management.**

**Steps:**

1.	**Open Bucket** 

2.	**Go to policies**

3.	**Go to Lifecycle Policy Rules** 

4.	**Click Create Rule** 


<img width="974" height="380" alt="image" src="https://github.com/user-attachments/assets/fee8853c-3a13-4da5-b253-9eb6e979c942" />


**Fill Details:**

•	**Name** 

•	**Target:**

o	**Objects** : This targets the actual files stored in your bucket, allowing you to automatically transition them to different storage tiers or 
delete them after a set time.

o	**Uncommitted multipart uploads** : This targets failed or incomplete file uploads that are taking up space; the rule can automatically clean these up to prevent unnecessary storage costs.

•	**Lifecycle Action**: 

o	Move to Archive

o	Delete 

•	**Condition:** 

o	Age (days) → e.g., 30 

**Click Create**

<img width="975" height="389" alt="image" src="https://github.com/user-attachments/assets/8bd658d6-e9f7-4f28-9a5c-e6760e8be2d8" />

## Step 5: Create Retention Rule

**Retention rules are for Compliance and Security. They prevent objects from being deleted or modified, even by an administrator. Protect objects from deletion/modification (compliance/legal use)**

 **Steps:**

1.	**Open Bucket**

2.	**Go to Policies**

3.	**Go to Retention Rules**

4.	**Click Create Retention Rule**


<img width="973" height="333" alt="image" src="https://github.com/user-attachments/assets/f54e6300-54b9-43b7-841e-6c2ed687ada4" />

**Fill Details:**

•	**Name**

•	**Retention rule type:** 

o	**Time-bound :** This rule protects objects for a specific duration (e.g., 5 years), preventing any deletion until the time expires. It is commonly used to meet regulatory requirements for data that must be kept for a set period.

o	**Indefinite :** This rule prevents the deletion or modification of objects for an unspecified amount of time. The data remains protected until an administrator explicitly deletes the rule itself.

•	**Retention duration:**

**The retention duration that you specify is applied to each object individually, and is based on the object's last modified timestamp.**

 **Click Create**

<img width="975" height="391" alt="image" src="https://github.com/user-attachments/assets/2813d874-83f2-4446-90de-6bfa04027c8a" />

**Optional: Lock the Rule**

•	**After testing, you can click Lock** 

•	**After locking:** 

o	Cannot delete objects before expiry 


o	Cannot modify rule 

 **VERY IMPORTANT**

•	**Once locked, rule cannot be removed or changed** 


