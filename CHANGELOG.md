Project Changelog: Student Enrollment System
All the updates, and fixes for the CSEC 3 Azure Cloud Final Project (Scenario C) are tracked here.

My Progress
# 2026-05-16 — The "Big Launch" Day
Final Deployment: After a bit of trial and error with the build commands, the app is officially live on Render .

-Search Functionality: Added a dynamic search bar to the "Enrolled Students" section. Spent some time getting the filter logic right so it updates the list in real-time.

-Empty State UI: Added a "No students enrolled yet" view with a cap icon so the bottom half of the screen doesn't look like a blank white void before data is entered.

Polish: Fixed the spacing on the "Submit Enrollment" button to make it more mobile-friendly.

# 2026-05-16 — Logic & Data Flow
-Form Validation: Coded the logic for the Student ID field to make sure it follows the 2025-XXXXXformat. No more accidental empty submissions.

-Dynamic Headers: Implemented the enrollment counter at the top right. It was a bit tricky getting the state to update immediately after a successful POST request, but it's working now.

-Backend Setup: Connected the frontend form to the database. Verified that the "Year Level" and "Semester" dropdowns are passing the correct strings.

# 2026-05-16 — The Pivot to Render
-Infrastructure Shift: Originally looked into Azure, but decided to pivot to Render for this scenario. It allowed for much faster deployment cycles and easier management of the database for this specific use case.

-UI Design: Chose a clean, "minimalist academic" look. I wanted it to feel like a real university portal—professional but easy to navigate.

Environment Variables: Set up the .envfiles to keep the database credentials secure and separate from the source code.
# 2026-05-16 — Research & Scaffolding
-Scenario Analysis: Broke down the requirements for Scenario C. Decided on the core fields needed: Student ID, Full Name, Course, and Year/Semester info.

-Project Init: Initialized the Git repo and set up the folder structure.

-Wireframing: Sketched out the layout. I knew I wanted the "Enroll" form on top and the "Enrolled List" at the bottom for a single-page feel.

# Personal Project Note
-This project was a great deep-dive into full-stack deployment. Moving from a local dev environment to a live Render URL really helped me understand how cloud platforms handle build logs and web services.