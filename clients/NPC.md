# NPC — Doha (Qatar)


**Last updated:** 05/11/2025

## Overview
NPC (Doha, Qatar) runs the Runtime system on their on-prem servers. The long-term plan is to migrate services to Azure after the Node/Angular rewrite completes and passes QA.

**Department we work with:** National Planning Council [NPC](https://www.npc.qa/en/Pages/default.aspx)

## Current Status
- Installation: Al-Khawarizmi Runtime installed on NPC servers
- Migration plan: Targeting Azure cloud once Node/Angular testing and development are complete

## Branches & Deployment
- Primary development branch on Amman servers: `qatar_prod`
- Release strategy: Prepare and test on `qatar_prod` (dev), then promote to the `qatar_release` branch for production deploys

## Environment Links
- Runtime (Amman environment): https://app.al-khwarizmi-me.com:8443/RuntimeQatar_Prod/landing-page/login
- Runtime (NPC environment): https://surveys.npc.qa/Runtime/landing-page/login

## Key Roles (Project Contacts)
For day-to-day questions, troubleshooting and deployment coordination, consult the project contacts below and the central team directory in [Contacts](../reference/contacts.md).

- Abdallah Mudaghmash — Lead QA / Business
- Mohammad Alhasan — Lead QA / Business
- Saleh Alsaket — Database Engineer
- Ahmad Naser — DevOps

## Support & Issue Tracking
- Support tickets are tracked in Jira. Current latest ticket: **NPC-297**

## Operational Notes
- Always consult the project leads (Abdallah or Mohammad) before scheduling production deployments to avoid conflicts with NPC's internal activities.
- Include PR/ticket numbers and a short rollback plan in deployment requests.
