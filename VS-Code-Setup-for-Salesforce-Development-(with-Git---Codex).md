🎯 Objective
Set up VS Code for Salesforce development, connect to a sandbox org, retrieve metadata, enable Git workflow, and configure Codex for AI-assisted development.

🧱 1. Prerequisites
Install:

VS Code

Salesforce CLI (sf)

Node.js

Git

Verify:



sf --version
git --version
node --version
🔌 2. Install VS Code Extensions
Salesforce Extension Pack

Prettier

ESLint

GitLens (recommended)

Codex – OpenAI (AI coding assistant)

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
Example:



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
🤖 9. Codex Setup (VS Code AI Assistant)
Step 1: Install Codex Extension
Go to Extensions (Ctrl+Shift+X)

Search: Codex – OpenAI

Install the official extension ()

Step 2: Open Codex in VS Code
Look for ChatGPT/Codex icon in left sidebar

Click to open Codex panel

Step 3: Sign In
Click “Sign in with ChatGPT”

Complete browser authentication

Return to VS Code

👉 Codex uses your ChatGPT account (Plus/Enterprise/etc.) ()

Step 4: Verify Setup
Open a file and try:



Explain this Apex class
If Codex responds → you’re set.

Step 5: (Optional) Configure Permissions
Codex modes:

Chat → read-only guidance

Agent (recommended) → can edit files + run commands

Full Access → unrestricted (use carefully) ()

Step 6: Start Using Codex
Examples:

“Optimize this Apex trigger”

“Explain this LWC component”

“Find performance issues in this class”

“Generate test class for this Apex”

Codex can:

Read your project

Modify files

Suggest diffs

Help with debugging ()

🔥 10. Recommended Workflow (Real World)
Daily Flow:
Pull latest:



git pull
Retrieve metadata:



sf project retrieve start --manifest manifest/package.xml
Develop in VS Code

Use Codex to:

Review code

Optimize logic

Generate components

Deploy:



sf project deploy start
Commit + push

⚠️ Best Practices
Avoid long-term use of * in package.xml

Use Git branches for all work

Do not develop directly in production

Avoid OneDrive for project storage

Review Codex changes before applying

🧭 Next Steps
Align with GitLab / Copado pipeline

Add Apex PMD + linting rules

Enable automated testing

Use Codex for PR reviews and refactoring

✅ Summary
You now have:

VS Code configured

Sandbox connected

Metadata retrieval working

Git workflow enabled

Codex AI fully integrated

This setup gives you a modern, scalable Salesforce development workflow with AI-assisted coding.