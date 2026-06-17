# N/W - connect application instance in private subnet from jumpserver instance(public instance)

## Scenario

An Application Instance is deployed in a private subnet without a public IP address. To securely access this instance, a Jump Server is deployed in a public subnet with a public IP address. The required Security List and Route Table configurations are in place to allow communication between the two instances. The objective is to validate connectivity and establish SSH access from the Jump Server to the Application Instance using its 
private IP address.

### Prerequisites

**1.	A VCN must be available.**

**2.	One Public Subnet for the Jump Server.**

**3.	One Private Subnet for the Application Instance.**

**4.	A Jump Server instance deployed in the Public Subnet with:**

* Public IP Address

* Private IP Address

**5.	An Application Instance deployed in the Private Subnet with:**

* Private IP Address

## Steps:

### Step 1: Log in to the Jump Server

**Connect to the Jump Server (bastion_server) using its Public IP address and SSH key.**

<img width="975" height="399" alt="image" src="https://github.com/user-attachments/assets/9b5bbd80-8a0f-4a24-8c88-12b916a128eb" />



### Step 2: Configure Ingress Rules on the Private Subnet

**To allow communication from the Jump Server to the Application Instance, add the following Ingress Rules in the Security List associated with the Private Subnet:**

•	**Allow ICMP traffic** from the **Public Subnet CIDR** for **Ping** validation.

•	**Allow TCP Port 22 (SSH)** from the P**ublic Subnet CIDR** for **SSH** connectivity.


<img width="974" height="354" alt="image" src="https://github.com/user-attachments/assets/84381591-e7c4-4923-89ca-ebfd660921c2" />



### Step 3: Configure Egress Rules on the Public Subnet

**To allow outbound communication from the Jump Server to the Application Instance, add the following Egress Rule in the Security List associated with the Public Subnet:**

•	**Allow ICMP traffic** to the **Private Subnet CIDR** for **Ping** connectivity

•	**Allow TCP Port 22 (SSH)** to the **Private Subnet CIDR** for **SSH** connectivity.


<img width="975" height="508" alt="image" src="https://github.com/user-attachments/assets/1bde8e59-8c76-4f8e-9b00-cb1310dfff6b" />

 
### Step 4: Verify Network Connectivity

**From the Jump Server, verify connectivity to the Application Instance using the ping command:**

```
ping <Application_Instance_Private_IP>
```

```
ping 10.0.0.190
```

<img width="975" height="465" alt="image" src="https://github.com/user-attachments/assets/fce95b4c-87bb-471d-a9e0-9a4861c1045d" />

 

**our ping is successful, verify SSH port reachability using telnet:**

```
telnet <Application_Instance_Private_IP> 22
```

```
telnet 10.0.0.190 22
```

<img width="975" height="364" alt="image" src="https://github.com/user-attachments/assets/0830e8c1-9adb-43fe-9dcc-9c481defab24" />


 
Successful responses confirm that network communication and SSH port access between the Jump Server and the Application Instance are working correctly.

### Step 5: Create a Directory and Store the SSH Private Key

**Create a directory on the Jump Server to store the SSH private key securely.**

```
mkdir keys
```
 
<img width="934" height="529" alt="image" src="https://github.com/user-attachments/assets/5799df2c-87d1-4435-b564-dbdcdc2d5885" />


**Navigate to the directory and create a file with the ```.pem``` extension. Paste the private key content into the file and save it.**

```
cd keys
```

```
vi privatekey.pem
```

<img width="975" height="849" alt="image" src="https://github.com/user-attachments/assets/38931120-7d99-4739-928c-68e5b0972310" />


 
**Assign the appropriate permissions to the private key file to ensure secure SSH authentication.**

```
chmod 600 <path of file>
```

```
chmod 600 /root/keys/privatekey.pem
 ```


<img width="975" height="241" alt="image" src="https://github.com/user-attachments/assets/74ce469e-dd4e-434d-9726-7ad6689e9190" />


### Step 6: Log in to the Application Instance from the Jump Server

**Use the SSH private key stored on the Jump Server to establish an SSH connection to the Application Instance using its private IP address.**

```
ssh -i <path of ssh key file> opc@<Application_Instance_Private_IP>
```

```
ssh -i /root/keys/privatekey.pem opc@10.0.0.190
```


<img width="975" height="358" alt="image" src="https://github.com/user-attachments/assets/f87fe9ba-8476-4088-b8fb-9ad2ef324434" />


Our connection is successful; we are successfully login in to the Application Instance.



