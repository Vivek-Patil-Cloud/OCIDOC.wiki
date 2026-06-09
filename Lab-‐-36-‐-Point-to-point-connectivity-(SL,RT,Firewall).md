# Point to point connectivity (SL,RT,Firewall)

**Scenario**

A user reports that they were able to access an OCI instance successfully until yesterday. Today, all login attempts are failing and the server is not reachable. Since the user must submit a Monthly Health Check Report to the client within the next 30 minutes, immediate troubleshooting is required.

The objective is to determine whether the issue is related to OCI networking, firewall configuration, or the user's local environment.

## Step 1: Understand the Issue

Before starting technical checks, gather basic information about the incident.

**Verify**

* When was the last successful login? 

* Is the issue affecting only one user? 

* What exact error is being received? 

* Has any recent network change been performed? 

**Example errors:**

* Connection Timed Out

* Host Unreachable

* Connection Refused

## Step 2: Gather Connectivity Details

Collect the source and destination information.

**Required Information**

* User Public IP Address 

* OCI Instance IP Address 

* OCI Region 

* Access Method (Public IP / VPN / Bastion) 

**Validate**


* Is the user connecting through a Public IP? 

* Is the user using VPN connectivity? 

* Is a Bastion Host involved? 

## Step 3: Confirm Instance Availability

Open the OCI Console and verify the instance status.

**Check**

* Instance State = Running 

* VNIC Attached Properly 

* Public IP Assigned (if required) 

**Also Verify**

* No OCI regional outage is affecting the service. 

## Step 4: Perform Basic Connectivity Test

**Check whether the destination host can be reached.**

```
ping <instance-ip>
```

**Observation**

**If ping succeeds:**

Network path is reachable.

**If ping fails:**

ICMP may be blocked. Continue with port connectivity testing.

## Step 5: Verify Port Connectivity

Check whether the required service port is accessible.

**Examples**


Service | Port
-- | --
SSH | 22
HTTP | 80
HTTPS | 443


**Example:**

```
telnet <instance-ip> 22
```

**Expected Result**

Connected

**If Connection Fails**

Proceed to verify OCI security and routing configurations.

## Step 6: Review Security List Configuration

Navigate to the Security List associated with the subnet.

**Validate Ingress Rules**

**Example:**

Source		 : User IP / Allowed CIDR

Protocol	 : TCP

Port		 : 22


**Validate Egress Rules**

**Example:**

Destination 	: 0.0.0.0/0

Protocol 	: All Traffic


**Confirm**

* Required source is allowed. 

* Required destination port is open. 

* No restrictive rule exists. 

## Step 7: Review Network Security Groups (NSG)

If the instance is associated with an NSG, verify its rules.

**Check**

* Ingress Rule allows required port. 

* Egress Rule allows return traffic. 


* User source IP is permitted. 

**Confirm**

NSG configuration is not blocking connectivity.

## Step 8: Verify Route Table Configuration

Inspect the Route Table attached to the subnet.

**Public Connectivity Requirement**

0.0.0.0/0 → Internet Gateway

**Validate**

* Correct route exists. 

* Correct target gateway is selected. 

* Route Table is attached to the subnet. 

## Step 9: Validate Operating System Firewall

If OCI networking is configured correctly, verify the server firewall.

**Check Firewall Status**

```
systemctl status firewalld
```

**View Active Rules**

```
firewall-cmd --list-all
```

**View Open Ports**

```
firewall-cmd --list-ports
```

**Confirm**


Required application port is allowed through the firewall.

## Step 10: Verify Client-Side Connectivity

If all OCI and server-side checks are successful, investigate the user's local network.

**Possible Causes**

* Corporate Firewall Restrictions 

* Local Machine Firewall 

* VPN Connectivity Issues 

* ISP Restrictions 

* Security Software Blocking Outbound Traffic 


**Investigation Summary**

During troubleshooting, validate:

* Instance Running Status 

* Ping Connectivity 

* Port Connectivity 

* Security List Rules 

* NSG Rules 


* Route Table Configuration 

* Firewall Configuration 


* Client Network Restrictions 


**Troubleshooting Sequence**

```
Understand the Issue
        ↓
Collect Connectivity Details
        ↓
Verify Instance Status
        ↓
Test Ping Connectivity
        ↓
Test Port Connectivity
        ↓
Review Security Lists
        ↓
Review NSGs
        ↓
Verify Route Table
        ↓
Check Firewall Rules
        ↓
Validate Client Network
        ↓
Identify Root Cause
```


## Summary – OCI Instance Reachability Troubleshooting

If a user reports that they were able to access the OCI instance previously but today the server is unreachable, I first gather basic information 
such as the source IP, destination IP, connection method, and the exact error message.

Next, I verify that the OCI instance is in a Running state and confirm that the VNIC and IP assignment are correct.
After that, I perform connectivity testing by first using ping to check basic network reachability and then telnet or a port connectivity test to 
verify whether the required service port is accessible.

If connectivity fails, I review the OCI Security Lists and Network Security Groups to ensure that the necessary ingress and egress rules are 
configured correctly and that the required port is allowed.

I then validate the Route Table attached to the subnet and confirm that the correct route, such as 0.0.0.0/0 pointing to the Internet Gateway, is present for public connectivity.

If OCI networking is configured correctly, I check the operating system firewall to verify that the required port is not being blocked at the server level.

Finally, if all OCI and server-side configurations are correct, I investigate client-side factors such as local firewall restrictions, VPN issues, corporate network policies, or ISP-level blocking.

This step-by-step approach helps me quickly determine whether the issue is related to OCI networking, firewall configuration, or the user's local environment and identify the root cause efficiently.

