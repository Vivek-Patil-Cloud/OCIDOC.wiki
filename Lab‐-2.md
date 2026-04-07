# User:

A User is an individual or a machine (service account) that needs to interact with OCI resources..

## Step-by-step guide to create user
1. Sign in to the OCI Console as an Administrator.
2. Open the Navigation Menu / burger menu (top-left).
3. Go to Identity & Security > Identity > Domains.
4. Select the domain you want to work in (usually the Default domain).
5. Click Users on the left sidebar, then click Create user.
a. Fill in the details:
First Name / Last Name
Username (usually an email address)
Email (for the password reset/welcome link)
7. Click Create.

# Group:

A Group is a collection of Users who all need the same level of access. We cannot give permissions to a user directly. We need a group.

## Step-by-step guide to create group
1. In the same Domain screen, click Groups on the left sidebar.
2. Click Create group.
3. Give it a name and a clear description.
4. Click Create.

## Link User to Group
1.	Go back to your new User's profile page.
2.	Scroll down to Groups under the "Resources" section.
3.	Click Add user to groups.
4.	Select the group you just created and click Add.

## Create the Policy (Permissions)
1.	Go to Identity & Security > Identity > Policies.
2.	Click Create Policy.
3.	Name: Give it a name like NetworkAccessPolicy.
4.	Compartment: Choose the compartment where the resources live (or the Root compartment for tenancy-wide access).
5.	Policy Builder: Switch the "Show manual editor" toggle to on and enter a statement like:
Allow group 'Your_Group_Name' to manage all-resources in compartment 'Your_Compartment_Name'
6.	Click Create.

## Credentials & Login
1.	Welcome Email: The user will receive an email to set their password.
2.	Manual Password (Optional): If you didn't use an email, go to the User's profile > Security > Edit Password to set a temporary one manually.
3.	API Keys: If the user is a developer using the CLI or SDK, they will need to go to their user profile and click API Keys > Add API Key to upload their public key.
