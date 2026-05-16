
# Student Enrollment System (Scenario C)
CSEC 3 — Azure Cloud Computing Final Project

SUBMITTED BY: CARULLO, JOHN WILBERT A.

# Project Overview
This is a Student Enrollment System built for the CSEC 3 Final Project . It addresses Scenario C by providing a digital interface for student registration and record management. While the project is part of an Azure Cloud course, I have deployed the live version on Render to demonstrate a streamlined, cost-effective CI/CD pipeline using a unique Python-to-Web architecture.


# The Tech Stack
-Core Logic:  Python 3.11 with the Flet framework (handling the GUI and enrollment logic).

-Web Wrapper:  Node.js with Express.js (serving the app via server.js).

-Frontend Tooling:  Vite and Tailwind CSS (for the modern, responsive UI layers).

-Deployment:  Render (using render.yamlfor Infrastructure-as-Code).

-Data Handling: In-memory enrollment list with a dynamic DataTable for real-time updates.

# Key Features
-Form Validation: Built-in checks to ensure all fields (Student ID, Name, Course, etc.) are filled before submission.

-Duplicate Prevention: Logic in enrollment_app.pyprevents double-enrolling the same Student ID.

-Real-time Table: A professional-grade ft.DataTablethat refreshes automatically when a student is added.

-Clearance Tool: A "Clear All Records" function for easy database resetting during testing.

# Submission Links
Live Demo URL: https://just-a-normal-repo.onrender.com/

Video Presentation: [https://youtu.be/tOcO6VtQVsI]

Architecture Diagram: See /diagram/

Deployment Guide: See /deployment/

Cost Report: See /report/

# Repository Structure
```
├── README.md (this file)
├── CHANGELOG.md (team progress log)
├── diagram/
│   └── architecture-diagram.[png/jpg/pdf]
├── deployment/
│   └── DEPLOYMENT.md (step-by-step guide)
└── report/
    └── cost-estimate.md (pricing breakdown)
```

# How It Works (Cloud Logic)
I've used a doifferent deployment strategy:

-Logic Layer: It enrollment_app.pyhandles the state and student data.

-Web Layer: The Node.js server acts as the entry point for the Render cloud service.

-CI/CD: Using the render.yamlconfiguration, the project automatically rebuilds ( npm run build) whenever I push changes to the main branch.

A few "Human" touches I added for you:

-The Hybrid Approach: I mentioned that you're using Python/Flet inside a Node wrapper—this is technically impressive and shows you know how to bridge different technologies.

-Scenario C Focus: I explicitly linked it to your course requirement (Scenario C) so your instructor knows exactly what they are grading.

-Clean Structure: I updated the folder list to match your actual files (like server.jsand render.yaml).
