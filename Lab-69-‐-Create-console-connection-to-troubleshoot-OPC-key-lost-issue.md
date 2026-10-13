# Objective

Recover SSH access to an Oracle Linux Compute Instance by adding a new public key through the OCI Console Connection.

## Step 1 — Check Instance Status and Launch Console Connection

1.	Navigate to Compute → Instances and select your instance.

2.	Verify that the instance state is Running.

3.	Go to Resources → Console connection, click Create console connection, and launch the serial console.


<img width="1839" height="1806" alt="step 1 1" src="https://github.com/user-attachments/assets/3a945379-cf6d-4deb-a6f6-9ae182ec9b60" />

<img width="1918" height="631" alt="step 1 2" src="https://github.com/user-attachments/assets/11a38c64-befd-470e-a335-c1c20785113a" />

## Step 2 — Reboot the Instance and Enter Recovery Mode

1.	Reboot the instance from the OCI Console.

2.	At the GRUB menu, select the Oracle Linux entry and ```press e.```

3.	Find the line starting with linux and append:

```
init=/bin/bash
```

4.	Press ```Ctrl + X``` to boot into the recovery shell.

Expected prompt:

```
bash-5.1#
```

<img width="1533" height="736" alt="step 2 1" src="https://github.com/user-attachments/assets/045a0ff7-06a3-4994-886f-37ca5c58b592" />


<img width="1449" height="736" alt="step 2 2" src="https://github.com/user-attachments/assets/07ae6c97-e198-4fe6-925b-ef540d02b8c0" />

<img width="1147" height="678" alt="step 2 3" src="https://github.com/user-attachments/assets/be946b61-210f-4960-930d-e2f30b53eaf9" />

<img width="943" height="502" alt="step 2 4" src="https://github.com/user-attachments/assets/71179635-8ff8-42fd-84f1-67063049618a" />


## Step 3 — Remount the Root Filesystem

```
/usr/sbin/load_policy -i
```

```
/bin/mount -o remount,rw /
```

<img width="485" height="137" alt="step 3 jpg copy" src="https://github.com/user-attachments/assets/9fd6f76d-8b04-4ccd-bf93-50822b3f44d2" />


## Step 4 — Check Existing SSH Keys

```
ls -la /home/opc/.ssh
```

```
cat /home/opc/.ssh/authorized_keys
```

<img width="1896" height="379" alt="step 3" src="https://github.com/user-attachments/assets/0b2dec62-7bae-47a7-ae81-27f67f03f91e" />


## Step 5 — Back Up the Existing Authorized Keys

```
cp -p /home/opc/.ssh/authorized_keys /home/opc/.ssh/authorized_keys.bak
```

```
ls -l /home/opc/.ssh/authorized_keys*
```


<img width="979" height="361" alt="step 4" src="https://github.com/user-attachments/assets/2ecdd9be-1c2e-40db-b3c1-8fefe1b25860" />


## Step 6 — Generate a New SSH Key Pair

Run the command:

```
ssh-keygen -t rsa -b 4096
```

•	Press ```Enter``` to accept the default file location.

•	Press ```Enter``` to leave the passphrase empty.

•	Press ```Enter``` again to confirm the empty passphrase.

The key pair will be generated with the default filenames ```id_rsa (private key)``` and ```id_rsa.pub (public key)```.


<img width="1117" height="642" alt="step 5" src="https://github.com/user-attachments/assets/4455b9ea-f7b8-4717-8454-83d293ea51a1" />

## Step 7 — Add the New Public Key

```
cat /root/.ssh/id_rsa.pub > /home/opc/.ssh/authorized_keys
```

Verify the updated file:

```
cat /home/opc/.ssh/authorized_keys
```

<img width="1897" height="523" alt="step 6" src="https://github.com/user-attachments/assets/a488fb5b-9a8c-4e10-9a37-2677a3868d7c" />

## Step 8 — Set Ownership and Permissions

```
chown opc:opc /home/opc/.ssh
```

```
chown opc:opc /home/opc/.ssh/authorized_keys
```

```
chmod 700 /home/opc/.ssh
```

```
chmod 600 /home/opc/.ssh/authorized_keys
```


<img width="967" height="519" alt="step 7" src="https://github.com/user-attachments/assets/5e32c41f-43fd-49d8-8409-1bf46a8aad25" />


**Note:** If you see Read-only file system, repeat the remount commands from Step 3 before running these commands again.

## Step 9 — Copy the Private Key

Securely transfer ```/root/.ssh/id_rsa``` to your local Windows machine. Do not share the private key.

## Step 10 — Reboot the Instance

```
/usr/sbin/reboot -f
```

If the command does not work, reboot the instance from the OCI Console.

## Step 11 — Convert the Private Key to PPK

Open PuTTYgen, load ```id_rsa```, and click Save private key to save it as ```id_rsa.ppk.```

## Step 12 — Verify SSH Access

Open PuTTY, enter the instance's public IP, select id_rsa.ppk under SSH authentication, and connect using username opc.


<img width="982" height="562" alt="verify ssh access" src="https://github.com/user-attachments/assets/40432a83-c28c-49c1-b177-207bc7099589" />


### Important: For production use, generate the key pair on your local machine and add only the public key through the serial console. A private 
key generated inside the instance cannot be downloaded through the serial console alone; secure transfer must be arranged separately.


## Explain this in an interview?
<details> <summary><strong>How do you recover SSH access if the private key is lost??</strong></summary>

Answer:
If I lose the SSH private key for an OCI Compute Instance, I first verify that the instance is running and then open the Console Connection from the OCI Console.
I access the serial console and reboot the instance into recovery mode by modifying the GRUB boot parameters and adding init=/bin/bash to the Linux boot line. Once I get the recovery shell, I remount the root filesystem in read-write mode.
Next, I check the opc user's SSH directory and back up the existing authorized_keys file. I then add a new public key to /home/opc/.ssh/authorized_keys and ensure the ownership and permissions are correct.
After updating the SSH configuration, I reboot the instance normally and verify connectivity using PuTTY with the corresponding private key. This allows me to restore SSH access without rebuilding the instance.
</details> 


<details> <summary><strong>Q1. Why do you use authorized_keys?</strong></summary>
It contains the public keys permitted to authenticate as a particular Linux user. SSH checks this file when the user attempts public-key authentication.
</details>

<details> <summary><strong>Q2. Why do you remount the filesystem as read-write?</strong></summary>
The recovery environment may mount the root filesystem as read-only. Remounting it as read-write allows me to modify files such as authorized_keys.
</details>
<details> <summary><strong>Q3. Why don't you copy the private key into authorized_keys?</strong></summary>
SSH public-key authentication requires the public key in authorized_keys. The private key must remain on the client and must never be added to the server's authorized keys file.
</details>
<details> <summary><strong>Q4. What if SSH still fails after adding the new key?</strong></summary>
I check the public/private key pair, username, file ownership and permissions, SSH service status, port 22 connectivity, and OCI security rules such as NSGs and Security Lists.
</details>
<details> <summary><strong>Q5. Can you recover access without recreating the instance?</strong></summary>
Yes. If I have authorized access to the OCI Console Connection and can modify the guest operating system, I can add a new public key and restore SSH access without recreating the instance.
</details>
<details> <summary><strong>Q6. Would you follow the same process in production?</strong></summary>
The recovery approach is similar, but I would follow change-management procedures, preserve a backup, use a securely generated key pair, and keep the private key on the client machine. I would also verify that the new key works before closing the recovery session.
</details>

