# IAM Policy:

An IAM Policy is a set of instructions that grants specific Groups permission to work with specific resources within specific Compartments. It is the "bridge" that connects the Who (Group) to the What (Verb/Resource) and the Where (Compartment).

# Statement:

Policy Statement is the actual line of code or text that grants permission. Every policy you create consists of one or more statements.
OCI enforces a limit of 500 statements along any single compartment path.

Example: ``**Allow group [group name] to [verb] [resource-type] in compartment [compartment name] where [condition] (Where is optional)**``

### Allow group [group name]:
Specifies the team of users who are receiving the permissions.

### Verb:
A Verb is a keyword used in a Policy to define the level of power a group has. There are four main verbs:
•	Inspect: Can see that a resource exists.
•	Read: Can see the resource and its details.
•	Use: Can work with the resource (e.g., turn a server on).
•	Manage: Full control (e.g., create or delete the resource)

### [resource-type]: 

Identifies the specific cloud service (like servers or databases) the group can access.

### in compartment [compartment name]: 

Sets the logical boundary or folder where the group's power is limited.

### where [condition]: 

Adds an extra security rule that must be true for the access to be granted.

