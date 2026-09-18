# IAM Family – Users, Groups, Dynamic Groups & Policies

**Objective**


The objective of this is to **extract all Users, Groups, Dynamic Groups, and IAM Policies across the tenancy and its compartments**, generate the 
information in **CSV format**, and upload the CSV file to **OCI Object Storage**.

**Why We Did This**

We performed this to **automate IAM inventory and access-related reporting** across the tenancy instead of manually checking Users, Groups, 
Dynamic Groups, and Policies in each compartment.

## OCI API Authentication Prerequisite

•	**OCI API Key Authentication** is configured for programmatic access to OCI. 

•	OCI configuration file is created at: ```~/.oci/config```

•	The configuration contains the required OCI API authentication details such as: 

o	**User OCID** 

o	**Tenancy OCID** 

o	**Fingerprint** 

o	**Region** 

o	**Private key file path** 

•	The OCI private key is stored securely at: ```~/.oci/oci_api_key.pem```

•	The Python scripts use **~/.oci/config** for OCI authentication. 

•	OCI CLI authentication was verified successfully before running the automation. 

•	Required **OCI Python SDK (oci)** and **Pandas (pandas)** packages are installed. 

•	Required permissions are available to read the respective OCI resources and upload the generated CSV to **Object Storage**.



**IAM Family – Copilot Agent Prompt**
```
Signin into oci account and open in vscode workspace

1. OPEN OCI CODE EDITOR
- Open OCI Code Editor from the OCI Console top-right "Code Editor" option.
- Do NOT use OCI Search.
- If Code Editor is already open and fully loaded, reuse it.
- After launching Code Editor, WAIT until it is completely loaded and interactive.
- Make sure Explorer, editor and terminal are available before continuing.
- Do NOT click Exit, close, restart, or launch another Code Editor while it is loading.

2. WORKSPACE AND AUTHENTICATION
Use this workspace:

/home/patilvivek/oci-capacity-analysis

Create a NEW Python script specifically for this IAM Family task.

Use the existing OCI API configuration:

~/.oci/config

Do NOT use any Terraform private-key path.

If required, create/update requirements.txt with the minimum required Python packages.

3. EXTRACT IAM INFORMATION
The Python script must discover the tenancy and recursively discover ALL compartments, including nested compartments.

Extract all available:

- Users
- Groups
- Dynamic Groups
- IAM Policies

Capture useful available information such as:

- Resource Type
- Name
- OCID
- Compartment / Tenancy
- Lifecycle State
- Description
- Time Created
- Policy Statements
- Other relevant IAM attributes available through OCI APIs

Handle:

- Pagination
- Nested compartments
- API errors
- Missing or unavailable fields

IAM policies may be tenancy-level or associated with compartments. Capture the available policy context correctly from the OCI API and do not invent compartment assignments.

Do NOT create, modify, update, delete, disable, or otherwise change any IAM resource.

4. GENERATE CSV

Create the output directory if required.

Generate:

/home/patilvivek/oci-capacity-analysis/output/iam_inventory.csv

The CSV must clearly identify whether each record is a User, Group, Dynamic Group, or Policy.

5. OBJECT STORAGE

Use Object Storage ONLY as the destination for the generated CSV.

Bucket name:

iam-inventory-output

If the bucket does not exist, create it.

Upload the generated CSV as:

capacity-analysis/iam_inventory.csv

After uploading, verify that the object exists successfully in the bucket.

6. VALIDATION

Actually create the script, save it, install required dependencies if necessary, run it, and verify the result.

If any error occurs:

- Diagnose the error.
- Fix the script.
- Run it again.
- Verify the CSV.
- Verify the Object Storage upload.
Do not just provide code or instructions. Actually complete the task.
At the end, provide a short completion summary containing:
```
**CSV Output**

[capacity-analysis_iam_inventory.csv](https://github.com/user-attachments/files/32371067/capacity-analysis_iam_inventory.csv)




**Python Script**

[iam_inventory.py](https://github.com/user-attachments/files/32371072/iam_inventory.py)






https://github.com/user-attachments/assets/19b673f6-3720-4d40-8280-b525f4b51264



