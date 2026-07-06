# Modular and Non-Modular Approach in Terraform

## Modular Approach

The **Modular Approach** organizes **Terraform** code into reusable modules. A module contains the **common resource definitions**, while environment-specific folders (such as dev, test, uat, and prod) invoke the module and provide only the **required input values**.

Instead of rewriting the same infrastructure code for every environment, a single reusable module is maintained and shared across multiple deployments.

**Characteristics**

•	Common infrastructure is stored in reusable modules. 

•	Environment-specific folders pass input values to the module. 

•	Promotes code reusability and consistency. 

•	Simplifies maintenance and future enhancements. 

•	Recommended for medium and large Terraform projects. 

**Advantages**

•	Eliminates code duplication. 

•	Easy to maintain and update. 

•	Reusable across multiple environments. 

•	Improves consistency and scalability. 

•	Follows Terraform best practices. 

**Disadvantages**

•	Slightly more complex for beginners. 

•	Requires proper module design and organization. 

•	Initial setup takes more time than the non-modular approach. 


## Non-Modular Approach

The **Non-Modular Approach** is a **Terraform** implementation where all infrastructure **resources and configurations** are defined directly within the same set of **Terraform files** (such as main.tf, provider.tf, and variables.tf) for a specific environment.

In this approach, every environment (Dev, Test, UAT, Prod) contains its own resource definitions. As a result, similar code is often duplicated across multiple environments, making maintenance and updates more time-consuming.

**Characteristics**

•	All resources are defined directly in the environment folder. 

•	Simple to understand and suitable for small projects. 

•	Requires code duplication when creating multiple environments. 

•	Changes must be applied separately in each environment. 

•	Less reusable and difficult to maintain as the infrastructure grows. 

**Advantages**

•	Easy to learn and implement. 

•	Suitable for small or one-time deployments. 

•	Minimal project structure. 

**Disadvantages**

•	Code duplication across environments. 


•	Higher maintenance effort. 

•	Increased risk of configuration inconsistencies. 


•	Limited scalability. 

## Non-Modular vs Modular Approach


Feature | Non-Modular Approach | Modular Approach
-- | -- | --
Code Reusability | Low | High
Code Duplication | High | Minimal
Maintenance | Difficult | Easy
Scalability | Limited | Excellent
Best for | Small Projects | Medium & Large Projects
Environment Management | Separate code for each environment | Reusable module with environment-specific inputs
Terraform Best Practice | No | Yes


## Part 1: Create Template Module

### Step 1 – Create the Terraform Template Folder

Create a new folder to store the Terraform configuration files. Inside the template folder, create the required Terraform files that will be used to provision the OCI Compute Instance.


<img width="520" height="317" alt="image" src="https://github.com/user-attachments/assets/403ad485-e901-4396-a71d-001ab223aa26" />


### Step 2 – Create the ```main.tf``` File

Contains the main Terraform configuration used to define OCI resources, such as the Compute Instance and its associated settings.


<img width="523" height="247" alt="image" src="https://github.com/user-attachments/assets/e81353d7-89ae-4b2a-895a-8d2a9b036809" />



### Step 3 – Create the ```provider.tf``` File

Configures the OCI Terraform provider by specifying the authentication details and region required to connect to Oracle Cloud Infrastructure.
 
•	Tenancy OCID 

•	User OCID 

•	Fingerprint 

•	Private Key Path 

•	Region


```
provider "oci" {
    auth             = "APIKey"
    tenancy_ocid     = "ocid1.tenancy.oc1..aaaaaaaasvoz3x7x2vccgtxgwu6gl62mtvagbiii527dk6mbvsuln5dg4ugq"
    user_ocid        = "ocid1.user.oc1..aaaaaaaa6htn3bibtumc35mypf6ldcuhog2jg32ojascod2d2ra2ecqtguha"
    fingerprint      = "5c:a9:e4:4b:73:2a:36:26:99:64:9f:dc:9e:1e:05:29"
    private_key_path = "~/terraform_compartment_template/privkey.pem"
    region           = "us-phoenix-1"
}
```



<img width="523" height="247" alt="image" src="https://github.com/user-attachments/assets/a946f5ed-4ad8-4ad6-aa9a-7a5ecb95550f" />


<img width="975" height="243" alt="image" src="https://github.com/user-attachments/assets/6ae3c961-eca4-4420-8b63-c31e2f5a3533" />



### Step 4 – Add the ```privkey.pem``` File

Stores the OCI API private key used by the Terraform provider for secure authentication with OCI.


<img width="960" height="457" alt="image" src="https://github.com/user-attachments/assets/b9d745e0-277b-4e95-90cf-ff4db75645e6" />



### Step 5 – Create the ```variable.tf``` File

Declares the input variables used throughout the Terraform configuration, making the code reusable and configurable.


•	Define all required input variables, their data types, and descriptions. 

•	These variables will be referenced in the ```main.tf``` file to make the configuration reusable and configurable. 



```
variable "env_display_name" {
    type = string
    description = "The display name assigned to the compute instance."
}

variable "env_memory_in_gbs" {
    type = string
    description = "The amount of memory (in GB) allocated to the compute instance."
}

variable "env_ocpus" {
    type = string
    description = "The number of OCPUs allocated to the compute instance."
}
```

<img width="523" height="247" alt="image" src="https://github.com/user-attachments/assets/e25844eb-290f-4108-b027-7fc870a2d9e4" />


<img width="975" height="387" alt="image" src="https://github.com/user-attachments/assets/169bcda2-0a70-4d14-b433-d80d9dd1498f" />



### Step 6 – Configure the Compute Instance Resource in ```main.tf```

•	Define the oci_core_instance resource. 

•	Reference the variables declared in ```variable.tf``` by using the ```var.<variable_name>``` syntax. 

•	This allows the compute instance configuration to dynamically use the input values provided through variables.
 

<img width="975" height="335" alt="image" src="https://github.com/user-attachments/assets/292d948a-40a6-4c65-83a3-b12c720ed032" />


## Part 2: Create Development Environment


### Step 1 – Create the Development Environment Folder

Create a new folder named dev. This folder contains the Terraform configuration for the Development environment.

<img width="526" height="335" alt="image" src="https://github.com/user-attachments/assets/710922fb-4bdb-44d6-88fd-1dcf08a300cb" />



### Step 2 – Create the ```provider.tf``` File

Create the ```provider.tf``` file inside the dev folder.

Configure the OCI Terraform provider by specifying the required authentication details to connect to Oracle Cloud Infrastructure.


<img width="531" height="114" alt="image" src="https://github.com/user-attachments/assets/d08a3e50-de18-482c-bc69-278052a1ae51" />


<img width="975" height="352" alt="image" src="https://github.com/user-attachments/assets/4d92d424-b353-4132-bb56-ad3b39c9ad06" />



### Step 3 – Create the ```instance.tf``` File

Create the ```instance.tf``` file inside the dev folder.

Use the module block to reference the reusable Terraform module located in the ```terraform_compute_template```  folder and provide the required input values for the Development environment.

<img width="531" height="114" alt="image" src="https://github.com/user-attachments/assets/f14a74ca-fdad-4045-b1b0-c18cb5b37303" />


**The module configuration includes:**

•	Module source path 

•	Display name 

•	OCPUs 

•	Memory 

•	Other environment-specific input values (if required) 
 



<img width="975" height="314" alt="image" src="https://github.com/user-attachments/assets/175c72c7-6fb3-4f54-bb33-273b959efa82" />



### Step 4 – Initialize the Terraform Working Directory

In the Code Editor, right-click the dev folder and select Open in Integrated Terminal.

Once the terminal opens, verify that the current working directory is the dev folder, then run the following command to initialize the Terraform working directory.

```
terraform init
```

This command initializes the Terraform working directory and downloads the required provider plugins.

 
<img width="975" height="388" alt="image" src="https://github.com/user-attachments/assets/d17d47c9-e68a-4f38-8094-724d48bc81b0" />




### Step 5 – Review the Execution Plan

Generate and review the execution plan before creating the Compute Instance.

```
terraform plan
```

This command displays the resources that Terraform will create without making any changes.

<img width="975" height="357" alt="image" src="https://github.com/user-attachments/assets/5da92a59-aba6-427e-8ddc-f89313e666ba" />


 
### Step 6 – Provision the Compute Instance

Apply the Terraform configuration to create the OCI Compute Instance.

```
terraform apply
```

When prompted, type:

```yes```

Terraform will provision the Compute Instance using the configuration defined in the reusable module.

 
 
<img width="975" height="308" alt="image" src="https://github.com/user-attachments/assets/a0b9f44d-92e5-42cb-92ee-fc7bd5840fec" />


<img width="975" height="260" alt="image" src="https://github.com/user-attachments/assets/447692eb-4838-4c95-b89b-d471a2b3c6e1" />


<img width="875" height="426" alt="image" src="https://github.com/user-attachments/assets/1370efc5-20cc-4c76-bb1c-7a8c926fffb6" />



 

### Step 7 – Verify the Compute Instance

After the ```terraform apply``` command completes successfully, sign in to the OCI Console and navigate to Compute → Instances.


Verify that the Compute Instance has been created successfully with the specified configuration, such as the display name, shape, OCPUs, memory, and compartment.

<img width="975" height="386" alt="image" src="https://github.com/user-attachments/assets/a4809851-57c4-48a5-be43-8a08e7c845bf" />


 
### Step 8 – View the Terraform State

To view the resources currently managed by Terraform, run the following command:

```
terraform state list
```

This command displays all the resources stored in the Terraform state file.

 
<img width="959" height="164" alt="image" src="https://github.com/user-attachments/assets/eb1c82d2-ea68-4c4c-83ea-963ab4542c9e" />



### Step 9 – Destroy the Compute Instance

To destroy only the Compute Instance without affecting other Terraform-managed resources, run the following command:

```
terraform destroy -target=<resource_address>
```

```
terraform destroy -target=module.dev_instance.oci_core_instance.generated_oci_core_instance
```

When prompted, type:
```yes```

This command destroys only the specified Compute Instance resource managed by the dev_instance module.

 
<img width="975" height="356" alt="image" src="https://github.com/user-attachments/assets/98f6aeab-badf-4bde-9847-5ab38e8bd0ed" />

<img width="975" height="346" alt="image" src="https://github.com/user-attachments/assets/0dd91a14-cb10-4e06-9dab-7a1c2fc8130b" />




 

### Step 10 – Verify the Resource Deletion

After the ```terraform destroy```  command completes successfully, sign in to the OCI Console and navigate to Compute → Instances.

Verify that the Compute Instance has been successfully deleted and is no longer listed in the selected compartment.

 
<img width="975" height="379" alt="image" src="https://github.com/user-attachments/assets/a8826a4a-7778-412c-b556-77b96d2d6262" />



**Creating Compute Instances for Multiple Environments**

The same procedure described for the Development environment can be followed to create Compute Instances for the Test, UAT, and Prod environments. 

The reusable Terraform module (terraform_compute_template) remains unchanged. Only the input values passed to the module need to be updated according to the target environment.

**The following code snippet demonstrates the module configuration for multiple environments.**

```
module "dev_instance" {

  source = "../terraform_compute_template"

  env_display_name  = "dev_instance"
  env_memory_in_gbs = "12"
  env_ocpus         = "1"
}

module "test_instance" {

  source = "../terraform_compute_template"

  env_display_name  = "test_instance"
  env_memory_in_gbs = "12"
  env_ocpus         = "1"
}

module "uat_instance" {

  source = "../terraform_compute_template"

  env_display_name  = "uat_instance"
  env_memory_in_gbs = "12"
  env_ocpus         = "1"
}

module "prod_instance" {

  source = "../terraform_compute_template"

  env_display_name  = "prod_instance"
  env_memory_in_gbs = "16"
  env_ocpus         = "2"
}
```

**Note:** The values shown above are sample values. Update the display name, OCPUs, memory, and any other required input variables according to your environment requirements before provisioning the Compute Instance.
 
