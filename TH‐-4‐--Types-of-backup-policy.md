# What is a Backup Policy?

A backup policy in OCI is a predefined rule set that automatically takes backups of Block Volumes at fixed intervals (daily, weekly, monthly) and 
retains them for a defined period.

Instead of manually creating backups every time, you assign a policy, and OCI handles everything automatically.

# Types of Backup Policies 

## Bronze Policy (Monthly Backup)

### Concept:

Bronze policy is designed for low-frequency backup needs where data does not change often. 

### Working Principle: 

•	Takes backup once per month 

•	Stores data for longer duration 

•	Uses incremental backup mechanism after first full backup 


### Purpose:

To reduce storage cost while still maintaining a recovery point. 

### Best suited for: 

•	Archive data 

•	Logs 

•	Old project data 


## Silver Policy (Weekly Backup)

### Concept:

Silver policy provides a balance between data safety and cost. 

### Working Principle: 

•	Takes backup once per week 

•	Maintains multiple restore points 

•	Combines full + incremental backups 


### Purpose:

To ensure moderate data protection without high cost. 

### Best suited for: 

•	Business applications 

•	Development environments 

•	Moderate critical workloads 


## Gold Policy (Daily Backup)

### Concept:

Gold policy is designed for high availability and maximum data protection. 

### Working Principle: 

•	Takes backup daily 

•	Provides frequent restore points 

•	Uses incremental backups after first full backup 

### Purpose:

To minimize data loss (low RPO - Recovery Point Objective) 

### Best suited for: 


•	Production systems 

•	Databases 

•	Critical applications 


## Core Concepts Behind All Policies

### 1. Full Backup

•	First backup is always full 

•	Copies entire data 
 

### 2. Incremental Backup

•	Only changed data is backed up 

•	Saves storage and cost 

### 3. Retention Period

•	Defines how long backups are stored 

•	Old backups are automatically deleted 


### 4. Automation

Once policy is assigned → no manual work needed 


## Key Differences


Policy | Data   Protection Level | Backup   Frequency | Risk of Data   Loss
-- | -- | -- | --
Bronze | Low | Monthly | High
Silver | Medium | Weekly | Medium
Gold | High | Daily | Low
