# Cloud Shell

A ready-to-use Linux terminal inside OCI that helps users manage cloud resources from the browser.


**OCI Cloud Shell is used to:**

•	Manage OCI resources 

•	Run OCI CLI commands 

•	Execute scripts 

•	Work with Terraform 

•	Access Kubernetes clusters 

•	Automate cloud tasks 

•	Troubleshoot OCI resources 

•	Perform DevOps activities

**Features of OCI Cloud Shell**

•	**Zero Installation**: It runs entirely in our browser. We don't need to manage SSH keys or install the OCI CLI on our personal computer.

•	**Pre-installed Tools**: It comes loaded with the OCI CLI, kubectl, terraform, ansible, git, and common programming languages like Python and 
Node.js.

•	**Persistent Storage**: We get 5GB of persistent storage for our home directory ($HOME), so our scripts and configurations stay there between sessions.

•	**Authenticated Access**: We launch it from within your OCI account, it is automatically authenticated to the region you are currently viewing.

## How to Access the OCI Cloud Shell

**Log in to your OCI Console.**

**Click the Cloud Shell icon under Developer Tool**

<img width="973" height="158" alt="image" src="https://github.com/user-attachments/assets/775ef3c6-114f-407a-b2b9-61cbf4bbdaf6" />

**Once we login we will get below environment**

<img width="975" height="188" alt="image" src="https://github.com/user-attachments/assets/1b71c022-4476-4e1c-ae14-cd68dfcfcaf1" />

### Types of Network in OCI Cloud Shell

<img width="625" height="416" alt="image" src="https://github.com/user-attachments/assets/f12f0429-6085-454f-bb01-5c0bbb1e5daa" />

**Public Network (Default)**

Cloud Shell connects through the public internet. It behaves like a normal internet-connected machine.

**2. OCI Service Network**

This network mode allows Cloud Shell to privately access OCI Services without using the public internet. It uses OCI internal backbone network.

**3. Private Network Definition List**

This option allows us to use predefined private network configurations. OCI administrators can create reusable private network definitions.



**To create private network definition – **



**Click on Create private network definition**

**Then give name to network**

**Choose compartment for VCN**

**Choose compartment for Subnet**

•	Choose Subnet (Public or Private)

**Then click Creat**

<img width="975" height="583" alt="image" src="https://github.com/user-attachments/assets/f577e0fc-bb65-4289-84e1-31ebfba2415c" />



**After creating if we want to use this private network we need to click on Use as Active Network**



<img width="975" height="595" alt="image" src="https://github.com/user-attachments/assets/69ca06d2-e03c-4941-9806-3902f694a1cf" />

<img width="654" height="764" alt="image" src="https://github.com/user-attachments/assets/24bd95ac-d2c0-4b70-b2dc-2ec531be8687" />

**4. Ephemeral Private Network Setup**

“Ephemeral” means temporary. This creates a temporary private network connection for the current Cloud Shell session.

**Simple Comparison Table**



Network   Type | Internet   Access | Private   Resource Access | Permanent | Main Use
-- | -- | -- | -- | --
Public   Network | Yes | Limited | Yes | General usage
OCI Service   Network | OCI services   only | OCI internal   services | Yes | Secure OCI   service access
Private   Network Definition List | Depends | Yes | Yes | Enterprise   private access
Ephemeral   Private Network Setup | Depends | Yes | Temporary | Temporary   private work



**We will create a test directory and create sample.txt file under the directory. And we will download the sample.txt file using Cloud Shell.**

<img width="975" height="375" alt="image" src="https://github.com/user-attachments/assets/ef4c8caf-a849-479a-b126-b4f7601c4774" />

**To download the file we need to give path of the file. But we don’t need to give full path (home directory path) here.  Only give parent folder name and file name.**

<img width="932" height="354" alt="image" src="https://github.com/user-attachments/assets/318f1db8-03ce-41d9-a78b-8c91ffbd6414" />

<img width="676" height="204" alt="image" src="https://github.com/user-attachments/assets/eee53191-8f27-4fa8-ab1a-fddef32c8f71" />

