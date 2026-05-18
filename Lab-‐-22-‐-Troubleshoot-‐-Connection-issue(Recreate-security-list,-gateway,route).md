# Troubleshoot - Connection issue(Recreate security list, gateway,route)

In OCI, connection problems usually happen because of incorrect networking configuration.

**The most common causes are:**

•	Wrong Security List 

•	Missing or incorrect Gateway 

•	Wrong Route Table / Route Rule 

•	Incorrect subnet configuration 

•	Instance firewall blocking traffic 

**This troubleshooting process helps restore connectivity by recreating:**

1.	Security List 

2.	Gateway 

3.	Route Table / Route Rules 


**What is a Connection Issue in OCI?**

A connection issue means:

•	Instance cannot access internet 

•	SSH connection fails 

•	Ping not working 

•	Website hosted on VM not opening 

•	Private subnet cannot communicate 

•	Outbound internet traffic blocked 

**Example:**

•	You created a VM instance but cannot SSH using PuTTY/OpenSSH. 

•	Web server on port 80/443 is inaccessible.

**Symptoms of Network Connection Problems**



Problem | Possible Cause
-- | --
SSH timeout | Port 22 blocked
Website not opening | Port 80/443 blocked
No internet in VM | Missing IGW or route
Private VM cannot update   packages | NAT Gateway missing
Ping fails | ICMP blocked


**Scenario: Troubleshooting SSH Connection Issue in OCI**

A Linux compute instance was created in Oracle Cloud Infrastructure, but the server was not accessible through PuTTY using SSH.

While attempting to connect to the instance, the connection request failed due to network configuration issues within the Virtual Cloud Network (VCN). The troubleshooting activity was performed to identify and resolve the connectivity problem.


<img width="975" height="162" alt="image" src="https://github.com/user-attachments/assets/bb5997e3-b14a-45dc-bdfb-2c237156722e" />


<img width="975" height="556" alt="image" src="https://github.com/user-attachments/assets/cdd974a2-f056-4e57-b3cb-15787070eacf" />

**Troubleshooting Approach**

**Follow this order:**

1.	Check VCN 

2.	Verify Subnet 

3.	Check Security List 

4.	Verify Route Table 

5.	Verify Gateway 

6.	Test Connectivity 

7.	Recreate faulty component if needed

