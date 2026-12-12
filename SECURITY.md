# Security Policy

Projects under [`sumoward`](https://github.com/sumoward) are designed to be **local-first and privacy-respecting**—avoiding tracking, analytics, ads, and unnecessary permissions.

## Reporting a Vulnerability

If you discover a security issue (for example, unintended data exposure, an unsafe permission scope, XSS/injection in an extension, or credential handling flaws in a BYOK tool):

1. **Prefer private reporting:** If **Private vulnerability reporting** is enabled on the repository's **Security** tab, use **Report a vulnerability** there so we can investigate before public disclosure.
2. **Otherwise:** Open a GitHub issue noting that you have a security concern without posting sensitive exploit details publicly, and we will coordinate next steps.

## What to Include

- Affected repository and branch/commit (or version)
- Clear description of the issue and potential impact
- Minimal reproduction steps or proof of concept
- Any suggested fix or mitigation (optional)

## Scope Notes

- Never commit real API keys, tokens, or personal data in issue reports or pull requests.
- For Bring-Your-Own-Key (BYOK) tools, API keys are intended to stay in local browser/app storage and communicate only with the provider configured by the user.
