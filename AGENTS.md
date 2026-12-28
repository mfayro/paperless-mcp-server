# Contributing to the MCP server

Keep changes focused on the MCP interface, its implementation, tests and documentation. Deployment configuration, private infrastructure inventories and operational reports belong outside this public repository. Do not reference private projects or include personal document content, tokens, private URLs or logs.

Use a topic branch and a pull request. Read README.md and the relevant workflow before changing code. Use synthetic fixtures. For code changes run the .NET restore, build and test steps in .github/workflows/ci.yml. Document any missing integration checks and compatibility impact for clients. Check image publishing triggers before merging. Never use a real archive for tests without explicit authorization.

## Release handoff

Maintain generic source, tests and compatibility notes here. Track deployment and credentials separately. Never publish private references in issues or PRs. Route service restarts and production verification to the operator through a private channel. Record the exact release and rollback requirements. A merge alone does not authorize deployment.
