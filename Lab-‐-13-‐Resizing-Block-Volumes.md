# Resizing Block Volumes in OCI (Step-by-Step)


## Step 1: Increase Size in OCI Console

### 1.	Go to OCI Console → Block Volumes

<img width="974" height="382" alt="image" src="https://github.com/user-attachments/assets/39e9063a-624c-4146-8a02-dc5d2cecb0f1" />

### 2.	Select your Block Volume 

### 3.	Click Edit 

<img width="973" height="300" alt="image" src="https://github.com/user-attachments/assets/3200bcb2-b420-4811-9566-5570d1818f4c" />

### 4.	Enter the new size (GB) 

### 5.	Click Save Changes 

<img width="975" height="450" alt="image" src="https://github.com/user-attachments/assets/f71f74b2-b6ff-4c9c-9897-f3aadf3f5b32" />

This increases size at cloud level only.


## Step 2: Increase Disk Size

We will receive a rescan commands that needs to be run in PuTTY to increase the size of the block volume after you select Save Changes in the Edit Size or Performance dialog, and you can copy them from that dialog.

<img width="974" height="384" alt="image" src="https://github.com/user-attachments/assets/e8f9241f-f658-4fbc-88f6-07a008416493" />

Before running the rescan, verify the current size of the block volume to establish a baseline.

### Check current disk size:

      Lsblk

<img width="975" height="294" alt="image" src="https://github.com/user-attachments/assets/9f1dc3bd-2415-4067-a005-3ab344e94828" />

### To check the current size of the specific disk we want to increase

       lsblk -ap /dev/sdb | head -2

<img width="975" height="113" alt="image" src="https://github.com/user-attachments/assets/97c46d69-2826-4f62-abd8-bb5a589f2688" />

### Run rescan commands:

Now, run the rescan commands (modified for your specific disk or as per requirement, e.g., sdb):

       sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1

       echo "1" | sudo tee /sys/class/block/sdb/device/rescan

<img width="975" height="274" alt="image" src="https://github.com/user-attachments/assets/35f67ce7-9ca8-405b-be56-c10340490137" />

### Verify disk size updated:

       lsblk

<img width="975" height="291" alt="image" src="https://github.com/user-attachments/assets/53f3df05-3452-4225-b43c-b6e5d63a3e47" />

### Check the specific disk (e.g., /dev/sdb):

        lsblk -ap /dev/sdb | head -2

<img width="975" height="118" alt="image" src="https://github.com/user-attachments/assets/42cc4bc2-0bd4-46fa-8e7d-0210152c1f17" />

You should see the disk size has increased, but the logical volume and partition will still show the old size.

<img width="975" height="294" alt="image" src="https://github.com/user-attachments/assets/c18c478e-581b-4cf2-9c1a-d28d9e41e154" />

## Step 3: Check Partition

       sudo parted /dev/sdb print

<img width="975" height="340" alt="image" src="https://github.com/user-attachments/assets/454cc07f-86f2-4b2c-a4a5-dee226bb5812" />

At this stage, the output will likely show the partition size is still the original size.

## Step 4: Extend Partition

     sudo growpart /dev/sdb 1


<img width="975" height="180" alt="image" src="https://github.com/user-attachments/assets/99f17d39-d9d3-4706-801b-63c3134f06f3" />

### Verify partition:

Now size of the partition is increased

      sudo parted /dev/sdb print

<img width="974" height="211" alt="image" src="https://github.com/user-attachments/assets/53f90cbf-a248-41d6-b67a-ffeeed0bb6c7" />

### Run lsblk to verify

      lsblk

<img width="974" height="277" alt="image" src="https://github.com/user-attachments/assets/2929f588-052c-49f4-b77a-be8310cabe0d" />

Partition size is now increased.

## Step 5: Check Logical Volume

         lvdisplay -am /dev/mapper/vg_u01-lv_u01

<img width="975" height="578" alt="image" src="https://github.com/user-attachments/assets/aeb0ba8a-385c-4448-ab5e-a6b3f886d8c9" />


Logical Volume (LV) still unchanged.

## Step 6: Resize Physical Volume (PV)

         pvresize /dev/sdb1

<img width="975" height="93" alt="image" src="https://github.com/user-attachments/assets/ea9cead3-ad1b-413b-b281-b8cb7f2fe0d1" />


          pvdisplay /dev/sdb1

<img width="975" height="331" alt="image" src="https://github.com/user-attachments/assets/13d0758d-37c2-4646-a62c-2d453d20aa95" />



Physical volume still displays the old volume in allocated PE.


## Step 7: Check Volume Group to see the newly available "Free PE":

       vgdisplay vg_u01

<img width="975" height="597" alt="image" src="https://github.com/user-attachments/assets/6d0bb677-8e63-4577-8ca0-1cd4f45780ae" />

You will see Free PE available

As we can see below, Logical volume is still not increased

        df -h

<img width="974" height="332" alt="image" src="https://github.com/user-attachments/assets/0774abed-5014-4270-b0a2-b92eea368b6b" />


        lsblk

<img width="975" height="268" alt="image" src="https://github.com/user-attachments/assets/81e8f420-1b55-4ac7-9b9b-fe40d0d719e8" />


## Step 8: Extend Logical Volume (LV)

        lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01

<img width="975" height="144" alt="image" src="https://github.com/user-attachments/assets/7dbe8a1e-1fd6-492c-aee1-fc45380c849b" />

Now Logical Volume is increased.

        lsblk

<img width="974" height="388" alt="image" src="https://github.com/user-attachments/assets/d8db7478-2552-481a-bb84-4c6905418cb6" />

But df –h still shows the old value

           df -h

<img width="974" height="332" alt="image" src="https://github.com/user-attachments/assets/4bf0dd64-2864-4499-a7f1-d6eff4d8c3a0" />


## Step 9: Resize Filesystem (FINAL STEP)

Without this, df -h will still show old size.

### For EXT4:

        resize2fs /dev/mapper/vg_u01-lv_u01

<img width="975" height="187" alt="image" src="https://github.com/user-attachments/assets/62b73404-0068-4510-b09e-2f21e3d6b47e" />


### For XFS (if applicable):

          xfs_growfs <mount_point>

## Step 10: Verify Final Size

       df -h


<img width="974" height="353" alt="image" src="https://github.com/user-attachments/assets/8c7e7157-2778-490e-a011-37c99892c3ed" />



The logical volume and filesystem should now reflect the new size configured in the OCI Console.