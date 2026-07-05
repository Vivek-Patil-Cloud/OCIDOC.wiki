# Part 1 – Create the Terraform Compartment Template

## Step 1 – Create the Terraform Compartment Template Folder

Create a new folder named terraform_compartment_template. This folder contains the reusable Terraform configuration used to create OCI compartments.

 
 
<img width="485" height="370" alt="image" src="https://github.com/user-attachments/assets/ed1f00df-1b3a-40cf-b751-c509397340bb" />



## Step 2 – Create the ```provider.tf``` File

Create the ```provider.tf```  file inside the terraform_compartment_template folder.

Configure the OCI Terraform provider by specifying the required authentication details, such as the tenancy OCID, user OCID, API key fingerprint, private key path, and region.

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


 
<img width="477" height="179" alt="image" src="https://github.com/user-attachments/assets/67716a66-8abf-487c-80c4-67d750b3abfc" />

<img width="975" height="293" alt="image" src="https://github.com/user-attachments/assets/7f4ba044-c4f9-4b6d-b5f0-b42dba68d393" />


 

## Step 3 – Create the ```privkey.pem``` File

Copy the OCI API private key ```privkey.pem``` into the terraform_compartment_template folder.

This private key is used by the OCI Terraform provider to authenticate and securely connect to Oracle Cloud Infrastructure.

 

<img width="476" height="179" alt="image" src="https://github.com/user-attachments/assets/db0a1ee3-abe3-4ed9-8eb2-2a39e54163f8" />

<img width="975" height="467" alt="image" src="https://github.com/user-attachments/assets/66f1acb5-8c6f-4776-a824-e733d0235553" />



## Step 4 – Create the ```variable.tf``` File

Create the ```variable.tf``` file inside the terraform_compartment_template folder.

Define the input variables required to create the compartment. These variables will be referenced in the ```main.tf``` file, making the Terraform module reusable and configurable.
 

```
variable "parent_compartment_ocid" {
  type        = string
  description = "The OCID of the parent compartment where the new compartment will be created."
}

variable "compartment_name" {
  type        = string
  description = "The name assigned to the compartment."
}

variable "compartment_description" {
  type        = string
  description = "The description of the compartment."
}

variable "enable_delete" {
  type        = bool
  description = "Specifies whether the compartment can be deleted."
}
```


<img width="476" height="179" alt="image" src="https://github.com/user-attachments/assets/e5c9bfd5-7560-4d97-a9bb-d56f35748d98" />

<img width="975" height="471" alt="image" src="https://github.com/user-attachments/assets/ba73251a-90ee-48e3-802d-156a1a822b15" />



## Step 5 – Create the ```main.tf``` File

Create the ```main.tf``` file inside the terraform_compartment_template folder.

Define the OCI Identity Compartment resource and reference the variables declared in the ```variable.tf``` file by using the ```var.<variable_name>``` syntax.

 
<img width="476" height="179" alt="image" src="https://github.com/user-attachments/assets/7abe1530-18a5-4256-a473-61eff2d5f230" />

<img width="923" height="326" alt="image" src="https://github.com/user-attachments/assets/733461b5-203c-4bdf-b894-e18cf65869ba" />
 

# Part 2 – Create the Amazon Compartment

## Step 1 – Create the Compartment Folder

Create a new folder named compartment.

 
<img width="488" height="370" alt="image" src="https://github.com/user-attachments/assets/6e8d876e-6f96-4251-8cb1-e5341a37ba72" />



## Step 2 – Create the ```provider.tf``` File

Create the ```provider.tf``` file inside the compartment folder.

Configure the OCI Terraform provider by specifying the required authentication details to connect to Oracle Cloud Infrastructure.
 

<img width="489" height="172" alt="image" src="https://github.com/user-attachments/assets/e6877bab-33ec-48b3-abb5-f853444994cd" />

<img width="975" height="355" alt="image" src="https://github.com/user-attachments/assets/ddaa483e-dc3a-4cac-baa5-dbc2b18bc71c" />



 

## Step 3 – Create the ```amazon.tf``` File

Create the ```amazon.tf``` file inside the compartment folder.

Use the module block to reference the reusable Terraform module located in the terraform_compartment_template folder and provide the required input values.

 
<img width="489" height="172" alt="image" src="https://github.com/user-attachments/assets/c835dd92-684e-4742-a438-83320d9275e0" />



**The module configuration includes:**

•	Module source path 

•	Parent Compartment OCID 

•	Compartment name 

•	Compartment description 

•	Enable delete option 

 
<img width="975" height="346" alt="image" src="https://github.com/user-attachments/assets/6770a6e8-c9d0-4c98-a3df-5747bc4dd1d7" />



## Step 4 – Initialize the Terraform Working Directory

In the OCI Code Editor, right-click the compartment folder and select Open in Integrated Terminal.

Run the following command:

```
terraform init
```

 
<img width="975" height="436" alt="image" src="https://github.com/user-attachments/assets/b03ae24c-c95b-43f7-baec-717d6cf0d096" />


## Step 5 – Review the Execution Plan

Run the following command:

```
terraform plan
```

<img width="975" height="409" alt="image" src="https://github.com/user-attachments/assets/e0ac91ea-18f7-4810-9ef0-338ff814c45d" />


  
## Step 6 – Create the Amazon Compartment

Run the following command:

```
terraform apply
```

When prompted, type:

```
yes
```

 
<img width="975" height="402" alt="image" src="https://github.com/user-attachments/assets/8d867391-110e-40a7-b0e5-e062819586c4" />



Terraform will create the Amazon compartment.


## Step 7 – Verify the Amazon Compartment

After the terraform apply command completes successfully, sign in to the OCI Console and navigate to Identity & Security → Compartments.

Verify that the Amazon compartment has been created successfully under the specified parent compartment.

 
<img width="975" height="331" alt="image" src="https://github.com/user-attachments/assets/2654b314-cb5e-4264-8590-623f145d6015" />



## Step 8 – View the Terraform State

Run the following command:

```
terraform state list
```

 
<img width="975" height="154" alt="image" src="https://github.com/user-attachments/assets/9d060612-191d-4c4c-b878-dabe4688e4ac" />


 

## Step 9 – Destroy the Amazon Compartment

Run the following command:

```
terraform destroy -target=<resource_address>
```

```
terraform destroy target=module.parent_compartment.oci_identity_compartment.compartment
```

When prompted, type:

```
yes
```

<img width="1125" height="455" alt="image" src="https://github.com/user-attachments/assets/ed8075f1-122c-4d8c-813b-8a0f343789b0" />
 



Replace <resource_address> with the resource address returned by the terraform state list command.


## Step 10 – Verify the Resource Deletion

After the terraform destroy command completes successfully, verify that the Amazon compartment is no longer displayed under the parent compartment.

 
<img width="1125" height="431" alt="image" src="https://github.com/user-attachments/assets/8afb1ca9-7a4f-4d15-b336-e8659080feb8" />


 

# Creating Child Compartments Using the Same Module

The same procedure described for the Amazon compartment can be followed to create child compartments. The reusable Terraform module (terraform_compartment_template) remains unchanged. Only the module input values need to be updated by specifying the Amazon Compartment OCID as the parent compartment.

**The following code snippet demonstrates the module configuration for creating the child compartments.**


```
module "amazon_compute_and_storage_compartment" {

  source = "../terraform_compartment_template"

  parent_compartment_ocid	 = "<Amazon_Compartment_OCID>"
  compartment_name      	 = "amazon_compute_and_storage_compartment"
  compartment_description	 = "this comparmtnet is use for  compute and storage resources for the Amazon application."
  enable_delete          	 = true
}

module "amazon_network_compartment" {

  source = "../terraform_compartment_template"

  parent_compartment_ocid 	= "<Amazon_Compartment_OCID>"
  compartment_name        	= "amazon_network_compartment"
  compartment_description	= "this comparmtnet is use for  network resources for the Amazon application."
  enable_delete			= true 		
}
```


 
<img width="504" height="356" alt="image" src="https://github.com/user-attachments/assets/fd5c84e1-9611-4829-8c6e-305dc1b63616" />


<img width="1125" height="916" alt="image" src="https://github.com/user-attachments/assets/4bd699c0-2121-4607-8c23-dee8cb940c65" />
 


**Note:** Replace <Amazon_Compartment_OCID> with the OCID of the Amazon compartment. After updating the module configuration, follow the same Terraform commands (terraform init, terraform plan, and terraform apply) to create the child compartments.

