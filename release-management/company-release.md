# Company Release Process

A simple, repeatable process for deploying code to each environment. Each environment maps to a single Git branch; deployments are performed via Jenkins.

## Basic rules
- One branch per environment.
- Always create a pull request for changes — keeps history, timestamps, and enables review.
- Do not merge locally unless resolving real conflicts; instead sync the target branch and create a PR.

## Deployment
- Deployments are performed from the environment branch through Jenkins.
- Ask DevOps for a Jenkins user if you need to trigger builds manually.
- Use the build "Changes" tab to verify the commits included in a deployment.

## Docker / local debugging
- Company servers run Docker on Unix-based hosts.
- If the production behavior is unexpected, replicate the service locally with Docker to debug.

## Communication
- Notify DevOps by email for every environment or config change so updates are tracked and not missed.
- Include links to PRs and Jenkins builds in your messages.

## Operational tips
- Be polite and coordinate with DevOps — they manage the deploy pipeline.
- Watch for memory leaks in systems that run Procedures.
- Keep commit messages clear and reference the related ticket or PR.

## Quick checklist before releasing
- [ ] Branch corresponds to intended environment
- [ ] PR created and approved
- [ ] Jenkins build verified (Changes tab, logs)
- [ ] Configs reviewed and communicated to DevOps