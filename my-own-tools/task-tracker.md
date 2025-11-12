# Task Tracker

Task tracking application for learning JavaScript and Node.js. Allows users to view assigned tasks, submit code solutions, and admins to review submissions with feedback.

## Description

A full-stack task management system designed for educational purposes. The Angular frontend displays tasks categorized by difficulty level (Easy/Medium), allows users to view task details, and submit code solutions. The Node.js backend manages tasks, user authentication, and submission reviews. Admins can review submitted solutions and provide feedback. The system uses SQLite for data storage and JWT for authentication.

## Tech Stack

- **Frontend**: Angular 19, Bootstrap, Tailwind CSS
- **Backend**: Node.js, Express, SQLite
- **Authentication**: JWT, bcrypt for password hashing
- **Database**: SQLite3

## Quick Start

```bash
# Backend
cd task-tracker-api
npm install
npm run dev            # Runs on http://localhost:3000

# Frontend
cd task-tracker-app
npm install
ng serve               # Runs on http://localhost:4200
```

**Default Admin**: admin@example.com / admin123

## Repository Location

This repository is part of the RealSoft WebTools collection:
http://tfs2018:8080/tfs/Realsoft-Projects/_git/RealSoft_WebTools
