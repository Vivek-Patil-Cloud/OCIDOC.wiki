# Phase 1: Create Template Module

## Step 1 – Create the Terraform Template Folder

Create a new folder to store the Terraform configuration files. Inside the template folder, create the required Terraform files that will be used to provision the OCI Compute Instance.

 
<img width="520" height="317" alt="image" src="https://github.com/user-attachments/assets/62a2702d-a422-4a0a-8e7e-9a5106ee2c73" />


## Step 2 – Create the ```provider.tf``` File

Configures the OCI Terraform provider by specifying the authentication details and region required to connect to Oracle Cloud Infrastructure.
 
•	Tenancy OCID 

•	User OCID 

•	Fingerprint 

•	Private Key Path 

•	Region


<img width="523" height="247" alt="image" src="https://github.com/user-attachments/assets/327ce8d0-188d-47b0-b956-0b91639c7097" />

<img width="975" height="243" alt="image" src="https://github.com/user-attachments/assets/6343f3bf-8b8c-4302-8cfa-349f38d15558" />


 

 
## Step 3 – Add the ```privkey.pem``` File

Stores the OCI API private key used by the Terraform provider for secure authentication with OCI.

 
<img width="960" height="457" alt="image" src="https://github.com/user-attachments/assets/e59d1c3e-c81d-4bdc-822d-817d69326e67" />


## Step 4 – Create the ```variable.tf``` File

Declares the input variables used throughout the Terraform configuration, making the code reusable and configurable.


•	Define all required input variables, their data types, and descriptions. 

•	These variables will be referenced in the ```main.tf``` file to make the configuration reusable and configurable. 

 
<img width="523" height="247" alt="image" src="https://github.com/user-attachments/assets/64bd8e03-26ba-428a-aa4f-e4f5e1b2f38b" />

<img width="975" height="387" alt="image" src="https://github.com/user-attachments/assets/57fddcde-eb89-4246-99dc-0a0bc9f3dc21" />


 

## Step 5 – Create the ```main.tf``` File and configure the Compute Instance Resource in ```main.tf```

Contains the main Terraform configuration used to define OCI resources, such as the Compute Instance and its associated settings.
 
<img width="523" height="247" alt="image" src="https://github.com/user-attachments/assets/1a228b33-7acc-47db-aa35-7d31e78ae74b" />


•	Define the oci_core_instance resource. 

•	Reference the variables declared in ```variable.tf``` by using the ```var.<variable_name>``` syntax. 

•	This allows the compute instance configuration to dynamically use the input values provided through variables.
 
<img width="975" height="335" alt="image" src="https://github.com/user-attachments/assets/8153e48d-94c7-4643-9a22-24cb1066669d" />


# Phase 2: Create Instance Code Folder


## Step 1 – Create the Dev Environment Folder

Create a new folder named dev. This folder contains the Terraform configuration for the Dev environment.

 

<img width="526" height="335" alt="image" src="https://github.com/user-attachments/assets/1598141f-d52d-4e66-b4fb-c7c05080b70c" />



## Step 2 – Create the ```provider.tf``` File

Create the ```provider.tf``` file inside the dev folder.

Configure the OCI Terraform provider by specifying the required authentication details to connect to Oracle Cloud Infrastructure.

 
<img width="531" height="114" alt="image" src="https://github.com/user-attachments/assets/dfaa163c-97a9-4784-b3f8-03d593ba3bf6" />

<img width="975" height="352" alt="image" src="https://github.com/user-attachments/assets/506acbbd-5b3b-4a39-9fbf-b66be576f5e9" />



 

**Important:**

This provider configuration is included as part of the template module. However, when implementing the **Advanced Modular Approach** using ```for_each```, ```count```, or ```depends_on```, the provider configuration must be moved to the root module (for example, the dev folder). In that case, remove the ```provider.tf``` file from the ```terraform_compute_template``` folder before running Terraform.

## Step 3 – Create the ```instance.tf``` File

Create the ```instance.tf``` file inside the dev folder.

Use the module block to reference the reusable Terraform module located in the ```terraform_compute_template``` folder and provide the required input values for the Dev environment.

**The module configuration includes:**

•	Module source path 

•	Display name 

•	OCPUs 

•	Memory 

•	Other environment-specific input values (if required) 

 
<img width="531" height="114" alt="image" src="https://github.com/user-attachments/assets/f613b729-3cbf-42b9-8f74-8d96a92379a4" />



```
module "dev_instance" {
        source            = "/home/patilvivek/instance_codes/terraform_compute_template"
        for_each          = var.inst_var
        env_display_name  = each.value.dev_display_name
        env_memory_in_gbs = each.value.dev_memory_in_gbs
        env_ocpus         = each.value.dev_ocpus
}
```

```
for_each          = var.inst_var    #Reads each instance configuration from the terraform.tfvars file 
                                     		#and creates a compute instance for each entry
```

 
<img width="975" height="306" alt="image" src="https://github.com/user-attachments/assets/99113e57-6d2a-4b50-ab47-2a0f47f0eb65" />



## Step 4 – Create the ```terraform.tfvars``` File
Create the ```terraform.tfvars``` file inside the dev folder.

The ```terraform.tfvars``` file is used to **store values for Terraform input variables**. Instead of hardcoding values inside the Terraform configuration files, you can define them in the ```terraform.tfvars``` file, making the code more reusable, organized, and easier to maintain.

 
<img width="259" height="386" alt="image" src="https://github.com/user-attachments/assets/d515b76a-8d69-407f-b5f2-ad6c3b9b2c1e" />



```
inst_var = {
        instance1 = {
            dev_display_name  = "dev_instance"
            dev_memory_in_gbs = "12"
            dev_ocpus         = "1"
                    }

        instance2 = {
            dev_display_name  = "dev2_instance"
            dev_memory_in_gbs = "24"
            dev_ocpus         = "2"
                    }
}

```

```
type = map(object({		#Defines the structure of each compute instance.
map is a Terraform collection type that stores data as key-value pairs.
```
 
<img width="828" height="503" alt="image" src="https://github.com/user-attachments/assets/a227deb4-2b01-4a73-8be5-fd822d1737a3" />


**Why do we use ```terraform.tfvars```?**
•	Stores environment-specific values separately from the Terraform code. 

•	Avoids hardcoding configuration values. 


•	Makes the same Terraform module reusable across multiple environments such as Dev, Test, UAT, and Prod. 

•	Simplifies configuration management by allowing only the variable values to change without modifying the module code.


Specify the values required for the Dev environment, such as the instance name, shape, OCPUs, memory, subnet, compartment, image, and other environment-specific configuration values.


## Step 5 – Create the ```variables.tf``` File

Create the ```variables.tf``` file inside the dev folder.

Declare all the variables referenced in the ```terraform.tfvars``` file and use them to pass values to the reusable Terraform module.

 
<img width="259" height="394" alt="image" src="https://github.com/user-attachments/assets/c6299859-8121-41c0-9f62-50a91542384e" />



```
variable "inst_var" {
        type = map(object({
            dev_display_name  = string
            dev_memory_in_gbs = string
            dev_ocpus         = string
   })
  )
}
```


 
<img width="704" height="404" alt="image" src="https://github.com/user-attachments/assets/ceb4acf9-250d-4b3d-bd7b-9a0f44a26301" />


## Step 6 – Remove the ```provider.tf``` File from the Terraform Template Module

Before using the reusable Terraform module, remove the ```provider.tf``` file from the ```terraform_compute_template``` folder.

 

<img width="273" height="176" alt="image" src="https://github.com/user-attachments/assets/d115506f-d421-479a-8dbb-9027d3b3bc34" />


<img width="975" height="254" alt="image" src="https://github.com/user-attachments/assets/3f59e627-2f46-4ccc-b6eb-7bb6eb9a2da4" />


 

The OCI provider configuration should exist only in the root module (dev environment). Keeping a ```provider.tf``` file inside the reusable module ```terraform_compute_template``` causes Terraform to treat it as a **legacy module**, which prevents the use of features such as ```for_each```, ```count```, and ```depends_on```.

This ensures that the reusable module remains compatible with the Advanced Modular Approach.

**Note:**

Keep the ```provider.tf``` file only inside the env folder. Remove it from the ```terraform_compute_template``` folder before running Terraform commands.

## Step 7 – Initialize the Terraform Working Directory

In the Code Editor, right-click the dev folder and select Open in Integrated Terminal.

Once the terminal opens, verify that the current working directory is the dev folder, then run the following command to initialize the Terraform working directory.

```
terraform init
```
 
<img width="870" height="459" alt="image" src="https://github.com/user-attachments/assets/e24aee45-c83f-46bb-bc43-8d96f23f07e5" />


This command initializes the Terraform working directory and downloads the required provider plugins.



## Step 8 – Review the Execution Plan

Generate and review the execution plan before creating the Compute Instance.

```
terraform plan
```

 
<img width="975" height="346" alt="image" src="https://github.com/user-attachments/assets/b9cd6659-8276-4cbe-a403-2a9a612f1f0d" />



This command displays the resources that Terraform will create without making any changes.


## Step 9 – Provision the Compute Instance

Apply the Terraform configuration to create the OCI Compute Instance.

```
terraform apply
```

When prompted, type:

```yes```

<img width="975" height="341" alt="image" src="https://github.com/user-attachments/assets/65dd5f09-f6d4-4373-acfc-1575b3a1fb4c" />


 

Terraform will provision the Compute Instance using the configuration defined in the reusable module.





## Step 10 – Verify the Compute Instance

After the ```terraform apply``` command completes successfully, sign in to the OCI Console and navigate to Compute → Instances.


Verify that the Compute Instance has been created successfully with the specified configuration, such as the display name, shape, OCPUs, memory, and compartment.

 
<img width="975" height="351" alt="image" src="https://github.com/user-attachments/assets/3b0ae990-008e-445c-a9e2-756d9a0e2253" />



## Step 10 – Destroy the Compute Instance

To destroy only the Compute Instance without affecting other Terraform-managed resources, run the following command:

```
terraform destroy
```

Or

```
terraform destroy -target=<resource_address>
```


When prompted, type:
```yes```


<img width="975" height="333" alt="image" src="https://github.com/user-attachments/assets/c333da8d-66b2-4925-84bf-23cb0391e62f" />


 


This command destroys only the specified Compute Instance resource managed by the dev_instance module.





## Step 11 – Verify the Resource Deletion

After the ```terraform destroy```  command completes successfully, sign in to the OCI Console and navigate to Compute → Instances.

Verify that the Compute Instance has been successfully deleted and is no longer listed in the selected compartment.


 
<img width="975" height="353" alt="image" src="https://github.com/user-attachments/assets/5b8415b8-876f-4bcb-883d-682872bb3704" />

