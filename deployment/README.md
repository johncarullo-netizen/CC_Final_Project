Student Enrollment System Deployment Guide
Complete step-by-step guide to deploy your CSEC 3 Scenario C project to Render .

# Prerequisites
Before deploying, make sure you have:

# Required Accounts
GitHub account (free) - for version control

# Render account (free) - for hosting

Local Setup
Git installed on your machine

Python 3.11 or higher

Node.js installed

The Student Enrollment System code working locally

Verify Local Setup
Bash
# Test the Python app logic
python enrollment_app.py

# Test the Web Server logic
node server.js
# Should say: Server listening on 3000
Step 1: Prepare Your GitHub Repository
# 1.1 Create a new GitHub repository
Go togithub.com

Click New

Name itstudent-enrollment-scenario-c

Set it to Public

Click Create repository

# 1.2 Push your code to GitHub
Run these commands in your project folder (VS Code terminal):

Bash
git init
git add .
git commit -m "Initial commit: Student Enrollment System"
git branch -M main
git remote add origin https://github.com/johncarullo-netizen/Final_Project.git
git push -u origin main
# 1.3 Verify Infrastructure Files
Ensure these files from your repo are in the root folder:

render.yaml: Tells Render how to build the app.

package.json: Lists the Node.js and Vite dependencies.

server.js: The Express server that hosts the web version.

enrollment_app.py: The core Fleet logic.

# Step 2: Create a Render Project
# 2.1 Sign up / Log in to Render
Go torender.com

Click GET STARTED and log in with GitHub .

# 2.2 Deploy using Blueprint (render.yaml)
In the Render Dashboard, click New + and select Blueprint .

Connect your GitHub repository ( "Final_Project" ).

Render will read your render.yamlfile.

Give the group a name (eg, enrollment-system) and click Apply .

# Step 3: Configure Environment Variables
# 3.1 Open Service Settings
Once the blueprint starts, click on the Web Service (it will be named simplify-appor similar based on your yaml).

Click the Environment tab.

# 3.2 Add Required Variables:
While your app currently uses in-memory storage, you can add these for professional configuration:

PORT=3000
NODE_VERSION=20.x
PYTHON_VERSION=3.11.0
Step 4: Build and Deploy
# 4.1 Automated Build
Render will automatically start the build based on your package.jsonscripts:

npm install: Installs Node dependencies.

npm run build: Runs Vite to compile the frontend assets into the dist/folder.

node server.js: Starts the live server.

# 4.2 Monitor Build Logs
Click the Events or Logs tab in Render.

Watch for the message: ==> Generating build...followed by ✅ ==> Your service is live.

# Step 5: Test the Live Application
# 5.1 Access the App
Copy the public URL from the top of your Render dashboard (eg, https://final-project-hwgn.onrender.com/).

Open it in your browser.

# 5.2 Test the Student Enrollment Flow
Enrollment: Enter a Student ID (eg, 2025-12345), Name, and select a Course.

Submit: Click Submit Enrollment .

Table Update: Verify the new student appears in the "Enrolled Students" table at the bottom.

Search: Type a name in the search bar to ensure the list filters correctly.

Clearance: Use the Clear All Records button to reset the list.

# Step 6: Troubleshooting
Build Failed: "Command not found"
Ensure your render.yamlspecifications env: node.

Verify that package.jsonthe "build": "vite build"script contains.

Empty Student List
Note: Because this app uses an in-memory list in enrollment_app.py, the data will reset every time the Render service restarts or goes to sleep (on the free plan). This is expected for this stage of the project.

App Crashes on Start
Check the Logs tab. If it says Port 3000 already in use, Render may be restarting a previous instance.

Ensure server.jsis set to process.env.PORT || 3000.

Success Checklist
[✔] Repository is public on GitHub.

[✔] render.yamlis present and correct.

[✔] Build status is "Live" (Green).

[✔] Render URL opens the "Student Enrollment System" UI.

[✔] Enrollment counter updates correctly.

[✔] Search functionality works in the lower table.

[✔] Logs show no Python or Node errors.

# Deployment Complete!

Your system is now live for Scenario C.

1. Next Steps:

2. Use your live Render link for your video demo.

3. Submit your GitHub link ( https://github.com/johncarullo-netizen/Final_Project.git) as part of your documentation.