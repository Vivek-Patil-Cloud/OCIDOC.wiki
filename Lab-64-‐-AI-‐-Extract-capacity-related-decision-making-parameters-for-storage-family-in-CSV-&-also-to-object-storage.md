# Storage Family – Capacity Related Decision-Making Parameters

**Objective**

The objective of this is to **extract capacity-related decision-making parameters from OCI Storage resources**, generate the information in **CSV 
format**, and upload the CSV file to **OCI Object Storage**.

**Why We Did This**

We performed this to **automate Storage resource inventory and capacity-related reporting** and avoid manually collecting storage information from 
multiple compartments.

**Note:** Object Storage is used only as the **destination for the generated CSV**, not as the source for Storage capacity analysis.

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



**Storage Family – Copilot Agent Prompt**

```
Signin into oci account and open in vscode workspace
IMPORTANT — CODE EDITOR OPENING:
- Do NOT use the OCI Search menu to find Code Editor.
- From the OCI Console top-right toolbar, open the Cloud Shell/Code Editor menu and select Code Editor directly.
- If Code Editor is already open and fully loaded, reuse it. Do NOT open another Code Editor.
- After selecting Code Editor, WAIT until Code Editor is completely loaded and the full Code Editor interface, workspace/file explorer, terminal, and editor are visible and ready.
- Do NOT click Exit, close the Code Editor, switch back to the OCI Console, or perform any other action while Code Editor is still loading.
- Do NOT start creating files or running commands until Code Editor is fully ready.
- If the Code Editor loading screen takes time, wait patiently and continue only after it is fully loaded.
- Never reopen Code Editor because it is still loading.

After Code Editor is fully ready:

1. Open/use the workspace `/home/patilvivek/oci-capacity-analysis`.
2. Create a separate Python script for the Storage Family lab and SAVE it in the workspace.
3. Create/update `requirements.txt` if required and install dependencies.
4. Use the existing `~/.oci/config` API-key configuration for OCI authentication.
5. Extract capacity-related decision-making parameters from OCI Storage resources, including relevant storage resource name/OCID, compartment, availability domain, lifecycle state, storage type, provisioned capacity/size, creation time, and other useful capacity-related parameters available through OCI APIs.
6. Handle pagination, multiple compartments, missing data, and unavailable parameters gracefully.
7. Generate and SAVE:
   `output/storage_capacity.csv`
8. Check whether the Object Storage bucket `storage-capacity-output` exists.
9. If the bucket does not exist, create it automatically.
10. Upload the CSV to:
    `capacity-analysis/storage_capacity.csv`
11. Verify the uploaded CSV successfully.
12. Run and test the complete workflow and fix errors where possible.
13. Provide a final summary showing the script path, CSV path, bucket name, and uploaded object path.

IMPORTANT:
- Object Storage is ONLY the destination for the generated CSV.
- Do NOT extract or analyze Object Storage capacity data.
- Do NOT generate an Object Storage capacity CSV.
- Do not modify, resize, delete, stop, or terminate existing Storage resources.

Do not just provide instructions or sample code. Actually create, save, run, test, and verify the complete Storage Family automation.
```
**CSV Output**

[capacity-analysis_storage_capacity.csv](https://github.com/user-attachments/files/32370936/capacity-analysis_storage_capacity.csv)

**Python Script**

[storage_capacity.py](https://github.com/user-attachments/files/32370976/storage_capacity.py)




https://github.com/user-attachments/assets/a2cf329d-4774-4ae0-814e-06578379398c

