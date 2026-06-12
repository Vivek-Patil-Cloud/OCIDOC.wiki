# Create an application instance in public network from custom image

## What is a Custom Image?

A Custom Image is a reusable copy of an existing OCI instance that contains:

* Operating System (OS) 

* Installed Software 

* Applications 

* Configuration Files 

* Packages 

* System Settings 

**In simple terms:**

A Custom Image is a template of a fully configured server that can be used to create new instances with the same configuration.

## Why Do We Create a Custom Image?

If we need to create multiple servers with the same setup, installing and configuring everything manually on each server would take a lot of time.

By creating a Custom Image, we can reuse the existing server configuration and quickly launch new instances.

**Benefits**

* Saves deployment time 

* Ensures consistent configuration 

* Reduces manual effort 

* Minimizes human errors 

* Enables faster server provisioning 

## What Is a Custom Image Used For?

**1. Application Deployment**

When a server already has all required software and applications installed, a Custom Image can be used to create additional servers with the same 
setup.

**Example**:

Server-1

```
├── Apache
├── Java
├── Tomcat
└── Application
```

**Create a Custom Image and launch:**

Server-2

Server-3

Server-4

with the same configuration.

**2. Backup and Recovery**

A Custom Image can serve as a backup of a configured server. If the original server fails or is deleted, a new instance can be launched from the 
image.

**3. Scaling**

When application demand increases, additional instances can be created quickly from the Custom Image instead of configuring new servers from 
scratch.

**4. Disaster Recovery**

In the event of server failure, a replacement server can be deployed rapidly using the Custom Image.

## When Do We Use a Custom Image?

**Scenario 1: Multiple Identical Servers Are Required**

When several servers need the same operating system, software, and configuration.

**Scenario 2: Software Is Already Installed**

When the source server already contains:

* Java 

* Apache 

* Tomcat 

* Python 

* Monitoring Tools 

* Business Applications 

and we want the same setup on new servers.

**Scenario 3: Training and Lab Environments**

To quickly create multiple machines with identical configurations for training or testing purposes.

**Scenario 4: Production Environments**

To maintain standardization and consistency across production servers.

## What Gets Copied in a Custom Image?

**Included**

* Operating System 

* Installed Packages 

* Applications 

* Configuration Files 

* Data stored on the Boot Volume 

**Not Included**

* Public IP Address 

* Private IP Address 

* VCN 

* Subnet 

* NSGs 

* Security Lists 

* Network Configuration associated with the original instance





## Scenario

An existing OCI instance already has the required software installed and configured. The goal is to create a Custom Image from this server and then launch a new application instance using that Custom Image.

### Step 1: Verify required  Softwares Installed on the Source Instance

```
yum list installed <software/service name>
```

<img width="975" height="404" alt="image" src="https://github.com/user-attachments/assets/7dcd0ff0-8416-45a9-9976-5d3bc4ac5c9e" />


 

### Step 2: Create a Custom Image

**Navigate to:**

OCI Console → Compute → Instances → Select the Source Instance

**Click:**

Actions→ More Actions → Create Custom Image

<img width="974" height="419" alt="image" src="https://github.com/user-attachments/assets/133bb487-264e-45ef-8b8b-20eeefc5687c" />



**Provide:**

Name: bastion_hardened_image_12062026

Compartment: Select Required Compartment

**Click:**

Create Custom Image

<img width="975" height="374" alt="image" src="https://github.com/user-attachments/assets/0e4d5c80-6067-4b51-a8ea-6c0d5180d0f8" />

 

**Monitor the image creation process:**

Compute

→ Custom Images

**Verify:**

State = Available


<img width="975" height="377" alt="image" src="https://github.com/user-attachments/assets/8c793f70-243d-43a0-81ce-7a91dbb717d7" />





### Step 3: Launch a New Instance from the Custom Image

**Navigate to:**

Compute → Instances → Create Instance

**Enter:**

Instance Name: new_server_withcustomimage


<img width="975" height="295" alt="image" src="https://github.com/user-attachments/assets/4eb61fae-3524-4d49-881c-0d94e76f954d" />



**Under Image and Shape:**

**Change Image**

→ My Images

→ Select bastion_hardened_image_12062026

Select the required shape as per requirement.


<img width="974" height="1144" alt="image" src="https://github.com/user-attachments/assets/1f908051-04ae-4241-b15d-6cee3e1868b7" />

 

**Fill all the required details**

**And Click Create**


<img width="974" height="1185" alt="image" src="https://github.com/user-attachments/assets/625fa8fe-f135-4cea-b95d-b016e77a7480" />


### Step 4: Connect to the New Instance

Connect instance via putty 

And verify the security softwares


<img width="975" height="400" alt="image" src="https://github.com/user-attachments/assets/21922e9a-e195-457d-a134-ef71f8556cca" />


**Validation**

* Installed software verified on source server

* Custom Image created successfully

* Custom Image state is Available

* New instance launched from Custom Image

* Public IP assigned

* SSH access successful

* Software and configurations inherited from Custom Image

* Application accessible on the new instance

## Short Answer

A Custom Image in OCI is a reusable template created from an existing configured instance. It contains the operating system, installed software, 
applications, and configuration settings. Custom Images are used to quickly deploy identical servers, maintain configuration consistency, reduce deployment time, support scaling, and simplify backup and disaster recovery processesv.

