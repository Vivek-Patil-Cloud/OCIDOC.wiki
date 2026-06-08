# N/W Troubleshooting – Two Servers in the Same Subnet, Unable to Reach Port (firewall-cmd)

**Scenario**

• Server A and Server B are in the same subnet.

• Ping is working between servers.

• OCI Security List / NSG rules are already configured correctly.

• Still unable to access a specific port (for example 80, 8080, 22, 443, etc.).

• Issue may be due to Linux Firewall (firewalld) on the target server.

## Troubleshooting Steps

### 1. Verify Basic Connectivity

**From Source Server:**

```
ping <target_server_ip>
```

```
ping  10.0.0.61
```


**If ping works, network connectivity is fine. Our ping works fine**.

<img width="722" height="592" alt="image" src="https://github.com/user-attachments/assets/283c8921-cdea-481a-923f-03f62842064e" />


### 2. Check Port Connectivity

**From Source Server:**

```
telnet <target_server_ip> <Port_Number>
```

```
telnet 10.0.0.61 80
```

<img width="732" height="216" alt="image" src="https://github.com/user-attachments/assets/61acd8cc-3d98-4f3a-9c13-2e5a62106146" />



**Our connection fails, so we have to continue troubleshooting.**

### 3. Verify OCI Network Configuration

**Security List Ingress Rule**

**Here we have the ingress rule** 

 
<img width="974" height="359" alt="image" src="https://github.com/user-attachments/assets/32483044-335c-4239-a75e-969b97e18c57" />




### 4. Check firewalld Status

**On Target Server:**

```
systemctl status firewalld
```

**Output:**

running

**If firewalld is running, check firewall rules. Our firewall is active(running).**


<img width="975" height="592" alt="image" src="https://github.com/user-attachments/assets/92f0e75f-667f-4f69-a0b4-27a56605e80b" />



**Check Allowed Ports**

```
firewall-cmd --list-ports
```

**Expected Output:**

80/tcp

**If our port is not listed, firewall is blocking it or port is not added in firewall**

<img width="964" height="169" alt="image" src="https://github.com/user-attachments/assets/baa155f5-1823-4dd6-9cc7-52c5cef1cbc7" />

 

**Add Required Port**

**Example for port 80**:

```
firewall-cmd --permanent --zone=public --add-port=80/tcp
```
 

<img width="970" height="172" alt="image" src="https://github.com/user-attachments/assets/959bdc1a-784a-469b-8f03-70a67d0fa0ed" />


**Reload firewall:**

```
firewall-cmd --reload
```
 
<img width="704" height="119" alt="image" src="https://github.com/user-attachments/assets/a125e506-e7f8-4bfe-9f2c-724955123832" />


**Verify:**

```
firewall-cmd --list-ports
```

**Expected:**

80/tcp

<img width="751" height="119" alt="image" src="https://github.com/user-attachments/assets/e3ba5569-fe3b-4fb4-8d27-16c2fa362446" />
 

### 5. Test Again

**From Target Server:**

```
telnet <Server_IP> <Port_Number>
```

```
telnet 10.0.0.61 80
```

**Expected:**

Connected to <Server_IP>

<img width="975" height="197" alt="image" src="https://github.com/user-attachments/assets/aa0548fd-9ca4-45a5-9835-5c807c7f40f6" />

 

**But still we get connection refused error.**

### 6. Verify Service is Listening on Port 80

```
netstat -tulnp | grep 80
```

**Expected Output**

tcp LISTEN 0 128 *:80 *:*

 
<img width="975" height="188" alt="image" src="https://github.com/user-attachments/assets/9d280f86-bf18-4c7d-a6cf-c59cd3649ed7" />



**No output is displayed. So no application/service is listening on Port 80.**

### 7. Verify Apache (httpd) Service Status

**Check whether Apache service is running:**

```
systemctl status httpd
```
 
<img width="960" height="179" alt="image" src="https://github.com/user-attachments/assets/586cb908-9a84-4ecf-8869-67ac5df990d5" />


Port 80 was allowed in OCI Security Lists and Linux firewalld. However, no application or service was listening on Port 80 on the target server. Therefore, connection attempts were rejected with **"Connection Refused".**


**Why "Connection Refused"?**

•	**Connection Timed Out** → Network/Firewall issue 

•	**Connection Refused** → Server reachable, but no service listening on that port

### 8. Install Apache HTTP service 

**Install the Apache package:**

```
yum install httpd -y 
```

<img width="969" height="1039" alt="image" src="https://github.com/user-attachments/assets/025bc5cc-e08c-49ed-88e7-816bda3a4be9" />


**Apache HTTP Service was installed successfully.**

**Start and Enable Apache Service**

```
systemctl start httpd
```

**Enable the service to start automatically after reboot:**

```
systemctl enable httpd
```

**Verify service status:**

```
systemctl status httpd
```

**Expected Output**

active (running)


<img width="975" height="826" alt="image" src="https://github.com/user-attachments/assets/b561376e-55a7-4b60-9f86-176041b26608" />


 
**Apache service is running successfully.**

### 9. Verify Port 80 is Listening

```
netstat -tulnp | grep 80
```

<img width="960" height="184" alt="image" src="https://github.com/user-attachments/assets/77e9a1af-85b5-4601-9223-83429f8a42a8" />


 
**The server is now listening on Port 80.**

### 10. Verify port connectivity on source Server

```
telnet 10.0.0.61 80
```

<img width="719" height="482" alt="image" src="https://github.com/user-attachments/assets/957a7486-5b19-45b6-a9f8-3e376f05d52d" />


**The web service is responding successfully on Port 80.**

## Troubleshooting Summary

The issue was related to port 80 connectivity between two servers in the same subnet. Initial troubleshooting confirmed that basic network connectivity was working successfully, as the target server responded to ping requests. Port connectivity testing using telnet failed, indicating that further investigation was required.

OCI Security List configuration was verified, and the required ingress rule for TCP port 80 was already present. The Linux firewall (firewalld) was checked and found to be active. Port 80 was verified in the firewall configuration and was successfully allowed.

Despite the firewall configuration being correct, telnet continued to return a "Connection Refused" error. This indicated that the target server was reachable, but no service was listening on port 80. Verification using netstat confirmed that no process was listening on the required port. 

Further investigation revealed that the Apache HTTP Server (httpd) package was not installed on the target server.
The Apache HTTP Server was installed, started, and enabled. After installation, port 80 was verified to be in a listening state. A final telnet test from the source server confirmed successful connectivity to port 80.

**Root Cause**

No application/service was listening on port 80 because the Apache HTTP Server (httpd) was not installed on the target server.

**Resolution**

Installed and started the Apache HTTP Server (httpd), verified port 80 was listening, and successfully restored connectivity between the servers.

