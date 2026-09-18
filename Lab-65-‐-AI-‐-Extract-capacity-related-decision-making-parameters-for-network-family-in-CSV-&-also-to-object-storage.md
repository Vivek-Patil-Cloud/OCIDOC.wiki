# Network Family – Capacity Related Decision-Making Parameters

**Objective**

The objective of this is to **extract capacity-related and decision-making parameters from OCI Network resources**, generate the information in **CSV format**, and upload the CSV file to **OCI Object Storage**.

**Why We Did This**

We performed this to **automate Network resource inventory and capacity-related reporting**, which helps avoid manually checking network resources 
across multiple compartments.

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



**Network Family – Copilot Agent Prompt**

```
Signin into oci account and open in vscode workspace
IMPORTANT:
- Do NOT use the OCI Search menu to find Code Editor.
- Open Code Editor directly from the OCI Console top-right Code Editor option.
- After launching Code Editor, WAIT until it is completely loaded and fully interactive.
- Do NOT click Exit, close it, restart it, or launch another Code Editor session while it is loading.
- Once fully loaded, use the existing workspace `/home/patilvivek/oci-capacity-analysis`.

Then automatically:

1. Inspect the workspace.
2. Create a separate Python script for the Network Family lab and SAVE it.
3. Create/update `requirements.txt` if required and install dependencies.
4. Use the existing `~/.oci/config` API-key configuration.
5. Extract capacity-related decision-making parameters from OCI Network resources, including VCNs, Subnets, Route Tables, Security Lists, Network Security Groups, Internet/NAT/Service Gateways, DRGs/DRG Attachments, and Load Balancers where applicable.
6. Collect useful capacity-related parameters such as resource name/OCID, compartment, CIDR, subnet capacity, lifecycle state, resource counts, and other relevant network parameters available through OCI APIs.
7. Handle pagination, multiple compartments, and missing data gracefully.
8. Generate and SAVE:
   `output/network_capacity.csv`
9. Check whether the Object Storage bucket `network-capacity-output` exists.
10. If it does not exist, create it automatically.
11. Upload the CSV to:
    `capacity-analysis/network_capacity.csv`
12. Verify the uploaded CSV.
13. Run, test, fix errors, and rerun the workflow if required.
14. Provide a final summary showing the script path, CSV path, bucket name, and uploaded object path.

IMPORTANT:
- Object Storage is ONLY the destination for the CSV.
- Do NOT extract or analyze Object Storage capacity.
- Do not modify, delete, stop, or disrupt existing Network resources.

Do not just provide instructions or sample code. Actually open Code Editor, wait for it to fully load, create and save the script, run it, generate the CSV, create/check the bucket, upload the CSV, and verify the complete Network Family workflow.
```

**CSV Output**

[capacity-analysis_network_capacity.csv](https://github.com/user-attachments/files/32371000/capacity-analysis_network_capacity.csv)

**Python Script**

[network_capacity_lab.py](https://github.com/user-attachments/files/32371025/network_capacity_lab.py)



https://github.com/user-attachments/assets/a599a1cd-1556-437d-8b2f-ef11bbcd1330

