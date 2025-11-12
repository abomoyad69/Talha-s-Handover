# Jira Fetcher

Web application to fetch, display, and export Jira tickets from service desk projects. Provides a user-friendly interface to view assigned tickets and export them to Excel format.

## Description

Jira Fetcher connects to Jira service desk APIs to retrieve tickets assigned to the current user. It displays tickets in a sortable, filterable table with details like issue key, summary, status, assignee, reporter, and creation date. Users can view individual ticket details and export the ticket list to Excel format for offline analysis or reporting.

## Tech Stack

- **Backend**: Node.js, Express, Axios
- **Frontend**: React, Material-UI (MUI)
- **Export**: ExcelJS for Excel file generation
- **Authentication**: Basic auth with Jira API tokens

## Quick Start

```bash
npm run install-all
# Create .env with JIRA_EMAIL and JIRA_API_TOKEN
npm start              # Backend on port 5001
npm run client         # Frontend on port 3000
```

## Repository Location

This repository is part of the RealSoft WebTools collection:
http://tfs2018:8080/tfs/Realsoft-Projects/_git/RealSoft_WebTools

