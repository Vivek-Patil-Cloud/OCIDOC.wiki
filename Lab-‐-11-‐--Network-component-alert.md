# Event (Events Service)

An Event is generated instantly when a specific action or change occurs in OCI resources.

It is stateless (trigger happens once per action)

## Event Use Cases (Activity Monitoring)

Instance start/stop

Resource creation/deletion

IAM changes (user/policy)

Security alerts

Focus: Actions & Changes

## Step-By-Step Guide

###  Step 1: 

1.	Log in to the OCI Console.

2.	Open the Navigation ( ☰ ) Menu > Observability & Management.

3.	Under Events Service, select Rules.
 
<img width="974" height="404" alt="image" src="https://github.com/user-attachments/assets/060bd372-6710-4f61-b4ab-c2fb719ebdd3" />




### Step 2: Set the Event Conditions

1.	Click Create Rule.
 
<img width="973" height="444" alt="image" src="https://github.com/user-attachments/assets/85dbd4fc-3887-497c-90ff-498b3c77a4e1" />



* Display Name: Network_Config_Change_Alert.

* Description: Alerts when security rules or routing changes. 

<img width="974" height="258" alt="image" src="https://github.com/user-attachments/assets/93572b5a-9f8f-4fb3-9569-e35a131b81d9" />



2.	In the Rule Conditions section:

o	Condition: Event Type.

o	Service Name: Networking.

o	Event Type: Select the following from the list:

	Security List - Update Begin

	Route Table - Update Begin

	Network Security Group - Update Begin

<img width="975" height="246" alt="image" src="https://github.com/user-attachments/assets/183cfbf6-4c7d-442c-a455-f4a13d9aba1e" />
 
### Step 3: Define the Action (Notification)

This tells OCI what to do when the rule is triggered.

1.	Under Actions:

o	Action Type: Notifications.

o	Compartment: Select the compartment where your Topic exists.

o	Topic: Select the topic you created earlier.

2.	Click Create Rule.

<img width="973" height="289" alt="image" src="https://github.com/user-attachments/assets/9ca3d9d7-54ae-466e-95e0-4070dba82974" />

<img width="959" height="373" alt="image" src="https://github.com/user-attachments/assets/74e08bff-45c9-474b-8ba4-add13e9627ab" />



 

