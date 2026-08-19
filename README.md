# devsecops-architecture

Architecture design documents with automated AI security review (threat modeling).

## How it works

When a PR modifies any file under `rfcs/`, the threat modeling pipeline triggers.
A GitHub Copilot agent reads the RFC and posts:
- Inline review comments for critical security gaps (OWASP API Top 10, CIS)
- A summary threat model comment

## Setup required

1. Set `COPILOT_GITHUB_TOKEN` repository secret (PAT with Copilot access)
2. Install gh-aw: `gh extension install github/gh-aw`
3. Compile the workflow: `gh aw compile .github/workflows/threat-modeling.md`
4. Commit the generated `.lock.yml`

## Demo RFC

`rfcs/demo-api-architecture.md` contains intentional security gaps that the
AI reviewer will flag:
- Hardcoded secrets
- Broken JWT auth
- PII stored without encryption
- Public RDS + wildcard IAM
- No kill switch or GDPR plan
