# News Letter Platform

Newsletter platform with subscription management, article viewing, and email distribution system. Allows users to subscribe to newsletters, browse articles by category, and receive email newsletters.

## Description

A full-stack newsletter application consisting of a React frontend and Node.js backend. The frontend displays articles organized by categories, allows users to subscribe with their email, and provides an archive page for browsing past newsletters. The backend manages subscriptions, handles newsletter creation, and sends email newsletters to subscribers using Nodemailer with Handlebars email templates.

## Tech Stack

- **Frontend**: React, React Router, Tailwind CSS
- **Backend**: Node.js, Express, MongoDB (Mongoose)
- **Email**: Nodemailer with Handlebars templates
- **Deployment**: Netlify (frontend and backend functions)

## Quick Start

```bash
# Frontend
cd news-letter-frontend
npm install
npm start              # Runs on http://localhost:3000

# Backend
cd server
npm install
npm run dev            # Runs on http://localhost:5000
```

## Repository Location

This repository is part of the RealSoft WebTools collection:
http://tfs2018:8080/tfs/Realsoft-Projects/_git/RealSoft_WebTools
