# Security Policy

This security policy applies to all public repositories maintained under the **`86hc-compliance`** GitHub organization, operated by **HC BUSINESS LIMITED** (`CR No. 2442486` · `BRN/UBI 66820292` · Licensed TCSP `TC006431` · HKGCC Full Member `HKH0982`):

- **MCP Server**: `hongkong-company-mcp` (`com.86hc/hongkong-company`)
- **CI/CD Action**: `hk-company-kyb-action`
- **Editor Extensions**: `hongkong-company-vscode` (VS Code & Open VSX / Cursor)
- **Browser Extensions**: `hongkong-company-chrome-extension` (Chrome & Firefox)
- **Workflow & Agent Plugins**: `dify-plugin-hongkong-company`, `n8n-nodes-hongkong-company`
- **Data & Utilities**: `hk-statutory-compliance-datasets`, `hk-company-registry-validator`, `awesome-hong-kong-corporate-compliance`, `hk-bank-onboarding-kyc-guide`, `86hc-compliance.github.io`

## Reporting a Vulnerability

Please **do not** disclose security vulnerabilities, live credentials, or sensitive data in public GitHub issues, pull requests, or discussions.

Report vulnerabilities privately through either official channel:

- **Email**: `compliance@86hc.com` (please include `[SECURITY]` in the subject line)
- **Web Form**: https://www.86hc.com/en/data-correction

### What to Include
- Affected repository, package name, and version (or endpoint URL)
- Clear reproduction steps or proof-of-concept
- Potential security or compliance impact

### Response SLA
We acknowledge all verified security reports within **24 hours** and coordinate remediation and disclosure with the reporter directly.

## Credential & Data Hygiene Reminder

Never post any of the following in public GitHub issues, PRs, screenshots, or logs:
- Live `hkq_live_...` API keys or OAuth 2.1 access/refresh tokens
- Client secrets, webhooks, or session cookies
- Personal identity documents, residential addresses, or client KYC/due diligence records

If you accidentally expose a key or token, revoke and rotate it immediately at [https://www.86hc.com/en/user?tab=mcp#mcp](https://www.86hc.com/en/user?tab=mcp#mcp) and notify `compliance@86hc.com`.

## Supported Versions

Security fixes are provided for the latest published release of each repository and package. Please upgrade to the current release before reporting resolved issues.
