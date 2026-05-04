#  What is Object Storage?

Object Storage is used to store unstructured data like:

•	Backups 


•	Images & videos 

•	Logs 

•	Large files 

It works using buckets (like folders) where objects (files) are stored.

## Prerequisites: IAM Policies

Before you can create a bucket, your user group needs the correct permissions. Policies in OCI are written at the compartment or tenancy level. 

•	To manage everything (Full Control):

Allow group <Group_Name> to manage object-family in compartment <Compartment_Name>

•	To just upload and view (Restricted):


Allow group <Group_Name> to use object-family in compartment <Compartment_Name>



Step-by-Step: Create Bucket
 
Step 1: Login to OCI Console

•	Go to → Storage → Object Storage & Archive Storage → Buckets 

<img width="973" height="444" alt="image" src="https://github.com/user-attachments/assets/0c682dc1-23aa-4cd7-b34d-bebbff60b8ad" />

•	Create Bucket

•	Select Compartment

o	Choose your working compartment (important) 

•	Click Create Bucket 



<img width="973" height="402" alt="image" src="https://github.com/user-attachments/assets/11537758-cfb6-4983-abf5-7534b947131d" />


