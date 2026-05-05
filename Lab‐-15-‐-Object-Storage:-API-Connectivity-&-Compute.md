# Steps to connect Object storage with compute

## Step 1 : Convert file in zip

Before uploading, it is best practice to bundle multiple files or directories into a single archive to maintain structure and speed up the transfer.

In below screen, we want to upload scripts file to bucket. so, first we have to convert this file in .tar format

<img width="835" height="324" alt="image" src="https://github.com/user-attachments/assets/631419a5-4b72-41fe-acac-ee8ef6e2cd9e" />

        tar -cvf <Target Name.tar> <Source>
     
        tar -cvf scripts0105206.tar scripts

This converts your scripts folder into a single .tar file.

In the screen below, you will find four tar files, which serve as backups for the scripts

<img width="835" height="533" alt="image" src="https://github.com/user-attachments/assets/5ec59950-5909-404f-ac5f-3788904ae6e1" />


Run this command to send file to bucket

oci os object put -bn Test-bucket --file scripts0105206.tar 

However, we can observe an error indicating that the OCI command is not found.

<img width="975" height="97" alt="image" src="https://github.com/user-attachments/assets/be2d991e-a601-4944-adfa-4d6d503d5592" />

Step 2 : Download OCI cli package

This step ensures your Compute instance has the tools and identity configuration to communicate with OCI services.

Run below command to download OCI cli package

A) Install Python 3: 

      sudo dnf install python3

<img width="974" height="593" alt="image" src="https://github.com/user-attachments/assets/cbc3834a-fc48-4422-a5c1-d371353167ad" />


B) Install Pip: 

       sudo dnf install python3-pip

<img width="974" height="315" alt="image" src="https://github.com/user-attachments/assets/715f463b-7725-43d8-af5e-f6065253f3ed" />


C) Install OCI CLI: 

       python3 -m pip install oci-cli  --upgrade


<img width="975" height="543" alt="image" src="https://github.com/user-attachments/assets/c21c22c5-8703-43b2-978e-44f1d79a38de" />


D) Verify Installation: 

      oci  -- version

<img width="475" height="139" alt="image" src="https://github.com/user-attachments/assets/756dc734-29f3-4790-9ba1-d67d1b97006a" />


Again Run below command to send file in bucket

oci os object put -bn Test-bucket --file scripts0105206.tar 

<img width="974" height="58" alt="image" src="https://github.com/user-attachments/assets/e78e9e1a-a2a1-402e-bc1b-4a884e77947e" />

Say yes (y) to create new config file


Say no (n) to creating through browser.


We will create through CLI.

•	Always enter default location to save config file

<img width="928" height="377" alt="image" src="https://github.com/user-attachments/assets/3a9757c0-871a-405d-add9-58991bb30fab" />


Enter user's OCID: Click on username and  Copy id from user profile