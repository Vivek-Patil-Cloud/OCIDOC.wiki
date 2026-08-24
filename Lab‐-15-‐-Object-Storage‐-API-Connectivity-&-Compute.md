# Steps to connect Object storage with compute

## Step 1 : Convert file in zip

**Before uploading, it is best practice to bundle multiple files or directories into a single archive to maintain structure and speed up the transfer.**

**In below screen, we want to upload scripts file to bucket. so, first we have to convert this file in .tar format**

<img width="835" height="324" alt="image" src="https://github.com/user-attachments/assets/631419a5-4b72-41fe-acac-ee8ef6e2cd9e" />

```
tar -cvf <Target Name.tar> <Source>
     
tar -cvf scripts0105206.tar scripts
```

**This converts your scripts folder into a single .tar file.**

**In the screen below, you will find four tar files, which serve as backups for the scripts**

<img width="835" height="533" alt="image" src="https://github.com/user-attachments/assets/5ec59950-5909-404f-ac5f-3788904ae6e1" />


**Run this command to send file to bucket**

```
oci os object put -bn <busket_name> --file <file_name>

oci os object put -bn Test-bucket --file scripts0105206.tar 
```

**However, we can observe an error indicating that the OCI command is not found.**

<img width="975" height="97" alt="image" src="https://github.com/user-attachments/assets/be2d991e-a601-4944-adfa-4d6d503d5592" />

## Step 2 : Download OCI cli package

**This step ensures your Compute instance has the tools and identity configuration to communicate with OCI services.**

**Run below command to download OCI cli package**

**A) Install Python 3:** 

```
yum  install python3
```

<img width="974" height="593" alt="image" src="https://github.com/user-attachments/assets/cbc3834a-fc48-4422-a5c1-d371353167ad" />


**B) Install Pip:** 

```
yum install python3-pip
```

<img width="974" height="315" alt="image" src="https://github.com/user-attachments/assets/715f463b-7725-43d8-af5e-f6065253f3ed" />


**C) Install OCI CLI:** 

```
python3 -m pip install oci-cli  --upgrade
```

<img width="975" height="543" alt="image" src="https://github.com/user-attachments/assets/c21c22c5-8703-43b2-978e-44f1d79a38de" />


**D) Verify Installation:** 

```
oci  --version
```

<img width="475" height="139" alt="image" src="https://github.com/user-attachments/assets/756dc734-29f3-4790-9ba1-d67d1b97006a" />


**Again Run below command to send file in bucket**

```
oci os object put -bn <busket_name> --file <file_name>

oci os object put -bn Test-bucket --file scripts0105206.tar 
```

<img width="974" height="58" alt="image" src="https://github.com/user-attachments/assets/e78e9e1a-a2a1-402e-bc1b-4a884e77947e" />

**Say yes (y) to create new config file**


**Say no (n) to creating through browser.**


**We will create through CLI.**

**•	Always enter default location to save config file**

<img width="928" height="377" alt="image" src="https://github.com/user-attachments/assets/3a9757c0-871a-405d-add9-58991bb30fab" />


**Enter user's OCID: Click on username and  Copy id from user profile**

<img width="974" height="24" alt="image" src="https://github.com/user-attachments/assets/e72c0e18-57be-433f-b575-9245dc7bcc5e" />


<img width="973" height="206" alt="image" src="https://github.com/user-attachments/assets/b029c468-bdee-438e-86d9-923e51717712" />


<img width="974" height="401" alt="image" src="https://github.com/user-attachments/assets/853a22bd-555a-4478-a07c-10ab427d40ee" />


**Enter tenancy's OCID: Click on Tenancy and copy id from Tenancy details**


<img width="973" height="206" alt="image" src="https://github.com/user-attachments/assets/8577e6cb-4fe7-4d9e-8fd0-df79ab85d023" />


<img width="975" height="402" alt="image" src="https://github.com/user-attachments/assets/27237df3-a1c5-4128-bd49-738b3a776e32" />


**Enter region's name**

<img width="974" height="228" alt="image" src="https://github.com/user-attachments/assets/74c1a423-42a3-487d-9873-3d9237da486a" />


**•	Enter default in below screen**

**•	write default password (N/A)**


<img width="947" height="331" alt="Screenshot 2026-08-24 182324" src="https://github.com/user-attachments/assets/39adf003-f376-434b-8005-7868bb543283" />



**Open .oci folder**

**view config file using cat command**

**Ensure that all the details are accurate and match what you initially entered while creating the configuration file.**

**1- go to cd /root/.oci/ folder**

**2-  ls -lrth to see details of files and folders inside**

**3- cat config to see whats inside config directory**

<img width="975" height="357" alt="image" src="https://github.com/user-attachments/assets/05d23561-9e02-45aa-8916-0b2529714033" />


**Use the cat command to view the API public key and copy it into Notepad for later use.**

          cat <filename>

         cat oci_api_key_public.pem

<img width="885" height="238" alt="image" src="https://github.com/user-attachments/assets/69d450cd-0596-43b4-8162-828695a6f263" />


## Step 3 : Setting Up API Key for OCI User

**Navigate toIdentity & Security --> domains --> choose default**

<img width="973" height="377" alt="image" src="https://github.com/user-attachments/assets/0f465af0-f224-4670-af9f-5fdc9fede91b" />


**Open the user profile, scroll down, and click on Add API Keys under the API Keys section**

<img width="975" height="329" alt="image" src="https://github.com/user-attachments/assets/39d9b47a-68fb-4f93-b27f-fc44101b258d" />


<img width="974" height="397" alt="image" src="https://github.com/user-attachments/assets/91d2b292-6617-425e-ae55-ed040be5beb8" />


<img width="974" height="345" alt="image" src="https://github.com/user-attachments/assets/97246281-2ced-4b4d-adf3-7700727b9eb0" />


**Paste the public key that we previously saved in Notepad, and click on Add**

<img width="974" height="473" alt="image" src="https://github.com/user-attachments/assets/4a2719af-f578-448a-8e58-c0508e1ebc84" />


**The following screen will appear after adding the API key**

**You can now verify that all the details in the tab match the ones we entered while creating the configuration file**

<img width="974" height="452" alt="image" src="https://github.com/user-attachments/assets/d6faaf92-234e-482d-be1b-e302835decdb" />


**The bucket is now successfully linked to the instance, allowing us to transfer the backup from the instance to the bucket.**

**Run below command to transfer file to bucket**

         oci os object put -bn <bucket name> --file <file name>

         oci os object put -bn Test_bucket --file scripts01012025.tar


<img width="775" height="229" alt="image" src="https://github.com/user-attachments/assets/b6d3e2c1-e925-4f82-b404-13609886c0ae" />


<img width="975" height="220" alt="image" src="https://github.com/user-attachments/assets/2bedee72-5758-47b5-9b47-37e910545be7" />


**As the user was an administrator, I had already created a policy to manage all resources in the tenancy.**

**However, if you encounter an error while uploading a file, it might be due to a lack of permissions. To address this, we created a policy that allows the user/group to manage objects in Compartment.**

                 allow service objectstorage <region> to manage object-family in compartment computecomp where target.bucket.name = <bucket name>

**Now try to send file again to bucket,**

**As we can see, file is transferred in bucket successfully.**

<img width="973" height="351" alt="image" src="https://github.com/user-attachments/assets/db9a92e9-c202-487f-b642-b042245e601d" />

