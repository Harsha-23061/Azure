🌐 Azure Multi-Environment Management Setup Guide

Root → Production → Development → Shared Services

This guide helps you set up a multi-environment Azure governance model, similar to AWS Organizations and SCPs.
You’ll create Management Groups, assign RBAC roles, and apply security guardrails (Azure Policies).

🧠 Prerequisites

Before you start, ensure you have:

✅ Azure CLI installed — Install guide

✅ You’re logged into your tenant:

az login


✅ You have Owner or Global Admin permissions on the root tenant
✅ You know your subscription IDs (list them with):

az account list -o table

🏗️ Step 1 — Create Management Group Hierarchy

What are Management Groups?
They are logical containers for subscriptions.
They let you apply policies, RBAC, and compliance at scale — similar to AWS Organizations.

🖱️ Manual Portal Steps

Open Azure Portal → Management Groups

Click + Add management group

Create:

RootMG — Root Management Group

ProdMG — Production

DevMG — Development

SharedMG — Shared Services

Ensure they appear in a tree view like this:

RootMG
├── ProdMG
├── DevMG
└── SharedMG

💻 CLI Equivalent
# List existing management groups
az account management-group list -o table

# Create Root Management Group
az account management-group create --name "RootMG" --display-name "Root Management Group"

# Create child management groups
az account management-group create --name "ProdMG" --display-name "Production" --parent "RootMG"
az account management-group create --name "DevMG" --display-name "Development" --parent "RootMG"
az account management-group create --name "SharedMG" --display-name "Shared Services" --parent "RootMG"

🔗 Step 2 — Attach Subscriptions

You need to assign each subscription to its environment.

🖱️ Manual Steps

Go to Azure Portal → Management Groups → ProdMG

Click + Add subscription

Select your Production subscription

Repeat for DevMG (Development subscription)

💻 CLI Equivalent

⚠️ Replace the subscription IDs with your actual ones:

7726ab88-e54e-4849-a6aa-824eff05a8ff → Production

f903a7b1-60a8-44bd-8ef3-d16235eaa116 → Development

az account management-group subscription add \
  --name ProdMG \
  --subscription 7726ab88-e54e-4849-a6aa-824eff05a8ff

az account management-group subscription add \
  --name DevMG \
  --subscription f903a7b1-60a8-44bd-8ef3-d16235eaa116


Verify:

az account management-group show --name RootMG --expand

🛡️ Step 3 — Create Azure Policies (Like AWS SCPs)

Azure Policies define what can and cannot be done in an environment.

🖱️ Manual Steps

Open Azure Portal → Policy → Definitions

Click + Policy definition

Add three policies (copy JSON below):

Allowed Locations — restricts where resources can be created

Deny Public IPs — blocks creation of public IPs

Require Tags — enforces tagging for governance

💻 CLI Commands

Create a directory for your policy files:

mkdir azure-policies
cd azure-policies


Create three JSON files:

1️⃣ allowed-locations-policy.json
{
  "if": {
    "not": {
      "field": "location",
      "in": ["eastus", "centralindia"]
    }
  },
  "then": {
    "effect": "deny"
  }
}

2️⃣ deny-publicip.json
{
  "if": {
    "field": "type",
    "equals": "Microsoft.Network/publicIPAddresses"
  },
  "then": {
    "effect": "deny"
  }
}

3️⃣ require-tags.json
{
  "if": {
    "not": {
      "field": "tags['Environment']",
      "exists": true
    }
  },
  "then": {
    "effect": "deny"
  }
}

Define the Policies
# Root - Allowed Locations
az policy definition create \
  --name "AllowedLocations" \
  --display-name "Allowed Locations" \
  --rules allowed-locations-policy.json \
  --mode All

# Prod - Deny Public IPs
az policy definition create \
  --name "DenyPublicIP" \
  --display-name "Deny Public IPs" \
  --rules deny-publicip.json \
  --mode All

# Dev - Require Environment Tags
az policy definition create \
  --name "RequireTags" \
  --display-name "Require Environment Tag" \
  --rules require-tags.json \
  --mode Indexed

✅ Assign the Policies

This is like attaching SCPs to accounts in AWS.

# Assign Allowed Locations to RootMG
az policy assignment create \
  --name "AllowedLocations-Assignment" \
  --display-name "Allowed Locations Policy" \
  --scope "/providers/Microsoft.Management/managementGroups/RootMG" \
  --policy "AllowedLocations"

# Assign Deny Public IP to ProdMG
az policy assignment create \
  --name "DenyPublicIP-Assignment" \
  --display-name "Deny Public IP Policy" \
  --scope "/providers/Microsoft.Management/managementGroups/ProdMG" \
  --policy "DenyPublicIP"

# Assign Require Tags to DevMG
az policy assignment create \
  --name "RequireTags-Assignment" \
  --display-name "Require Tags Policy" \
  --scope "/providers/Microsoft.Management/managementGroups/DevMG" \
  --policy "RequireTags"

👥 Step 4 — RBAC Role Assignments

Define user access per environment:

Admin: Full root access (like AWS root user)

Owner: Manage resources (Prod)

RW User: Read/write only (Dev)

Read User: Read-only (Dev)

🖱️ Manual Steps

Go to Azure Portal → Management Groups

Select group → Access Control (IAM)

Click Add → Add role assignment

Choose:

Role (Owner/Contributor/Reader)

Assign access to: User

Select the user (admin, owner, etc.)

Click Save

💻 CLI Equivalent

Replace email addresses with your Azure AD users’ UPNs.

# Admin (RootMG)
az role assignment create \
  --assignee adminuser@harshavardhandevops63gmail.onmicrosoft.com \
  --role "Owner" \
  --scope "/providers/Microsoft.Management/managementGroups/RootMG"

# Owner (ProdMG)
az role assignment create \
  --assignee owneruser@harshavardhandevops63gmail.onmicrosoft.com \
  --role "Contributor" \
  --scope "/providers/Microsoft.Management/managementGroups/ProdMG"

# Read-Write (DevMG)
az role assignment create \
  --assignee rwuser@harshavardhandevops63gmail.onmicrosoft.com \
  --role "Contributor" \
  --scope "/providers/Microsoft.Management/managementGroups/DevMG"

# Reader (DevMG)
az role assignment create \
  --assignee readuser@harshavardhandevops63gmail.onmicrosoft.com \
  --role "Reader" \
  --scope "/providers/Microsoft.Management/managementGroups/DevMG"


Verify role assignments:

az role assignment list --scope "/providers/Microsoft.Management/managementGroups/RootMG" -o table

🔍 Step 5 — Validate Policy Enforcement

Use this to check compliance:

az policy state summarize


🖱️ Or in Portal:
Go to Policy → Compliance → select management group → view results.

🧱 Step 6 — Security & Governance Best Practices
Area	Recommendation
🔐 Access	Enable MFA and Conditional Access for all privileged accounts
🧩 Governance	Bundle policies using Initiatives (like guardrails)
🏛️ Locks	Apply Management Locks to RootMG
🔎 Monitoring	Enable Azure Defender and Microsoft Sentinel
🔄 Version Control	Store JSON policies in a Git repo for CI/CD integration
🧭 AWS Comparison
AWS Concept	Azure Equivalent
AWS Organizations	Azure Management Groups
Service Control Policies	Azure Policy
Root Account	Root Management Group
IAM Roles	Azure RBAC Roles
AWS Config	Azure Policy Compliance
✅ Final Verification Checklist
Task	Status
RootMG, ProdMG, DevMG, SharedMG created	✅
Subscriptions attached	✅
Policies defined & assigned	✅
Users assigned via RBAC	✅
Compliance verified	✅
📚 References

Azure Management Groups

Azure Policy Overview

Azure Role-Based Access Control (RBAC)
