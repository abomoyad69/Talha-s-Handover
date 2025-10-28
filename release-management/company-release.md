Company releasing is an easy process, for each env we have we assign a branch and from that branch we deploy to Jenkins with the help of our lovely System Admin team.


Tips that helps the process:
    - Only One branch for Each Env
    - Always do pull requests so it stores logs and timestamps for you and helps with reviewing
    - know that the current implmenetation at Company Servers is dockerfiles at Unix based env, so if there is an issue or weird behaviour happening it wouldn't hurt to run the app with docker at your machine and debug the issue
    - Always be nice to DevOps
    - Don't do merges locally unless there are some conflicts, so sync with the main branch to the conflicted branch then do a pull request
    - Ask for a Jenkins user so you could deploy your changes with a click of a button
    - Look for changes tab at the build you started to checkout your commit messages
    - Watch out for memory leaks at any system that uses Procedures
    