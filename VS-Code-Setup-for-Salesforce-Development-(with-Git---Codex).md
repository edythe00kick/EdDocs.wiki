Here’s a clean, properly formatted version you can paste directly:

# VS Code Setup for Salesforce Development (with Git + Codex)

## 🎯 Objective
Set up VS Code for Salesforce development, connect to a sandbox org, retrieve metadata, enable Git workflow, and configure Codex for AI-assisted development.

---

## 🧱 1. Prerequisites

Install:

- VS Code  
- Salesforce CLI (`sf`)  
- Node.js  
- Git  

### Verify
```bash
sf --version
git --version
node --version
🔌 2. Install VS Code Extensions

Salesforce Extension Pack

Prettier

ESLint

GitLens (recommended)

Codex – OpenAI

🏗️ 3. Create Salesforce Project
sf project generate --name myProject
cd myProject
code .
🔐 4. Login to Sandbox Org
sf org login web --alias mySandbox --instance-url https://test.salesforce.com

Set default:

sf config set target-org=mySandbox

Verify:

sf org list
📦 5. Setup package.xml

Create:

myProject/manifest/package.xml
Example
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">

    <types>
        <members>*</members>
        <name>ApexClass</name>
    </types>

    <types>
        <members>*</members>
        <name>ApexTrigger</name>
    </types>

    <types>
        <members>*</members>
        <name>LightningComponentBundle</name>
    </types>

    <types>
        <members>*</members>
        <name>AuraDefinitionBundle</name>
    </types>

    <types>
        <members>*</members>
        <name>StaticResource</name>
    </types>

    <version>60.0</version>
</Package>
📥 6. Retrieve Metadata
sf project retrieve start --manifest manifest/package.xml
🚀 7. Deploy Changes
sf project deploy start
🔁 8. Git Setup
Clone Repo (Recommended)

Command Palette → Git: Clone

Open project in VS Code

OR Initialize Git
git init
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
Basic Workflow
git checkout -b feature/my-change
git add .
git commit -m "Update Apex logic"
git push origin feature/my-change
🤖 9. Codex Setup
Step 1: Install Extension

Open Extensions (Ctrl + Shift + X)

Search: Codex – OpenAI

Install

Step 2: Open Codex

Click ChatGPT/Codex icon in sidebar

Step 3: Sign In

Click Sign in with ChatGPT

Complete authentication

Step 4: Verify

Try:

Explain this Apex class
⚙️ Codex Modes

Chat → read-only

Agent (recommended) → can edit files + run commands

Full Access → unrestricted

💡 Example Prompts

Optimize this Apex trigger

Explain this LWC component

Generate test class for this Apex

Find performance issues in this class

🔥 10. Recommended Workflow
Daily Flow
git pull
sf project retrieve start --manifest manifest/package.xml

Then:

Develop in VS Code

Use Codex for review/optimization

Deploy:

sf project deploy start

Commit:

git add .
git commit -m "your message"
git push
⚠️ Best Practices

Avoid long-term use of * in package.xml

Always use Git branches

Do not develop in production

Avoid OneDrive for projects

Review Codex changes before applying

✅ Summary

VS Code configured

Sandbox connected

Metadata retrieval working

Git workflow enabled

Codex integrated