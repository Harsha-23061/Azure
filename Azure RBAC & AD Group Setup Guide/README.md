🧭 Azure RBAC & AD Group Setup Guide (with Example Values)

This guide explains how to set up Azure AD groups, users, and role-based access control (RBAC) in your tenant:
👉 harshavardhandevops63gmail.onmicrosoft.com
for subscription:
👉 3c7894b8-ecba-4335-88a2-7472edc5b1d6.

It is written so any new joiner can follow it step-by-step, using either Azure Portal or Azure CLI.

⚙️ Prerequisites
1️⃣ Install Azure CLI

Follow Microsoft’s official installation guide
.

2️⃣ Login to Azure
az login

3️⃣ Check Active Subscription
az account show --query id -o tsv


✅ Example output:

3c7894b8-ecba-4335-88a2-7472edc5b1d6

4️⃣ Permissions Required

Ensure your account has Global Administrator or Privileged Role Administrator access in Azure AD.

🏗️ Step 1 – Create a Resource Group

All permissions will be tested within this resource group.

💻 CLI Command
az group create --name TestRG --location eastus

🖱️ Portal Steps

Go to Azure Portal → Resource groups → + Create

Enter:

Resource Group Name: TestRG

Region: East US

Click Review + Create → Create

✅ You now have a sandbox for RBAC testing.

👥 Step 2 – Create Azure AD Groups

Create one group per permission tier.

Group	Purpose
AdminGroup	Full root-like access
OwnerGroup	Create, read, update, delete
ReadWriteGroup	Read & write, but not delete
ReadOnlyGroup	Read-only access
💻 CLI Commands
az ad group create --display-name "AdminGroup" --mail-nickname "AdminGroup"
az ad group create --display-name "OwnerGroup" --mail-nickname "OwnerGroup"
az ad group create --display-name "ReadWriteGroup" --mail-nickname "ReadWriteGroup"
az ad group create --display-name "ReadOnlyGroup" --mail-nickname "ReadOnlyGroup"

🖱️ Portal Steps

Go to Azure Portal → Microsoft Entra ID → Groups → + New Group

Group Type: Security

Name (e.g., AdminGroup)

Membership type: Assigned

Repeat for all 4 groups.

👤 Step 3 – Create Users

Each user represents a unique access level.

⚠️ Replace the domain with your tenant (e.g., @harshavardhandevops63gmail.onmicrosoft.com).

💻 CLI Commands
# 1️⃣ Admin User
az ad user create \
  --display-name "Admin User" \
  --user-principal-name adminuser@harshavardhandevops63gmail.onmicrosoft.com \
  --password "Admin@123!"

# 2️⃣ Owner User
az ad user create \
  --display-name "Owner User" \
  --user-principal-name owneruser@harshavardhandevops63gmail.onmicrosoft.com \
  --password "Owner@123!"

# 3️⃣ ReadWrite User
az ad user create \
  --display-name "RW User" \
  --user-principal-name rwuser@harshavardhandevops63gmail.onmicrosoft.com \
  --password "Secure@5678!"

# 4️⃣ ReadOnly User
az ad user create \
  --display-name "Read User" \
  --user-principal-name readuser@harshavardhandevops63gmail.onmicrosoft.com \
  --password "Read@123!"

🖱️ Portal Steps

Go to Microsoft Entra ID → Users → + New User

Fill in Display Name, UPN, and Password.

Repeat for all four users.

✅ You’ve now created 4 test users.

🧩 Step 4 – Add Users to Groups

Assign each user to their respective group.

💻 CLI Commands
# Admin user → AdminGroup
az ad group member add \
  --group "AdminGroup" \
  --member-id $(az ad user show --id adminuser@harshavardhandevops63gmail.onmicrosoft.com --query id -o tsv)

# Owner user → OwnerGroup
az ad group member add \
  --group "OwnerGroup" \
  --member-id $(az ad user show --id owneruser@harshavardhandevops63gmail.onmicrosoft.com --query id -o tsv)

# ReadWrite user → ReadWriteGroup
az ad group member add \
  --group "ReadWriteGroup" \
  --member-id $(az ad user show --id rwuser@harshavardhandevops63gmail.onmicrosoft.com --query id -o tsv)

# ReadOnly user → ReadOnlyGroup
az ad group member add \
  --group "ReadOnlyGroup" \
  --member-id $(az ad user show --id readuser@harshavardhandevops63gmail.onmicrosoft.com --query id -o tsv)

🖱️ Portal Steps

Go to Microsoft Entra ID → Groups

Select each group → Members → + Add members

Select the corresponding user → Add

🔍 Step 5 – Verify Group Memberships
az ad group member list --group "AdminGroup" --query "[].displayName" -o table
az ad group member list --group "OwnerGroup" --query "[].displayName" -o table
az ad group member list --group "ReadWriteGroup" --query "[].displayName" -o table
az ad group member list --group "ReadOnlyGroup" --query "[].displayName" -o table


✅ Expected Output:

Admin User
Owner User
RW User
Read User

🧱 Step 6 – Create a Custom ReadWrite Role

We’ll define a custom role that allows read and write but denies delete.

💻 CLI Commands

Create a new JSON file:

cat <<EOF > readwrite.json
{
  "Name": "ReadWriteRole",
  "IsCustom": true,
  "Description": "Can read and write but not delete",
  "Actions": [
    "Microsoft.Resources/subscriptions/resourceGroups/read",
    "Microsoft.Resources/deployments/*",
    "Microsoft.Compute/*/read",
    "Microsoft.Compute/*/write",
    "Microsoft.Network/*/read",
    "Microsoft.Network/*/write",
    "Microsoft.Storage/*/read",
    "Microsoft.Storage/*/write"
  ],
  "NotActions": [
    "Microsoft.Compute/*/delete",
    "Microsoft.Network/*/delete",
    "Microsoft.Storage/*/delete"
  ],
  "AssignableScopes": [
    "/subscriptions/3c7894b8-ecba-4335-88a2-7472edc5b1d6/resourceGroups/TestRG"
  ]
}
EOF


Then create the role:

az role definition create --role-definition readwrite.json


✅ A new role named ReadWriteRole is now available in your subscription.

🧩 Step 7 – Get Group IDs
az ad group show --group AdminGroup --query id -o tsv
az ad group show --group OwnerGroup --query id -o tsv
az ad group show --group ReadWriteGroup --query id -o tsv
az ad group show --group ReadOnlyGroup --query id -o tsv


✅ Example Output:

Group	Object ID
AdminGroup	4186ac78-6762-4c5d-bbf2-3b9f5fdb847b
OwnerGroup	c3151251-9ced-4750-b4b1-c126ac0b77e3
ReadWriteGroup	cdb797e9-45b7-4ccb-870f-cd54801691e8
ReadOnlyGroup	abd53b8e-d162-46ef-b1a8-e1e1409bd3eb
🔐 Step 8 – Assign Roles to Groups
💻 CLI Commands
# AdminGroup — Full Owner rights
az role assignment create \
  --assignee 4186ac78-6762-4c5d-bbf2-3b9f5fdb847b \
  --role "Owner" \
  --scope /subscriptions/3c7894b8-ecba-4335-88a2-7472edc5b1d6/resourceGroups/TestRG

# OwnerGroup — Contributor
az role assignment create \
  --assignee c3151251-9ced-4750-b4b1-c126ac0b77e3 \
  --role "Contributor" \
  --scope /subscriptions/3c7894b8-ecba-4335-88a2-7472edc5b1d6/resourceGroups/TestRG

# ReadWriteGroup — Custom ReadWriteRole
az role assignment create \
  --assignee cdb797e9-45b7-4ccb-870f-cd54801691e8 \
  --role "ReadWriteRole" \
  --scope /subscriptions/3c7894b8-ecba-4335-88a2-7472edc5b1d6/resourceGroups/TestRG

# ReadOnlyGroup — Reader
az role assignment create \
  --assignee abd53b8e-d162-46ef-b1a8-e1e1409bd3eb \
  --role "Reader" \
  --scope /subscriptions/3c7894b8-ecba-4335-88a2-7472edc5b1d6/resourceGroups/TestRG


✅ Each group now has its role assignment.

✅ Step 9 – Verify Role Assignments
az role assignment list \
  --scope /subscriptions/3c7894b8-ecba-4335-88a2-7472edc5b1d6/resourceGroups/TestRG \
  --output table


✅ Example Output:

PrincipalName      RoleDefinitionName   Scope
--------------------------------------------------------
AdminGroup         Owner                TestRG
OwnerGroup         Contributor          TestRG
ReadWriteGroup     ReadWriteRole        TestRG
ReadOnlyGroup      Reader               TestRG

🧪 Step 10 – Test Permissions

Login as each user and test in Azure Portal or CLI:

User	Group	Role	Expected Access
adminuser@harshavardhandevops63gmail.onmicrosoft.com
	AdminGroup	Owner	Full Access
owneruser@harshavardhandevops63gmail.onmicrosoft.com
	OwnerGroup	Contributor	Create/Modify/Delete
rwuser@harshavardhandevops63gmail.onmicrosoft.com
	ReadWriteGroup	ReadWriteRole	Read + Write only
readuser@harshavardhandevops63gmail.onmicrosoft.com
	ReadOnlyGroup	Reader	View Only
🧹 Cleanup (Optional)

Remove all created resources:

az group delete --name TestRG --yes --no-wait
az role definition delete --name "ReadWriteRole"

🧾 Summary

✅ Created 4 Azure AD groups
✅ Created 4 test users
✅ Created and assigned a custom RBAC role
✅ Verified access levels for each user
✅ Follows least privilege principle

🛡️ Security Best Practices
Recommendation	Description
🔐 MFA	Enforce Multi-Factor Authentication for all admin users
🧩 Role-Based Access	Assign permissions to groups, not users
🧾 Audit Logs	Enable Azure AD Sign-in logs and Activity logs
🏗️ Custom Roles	Use Custom Roles only when built-in roles don’t fit
🔎 Periodic Review	Review role assignments quarterly
📚 References

Azure RBAC Overview

Custom Roles in Azure

Azure AD Groups
