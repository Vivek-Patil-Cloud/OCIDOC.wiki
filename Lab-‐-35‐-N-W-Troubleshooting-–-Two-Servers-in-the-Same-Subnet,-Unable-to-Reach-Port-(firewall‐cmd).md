# N/W Troubleshooting – Two Servers in the Same Subnet, Unable to Reach Port (firewall-cmd)

**Scenario**

•	Server A and Server B are in the same subnet. 

•	Ping is working between servers. 

•	OCI Security List / NSG rules are already configured correctly. 

•	Still unable to access a specific port (for example 80, 8080, 22, 443, etc.). 

•	Issue may be due to Linux Firewall (firewalld) on the target server. 



# Troubleshooting Steps

## 1. Verify Basic Connectivity

From Server 

```
ping <Server_Private_IP>
```
```
ping 10.0.0.2
```

If ping works, network connectivity is fine. Our ping works fine.

<img width="975" height="492" alt="image" src="https://github.com/user-attachments/assets/e54f49d5-e406-4a1c-9398-0284f09eb351" />

 

## 2. Check Port Connectivity

**From Source Server:**

```
telnet <Server_Private_IP> <Port_Number>
```

**Example:**

```
telnet 10.0.0.2 80
```
 
<img width="975" height="203" alt="image" src="https://github.com/user-attachments/assets/ea5e80d2-16ab-47d7-906e-b6cc1bdf4801" />


Our connection fails, so we have to continue troubleshooting.


## 3. Check firewalld Status

```
systemctl status firewalld
```

**Output:**

running

If firewalld is running, check firewall rules. Our firewall is active(running).


<img width="975" height="432" alt="image" src="https://github.com/user-attachments/assets/23188c7a-4658-4bcf-91ee-50bea27610e1" />


## 4. Check Allowed Ports

```
firewall-cmd --list-ports
```

**Example Output:**

80/tcp

If our port is not listed, firewall is blocking it or port is not added in firewall

<img width="975" height="154" alt="image" src="https://github.com/user-attachments/assets/ab287606-8310-4e38-943a-840ed3a35fa3" />



## 5. Add Required Port

**Example for port 80:**

```
firewall-cmd --permanent --zone=public --add-port=80/tcp
```

<img width="975" height="176" alt="image" src="https://github.com/user-attachments/assets/4e75594b-030d-4ec6-a1b9-b2aad7b37cd4" />

 
**Reload firewall:**

```
firewall-cmd –reload
```

<img width="863" height="154" alt="image" src="https://github.com/user-attachments/assets/9f5b21c5-0c10-4446-99a9-8302c8065ffd" />


**Verify:**

```
firewall-cmd --list-ports
```

**Expected:**

80/tcp

 
<img width="953" height="163" alt="image" src="https://github.com/user-attachments/assets/48ef42b6-a07f-4728-89de-26df9099af11" />



## 6. Test Again

**From Source Server:**

```
telnet <Server_IP> <Port_Number>
```
```
telnet 10.0.0.2 80
```

**Expected:**


Connected to <Server_IP>

<img width="903" height="191" alt="image" src="https://github.com/user-attachments/assets/b34c085c-a0a4-40c5-bc56-26137d86825a" />


**Short Answer**

Both servers were in the same subnet and ping was working. I verified the service was listening on the required port using telnet <server ip> <port no>. OCI Security List and NSG rules were already configured. Then I checked the Linux firewall using firewall-cmd --list-ports and found the port was not allowed. I added the required port using firewall-cmd --permanent –zone=public --add-port=<port>/tcp, reloaded the firewall, and verified connectivity successfully using telnet.


