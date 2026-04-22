# Topic: 

A logical communication channel or "hub" used to group and collect messages. It acts as the central point where publishers (like Alarms or Events) send messages and where subscribers listen for updates.

# Notification: 

The actual message or alert broadcast through the service. It is a managed "Publish/Subscribe" (Pub/Sub) system that delivers these messages to distributed endpoints (such as Email, Slack, or SMS) to inform users or trigger automated workflows.

## When to Use It

### Monitoring Alerts: 

Get notified when CPU usage is high or a database is down.

### Infrastructure Changes: 

Get an alert when someone deletes a resource or changes a security rule.

### Automation: 

Automatically scale resources or trigger backups by linking a notification to an OCI Function.

## Step-By-Step Guide 

###  Step 1: Navigate to Notifications

1.	Log in to your OCI Console.

2.	Open the Navigation Menu (the "hamburger" icon in the top left).
 
<img width="974" height="445" alt="image" src="https://github.com/user-attachments/assets/42a866a7-f635-420e-939c-2d82a077b17a" />

3.	Go to Developer Services. Under the Application Integration section, select Notifications. 

<img width="973" height="431" alt="image" src="https://github.com/user-attachments/assets/f8a5f6c9-5287-49ad-a77b-1f7e35787eae" />

### Step 2: Choose the Correct Compartment

1. On the left side of the screen, ensure you have selected the correct Compartment where you want the Topic to reside. 

<img width="975" height="235" alt="image" src="https://github.com/user-attachments/assets/cf3265d6-cff2-4c7f-8c1b-3bcca205b604" />

     Note: It is a best practice to organize resources into specific child compartments rather than the root compartment.

### Step 3: Create the Topic

1.	Click the Create Topic button. 

<img width="973" height="426" alt="image" src="https://github.com/user-attachments/assets/e8f583a9-1545-424b-a41a-d6b245961627" />

2.	In the dialog box, enter the following:

o	Name: Give it a clear, descriptive name (e.g., Network_Alarms_Topic).

o	Description (Optional): Briefly explain what this topic is for.

3.	Click Create. Your topic will now appear in the list with an "Active" status. 

<img width="973" height="424" alt="image" src="https://github.com/user-attachments/assets/f45e76da-2987-47fa-9512-fec5a4415267" />

### Step 4: Add a Subscription (The Endpoint)

A Topic is just a "container" until you add a subscription to tell OCI where to send the data.

1.	Click on the Name of the topic you just created. 

<img width="973" height="399" alt="image" src="https://github.com/user-attachments/assets/004a158c-8beb-4139-8744-3732e8c4e2c8" />

2.	Click Create Subscription. 

<img width="975" height="411" alt="image" src="https://github.com/user-attachments/assets/282b9408-f0fd-4187-8387-6b85fee9cbb6" />

3.	Select a Protocol (e.g., Email).

4.	Enter the Value (e.g., your email address).

5.	Click Create. 

<img width="973" height="419" alt="image" src="https://github.com/user-attachments/assets/420d07dc-f6e9-4678-91a8-b32afa47e348" />


### Step 5: Confirm the Subscription (Crucial)

1.	If you chose Email or SMS, the status will initially be Pending. 

<img width="973" height="422" alt="image" src="https://github.com/user-attachments/assets/b0dd0bea-555c-4f03-94b3-a8a6c20b8e4c" />


2.	Check your inbox for a "Notification Subscription Confirmation" email from Oracle.

3.	Click the Confirm Subscription link in that email.

4.	Refresh your OCI Console; the status should now change to Deleted (if rejected) or Active. 

<img width="975" height="423" alt="image" src="https://github.com/user-attachments/assets/3d747bb2-2696-4f6f-b95f-7e41835619a9" />

