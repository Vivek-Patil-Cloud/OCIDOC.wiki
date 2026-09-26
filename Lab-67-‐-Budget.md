# OCI Budget 

## What is OCI Budget?

**OCI Budget is a cost-control feature used to set a planned spending limit for OCI resources and generate alerts when the spending reaches a 
defined threshold.**

**Simple Example**

If we set:

•	**Budget Amount:** SGD 100 

•	**Alert Threshold:** 80% 

When the actual spending reaches **SGD 80**, OCI can generate a budget alert.

________________________________________

## Purpose of OCI Budget

OCI Budget helps us to:

•	Monitor OCI spending 

•	Set a planned spending limit 

•	Receive alerts when spending increases 

•	Control unexpected cloud costs 

•	Monitor spending for a specific compartment or tagged resources 

________________________________________

## OCI Budget  Key Concepts:- 

### 1. Budget Scope

**Budget Scope defines what spending the budget will monitor.**

OCI provides two scope options:

**Compartment**

A budget can be created for a **specific compartment** to monitor the spending associated with that compartment.

**Example:**

```
Tenancy
   |
   └── amazon_compute_and_storage_compartment
             |
           Budget
```

**Tags**

A budget can also use **tags** to identify and monitor spending for resources with specific tags.
________________________________________

### 2. Budget Schedule

**Budget Schedule defines the time period for which the budget is evaluated.**

OCI provides:

**Monthly**

The budget is evaluated on a **monthly basis**.

**Custom (Non-recurring)**

Used when the budget is required for a **specific period without recurring monthly cycles**.

________________________________________

### 3. Budget Amount

**Budget Amount is the planned spending limit for the selected budget period.**

**Example:**

```
Budget Amount = SGD 100

Schedule      = Monthly
```

This means the planned monthly budget is **SGD 100**.

**Note:** Budget is used for monitoring and alerting; it does not automatically stop OCI resources when the budget is reached.

________________________________________

### 4. Day of the Month to Begin Budget Processing

This defines the **day on which the budget processing period starts**.

**Example:**

```Day = 1```

The budget processing period starts from the **1st day of the month**.

________________________________________

### 5. Budget Alert Rule

**Budget Alert Rule defines the condition under which OCI generates a budget alert.**

Multiple alert rules can be configured for the same budget.

**Example:**

```
Budget = SGD 100

80%  → Alert
100% → Alert
```
________________________________________


### 6. Threshold Metric

**Threshold Metric defines which spending value is used to trigger the alert.**

**Actual Spend**

Measures the **actual spending** during the budget period.

**Example:**

```
Budget       = SGD 100
Threshold    = 80%
Actual Spend = SGD 80
                  ↓
                Alert
```

**Forecast Spend**

Uses the **forecasted spending** to determine whether the configured threshold is expected to be reached.

________________________________________

### 7. Threshold Type

**Threshold Type defines how the alert threshold is specified.**

**Percentage of Budget**

The threshold is defined as a **percentage of the total budget**.

**Example:**

```
Budget    = SGD 100
Threshold = 80%

Alert at  = SGD 80
```

**Absolute Amount**

The threshold is defined as a **fixed monetary amount**.

**Example:**

```
Budget    = SGD 100
Threshold = SGD 75

Alert at  = SGD 75
```


# Step-by-step guide

## Step 1: Open Budgets

1.	Sign in to the **OCI Console**. 

2.	Go to **Navigation Menu → Billing & Cost Management → Budgets**. 

3.	Click **Create Budget**. 


<img width="804" height="251" alt="image" src="https://github.com/user-attachments/assets/bff2b292-ebb9-4066-b440-473ca084bb80" />

________________________________________

## Step 2: Configure Budget Details

Enter the basic budget information:

•	**Name:** Enter a meaningful name for the budget. Use a name that clearly identifies the purpose of the budget.

o	**Example:** Dev-Monthly-Budget 

•	**Description:** Provide a short description.

o	**Example:** Monthly budget for development resources 

•	**Budget Scope:** Choose the required compartment. Select the Root Compartment (Tenancy) when you want the budget to track spending across 
the entire tenancy. 

•	**Tags:** Optional; use them if tag-based monitoring is required. 

________________________________________

## Step 3: Configure Budget Schedule and Amount

Configure the budget period and spending limit:

•	**Schedule:** Select **Monthly**. 

•	**Budget Amount:** Enter 10 SGD. 

•	**Day of the Month to Begin Budget Processing:** Select 1. 

This creates a **monthly budget of SGD 10** starting from the first day of the month.

________________________________________

## Step 4: Configure Budget Alert Rule

Create the alert rule and configure:

•	**Threshold Metric:** Actual Spend 

•	**Threshold Type:** Percentage of Budget 

•	**Threshold:** 80% 

For a **SGD 10** budget, the alert threshold will be **SGD 8**.

You can add additional alert rules if required.

________________________________________

## Step 5: Configure Notification

Configure the alert notification:

•	**Email Recipient:** Enter your email address. 

•	**Email Message:** Add a meaningful message. 

**Example:**

Development budget has reached 80% of the configured monthly budget. Please review the current OCI spending.

## Step 6: Verify the Budget

After creation, open the budget and verify:

•	**Budget name** 

•	**Scope** 

•	**Budget amount** 

•	**Schedule** 

•	**Alert rule** 

•	**Threshold** 

•	**Notification configuration** 

•	**Current spending**


<img width="1917" height="2525" alt="image" src="https://github.com/user-attachments/assets/a165da65-14c4-40e9-a2f2-1f6d3853405f" />


<img width="1836" height="703" alt="image" src="https://github.com/user-attachments/assets/53504377-7ea8-45ed-90b1-45aa354002dd" />



