# Auth Flows

> Credits and acknowledgments: [waybetterui (waybetterui)](https://github.com/waybetterui)

## What this project is

A skill with rules for building and fixing authentication flows: sign up, login, logout, password reset, email verification, login codes, magic links, email changes, MFA, passkeys, social login, and sessions.

The main goal is keeping every flow consistent and making sure old codes, reset links, and active sessions are invalidated properly when credentials change or a new code is requested.

## Installation

Install directly from GitHub:

```bash
npx skills add waybetterui/waybetterlogin
```

For manual workspace installation, copy this directory into `.agents/skills/auth-flows/` in your project (or `~/.gemini/config/skills/auth-flows/` globally).

Read the complete skill in [SKILL.md](SKILL.md).

![waybetterlogin - Auth Flows](.github/banner.jpg)
