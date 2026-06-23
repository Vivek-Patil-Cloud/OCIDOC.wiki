# Subnet Migration in OCI

Subnet Migration in OCI means moving a Compute Instance (VM) from one subnet to another subnet within the same VCN.

Since OCI does not allow changing the subnet of an existing primary VNIC directly, subnet migration is typically performed by:

•	Attaching a new VNIC in the target subnet (Recommended Method)

•	Recreating the instance in a new subnet (Downtime Method)

## Why is Subnet Migration Required?

**1. Network Segmentation**

Move workloads from a Public Subnet to a Private Subnet for enhanced security.

**2. IP Address Reorganization**

When the current subnet is running out of IP addresses or a new IP addressing scheme is introduced.

**3. Security Compliance**

Applications may need to be moved to a subnet with stricter Security Lists or NSG rules.

**4. Environment Separation**

Separate Production, UAT, and Development workloads into dedicated subnets.

**5. Application Migration**

Move applications to a new network architecture without changing the VCN.

## When is Subnet Migration Required?

•	Public Subnet to Private Subnet Migration

•	CIDR Redesign Projects

•	Security Remediation Activities

•	Data Center to Cloud Migration


•	Application Modernization

•	Network Restructuring

## Prerequisites

**OCI Access**
•	OCI Console access

•	Required IAM permissions for Compute and Networking resources

**Instance Requirements**

•	Running Compute Instance

•	SSH/RDP access to the server

•	Boot Volume Backup or Instance Backup available

**Network Requirements**

•	Source and Destination Subnets already created

•	Both subnets should belong to the same VCN (for VNIC migration method)

•	Destination subnet should have available IP addresses

•	Route Tables configured

•	Security Lists configured

•	NSGs configured (if applicable)

**Application Requirements**

•	Application owner approval (for production workloads)

•	Maintenance window planned (if downtime is expected)

•	Application dependencies documented

**Validation Tools**

•	Ping utility

•	Telnet 

•	Curl command

•	OCI Console access for verification

## Pre-Checks

**Instance Checks**

•	Instance state should be Running

•	Verify hostname

•	Verify current private IP address

•	Take Boot Volume Backup or Instance Backup

**Network Checks**

•	Source and Destination Subnets are in the same VCN

•	Destination Subnet CIDR has available IP addresses

•	Verify Route Tables

•	Verify Security Lists

•	Verify NSGs (if used)

**Connectivity Checks**

•	Verify SSH/RDP access

•	Verify application ports

•	Verify existing network connectivity

**Dependency Checks**

•	Load Balancer backend configuration

•	DNS records

•	Monitoring and Alert rules

•	Application dependencies

## Methods to Perform Subnet Migration

### Method 1 – Using Secondary VNIC (Recommended) 

**Step 1**

Navigate to:

OCI Console → Compute → Instances → Select Instance

**Step 2**

Click:

Attached VNICs → Create VNIC

**Step 3**

Select:

•	Destination Subnet

•	Private IP Assignment

•	NSG (if required)

Click Create VNIC.

**Step 4**

Login to the server and verify the new network interface:

```
ip addr
```

or

```
ifconfig
```

**Step 5**

Update the application or network configuration to use the new IP address.

**Step 6**

Validate connectivity:

```
ping <target-ip>
```

```
telnet <target-ip> <port>
```

```
curl http://<target-ip>
```


**Step 7**

After successful validation:

•	Detach/Delete the old VNIC

•	Traffic will now flow through the new subnet

### Method 2 – Recreate Instance (Downtime Involved)

**Step 1**

Stop the instance.

**Step 2**

Detach the Boot Volume.

**Step 3**

Launch a new instance.

**Step 4**

Select:

•	Existing Boot Volume

•	New Subnet

**Step 5**

Start the instance.

**Step 6**

Validate:

•	Network connectivity

•	Application functionality

•	User access

## Post-Checks

**Network Validation**

Verify the new IP address:

```
ip addr
```

**Routing Validation**

Verify routing and gateway:

```
ip route
```

**Connectivity Validation**

```
ping <destination-ip>
```

```
telnet <destination-ip> <port>
```

```
curl http://<application>
```

**OCI Validation**

**Verify:**

•	Route Table Association

•	Security List Rules

•	NSG Rules

•	VNIC Attachment

•	Public IP Assignment (if required)

**Application Validation**

**Verify:**

•	Application service is running

•	User access is working

•	Load Balancer health checks are passing

•	Monitoring alerts are normal





