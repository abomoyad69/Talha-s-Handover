# Survey Copy Tool

Web application to copy surveys between different environments (development, staging, production). Authenticates to multiple survey system environments and transfers survey configurations.

## Description

Survey Copy Tool is a Next.js application that enables users to copy surveys from one environment to another. It supports multiple survey environments (Sharjah, Qatar, Ras Alkhaimah, etc.) and handles authentication for each environment. Users can select a source environment, authenticate, browse available surveys, and copy them to a target environment. Credentials are encrypted and stored securely in the browser.

## Tech Stack

- **Framework**: Next.js 15, React 19, TypeScript
- **UI Components**: shadcn-ui, Tailwind CSS, Radix UI
- **Security**: Crypto-js for credential encryption
- **Deployment**: Vercel

## Quick Start

```bash
npm install
npm run dev
```

Visit `http://localhost:3000`

## Repository Location

This repository is part of the RealSoft WebTools collection:
http://tfs2018:8080/tfs/Realsoft-Projects/_git/RealSoft_WebTools
