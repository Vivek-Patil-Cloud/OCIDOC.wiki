# What is Instance?

An Instance in Oracle Cloud Infrastructure (OCI) is essentially a virtual or physical computer hosted in the cloud. Think of it as a remote server that you can rent to run applications, host websites, or process data without having to buy and maintain the physical hardware yourself.

## Step-By-Step Guide to Create Instance

### Step 1: Access the Console

1.	Log in to your OCI Cloud Console.

2.	Open the Navigation Menu (the "hamburger" icon in the top-left). 

<img width="973" height="445" alt="image" src="https://github.com/user-attachments/assets/817fb6c5-765c-48c9-9922-99897b11f385" />


3.	Select Compute and then click Instances. 

<img width="973" height="447" alt="image" src="https://github.com/user-attachments/assets/a7fbe1fc-2879-4b09-9d55-b7958adab342" />


4.	Click the Create Instance button. 

<img width="974" height="444" alt="image" src="https://github.com/user-attachments/assets/e321d2f7-8d16-4d59-add6-f96a170171bf" />

### Step 2: Basic Information

1.	Name: Enter a name (e.g., My-First-VM).

2.	Compartment: Choose the compartment where you want the instance to live. 

<img width="973" height="294" alt="image" src="https://github.com/user-attachments/assets/68228510-6987-4f40-a520-50480da3960e" />

3.	Placement: Select an Availability Domain (AD). If you are using the Free Tier, look for the "Always Free Eligible" tag. 

<img width="975" height="200" alt="image" src="https://github.com/user-attachments/assets/6f5c3964-279b-4fdb-b3b9-236254e34dc5" />

### Advance Option-

### Capacity type:

<img width="975" height="266" alt="image" src="https://github.com/user-attachments/assets/003f1f87-b996-4ab6-8d96-ebe65e7a8037" />

Usually by default we select On-demand capacity.

On-demand capacity: 

The "standard" option. You pay for what you use, and Oracle guarantees the resources are yours until you stop the instance. It's the most common choice for general workloads.
Preemptible capacity: 
The "budget" option. It is significantly cheaper (up to 80% off), but Oracle can "reclaim" (delete) the instance at any time if they need the capacity for other users. Great for testing or batch jobs that can be interrupted.

Capacity reservation: 

Use this if you have already "pre-paid" or reserved a specific amount of capacity in an Availability Domain. It ensures that even during high-demand periods, your instance will always have a spot to start.

Dedicated host: 

Your instance runs on a physical server that is not shared with any other customers. This is usually for high security, specific compliance requirements, or strict software licensing needs.

Compute cluster: 

This places the instance on a high-speed, low-latency network (RDMA). This is specifically for massive workloads like AI training or scientific simulations where multiple instances need to talk to each other incredibly fast.

4.Image and Shape: Click Change Image to choose OS  and Version(Oracle Linux is the default). 

<img width="975" height="440" alt="image" src="https://github.com/user-attachments/assets/86572a21-fe29-4105-aa44-46776ccb66b4" />

<img width="975" height="489" alt="image" src="https://github.com/user-attachments/assets/5d77d8b0-4f29-4b07-af30-2a8e36766de1" />

  Click Change Shape to choose your CPU/RAM configuration. 

<img width="974" height="410" alt="image" src="https://github.com/user-attachments/assets/7f39614b-089b-418d-98be-809ceb8bc482" />

### Step 3: Networking

1.	VCN: Select the Virtual Cloud Network you created earlier.

2.	Subnet: Select a subnet.

o	Choose a Public Subnet if you want to access the instance via the internet.

o	Choose a Private Subnet for internal-only databases or backend services.  

<img width="974" height="343" alt="image" src="https://github.com/user-attachments/assets/6919f46e-1b7e-4072-a7f5-a3ea970d9843" />

<img width="974" height="325" alt="image" src="https://github.com/user-attachments/assets/df4be5b2-07d7-4716-9bf3-5b3e8d248151" />

3.	Public IP: Ensure Assign a public IPv4 address is selected if you need internet access. 

<img width="974" height="144" alt="image" src="https://github.com/user-attachments/assets/b0944feb-e5ac-4962-a07d-52c1d7f3a7be" />

### Step 4: Authentication (The Key Step)

1.	Add SSH Keys: For Linux, you need a key pair to log in.

o	Select Generate a key pair for me. Download Private key and Public key. 

<img width="974" height="484" alt="image" src="https://github.com/user-attachments/assets/63744766-b23a-46ba-9bbe-78a98603af03" />

o	CRITICAL: Click Save Private Key. If you lose this file, you will be locked out of your instance forever.

### Step 5: Storage 

Boot Volume (C drive in laptop/computer.)

1.	Choose Specify a custom boot volume size and performance setting. Give Boot Volume Size. Press next. 

<img width="974" height="900" alt="image" src="https://github.com/user-attachments/assets/90feb15d-080c-4d98-aa1c-b08f3a92de63" />


### Step 6: Finalize

1. Review Click Create.
 
<img width="456" height="1349" alt="image" src="https://github.com/user-attachments/assets/2533bb97-b4f9-474f-9e4f-542d72651c36" />

2. The instance state will show PROVISIONING (orange icon).
 
<img width="975" height="446" alt="image" src="https://github.com/user-attachments/assets/c23a79eb-20e6-4632-8584-d4e8cbfa45e9" />

3. Once it turns RUNNING (green icon), your instance is live!
 
<img width="975" height="444" alt="image" src="https://github.com/user-attachments/assets/ddd3509b-e20b-454b-a384-f62d347f3036" />

### Step 7: Log in in Server using Putty

1. Change Private key using “putty key gen" from type=key to .ppk format. Load they key then select save private key.
 
<img width="926" height="723" alt="image" src="https://github.com/user-attachments/assets/08feef94-ffc6-4279-a7bc-1d797d6c5ccb" />

2. In session  give ip address or server and then in connection -> ssh -> auth -> Credentials -> browse private key for authentication then click Open.
 
<img width="704" height="689" alt="image" src="https://github.com/user-attachments/assets/e422f48e-cd0a-4ff4-a303-b42f2a118739" />

<img width="707" height="695" alt="image" src="https://github.com/user-attachments/assets/f307181f-6488-4f93-b4ff-ed88ad6bc50e" />

<img width="910" height="570" alt="image" src="https://github.com/user-attachments/assets/071e94c2-4d1e-4049-928a-eb2de38c22c2" />

  
