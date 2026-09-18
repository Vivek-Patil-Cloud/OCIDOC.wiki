# Compute Family – Capacity Related Decision-Making Parameters

**Objective**

The objective of this is to **extract capacity-related decision-making parameters from OCI Compute resources**, generate the information in 
**CSV format**, and upload the CSV file to **OCI Object Storage**.
**Why We Did This**

We performed this to **automate Compute resource inventory and capacity-related reporting** instead of collecting the information manually from the OCI Console.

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





**Compute Family – Copilot Agent Prompt**

```
Signin into oci account and open in vscode workspace
IMPORTANT BROWSER INSTRUCTION:
- Do NOT use the OCI Search menu to find Code Editor.
- From the OCI Console top-right toolbar, open the Cloud Shell/Code Editor menu and select Code Editor directly.
- If Code Editor is already open, reuse the existing Code Editor instead of opening another one.
- Wait for Code Editor to fully load before continuing.
- Do not navigate to unrelated OCI services.

After Code Editor is open, automatically:

1. Open/use the workspace `/home/patilvivek/oci-capacity-analysis`.
2. Inspect the workspace.
3. Create and SAVE the Python script for this Compute Family lab.
4. Create and SAVE `requirements.txt`.
5. Install the required Python dependencies.
6. Use the existing `~/.oci/config` API-key configuration.
7. Test OCI authentication.
8. Extract capacity-related decision-making parameters from OCI Compute, including instance name/OCID, compartment, shape, OCPU, memory, boot volume size, availability domain, fault domain, lifecycle state, and available CPU/memory utilization metrics.
9. Handle pagination, missing data, and unavailable metrics gracefully.
10. Generate and SAVE `output/compute_capacity.csv`.
11. Check whether the Object Storage bucket `compute-capacity-output` exists.
12. If it does not exist, create it automatically.
13. Upload the CSV to `capacity-analysis/compute_capacity.csv`.
14. Verify the uploaded CSV.
15. Fix errors and rerun the workflow if required.

Do not ask me to manually perform any step unless OCI requires credentials/MFA.

Do not modify, stop, resize, terminate, or delete any Compute resources.

Do not just explain or provide sample code. Actually navigate to Code Editor, create, save, run, test, and verify the complete Compute lab end-to-end.
```

**CSV Output**

[capacity-analysis_compute_capacity.csv](https://github.com/user-attachments/files/32370680/capacity-analysis_compute_capacity.csv)


**Python Script**

[compute_capacity.py](https://github.com/user-attachments/files/32370688/compute_capacity.py)

https://github.com/user-attachments/assets/edec96ee-671d-4675-a58e-60c2f0667857

