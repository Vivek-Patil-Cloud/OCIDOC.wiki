# Alarm (Monitoring Service)

An Alarm continuously evaluates metrics (CPU, memory, network, etc.) over a time window and triggers when a defined threshold is breached.

## Types of Use Cases

### Alarm Use Cases (Performance Monitoring)

CPU utilization high

Memory usage spike

Disk usage high

Network traffic abnormal

Focus: Health & Performance

# Method 1: Create Alarm from Metrics (Quick Method)

## Step-by-Step

### Step 1:
•	Go to: 

   o	Compute → Instances 

•	Click your instance 

•	Open Monitoring tab 

•	Scroll to Metrics section 

•	Find CPU Utilization graph 

•	Click 3 dots (⋮) on the graph 

•	Select:

 Create an alarm on this query 
 
<img width="974" height="534" alt="image" src="https://github.com/user-attachments/assets/e78bceab-4bf4-4a00-9775-dd2bfcd50ea6" />

### Step 2: Create Alarm

Define Alarm:

•	Alarm Name

•	Alarm Summary

<img width="974" height="330" alt="image" src="https://github.com/user-attachments/assets/58a9fecd-5b8f-4b81-9959-64790f1a73f9" />

 
OCI will automatically fill:

•	Namespace 

•	Metric name 

•	Resource 

<img width="974" height="417" alt="image" src="https://github.com/user-attachments/assets/a6fce0e3-a7c1-43df-b642-e5dd31c6d3ce" />


Saves time and avoids mistakes
 
### Step 3: Set Condition

•	Condition: 

    o	CPU Utilization > 80% 

•	Trigger delay: 

    o	15 minutes 

•	Warning or Critical 

 
<img width="974" height="266" alt="image" src="https://github.com/user-attachments/assets/24ab05b3-1769-451d-9e71-f846ff64eeaf" />


### Step 4: Attach Notification

•	Destination service  Notification

•	Select Compartment

•	Select existing Topic OR Create new topic 


•	Save Alarm 
 
<img width="974" height="802" alt="image" src="https://github.com/user-attachments/assets/20d19f55-72cd-48ee-951b-4407a1ac58ae" />

<img width="975" height="1125" alt="image" src="https://github.com/user-attachments/assets/2947c3ee-7bdc-4c41-8dd7-81dd138abba9" />

 

## Advantages

Very fast (few clicks)

No need to remember metric details

Best for beginners

# Method 2: Create Alarm from Alarm Definitions (Manual Method)

This method gives full control

## Steps-

### Step 1:

•	Go to: 

o	☰ Menu →

Observability & Management → Alarm Definitions 

<img width="973" height="449" alt="image" src="https://github.com/user-attachments/assets/9152bc15-5314-42fd-a2e0-5d63f840edf0" />
 


### Step 2:

•	Click Create Alarm  

<img width="973" height="316" alt="image" src="https://github.com/user-attachments/assets/66e9f404-7eff-4b5e-a378-3b810e45f965" />

### Step 3: Basic Info

•	Name: 

•	Description:  

<img width="974" height="297" alt="image" src="https://github.com/user-attachments/assets/37f568bc-a66e-4689-afe5-6e5fa132f117" />

### Step 4: Configure Metric Description and Dimension

1. Metric Description :

•	Compartment: Select your compartment 

•	Namespace: oci_computeagent

•	Metric Name: CpuUtilization 

•	Interval: 1 minute 

•	Statistic: Mean 

<img width="1920" height="485" alt="image" src="https://github.com/user-attachments/assets/b1be336a-1dba-4fda-92f6-6e29411fa0f9" />


2. Metric Dimension:

•	Dimension Name

•	Dimension Value

<img width="1920" height="329" alt="image" src="https://github.com/user-attachments/assets/3006eacc-dbcd-423c-af00-86c068e3c70b" />

### Step 5: Set Trigger Condition

•	CpuUtilization > 80 

•	For 15 minutes 

 
<img width="974" height="266" alt="image" src="https://github.com/user-attachments/assets/9a2cb81c-9e5b-4bd1-94be-bdeb1e697c90" />


### Step 6: Notification

•	Destination service  Notification

•	Select Compartment

•	Select existing Topic OR Create new topic 


Save Alarm 
 

<img width="974" height="802" alt="image" src="https://github.com/user-attachments/assets/5487f051-fb61-403f-ac65-9c020dcfc74b" />
