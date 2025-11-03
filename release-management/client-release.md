# Client Release Process

Client projects follow a similar process to company releases but with client-specific branches. This document uses NPC as an example.

## Branch structure
- Each client has dedicated branches:
  - Development branch (e.g., `qatar_prod`) - for active development and QA testing at our servers in Amman and it's deployed by Jenkins.
  - Release branch (e.g., `qatar_release`) - clean branch for production deployments at NPC-Doha servers and deployed by DevOps.
- Keep branches separate to enable rollbacks and maintain a clean release history

## Testing environments
- Development server hosts client-specific links
  - Example: NPC Qatar Prod link for testing `qatar_prod` branch
- Production environment pulls from release branch

## Release process
1. **Development phase**
   - Work on assigned tickets/features based on priority
   - Push changes to development branch (e.g., `qatar_prod`)
   - Changes are available on development server for testing

2. **QA phase**
   - QA team tests on development environment
   - Reports issues/feedback for fixes
   - Project lead QA coordinates testing efforts

3. **Release phase**
   - Once lead QA and Project Manager approve
   - Create pull request: development → release branch
   - Example: `qatar_prod` → `qatar_release`
   - Always use pull requests to maintain history for debugging/tracking

## Key points
- Don't mix branches - keep development and release branches clean
- Development branch is for iterative work and testing
- Release branch only receives approved, tested changes
- Main project QA is your hero/go-to person for project questions
  for me personally:  Abdallah Mudaghamash is the one

## Deployment Request Email Template

Use the template below when asking the system/admin team to deploy a client release to production. Replace the placeholders with real values before sending. This is my iconic email deployment template:

```text
Subject: <$ENV> Deployment

Hello <$SystemAdminName>,

Could you please deploy a new build at <$ENV> Production Links for these systems:
   - <$SystemOneFE>: branch<$branch_name>
   - <$SystemOneBE>: branch<$branch_name>
   - <$SystemTwoBE>: branch<$branch_name>
Changes:
   - Change Number 1
   - Change Number 2
   - Change Number 3

Regards,
<$YourName>
```

Placeholders:
- `<$SystemAdminName>` — the deployment/ops contact
- `<$ENV>` — environment name (e.g., NPC Qatar)
- `<$SystemOneFE>` / `<$SystemOneBE>` / `<$SystemTwoBE>` — system names (front-end / back-end)
- `<$branch_name>` — git branch to deploy (e.g., `qatar_release`)
- `<$YourName>` — your full name

Notes:
- Include ticket/PR numbers in the Changes list when possible.
- If any database migrations are required, call them out separately by mentioning them.