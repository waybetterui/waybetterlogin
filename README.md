# Auth Flows (`waybetterlogin`)

> Credits and acknowledgments: [waybetterui (waybetterui)](https://github.com/waybetterui)

## What this skill does

`auth-flows` enforces coherent, secure authentication lifecycles whenever building, editing, or auditing user account systems—including sign up, login, logout, password reset, password change, email verification, OTP login codes, magic links, email change, invites, MFA, passkeys, social login, and session revocation.

## Installation

Install directly from GitHub:

```bash
npx skills add waybetterui/waybetterlogin
```

For manual workspace installation, copy this directory into `.agents/skills/auth-flows/` in your project (or `~/.gemini/config/skills/auth-flows/` globally).

## Core rules

- Mandatory pre-implementation intake before writing or changing auth code.
- Single active code/link per user and purpose, single-use atomic consumption, and strict expiry checks.
- Full invalidation matrix for password resets, password changes, email changes, MFA updates, and logouts.
- Protection against account enumeration, email scanner pre-consumption, open redirects, and insecure redirects/tokens.

Read the complete skill specification in [SKILL.md](SKILL.md).
