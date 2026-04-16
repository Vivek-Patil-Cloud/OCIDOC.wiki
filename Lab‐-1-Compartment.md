# Compartment:

A Compartment is a logical container used to organize and isolate your cloud resources. It as a folder in a filing system; it doesn’t represent physical infrastructure, but rather a way to group resources for security and management.

## Step-by-Step Guide (OCI Console)

### 1. Navigate to Identity & Security:

Log in to your OCI account. Open the Navigation Menu or burger menu (top-left corner ☰). Go to Identity & Security, then under Identity, click on Compartments.
<img width="1894" height="508" alt="image" src="https://github.com/user-attachments/assets/33d0adc7-da92-438d-affc-938b4f1397ed" />

### 2. Initiate Creation:

You will see a list of existing compartments, starting with the Root compartment. Click on the Create Compartment button.
<img width="1909" height="376" alt="image" src="https://github.com/user-attachments/assets/523f3208-3357-4f6e-aea0-dcc20e869922" />

### 3. Fill in the Details:

In the form, enter the following:

• Name: Give a unique name (don’t use spaces, use _ or - instead)

• Description: Write a short note about what this compartment is for

• Parent Compartment: Choose where to create it 

• Tags (Optional): Add tags if you want to track cost or manage resources easily


Click Create Compartment. The compartment will be created and shown in the list. It may take a few seconds to fully update everywhere.

<img width="1918" height="709" alt="image" src="https://github.com/user-attachments/assets/0e35714c-a004-4d6b-8374-0eeef79eaa8a" />


# Child Compartments:

Child Compartments are compartments created inside another compartment instead of directly under the Root.

If we will not create child compartment then the services which we create will automatically create under root compartment. And anyone can access it.

## Structure

You can create compartments inside other compartments up to six levels. This helps you organize resources based on your company structure (like department → project → environment).

### Example:

Root (Tenancy) OR New Compartment 

       IT (Child of Root OR New Compartment)

            Web_App (Child of IT)

                 Production (Grandchild of IT)

                 Testing (Grandchild of IT)

## Step-by-Step Guide (OCI Console)

### Step 1: 

• Log in to OCI.

• Click the Menu/ Burger menu  (top-left ☰).

• Click Identity & Security.

• Click Compartments


### Step 2: 

Click the blue Create Compartment button.
<img width="1810" height="345" alt="image" src="https://github.com/user-attachments/assets/c293f489-f57a-4cc0-89ce-81624bae4f19" />


### Step 3: 

• Name: Enter a name (e.g., Child_Folder)

• Description: Write what it is used for (e.g., For my web project)

• Parent Compartment: This is the most important step. Choose where to create it:

      • If you select Root, it will be a main compartment 

      • If you select any existing compartment, it will become a Child Compartment 
<img width="1918" height="741" alt="image" src="https://github.com/user-attachments/assets/13543337-ef99-45d4-b136-0b53d36c2915" />

### Step 4:

Click Create Compartment.

