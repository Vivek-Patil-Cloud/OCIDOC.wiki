# Step-By-Step Guide 

## Login & Navigate

### 1.	Login to OCI Console 

### 2.	Go to: Menu → Storage → Block Storage → Block Volumes 

<img width="973" height="382" alt="image" src="https://github.com/user-attachments/assets/49aa673e-ae56-4fd6-b341-dc9c78e7b858" />

## Create Block Volume

### 1.	Click “Create Block Volume” 

<img width="974" height="330" alt="image" src="https://github.com/user-attachments/assets/b6b301f7-48b7-4a77-a9c4-49b23ed151c9" />

### 2.	Fill details: 

o	Name → e.g., Bastion_Block

o	Compartment → Select your compartment 

o	Availability Domain (AD) → Same as your instance 

<img width="974" height="273" alt="image" src="https://github.com/user-attachments/assets/dc2dc143-f959-44a4-ae2d-764fa21f7eb8" />


### 3.	Volume Size and Performance:

o	Select Custom

o	Specify the size in GB (e.g., 50 GB).

<img width="974" height="720" alt="image" src="https://github.com/user-attachments/assets/7d39427a-9276-46dc-a372-eeed0509b4d5" />


## Configure the Backup Policy

There are two ways to handle backups in OCI: Policy-based (automated) or Manual.

### Option A: Policy-Based Backups (Recommended)

This is the most efficient way to ensure consistent protection.

### 1.	In the Create Block Volume screen, scroll down to the Backup Policy section.

### 2.	Select a Bronze, Silver, or Gold Oracle-defined policy:

o	Bronze: Monthly full backups.

o	Silver: Weekly incremental backups + monthly full.

o	Gold: Daily incremental backups + weekly/monthly full. 

<img width="975" height="231" alt="image" src="https://github.com/user-attachments/assets/72bc86c5-e360-4305-a448-ae2c4cd1aa36" />


### 3.	Alternatively, you can create a User Defined Policy if you need a specific retention window.

### Option B: Manual Backup

If you have already created a volume and want a one-time backup:

### 1.	Go to the Block Volume Details page.

### 2.	Click Create Manual Backup.

### 3.	Choose between an Incremental (changes since last backup) or Full backup.

### 4.	Encryption: By default, OCI uses Oracle-managed keys, but you can use your own Vault keys if preferred.
 
<img width="974" height="367" alt="image" src="https://github.com/user-attachments/assets/9d84c508-1b09-4507-8163-9d3c5d4e8dcd" />

### 5.	Click Create Block Volume 

<img width="975" height="1335" alt="image" src="https://github.com/user-attachments/assets/55234f90-9733-40f3-8138-c7382c6996c4" />

## Attach Block Volume to Instance

### Option 1 : Attach Volume

### 1.	Open created Block Volume 

### 2.	Click “Attach to Instance” 

<img width="974" height="656" alt="image" src="https://github.com/user-attachments/assets/167508c0-eac4-40be-9c9b-510431304f68" />

### 3.	Select: 

o	Attachment type → iSCSI (default) 

o	Access Type 

o	Instance 

    >	Select instance 

    >	Choose compartment and select instace

<img width="974" height="1198" alt="image" src="https://github.com/user-attachments/assets/c4f1f038-c27e-4c46-881a-912743f3b106" />

### 4.	Click Attach 

### Option 2: 

Once the volume is "Available," you must attach it to your compute instance:

### 1.	Go to Compute > Instances and select your instance.

### 2.	Under Storage, click Attached Block Volumes.

### 3.	Click Attach Block Volume.

<img width="974" height="848" alt="image" src="https://github.com/user-attachments/assets/cbce4f1f-a5ce-4a90-ac33-bdd9fc3fa3bb" />


### 4.	Select the volume you just created 

### 5.	choose the attachment type (typically iSCSI or Paravirtualized).

### 6.	Choose access

### 7.	Click attach


<img width="974" height="958" alt="image" src="https://github.com/user-attachments/assets/2d73d924-3383-4599-a649-24536c2cc875" />


## Connect inside Instance (Linux)

Once the volume is "Available," you must attach it to your compute instance:


### On the Attached Block Volumes list, click the three dots (menu) next to your volume and select iSCSI Commands & Information.

<img width="974" height="723" alt="image" src="https://github.com/user-attachments/assets/c035cc54-8af5-43e5-a043-bce42a3d6853" />


### Copy the Attach Commands

<img width="975" height="466" alt="image" src="https://github.com/user-attachments/assets/4f53c992-f6f6-4226-bf64-ae89e3b98f81" />



## Attach Block Volume via Putty

### 1. Log in to your instance via SSH in Putty.

### 2.	Run lsblk command to check the existing volumes in the server


        lsblk

<img width="975" height="334" alt="image" src="https://github.com/user-attachments/assets/5962374a-82d4-49ba-ba8e-fe9a4ee41beb" />


### 3. Paste and run the commands. These commands log the instance into the OCI storage network.

<img width="975" height="511" alt="image" src="https://github.com/user-attachments/assets/a86e530e-41c2-48d9-b30c-6283b4358c1d" />

### 4. Run lsblk on Linux to verify the new disk (e.g., sdb or sdc) is visible.

        lsblk

<img width="974" height="501" alt="image" src="https://github.com/user-attachments/assets/f3474ed8-a10e-44b4-a201-50b31dc7412e" />


### 5. We can run df –h command to check if this volume is showing or not. (It is still not showing so now we have to mount this volume to be ready to be used.)

       df -h

<img width="975" height="577" alt="image" src="https://github.com/user-attachments/assets/91dfbbf1-ded2-45cc-aa20-fdcee50b2e77" />

## Mounting Block Volumes to Instance.

### create new partition

### 1. format disk

Run fdisk /dev/sdb command and type m for help

        fdisk /dev/sdb

<img width="842" height="1029" alt="image" src="https://github.com/user-attachments/assets/90555e81-c0ec-4544-982e-3a9d0e178108" />

Type “n” to create a new partition

Press n to create new partition

- Press p or enter key to create primary partition

- Then add partition number 

- Then enter twice for 1st sector and last sector 

select default and type "w"

<img width="975" height="331" alt="image" src="https://github.com/user-attachments/assets/b7c2d36f-2e41-41ce-a396-addeefd26e96" />

### 2.  Create a Physical Volume

       pvcreate /dev/sdb1

<img width="974" height="86" alt="image" src="https://github.com/user-attachments/assets/99092720-906e-4f3f-9abe-cbba661f955e" />

### To display the physical volume created

        pvdisplay /dev/sdb1

<img width="974" height="333" alt="image" src="https://github.com/user-attachments/assets/7f1e61e7-ccb6-48c0-a2b1-55c4a41f9223" />

### 3.  Create a Volume Group

         vgcreate vg_u01 /dev/sdb1
 
<img width="974" height="84" alt="image" src="https://github.com/user-attachments/assets/33d7bdd1-5052-4641-8fba-0288254f8b29" />

### Run “vgdisplay vg_u01” to display the volume group created and to see the Number of Physical Extent (PE).

       vgdisplay vg_u01

<img width="974" height="589" alt="image" src="https://github.com/user-attachments/assets/a4a29fca-1744-441a-9211-d0821543ca3a" />
 
### 4. Create a logical volume and map it to our volume group
        
         lvcreate -l 12799 -n lv_u01 vg_u01

<img width="975" height="46" alt="image" src="https://github.com/user-attachments/assets/62b2b55a-639f-49e8-b517-b0763fe1e7fc" />
 
The number 12799 represents the extent size in the volume group vg_u01. Each extent is typically 4MB, so this would create a logical volume of 

approximately 51.2GB (12799 extents * 4MB per extent).

### To check the size of created lv run lsblk
     
            lsblk
 
<img width="975" height="226" alt="image" src="https://github.com/user-attachments/assets/3ab35f05-fe79-4dfe-9f3e-ed329b5fe45f" />

       ls -l /dev/mapper/vg_u01-lv_u01

<img width="975" height="44" alt="image" src="https://github.com/user-attachments/assets/95142cf4-4179-4a84-a47f-4ce7a6cb8c10" />
 
Logical volume is created inside our volume group.


### 5. Format this logical volume using a file system

        mkfs.ext4 /dev/mapper/vg_u01-lv_u01

<img width="975" height="270" alt="image" src="https://github.com/user-attachments/assets/d94d239d-a02a-4737-a4ef-3bb8ad84b9eb" />
 
### Create a Directory and mount the logical volume 

          mkdir /u01

<img width="975" height="39" alt="image" src="https://github.com/user-attachments/assets/e455858c-ce59-42f5-b45f-d25bec36cb3f" />
 
### Mount  file system (etx4/xfs)
       
         mount –t ext4 /dev/mapper/vg_u01-lv_u01 /u01

<img width="975" height="76" alt="image" src="https://github.com/user-attachments/assets/4fe1c395-5796-495d-a1bb-8b17fbe88979" />
 
Now we can see the logical volume is mounted.

### 6. Mount this volume permanently in /etc/fstab or else after server reboot this volume will be removed.
       
          vi /etc/fstab

<img width="628" height="70" alt="image" src="https://github.com/user-attachments/assets/f58ae421-e760-4b29-a03a-8ec1e398de01" />
 
add in last line of fstab file “/dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2”

         /dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2

and


     :wq!

<img width="975" height="608" alt="image" src="https://github.com/user-attachments/assets/2da5e3c6-edd0-4489-b6d6-b4859807d77a" />
 
### To check mount is properly done or not
     
           mount -a

<img width="975" height="608" alt="image" src="https://github.com/user-attachments/assets/8326834b-4419-4713-bc3b-7ea6cdd76f62" />
 
### Then check disk
      
          df -h

<img width="974" height="327" alt="image" src="https://github.com/user-attachments/assets/8c79821e-3ffc-4197-a87a-8cf9e1c495e7" />


### In last, reboot the server and again run df -h and check

     df -h 


