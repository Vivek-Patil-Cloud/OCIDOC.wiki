# Create Instance through Terraform and Stack in OCI

## Introduction to Terraform

**Terraform** is an **Infrastructure as Code (IaC)** tool developed by **HashiCorp** that is used to **create, manage, and automate infrastructure** through code. Instead of **manually creating resources** from the **cloud console**, Terraform allows users to define the required infrastructure in **configuration files** and **deploy** it in a consistent and repeatable way.

In **Oracle Cloud Infrastructure (OCI)**, **Terraform** can be used to **provision and manage resources** such as c**ompute instances, virtual cloud networks (VCNs), subnets, block volumes, load balancers**, and **many other OCI services**. Terraform uses **provider blocks** to connect to OCI and **resource blocks** to define what infrastructure needs to be created.

**Terraform follows a simple workflow:**

•	Write the Terraform configuration 

•	Initialize the working directory using terraform init 

•	Review the execution plan using terraform plan 

•	Create or update resources using terraform apply 

•	Delete resources when no longer needed using terraform destroy 

**Using Terraform provides several benefits such as:**

•	Automation of infrastructure deployment 

•	Consistency and repeatability 

•	Version control for infrastructure 

•	Reduced manual effort 

•	Faster provisioning and easier management of cloud resources





# Method 1: Create Instance through Terraform and Stack using CLI



## Step 1: Create the Compute Instance and Save it as a Stack

In the **OCI Console**, start creating a **Compute Instance** and complete all the required details. On the Review page, click **Save as Stack** instead of **Create**. This saves the instance configuration as a **Resource Manager Stack** that can be used with Terraform.

 
<img width="974" height="379" alt="image" src="https://github.com/user-attachments/assets/c23e0038-cca4-4d51-87bb-911873f61e3d" />


## Step 2: Create the Resource Manager Stack

After clicking **Save as Stack**, the **Create Stack** page opens.

•	In S**tack information**, verify the **Stack Name**, **Compartment**, and **Terraform Version**, then click **Next**. 

 
<img width="974" height="729" alt="image" src="https://github.com/user-attachments/assets/9de90c5d-0658-4ae9-8047-1ff2239a5220" />


•	In **Configure variables**, review the variables and keep the default values if no changes are required, then click **Next**. 


<img width="975" height="197" alt="image" src="https://github.com/user-attachments/assets/2414e39c-f8d5-4456-b900-5afa087886d1" />

 

•	In the **Review page**, verify the **stack details**. If you want OCI to create the resources immediately, select **Run apply**. 

•	Click **Create**. 


<img width="974" height="603" alt="image" src="https://github.com/user-attachments/assets/dce8d300-5949-436d-87c1-32acc0e80d9f" />


 

## Step 3: Download the Terraform Configuration

After the stack is created, open the **Stack details** page and click **Download** next to **Terraform configuration** to download the Terraform files to our local machine.


<img width="974" height="382" alt="image" src="https://github.com/user-attachments/assets/530dc990-2203-44c8-9237-0e8364c334b1" />



## Step 4: Open the Code Editor

Open your preferred code editor, such as **VS Code, IntelliJ**, or any editor where you want to work with the Terraform files. Here we use **Oracle Code Editor.**


<img width="479" height="220" alt="image" src="https://github.com/user-attachments/assets/e0bf5fb9-c688-42d6-976e-6a900eff769d" />


## Step 5: Create the Terraform Script File

Create a new file for the Terraform script. Then open the Terraform configuration file downloaded from the stack, copy its code, paste it into the 
new file, and save it.

Example file name: main.tf

 
<img width="973" height="402" alt="image" src="https://github.com/user-attachments/assets/00287fe1-7ba1-4d3a-8c96-b14e3c3373ac" />



## Step 6: Generate and Configure the OCI API Signing Key

Open the **OCI Console**, click the **Profile icon**, and go to **User settings**. Under **Resources**, open **Tokens and Keys** and click **Add API Key.**

 
 
<img width="974" height="252" alt="image" src="https://github.com/user-attachments/assets/6f97c231-f434-4743-a627-23397b0ab1b5" />


<img width="975" height="314" alt="image" src="https://github.com/user-attachments/assets/148c24e7-0cf1-4b56-936c-59f60d4bb340" />



Choose **Generate API Key Pair** if you want OCI to create the key pair automatically, or choose **Paste public keys** if you already have a public key. Download the generated **private key** and **public key**, or save the private key securely if it is already available.

 
<img width="975" height="472" alt="image" src="https://github.com/user-attachments/assets/e6c61155-0a96-4408-a393-025dda344923" />



After the key is generated, click **Add** to upload the public key to OCI. The **configuration preview** displays details such as **user OCID, tenancy OCID,** **fingerprint**, and **region**, which can be used in the Terraform provider block.
 

<img width="975" height="460" alt="image" src="https://github.com/user-attachments/assets/c5c50b6e-fa33-4b31-9a45-5db9803aa564" />


## Step 7: Create the Private Key File

Create a file for the **private key**, paste or upload the private key content into that file, and save it in the required location. This file will be referenced in the OCI Terraform provider configuration.

Example path: ~/.oci/oci_api_key.pem


<img width="974" height="374" alt="image" src="https://github.com/user-attachments/assets/cc6a43b2-91e5-48b8-a406-b7cf2cf3d281" />


## Step 8: Configure the OCI Provider Block

In the Terraform script, update the provider "oci" block with the required OCI authentication details such as:

**•	auth**

**•	tenancy_ocid**

**•	user_ocid**

**•	fingerprint**

**•	private_key_path**

**•	region**

Example:

```
provider "oci" {
  auth             = "APIKey"
  tenancy_ocid     = "ocid1.tenancy.oc1...."
  user_ocid        = "ocid1.user.oc1...."
  fingerprint      = "xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx:xx"
  private_key_path = "~/.oci/oci_api_key.pem"
  region           = "us-phoenix-1"
}
```

<img width="975" height="185" alt="image" src="https://github.com/user-attachments/assets/3c8fac6f-918f-489f-aa35-18980c0e883b" />


## Step 9: Open the Terminal

Open the terminal and navigate to the folder where the Terraform files are saved.

Example:

```
cd <terraform-folder-path>
```

## Step 10: Initialize Terraform

Run the following command to initialize Terraform in the working directory:

```
terraform init
```

<img width="975" height="373" alt="image" src="https://github.com/user-attachments/assets/461706d6-dab9-4cef-a425-41eb9b8545b2" />

 

This command downloads the required Terraform provider plugins and prepares the working directory.

## Step 11: Review the Execution Plan

Run the following command to review the execution plan and verify the resources Terraform will create:

```
terraform plan
```
 

<img width="975" height="209" alt="image" src="https://github.com/user-attachments/assets/b1d78342-04cd-4b98-98f2-7c25162d6b1e" />


<img width="975" height="171" alt="image" src="https://github.com/user-attachments/assets/e00f10cb-cb8d-48dc-8f6f-0c54dae775dd" />

 

This step helps confirm that the configuration is correct before creating the resources.

## Step 12: Apply the Terraform Configuration



Run the following command to create the resources in OCI:

```
terraform apply
```
 

<img width="974" height="211" alt="image" src="https://github.com/user-attachments/assets/86100e56-2f79-48f8-8f58-754fb0da79d7" />


<img width="974" height="155" alt="image" src="https://github.com/user-attachments/assets/71ebfa42-3181-41b2-9dfe-2cd1c6cf2a66" />


 

When prompted for confirmation, type **yes** and press **Enter**.

## Step 13: Verify the Compute Instance

After the terraform apply command completes successfully, go to the **OCI Console** and verify that the **compute instance** has been created 
successfully.


<img width="975" height="390" alt="image" src="https://github.com/user-attachments/assets/7adb386b-9985-4533-bc62-4f4d724109c2" />

 

## Step 14: Destroy the Terraform Resources

If you want to delete the resources created by Terraform, run the following command:

```
terraform destroy
```


Review the resources listed for deletion. When prompted for confirmation, type **yes** and press **Enter**.

 
<img width="974" height="180" alt="image" src="https://github.com/user-attachments/assets/5206752d-5e2e-4608-acdf-ee653dfdb3bb" />

<img width="974" height="163" alt="image" src="https://github.com/user-attachments/assets/5573dc79-db4a-421a-ad7e-832fb5d37e15" />


## Step 15: Verify Resource Deletion

After the terraform destroy command completes successfully, verify in the OCI Console that the compute instance and any related resources created 
by Terraform have been deleted.


<img width="975" height="325" alt="image" src="https://github.com/user-attachments/assets/19800e48-effe-486e-a306-10020cf1d0c0" />



### Additional Notes

•	Make sure the **Terraform file, private key file,** and **provider** configuration are all correct before running terraform init, plan, or apply. 

•	The **region** in the provider block should match the OCI region where you want to create the resources. 

•	If we are running Terraform from our **local machine**, the recommended authentication method is **APIKey**. 

•	Keep the private key file secure and do not share it with others.



### Common auth methods in the OCI Terraform provider

**1. APIKey**

**When to use:**

Use this method when running Terraform from our **local machine, laptop, VS Code, or any external system** outside OCI.

**How it works:**

You generate an **OCI API signing key** for your user, upload the public key to OCI, and then provide details such as **tenancy OCID, user OCID, fingerprint, private key path,** and **region** in the provider block.

**2. InstancePrincipal**

**When to use:**

Use this when Terraform is running **from an OCI Compute instance** and you want that instance to access OCI resources without storing API keys.

**How it works:**

You create a **dynamic group** for the instance and add the required **IAM policies**. Then Terraform authenticates using the instance identity itself.

**3. SecurityToken**

**When to use:**

Use this when you want **temporary, session-based authentication** instead of a permanent API key.

**How it works:**

A temporary **security token** is generated (usually through OCI CLI/session authentication), and Terraform uses that token to access OCI resources.

**4. ResourcePrincipal**

**When to use:**

Use this when Terraform or automation is running **inside an OCI service** that needs to access other OCI resources.

**How it works:**

The OCI service/resource uses its own identity to authenticate, and access is controlled through **IAM policies**.

**5. OKEWorkloadIdentity**

**When to use:**

Use this when your workload is running **inside an OKE (Oracle Kubernetes Engine) cluster** and needs access to OCI resources.

**How it works:**

The Kubernetes workload uses **OKE workload identity** instead of API keys, and OCI permissions are granted through the required policies.



# Method 2: Create Instance through Terraform and Stack using GUI in OCI

## Step 1: Save the Instance Configuration as a Stack

In the **OCI Console**, start creating a **Compute Instance** and complete all the required details. On the **Review** page, click **Save as Stack** instead of **Create**. This saves the instance configuration as a **Resource Manager Stack** that can be managed through Terraform in OCI.

 
<img width="974" height="379" alt="image" src="https://github.com/user-attachments/assets/90586b15-6c99-4a0f-8338-f733e7324cde" />


## Step 2: Verify the Created Stack in Resource Manager

After clicking **Save as Stack**, the stack is created successfully in **Resource Manager**. Open **Developer Services → Resource Manager → Stacks** and verify that the newly created stack is listed with the status **Active**.

 

<img width="975" height="381" alt="image" src="https://github.com/user-attachments/assets/042b7a95-57b0-4c92-b438-e21142bf7c0d" />


## Step 3: Open the Stack and Run a Plan Job

Open the created stack in **Resource Manager** and run a **Plan** job. The Plan job reviews the Terraform configuration and shows the resources that will 
be created by the stack without actually provisioning them.

 
<img width="975" height="361" alt="image" src="https://github.com/user-attachments/assets/abad7c24-5c6b-44f2-8dc2-823cd7fbea56" />

 
<img width="974" height="374" alt="image" src="https://github.com/user-attachments/assets/0e679a54-83dd-41f5-8163-08818a89e899" />



## Step 4: Review the Plan Job Output

After the Plan job completes successfully, open the **Jobs** section of the stack and review the plan output. Verify the resources that Terraform is going to create and confirm that the configuration is correct before proceeding with the apply operation.

 
<img width="975" height="607" alt="image" src="https://github.com/user-attachments/assets/adb0ff14-ba2f-48b1-95ad-c1a0965391de" />


## Step 5: Run the Apply Job

After reviewing the Plan job output, click **Apply** in the stack to create the resources defined in the Terraform configuration.

 

<img width="975" height="361" alt="image" src="https://github.com/user-attachments/assets/2be62499-c656-49e1-a5c4-4b0bc5729f78" />

<img width="974" height="372" alt="image" src="https://github.com/user-attachments/assets/3a69b12d-6b40-4742-9e90-7932289a8226" />
 

**Apply job plan resolution:**

This option defines how the apply job uses the existing Terraform plan before creating resources. When it is set to **Automatically approved**, the apply job proceeds directly without waiting for manual approval.

## Step 6: Review the Apply Job Output

After the Apply job completes successfully, open the **Jobs** section of the stack and verify that the apply job status is **Succeeded**.

<img width="975" height="606" alt="image" src="https://github.com/user-attachments/assets/df0ed508-8fca-4c18-9ec1-d4d26bc2c1f9" />



## Step 7: Verify the Created Compute Instance

After the apply job is completed successfully, go to the **OCI Console** and verify that the **compute instance** has been created successfully.

<img width="974" height="391" alt="image" src="https://github.com/user-attachments/assets/88fd5c2e-1aa9-476d-92b3-a511cfe7b8a8" />


## Step 8: Run the Destroy Job

If you want to remove the resources created by the stack, open the stack in **Resource Manager** and run a **Destroy** job.

A **Plan** job **is not mandatory before Destroy**. You can directly run the Destroy job from the stack. Running a plan before destroy is optional and is useful only if you want to review which resources will be deleted before starting the destroy operation.

 
<img width="974" height="397" alt="image" src="https://github.com/user-attachments/assets/8de15d24-c36c-4c5c-be74-81cd3bb60ed7" />

<img width="974" height="373" alt="image" src="https://github.com/user-attachments/assets/6beb520a-4daa-4335-ad23-853c734f803e" />


## Step 9: Review the Destroy Job Output



After the Destroy job completes successfully, open the **Jobs** section of the stack and verify that the destroy job status is **Succeeded**.
 
<img width="975" height="598" alt="image" src="https://github.com/user-attachments/assets/0e05626d-dd09-4ae9-99c9-7a8b5e49ed03" />


## Step 10: Verify Resource Deletion


After the destroy job completes successfully, go to the **OCI Console** and verify that the **compute instance** and any related resources created by the stack have been deleted successfully.

 
<img width="973" height="390" alt="image" src="https://github.com/user-attachments/assets/dd57964b-9b1b-4f12-a709-fcadc28ece2a" />



