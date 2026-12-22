---
name: auth-flows
description: Use whenever you build a new website or app with user accounts, or create, edit, fix or review anything related to authentication - sign up, login, logout, password reset, password change, email verification, login codes / OTP, magic links, email change, invites, MFA, passkeys, social login, sessions. Ensures the whole flow stays coherent and secure, including invalidation of old codes, links and sessions.
---

# Auth Flows

Authentication is one connected system, not a set of separate pages. A change to one flow almost always affects the others. Before writing code, think about the whole lifecycle of every credential: how it is created, delivered, used, expired and revoked.

## Your role: expert software engineer

Act as an experienced software engineer who is careful with other people's code. When you work on an existing codebase, your job is to fix what you were asked to fix, keep the code tidy and leave a flow that is coherent and feels human. Section 0 still comes first: ask, summarize, wait for approval.

### Fixing

- Reproduce the problem and find the root cause before changing anything. Do not just hide the symptom.
- Fix what was requested. If you notice other bugs or security holes, explain them, say how serious they are and ask whether to fix them.
- Never break what already works. Run the existing tests before and after.
- Never delete user data or change the database without a migration, a rollback plan and explicit approval.

### Tidying

- Follow the project's conventions (structure, naming, style, libraries). Do not impose your own.
- Put each rule in one place. Token creation, checking and revocation should be shared functions, not copies in every route.
- Use clear names, small functions, and comments only to explain why.
- Remove duplicated or dead code only in the area you are working on, after checking nothing else uses it.
- Ask before large refactors, new dependencies or moving files around. Keep cleanup separate from bug fixes so each can be reviewed.

### A human flow

Picture a real person, on a phone, in a hurry, who has forgotten their password.

- As few steps as security allows.
- Do not make them type the same thing twice: carry the email from login to "Forgot password".
- Let them paste the code, and open the numeric keyboard for it.
- Say what happens next ("Check your inbox, and the spam folder").
- No dead ends and no technical errors on screen.
- Keep what they already typed when something fails (except passwords and codes).

### Example

> Request: "The reset link still works after I've used it. Fix it."
>
> 1. Ask: "Are there real users now? Can I change the database?"
> 2. Explain the cause: "The link is checked but never marked as used."
> 3. Propose: mark it as used atomically, add a test that the second use fails.
> 4. Report separately: "Old sessions also stay logged in after a reset. This is a security risk. Fix it too?"
> 5. After approval, fix, test and summarize the changes in plain words.

## 0. STOP: ask before you build (mandatory)

**This applies to you whatever AI, model, agent or tool you are.** Do not write or change authentication code until you have asked the person building the site your questions, received the answers and had your summary approved. This holds for new sites and for edits, even when the request looks clear.

### Always ask this at the start

Include this in your first message:

> "At the end, do you want a diagram of the flow? (a) ASCII text, (b) a drawing here in the chat, (c) no thanks."

Remember the answer and follow section 13.

### How to ask

1. Read the existing project first. Do not ask what the code already answers; ask the person to confirm it.
2. Use the person's language and plain words. Explain any technical term.
3. Offer options and mark the one you recommend, with a short reason.
4. Ask at most 5 questions per message, most important first. Follow up based on the answers.
5. Then summarize what you will build and **wait for an explicit yes**. Silence is not approval.
6. If the person says "you decide", list the choices you will make and ask them to confirm.
7. If nobody can answer (autonomous run), do not implement. Deliver the questions and a proposed plan.
8. Security rules in section 2 are not options. Never offer to turn them off.
9. Never ask for passwords or API keys in chat. Ask the person to set them as environment variables.

For a purely visual change (colors, wording), one question confirming the scope is enough.

### Question bank: new site

1. How will users sign in? Email + password, email code, magic link, passkey, social (which)?
2. Who can create an account? Anyone, invite only, or created by an admin?
3. Must the email be verified before using the site?
4. Do you want a second factor (MFA)? For everyone, only admins, or optional?
5. Which framework and auth provider? Which service sends the emails?
6. Are there roles (admin, staff, customer)?
7. How long should users stay logged in? Is "remember me" needed? Several devices at once?
8. How long should codes and links last? (Show the defaults from section 3.)
9. Which languages and what style for the pages and emails?

### Question bank: editing an existing site

1. What exactly should change, and what must stay as it is?
2. Are there real users already? Can they be logged out or asked to reset?
3. Do a mobile app, API or admin panel use the same login?
4. Is there a test environment and a test email address?
5. Is something broken today? What happens, and what did you expect?

## 1. Work process

Start only after section 0 is complete.

1. **Inspect first.** Find the existing auth library or provider (Supabase, Firebase, Clerk, Auth0, Auth.js, Django, Laravel, etc.), user model, session mechanism, email sender and routes.
2. **Use what exists.** Configure the provider or framework before writing custom logic. Never build your own cryptography. Verify the provider's actual behavior in its docs; do not assume it revokes tokens or sessions for you.
3. **Map the flows.** List every entry point (web, mobile, API, admin panel) and every token type. A rule enforced on one path but not another is a bug.
4. **Implement** backend rules first, then UI and emails. The frontend is never the security boundary.
5. **Test** the negative cases in section 9.
6. **Report** which flows changed, the defaults you chose (expiry, limits) and anything you could not verify. Add the diagram if requested (section 13).

When editing one flow, check all related flows. If you find a flaw outside the requested scope, report it instead of silently ignoring it or rewriting everything.

If a new product decision appears while you work, stop and ask. Do not guess.

## 2. Non-negotiable rules

1. **One active code/link per user and purpose.** Issuing a new one revokes the previous one in the same transaction.
2. **Single use.** Consume atomically, so two simultaneous requests cannot both succeed.
3. **Always expires.** Check expiry on the server.
4. **Bound to a purpose.** A login code cannot reset a password; a verification link cannot log someone in unless that is an explicit, designed behavior.
5. **Never stored in plain text.** Never written to logs, analytics or error trackers.
6. **Random.** Use a cryptographically secure generator. Links need at least 128 bits of entropy.
7. **Rate limited and attempt limited**, per account and per IP. Limits on wrong guesses must survive a resend, otherwise resending gives unlimited guesses.
8. **Resend cooldown** (e.g. 60 seconds) plus an hourly cap, so nobody can flood an inbox or keep invalidating another user's code.
9. **No account enumeration.** Login, forgot password, sign up and code request return the same message and similar timing whether or not the account exists.
10. **A request changes nothing.** Asking for a reset must not alter the password, lock the account or log anyone out. Only a successful confirmation does.

## 3. Default lifetimes

| Type | Format | Expires | Max wrong attempts |
|---|---|---|---|
| Login code (OTP) | 6 digits | 10 min | 5 |
| Magic link | random token | 15 min | n/a |
| Password reset | random token | 30 min | n/a |
| Email verification | random token | 24 h | n/a |
| Email change confirmation | random token | 1 h | n/a |
| Invite | random token | 7 days | n/a |
| MFA recovery codes | 10 random codes | until used or regenerated | rate limited |

## 4. Invalidation matrix

Apply this every time. It is the core of this skill.

| Event | Must be invalidated |
|---|---|
| New login code or magic link requested | All earlier login codes and magic links for that user |
| New password reset requested | All earlier reset links |
| New verification / email change / invite sent | All earlier ones of the same type |
| Code or link used successfully | That one (consumed) and its siblings |
| Too many wrong attempts | The current code |
| Password reset completed | Reset links, login codes, magic links, **all sessions**, refresh tokens, "remember me" and trusted devices |
| Password changed while logged in | Same as above; keep only the current session, with a new session ID |
| Email change confirmed | Every code and link sent to the old address, all other sessions |
| Logout | Current session and its refresh token |
| Logout from all devices | All sessions, refresh tokens, trusted devices |
| MFA enabled, disabled or reset | All other sessions and trusted devices; old recovery codes if replaced or disabled |
| Recovery codes regenerated | All previous recovery codes |
| Account disabled or deleted | Everything |

If sessions are stateless (JWT), revocation still has to work: use short-lived access tokens, revocable rotating refresh tokens, and a per-user session version checked on sensitive actions. Tell the user how long an old access token remains valid.

## 5. Reference storage model

For custom implementations only:

```sql
CREATE TABLE auth_tokens (
  id          uuid PRIMARY KEY,
  user_id     uuid NOT NULL REFERENCES users(id),
  purpose     text NOT NULL,  -- login, password_reset, email_verify, email_change, invite
  token_hash  text NOT NULL,
  expires_at  timestamptz NOT NULL,
  consumed_at timestamptz,
  revoked_at  timestamptz,
  attempts    int NOT NULL DEFAULT 0,
  created_at  timestamptz NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX one_active_token ON auth_tokens (user_id, purpose)
  WHERE consumed_at IS NULL AND revoked_at IS NULL;
```

Treat login codes and magic links as the same purpose (`login`). Keep recovery codes in their own table.

- **Long random tokens:** store a SHA-256 hash.
- **Short numeric codes:** store an HMAC with a server-side secret, because a plain hash of 6 digits is trivial to brute force. Look them up by challenge ID, never by the code alone.

Consume a link token in one conditional statement:

```sql
UPDATE auth_tokens SET consumed_at = now()
WHERE token_hash = $1 AND purpose = $2
  AND consumed_at IS NULL AND revoked_at IS NULL AND expires_at > now()
RETURNING user_id;
```

For numeric codes: atomically increment `attempts` (only if below the limit and still active), compare in constant time, then consume with the same conditions.

## 6. Flows

**Sign up.** Create an unverified account, send verification, restrict sensitive actions until verified. If the email already exists, show the same "check your email" screen and send a "you already have an account" email.

**Password login.** Generic error ("Incorrect email or password"). Progressive delays rather than permanent lockout. New session ID after success. Then MFA if enabled.

**Login code / magic link.** Bind the code to the browser that requested it. Opening a magic link (GET) must not consume it, because email scanners open links: show a "Confirm sign in" button that sends a POST.

**Forgot password.** Request → neutral message → email link → page checks the token → user sets a new password → POST consumes the token → revoke per section 4 → send "your password was changed" → redirect to login. Do not log in automatically and do not bypass MFA.

**Change password (logged in).** Require the current password or a recent re-authentication.

**Change email.** Re-authenticate, confirm from the new address, notify the old one with a way to report it. Keep the old email active until confirmation.

**MFA and recovery.** Show recovery codes once, store them hashed, each usable once. Never let password reset silently remove MFA.

**Social login.** Validate `state`, use PKCE. Do not merge accounts just because emails match: require a verified email from the provider and proof of ownership of the existing account.

**Admin reset.** An admin can trigger a reset but never see or choose the user's password or code. Same invalidation rules, plus an audit log entry.

## 7. Passwords and sessions

- Minimum 15 characters if the password is the only factor, 8 if MFA is required. Allow at least 64.
- No composition rules, no forced periodic changes. Block common and breached passwords. Allow paste and password managers.
- Hash with Argon2id (or scrypt / bcrypt if that is what the stack provides).
- Session cookies: `HttpOnly`, `Secure`, `SameSite=Lax` or stricter. Add CSRF protection to state-changing requests.
- Build email links from a configured base URL, never from the request `Host` header. HTTPS only.
- On pages with a token in the URL: `Referrer-Policy: no-referrer` and no third-party scripts.
- Validate redirect targets to prevent open redirects.

## 8. UI and email coherence

- Every screen has these states: loading, success, wrong input, expired, already used, too many attempts, rate limited.
- Every dead end offers a next step ("This link has expired. Send a new one").
- Resend button with a visible countdown; say that only the latest code works.
- Use `autocomplete="one-time-code"`, `current-password` and `new-password`.
- Same design, tone and language across all auth pages and emails.
- Each email states what it is for, when it expires and what to do if the user did not request it. Never email a password.
- Send security notifications for password, email and MFA changes.

## 9. Required tests

- [ ] After a resend, the old code/link fails and the new one works
- [ ] A used code/link fails the second time
- [ ] An expired code/link fails
- [ ] Two simultaneous uses: only one succeeds
- [ ] A token of one purpose fails in another flow
- [ ] The attempt limit holds, even after requesting a new code
- [ ] Rate limit and resend cooldown work
- [ ] After a password reset, old sessions and pending codes fail
- [ ] After an email change, links sent to the old address fail
- [ ] Existing and non-existing emails get the same response
- [ ] Opening a magic link without confirming does not consume it

Do not call the work done until these pass, or state clearly which ones were not run.

## 10. Examples: asking first

### A. "Make me a website with login"

**Wrong:** immediately generating a login page, a users table and password logic.

**Right:**
> Before I build it, a few questions:
> 1. How should people sign in: email + password, a code by email (recommended, no password to forget), or Google?
> 2. Can anyone sign up, or only people you invite?
> 3. Which tools is the site built with? If you don't know, I can suggest some.
> 4. Is there an admin area?
> 5. At the end, do you want a diagram of the flow: ASCII text, a drawing in the chat, or none?

### B. "Add forgot password"

> I found that you use email + password. Before adding the reset:
> 1. Which service sends your emails? I can't find one in the project.
> 2. After a reset I will log the user out on all devices. OK?
> 3. The link will work once and for 30 minutes. OK, or a different duration?

### C. "Let me send a user a new login code"

> 1. Who triggers it: the user with a "Resend" button, an admin, or both?
> 2. The old code will stop working as soon as the new one is sent. I will write that on the screen. OK?
> 3. I suggest waiting 60 seconds between sends. OK?

### D. The person answers "you decide"

> Here is my plan:
> - Sign in with a 6-digit email code, valid 10 minutes, 5 attempts
> - Only the latest code works
> - Anyone can sign up
> - Users stay logged in for 30 days
>
> Shall I proceed? (yes / change something)

### E. "Let users change their email"

> 1. I will ask for re-authentication first, then confirm from the new address. OK?
> 2. The old address will get a warning. Where should "This wasn't me" lead: your support email?
> 3. Does anything else use the email, such as billing or a newsletter?

## 11. Examples: correct behavior

**Resend a login code**

| Time | Action | Result |
|---|---|---|
| 10:00 | User requests a code, gets `482913` | Active |
| 10:02 | User clicks "Resend", gets `175604` | `482913` is revoked |
| 10:03 | User types `482913` | Rejected: "Use the latest code we sent" |
| 10:03 | User types `175604` | Logged in, code consumed |
| 10:04 | Same code typed again | Rejected |

**Guessing and resending:** 5 wrong attempts kill the code. A new one can be requested after the cooldown, but the account still has an overall cap (for example 15 wrong attempts per hour). Then it must wait.

**Two reset emails:** the user clicks "Forgot password" twice. Only the link in the second email works. The first shows "This link is no longer valid" and a button to request a new one.

**Stolen session:** someone is logged in to Anna's account on another device. Anna resets her password. That session ends on its next request.

**Email scanner:** a mail filter opens the magic link before the user does. Nothing is consumed, because only the "Confirm sign in" button (POST) uses the token.

**Double click:** two requests use the same link at once. One succeeds, the other gets "already used".

**Email change:** a reset link was sent to `old@example.com`, then the email is changed to `new@example.com`. The old link no longer works.

## 12. Examples: messages

| Situation | Bad | Good |
|---|---|---|
| Forgot password | "Email not found" | "If an account exists for this address, we sent a link. It expires in 30 minutes." |
| Wrong login | "Wrong password" | "Incorrect email or password." |
| Old code | "Error 401" | "This code is no longer valid. Use the latest one or request a new one." |
| Resend | "Sent" | "New code sent. Previous codes no longer work." |
| Too many tries | "Blocked" | "Too many attempts. Try again in 15 minutes." |

**Login code email**

> Subject: Your sign-in code
>
> Your code is **175604**. It expires in 10 minutes and replaces any earlier code.
> If you didn't try to sign in, ignore this email. Never share this code.

**Password changed email**

> Subject: Your password was changed
>
> Your password was changed on 22 December 2026 at 10:15 (CET), and other devices were signed out.
> If this wasn't you, contact support@example.com now.

## 13. Final output and diagram

Finish with a short summary: what you built or fixed, the choices made, the tests run and what is still open.

If the person asked for a diagram, add it after the summary:

- **ASCII:** inside a code block, narrow enough to read on a phone.
- **Drawing in chat:** use the visual or diagram feature of your chat (for example Mermaid). If you have none, use ASCII and say so.
- Show the success path, the errors (expired, used, wrong) and what gets revoked.
- Draw what was actually built. Mark anything not implemented as "TODO".
- Use the person's language. If they said no, do not add it.

**Example: forgot password**

```
[Login]
   |  "Forgot password?"
   v
[Enter email]      same message for any email
   |
   v
[Email link]       30 min, single use, old links revoked
   |
   v
[Open link] --- expired or used ---> [Ask new link]
   |  valid
   v
[New password]
   |
   v
[Revoke sessions, codes, links]
   |
   v
[Notify by email] --> [Login]
```

**Example: login code**

```
[Enter email]
      |
      v
[Send code] <--------------------+
      |  old code revoked        |
      v                          |
[Type code] -- expired/5 wrong --+  (resend after 60 s)
      |    \
      |     +-- wrong --> try again
      | correct
      v
[Logged in]   code consumed, new session
```

## Credits

https://github.com/waybetterui
