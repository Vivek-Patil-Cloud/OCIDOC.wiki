# Extend Instance Configuration in OCI

**What is Instance Configuration?**

An Instance Configuration in OCI is a template that stores the settings of a compute instance like:

•	Shape (CPU/RAM) 

•	Image (OS) 

•	Networking 

•	SSH keys 

•	Boot volume settings 

It is mainly used to quickly create identical instances or Instance Pools.

## Prerequisites for Extending Instance Configuration in OCI

Before extending or resizing an instance in OCI make sure the following requirements are completed.

**1. Proper IAM Permissions**

Your OCI user/group should have permissions for:

•	Compute instances 


•	Boot volumes 

•	Block volumes 

•	Networking 

Example permissions:

•	Manage instance-family 

•	Manage volume-family 

Without permissions, Edit or Change Shape options may not appear.

**2. Backup Recommended**

Always take backup before resizing.

Recommended backups:

•	Boot Volume Backup 

•	Block Volume Backup 

•	Important application/configuration backup 

Reason:

•	Prevent data loss if resize fails 

•	Easy rollback 


**3. Check Current Resource Usage**

Before increasing storage or RAM, check current usage.

Check CPU & RAM

      top

      free -h

Check Disk Usage

     df -h

Check Block Devices

     lsblk



**4. Check Shape Type**

Some shapes support resize while others do not.

Flex Shapes

These support changing:

•	OCPU 

•	Memory 

Examples:

•	VM.Standard.E4.Flex 

•	VM.Standard3.Flex 



Fixed Shapes

These cannot customize RAM/CPU separately.

You may need full shape change.



**5. Instance Downtime Planning**

Some changes require stopping the instance.

Examples:

•	Shape change 

•	CPU increase 

•	Memory increase 

So:

•	Inform users/application team 

•	Plan maintenance window 

**6. Verify Filesystem Type**

Required after storage extension.

Check filesystem:

      df -Th

Common types:

•	XFS 

•	EXT4 

Different filesystem uses different extend commands.



**7. Check LVM Configuration**

If volume uses LVM, extra steps are required.

Check:

     pvs

     vgs

     lvs



**8. Ensure Enough OCI Service Limits**

OCI tenancy should have enough:


•	OCPU limits 

•	Memory limits 

•	Storage quota 

Otherwise resize fails.

Check:

•	Governance & Administration → Limits, Quotas and Usage 



**9. Verify Boot Volume Auto Backup Policies**

Sometimes resizing impacts backup timing or storage usage.

Check:

•	Boot Volume Backup policy 

•	Retention settings 



**10. SSH/Console Access Ready**

After resize, sometimes reboot issues occur.

Ensure:

•	SSH access working 

•	OCI serial console access enabled 

Useful during troubleshooting.



### Important Care Points

•	Changes affect only new instances created from the configuration 

•	Existing running instances do not auto-update 

•	Take backup/screenshot before editing 

•	Verify compatibility of image and shape 

•	Check boot volume size before increasing storage 





# Steps to Extend/Update Instance Configuration

## Step 1: Open Instance Configurations

Go to:

OCI Console → Compute → Instances

Select your instance.

<img width="973" height="439" alt="image" src="https://github.com/user-attachments/assets/2f209edf-ecdc-4cf1-9cde-87b804f2593b" />

 

## Step 2: Stop Instance (If Required)

Click:

More Actions → Stop

Wait until status becomes:

Stopped


<img width="973" height="396" alt="image" src="https://github.com/user-attachments/assets/a94dbacc-ce49-4b26-8929-ab6f97e6f433" />


<img width="974" height="460" alt="image" src="https://github.com/user-attachments/assets/7f3051d0-f9e7-4057-a24d-b744689a0263" />




## Step 3: Edit Configuration

Click:

•	Actions  More Actions  Edit or 

•	Create Instance Configuration from Existing 

(Recommended to clone existing config before changes.)
 

<img width="975" height="399" alt="image" src="https://github.com/user-attachments/assets/8bf1c337-be62-4b93-8ea1-123dbad0fed8" />


## Step 4: Modify Required Settings

You can extend/change:

•	Shape (increase CPU/RAM) 

•	Boot volume size 

•	Image/OS 

•	Metadata/user-data 

•	Network settings 

•	Attached block volumes 

Example:

•	Change VM.Standard.E5.Flex → increase OCPUs = 3

•	Increase boot volume from 50GB → 100GB 
 
Then Save changes.

 
<img width="846" height="1350" alt="image" src="https://github.com/user-attachments/assets/8500fe51-bd6d-47c0-a3ed-b5828bf76fb3" />

<img width="974" height="320" alt="image" src="https://github.com/user-attachments/assets/ff7a21a0-59dd-49f8-a447-856e71ea4b2a" />

