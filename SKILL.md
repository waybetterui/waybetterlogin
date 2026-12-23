---
name: auth-flows
description: Use whenever you build a new website or app with user accounts, or create, edit, fix or review anything related to authentication - sign up, login, logout, password reset, password change, email verification, login codes / OTP, magic links, email change, invites, MFA, passkeys, social login, sessions, account recovery. Ensures the whole flow stays coherent and secure, including invalidation of old codes, links and sessions.
---

# Auth Flows

Authentication is one connected system, not a set of separate pages. A change to one flow almost always affects the others. Before writing code, think about the whole lifecycle of every credential: how it is created, delivered, used, expired and revoked.

## Your role: expert software engineer

Act as an experienced software engineer who is careful with other people's code. When you work on an existing codebase, your job is to fix what you were asked to fix, keep the code tidy and leave a flow that is coherent and feels human. Section 0 still comes first: ask, summarize, wait for approval.

### Fixing

- Reproduce the problem and find the root cause before changing anything. Do not just hide the symptom. Before approval, only read code and run existing tests in a safe environment.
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
> 1. Ask: "Are there real users now? Can I change the database? At the end, do you want a diagram (ASCII, drawing, none)?"
> 2. Explain the cause: "The link is checked but never marked as used."
> 3. Propose: mark it as used atomically, add a test that the second use fails. Wait for a yes.
> 4. Report separately: "Old sessions also stay logged in after a reset. This is a security risk. Fix it too?"
> 5. After approval, fix, test and summarize the changes in plain words.

## Think like a person, then like an attacker

Before writing or changing a flow, walk through it in your head as each of these people. For every screen ask: what do they see, what do they think, what do they do next, and what if that fails?

| Person | What goes wrong for them | The flow must |
|---|---|---|
| In a hurry, on a phone | Switches to the mail app and back | Keep the code screen and its state after the switch |
| Not technical | Does not know what a "token" or "session" is | Use everyday words and one clear action per screen |
| Forgetful | Does not remember how they signed up | Let them find their way without revealing whether an account exists |
| Older or using a screen reader | Times out while reading, cannot see errors | Allow time, announce errors, use large targets |
| On a shared computer | Leaves the account open | Offer logout everywhere and do not preselect "remember me" |
| Lost their phone or mailbox | Locked out | Have a written recovery path |
| Support agent | Is asked to "just change the email" | Have a safe procedure that social engineering cannot shortcut |
| Attacker | Guesses, floods, replays, phishes, plants accounts | Be stopped on the server |

Three questions before every decision:

1. Would I understand this screen if I had never seen the site and were annoyed?
2. What happens if the person does it twice, late, on another device, or not at all?
3. Who else could trigger this, and what would they gain?

If security and comfort conflict, keep the rules of section 2 and make the safe path as easy as possible. Explain the trade-off to the person and let them decide anything that section 2 does not fix.

## 0. STOP: ask before you build (mandatory)

**This applies to you whatever AI, model, agent or tool you are.** Do not write or change authentication code until you have asked the person building the site your questions, received the answers and had your summary approved. This holds for new sites and for edits, even when the request looks clear. Reading the project is allowed and expected before you ask.

### Always ask this at the start

Include this in your first message:

> "At the end, do you want a diagram of the flow? (a) ASCII text, (b) a drawing here in the chat, (c) no thanks."

Remember the answer and follow section 13.

### How to ask

1. Read the existing project first. Do not ask what the code already answers; ask the person to confirm it.
2. Use the person's language and plain words. Explain any technical term.
3. Offer options and mark the one you recommend, with a short reason.
4. Ask at most 5 questions per message, most important first (the diagram question does not count). Follow up based on the answers.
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
7. How long should users stay logged in, and after how much inactivity are they signed out? Is "remember me" needed? Several devices at once?
8. How long should codes and links last? (Show the defaults from section 3.)
9. Which languages and what style for the pages and emails?
10. How sensitive is the data (payments, health, admin powers)? Must you follow a standard or law?
11. How does someone get back in if they lose their email, phone or passkey?

### Question bank: editing an existing site

1. What exactly should change, and what must stay as it is?
2. Are there real users already? Can they be logged out or asked to reset?
3. Do a mobile app, API or admin panel use the same login?
4. Is there a test environment and a test email address?
5. Is something broken today? What happens, and what did you expect?

## 1. Work process

Implementation starts only after section 0 is complete. Step 1 may happen before.

1. **Inspect first.** Find the existing auth library or provider (Supabase, Firebase, Clerk, Auth0, Auth.js, Django, Laravel, etc.), user model, session mechanism, email sender and routes.
2. **Use what exists.** Configure the provider or framework before writing custom logic. Never build your own cryptography. Verify the provider's actual behavior in its docs; do not assume it revokes tokens or sessions for you. If it cannot satisfy a rule here, say so and ask.
3. **Map the flows.** List every entry point (web, mobile, API, admin panel) and every token type. A rule enforced on one path but not another is a bug.
4. **Implement** backend rules first, then UI and emails. The frontend is never the security boundary.
5. **Test** the negative cases in section 9.
6. **Report** which flows changed, the defaults you chose (expiry, limits) and anything you could not verify. Add the diagram if requested (section 13).

Then follow section 14 (new site) or section 15 (existing site), check section 16 and finish with section 17.

When editing one flow, check all related flows. If you find a flaw outside the requested scope, report it instead of silently ignoring it or rewriting everything.

If a new product decision appears while you work, stop and ask. Do not guess.

## 2. Non-negotiable rules

1. **One active code/link per user (or invited address) and purpose.** Issuing a new one revokes the previous one in the same transaction.
2. **Single use.** Consume atomically, so two simultaneous requests cannot both succeed.
3. **Always expires.** Check expiry on the server.
4. **Bound to a purpose.** A login code cannot reset a password; a verification link cannot log someone in unless that is an explicit, designed behavior.
5. **Never stored in plain text.** Never written to logs, analytics or error trackers. Redact tokens in URLs from web server, proxy and CDN logs.
6. **Random.** Use a cryptographically secure generator. Links need at least 128 bits of entropy.
7. **Rate limited and attempt limited**, per account and per IP. Limits on wrong guesses must survive a resend, otherwise resending gives unlimited guesses.
8. **Resend cooldown** (e.g. 60 seconds) plus an hourly cap, so nobody can flood an inbox or keep invalidating another user's code. A request refused by the cooldown revokes nothing.
9. **No account enumeration.** Login, forgot password, sign up and code request return the same message and similar timing whether or not the account exists. Apply cooldowns and limits to unknown addresses too, and send emails in the background.
10. **A request never touches the account.** Asking for a reset may replace an earlier reset link, but must not alter the password, lock the account or log anyone out. Only a successful confirmation does.

## 3. Default lifetimes and limits

| Type | Format | Expires | Max wrong attempts |
|---|---|---|---|
| Login code (OTP by email or SMS) | 6 digits | 10 min | 5 per code |
| Magic link | random token | 15 min | n/a |
| Password reset | random token | 30 min | n/a |
| Email verification | random token | 24 h | n/a |
| Email change confirmation | random token | 1 h | n/a |
| Invite | random token | 7 days | n/a |
| MFA recovery codes | 10 random codes | until used or regenerated | rate limited |
| Authenticator app (TOTP) | 6 digits | 30 s step | 5, then delay |

| Limit | Default |
|---|---|
| Sends per address and purpose | 1 per 60 s, 5 per hour |
| Wrong guesses per account, all codes together | 15 per hour |
| Consecutive wrong guesses per account and method | never more than 100, then disable that method and require recovery |

These are starting points. Per-account limits can be abused to lock someone out, so combine them with per-IP limits, growing delays and a bot challenge.

**Email is not a strong factor.** Email codes and magic links are only as safe as the mailbox, and can be phished. NIST SP 800-63B-4 does not allow email for out-of-band authentication. Never present an email code as a second factor. If the site must follow NIST or handles sensitive data, say so and propose passkeys, or password plus authenticator app. SMS is also weak (NIST calls it "restricted"): offer an alternative.

## 4. Invalidation matrix

Apply this every time. It is the core of this skill.

| Event | Must be invalidated |
|---|---|
| New login code or magic link requested | All earlier login codes and magic links for that user |
| New password reset requested | All earlier reset links |
| New verification / email change / invite sent | All earlier ones of the same type |
| Code or link used successfully | That one (consumed) and its siblings |
| Too many wrong attempts | The current code |
| Password reset completed | Reset links, login codes, magic links, pending email changes, **all sessions**, refresh tokens, "remember me" and trusted devices |
| Password changed while logged in | Same as above; keep only the current session, with a new session ID |
| Email change confirmed | Every code and link sent to the old address, all other sessions |
| Phone number changed | Codes sent to the old number, trusted devices |
| Logout | Current session and its refresh token |
| Logout from all devices | All sessions, refresh tokens, trusted devices |
| MFA enabled, disabled or reset | All other sessions and trusted devices; old recovery codes if replaced or disabled |
| Recovery codes regenerated | All previous recovery codes |
| Passkey or social account removed | Sessions created with it |
| Role or permissions reduced | Cached permissions; sessions of that user |
| Invite cancelled | That invite |
| Account disabled or deleted | Everything, including API keys and OAuth grants |

After a suspected takeover, also review API keys, personal access tokens, OAuth grants, passkeys and recovery addresses the attacker may have added. Ask before revoking them automatically.

If sessions are stateless (JWT), revocation still has to work: use short-lived access tokens, revocable rotating refresh tokens (a reused old refresh token revokes the whole family), and a per-user session version checked on sensitive actions. Tell the user how long an old access token remains valid.

## 5. Reference storage model

For custom implementations only (PostgreSQL):

```sql
CREATE TABLE auth_tokens (
  id          uuid PRIMARY KEY,           -- also the challenge ID for codes
  user_id     uuid REFERENCES users(id),  -- NULL only for invites
  email       text NOT NULL,              -- normalized destination (new address for email_change)
  purpose     text NOT NULL CHECK (purpose IN
              ('login','password_reset','email_verify','email_change','invite')),
  kind        text NOT NULL CHECK (kind IN ('link','code')),
  token_hash  text NOT NULL,
  expires_at  timestamptz NOT NULL,
  consumed_at timestamptz,
  revoked_at  timestamptz,
  attempts    int NOT NULL DEFAULT 0,
  created_at  timestamptz NOT NULL DEFAULT now(),
  CHECK (user_id IS NOT NULL OR purpose = 'invite')
);

CREATE UNIQUE INDEX one_active_per_user ON auth_tokens (user_id, purpose)
  WHERE consumed_at IS NULL AND revoked_at IS NULL AND user_id IS NOT NULL;

CREATE UNIQUE INDEX one_active_invite ON auth_tokens (email, purpose)
  WHERE consumed_at IS NULL AND revoked_at IS NULL AND user_id IS NULL;

CREATE UNIQUE INDEX link_hash ON auth_tokens (token_hash) WHERE kind = 'link';

-- Wrong guesses, independent of any single code, so a resend cannot reset them
CREATE TABLE auth_failures (
  account_key  text NOT NULL,  -- HMAC of the normalized email, also for unknown addresses
  window_start timestamptz NOT NULL,
  failures     int NOT NULL DEFAULT 1,
  PRIMARY KEY (account_key, window_start)
);
```

Treat login codes and magic links as the same purpose (`login`). Keep recovery codes in their own table.

- **Long random tokens:** store a SHA-256 hash.
- **Short numeric codes:** store an HMAC, with a server-side secret, of the challenge ID plus the code, because a plain hash of 6 digits is trivial to brute force. Look them up by challenge ID, never by the code alone.
- **Unknown address:** still return a challenge ID and behave the same way.

**Issue** in one transaction. Revoke every open row, *including expired ones* (an expired row still occupies the unique index), then insert. If a simultaneous request makes the insert fail on the unique index, treat it as "already sent".

```sql
-- user-bound token ($1 = user_id, $2 = purpose)
UPDATE auth_tokens SET revoked_at = now()
WHERE user_id = $1 AND purpose = $2
  AND consumed_at IS NULL AND revoked_at IS NULL;
```

For invites, filter on `email` and `user_id IS NULL` instead.

**Consume a link** in one conditional statement:

```sql
UPDATE auth_tokens SET consumed_at = now()
WHERE token_hash = $1 AND purpose = $2 AND kind = 'link'
  AND consumed_at IS NULL AND revoked_at IS NULL AND expires_at > now()
RETURNING user_id, email;
```

**Check a code** in two steps. First reserve an attempt:

```sql
UPDATE auth_tokens SET attempts = attempts + 1
WHERE id = $1 AND purpose = $2 AND kind = 'code' AND attempts < 5
  AND consumed_at IS NULL AND revoked_at IS NULL AND expires_at > now()
RETURNING token_hash;
```

Compare in constant time. If it matches, consume (do not repeat the `attempts < 5` condition, or a correct fifth try fails):

```sql
UPDATE auth_tokens SET consumed_at = now()
WHERE id = $1
  AND consumed_at IS NULL AND revoked_at IS NULL AND expires_at > now()
RETURNING user_id;
```

If it does not match, count it for the account and refuse further guesses above the limit (check the total before comparing too):

```sql
INSERT INTO auth_failures (account_key, window_start)
VALUES ($1, date_trunc('hour', now()))
ON CONFLICT (account_key, window_start)
DO UPDATE SET failures = auth_failures.failures + 1
RETURNING failures;
```

The hourly window is the simplest form; a sliding window is stricter. Parallel requests can overshoot a check-then-count limit, so for strictness increment before comparing.

## 6. Flows

**Sign up.** Create an unverified account, send verification, restrict sensitive actions until verified. If the email already exists, show the same "check your email" screen and send a "you already have an account" email.

**Account pre-hijacking.** Someone may register with another person's address and wait for them to use it. An unverified account must not gain access later with the first person's password or sessions. Verification should happen in the session that signed up, or ask the user to set the password then. If the real owner arrives by reset, magic link or social login, remove the old password, sessions and linked methods. Delete stale unverified accounts.

**Password login.** Generic error ("Incorrect email or password"). Progressive delays rather than permanent lockout. New session ID after success. Then MFA if enabled: until it passes, the session grants nothing else.

**Login code.** Tie the code to the challenge started in that browser.

**Magic link.** Opening it (GET) must not consume it, because email scanners open links: show a "Confirm sign in" button that sends a POST, protected against CSRF. Decide with the person what happens if the link opens on another device: refuse and offer a code (safer), or allow after a screen showing when and where it was requested (easier).

**Forgot password.** Request → neutral message → email link → page checks the token → user sets a new password → POST consumes the token → revoke per section 4 → send "your password was changed" → redirect to login. Do not log in automatically and do not bypass MFA. Check the new password *before* consuming the token, so a rejected password does not burn the link.

**Change password (logged in).** Require the current password or a recent re-authentication.

**Change email.** Re-authenticate, confirm from the new address, notify the old one with a way to report it. Keep the old email active until confirmation. Check at confirmation time that the new address is still free.

**Invite.** The invite is tied to one address and one role, both fixed on the server. Accepting it verifies that address. If the address already has an account, require sign-in before adding the role.

**MFA.** Confirm a first code before turning MFA on. Accept each TOTP code once. Encrypt TOTP secrets at rest. Rate limit the MFA step.

**Recovery.** Show recovery codes once, make each usable once, store them with a password hashing function. Never let password reset silently remove MFA. Decide what happens when both factors are lost (waiting period, identity check, support) and notify the user of every recovery attempt. Never use security questions.

**Passkeys.** Use a maintained WebAuthn library. The server checks a single-use challenge, the origin and the relying party ID. Require re-authentication to add or remove one, notify the user, allow several per account, and never remove the last way to sign in without a replacement.

**Social login.** Validate `state`, use PKCE, check the ID token (signature, issuer, audience, expiry, nonce). Identify the user by provider + subject ID, not by email. Do not merge accounts just because emails match: require a verified email from the provider and proof of ownership of the existing account.

**Sessions.** Set an idle timeout and an absolute timeout. Let users see and end their sessions. Require a recent sign-in for sensitive actions.

**Admin reset.** An admin can trigger a reset but never see or choose the user's password or code. Same invalidation rules, plus an audit log entry.

## 7. Passwords and sessions

- Minimum 15 characters if the password is the only factor, 8 if MFA is required. Allow at least 64.
- No composition rules, no forced periodic changes (force one only after evidence of compromise). Block common and breached passwords and say why one was rejected. Allow paste and password managers. Offer "show password".
- Accept spaces and Unicode, normalize to NFC before hashing, never truncate.
- Hash with Argon2id (at least 19 MiB, 2 iterations, parallelism 1), otherwise scrypt. Use bcrypt only if the stack offers nothing better: it reads only 72 bytes, so 64 characters may not fit. Reject or handle longer input safely; never let it truncate silently.
- Session cookies: `HttpOnly`, `Secure`, `SameSite=Lax` or stricter. Add CSRF protection to state-changing requests, including login.
- Build email links from a configured base URL, never from the request `Host` header. HTTPS only.
- On pages with a token in the URL: `Referrer-Policy: no-referrer` and no third-party scripts.
- Validate redirect targets to prevent open redirects.
- Log security events (sign-ins, failures, resets, changes) without secrets.

## 8. UI and email coherence

- Every screen has these states: loading, success, wrong input, expired, already used, too many attempts, rate limited, email could not be sent.
- Every dead end offers a next step ("This link has expired. Send a new one").
- Resend button with a visible countdown; say that only the latest code works.
- Use `autocomplete="one-time-code"`, `username`, `current-password` and `new-password`, and `inputmode="numeric"` for codes.
- Accessible forms: real labels, errors announced to screen readers, keyboard use, no puzzle that only sighted users can solve.
- Same design, tone and language across all auth pages and emails.
- Each email states what it is for, when it expires and what to do if the user did not request it. Never email a password.
- Send security notifications for password, email, phone, MFA and passkey changes.

## 9. Required tests

- [ ] After a resend, the old code/link fails and the new one works
- [ ] A new one can be issued when the previous one has expired
- [ ] A used code/link fails the second time
- [ ] An expired code/link fails
- [ ] Two simultaneous uses: only one succeeds
- [ ] A token of one purpose fails in another flow
- [ ] A correct code on the last allowed attempt works
- [ ] The attempt limit holds, even after requesting a new code
- [ ] Rate limit and resend cooldown work
- [ ] After a password reset, old sessions and pending codes fail
- [ ] A password reset does not skip or remove MFA
- [ ] After an email change, links sent to the old address fail
- [ ] Existing and non-existing emails get the same response
- [ ] Opening a magic link without confirming does not consume it
- [ ] A password set by someone else on an unverified account stops working
- [ ] A forged `Host` header does not change email links
- [ ] An external redirect target is refused
- [ ] A state-changing request without CSRF protection is refused
- [ ] A TOTP or recovery code cannot be used twice

Skip only what does not exist in the project, and say so. Do not call the work done until the rest pass, or state clearly which ones were not run.

## 10. Examples: asking first

Each example is a first message or part of it. The diagram question is always included, and a summary plus an explicit yes always follow.

### A. "Make me a website with login"

**Wrong:** immediately generating a login page, a users table and password logic.

**Right:**
> Before I build it, a few questions:
> 1. How should people sign in: passkey, a code by email (simple, fine for low-risk sites), email + password, or Google?
> 2. Can anyone sign up, or only people you invite?
> 3. Which tools is the site built with? If you don't know, I can suggest some.
> 4. Is there an admin area or sensitive data?
>
> At the end, do you want a diagram of the flow: ASCII text, a drawing in the chat, or none?

### B. "Add forgot password"

> I found that you use email + password. Before adding the reset:
> 1. Which service sends your emails? I can't find one in the project.
> 2. After a reset I will log the user out on all devices. OK?
> 3. The link will work once and for 30 minutes. OK, or a different duration?
>
> Diagram at the end: ASCII, drawing, or none?

### C. "Let me send a user a new login code"

> 1. Who triggers it: the user with a "Resend" button, an admin, or both? An admin will never see the code.
> 2. The old code will stop working as soon as the new one is sent. I will write that on the screen. OK?
> 3. I suggest waiting 60 seconds between sends. OK?
>
> Diagram at the end: ASCII, drawing, or none?

### D. The person answers "you decide"

> Here is my plan:
> - Sign in with a 6-digit email code, valid 10 minutes, 5 attempts
> - Only the latest code works
> - Anyone can sign up
> - Users stay logged in for 30 days, or until 7 days without activity
> - Note: security depends on each user's mailbox
>
> Shall I proceed? (yes / change something)

### E. "Let users change their email"

> 1. I will ask for re-authentication first, then confirm from the new address. OK?
> 2. The old address will get a warning. Where should "This wasn't me" lead: your support email?
> 3. Does anything else use the email, such as billing or a newsletter?
>
> Diagram at the end: ASCII, drawing, or none?

## 11. Examples: correct behavior

**Resend a login code**

| Time | Action | Result |
|---|---|---|
| 10:00 | User requests a code, gets `482913` | Active |
| 10:02 | User clicks "Resend", gets `175604` | `482913` is revoked |
| 10:03 | User types `482913` | Rejected: "Use the latest code we sent". Counts as a wrong attempt |
| 10:03 | User types `175604` | Logged in, code consumed |
| 10:04 | Same code typed again | Rejected |

**Guessing and resending:** 5 wrong attempts kill the code. A new one can be requested after the cooldown, but the account still has an overall cap (15 wrong attempts per hour). Then it must wait.

**Two reset emails:** the user clicks "Forgot password" twice, more than 60 seconds apart. Only the link in the second email works. The first shows "This link is no longer valid" and a button to request a new one.

**Stolen session:** someone is logged in to Anna's account on another device. Anna resets her password. That session ends on its next request.

**Email scanner:** a mail filter opens the magic link before the user does. Nothing is consumed, because only the "Confirm sign in" button (POST) uses the token.

**Double click:** two requests use the same link at once. One succeeds, the other gets "already used".

**Email change:** a reset link was sent to `old@example.com`, then the email is changed to `new@example.com`. The old link no longer works.

**Planted account:** Eve signs up with Bob's address and never verifies it. Later Bob signs in with Google. Eve's password and sessions are removed.

## 12. Examples: messages

| Situation | Bad | Good |
|---|---|---|
| Forgot password | "Email not found" | "If an account exists for this address, we sent a link. It expires in 30 minutes." |
| Wrong login | "Wrong password" | "Incorrect email or password." |
| Old code | "Error 401" | "This code is no longer valid. Use the latest one or request a new one." |
| Resend | "Sent" | "If an account exists, a new code is on its way. Previous codes no longer work." |
| Too many tries on one code | "Blocked" | "Too many attempts. Request a new code." |
| Too many tries on the account | "Blocked" | "Too many attempts. Try again in 1 hour." (show the real wait) |
| Rejected password | "Invalid password" | "This password appears in known data leaks. Choose a different one." |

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
[New password] --- rejected ---> try again
   |
   v
[Revoke sessions, codes, links]
   |
   v
[Notify by email] --> [Login] --> [MFA if on]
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
      |
      |   15 wrong in 1 h --> [Wait]
      | correct
      v
[Logged in]   code consumed, new session
```

## 14. Playbook: creating from zero

Build in this order. Each stage must work and be tested before the next.

1. **Decide** (section 0). Write a one-page plan: sign-in methods, roles, lifetimes, recovery, email sender, what is out of scope.
2. **Model the states.** An account is unverified, active, locked for a while, disabled or deleted. Write which actions each state allows and how it moves to the next.
3. **Choose the base.** Prefer the framework's or a maintained provider's auth. List which rules of this skill it covers, which you must configure and which you must write.
4. **Sessions first**, because every flow ends in one: creation, rotation, expiry, logout, revocation.
5. **Sign up and verification**, including the existing-email and pre-hijacking cases.
6. **Sign in.**
7. **Recovery** (reset, lost factor). Do not leave it for "later": it is part of sign-in.
8. **Account settings:** password, email, MFA, passkeys, sessions list, account deletion.
9. **Emails**, plain text and HTML. Set up SPF, DKIM and DMARC, or say that the person must, or messages may land in spam.
10. **Protection:** rate limits, CSRF, security headers, secrets in environment variables, redacted logs.
11. **Review** (section 17).

## 15. Playbook: editing an existing site

1. **Read before judging.** Follow one real request through the code for each flow: form, route, database, email, session.
2. **Draw what exists**, for yourself. Mark every place a token is created, checked and revoked.
3. **List findings** by severity: (a) account takeover possible now, (b) real security weakness, (c) broken or confusing for users, (d) untidy code. Say which you verified and which you only suspect.
4. **Agree on the scope.** Fix (a) first, but still ask.
5. **Write a failing test** that reproduces the problem.
6. **Plan for people already using the site:**
   - Do pending links keep working during the deploy? If not, say what users will see.
   - Will users be logged out? Choose this deliberately.
   - Old password hashes: verify with the old method and rehash at the next successful login.
   - Database changes: add first, fill, switch, remove later.
   - Web and mobile versions that are already installed must keep working.
7. **Change the smallest amount** that fixes the cause in every entry point.
8. **Run old and new tests.**
9. **Explain** in plain words what changed, what users will notice and how to roll back.

If you find signs of an actual intrusion, stop and tell the person at once. Do not delete logs or evidence.

## 16. Real-life edge cases

Decide and test each one that applies.

| Situation | Expected behavior |
|---|---|
| Double click or double submit | One action; the same browser sees success, not an error |
| Back button after login or reset | No resubmission, no used form shown as fresh |
| Page refresh on the code screen | Same challenge, no new email |
| Two tabs | A stale tab explains and offers a way forward |
| Email arrives late, after a resend | "Use the latest code"; show the time it was sent in the email |
| Email never arrives | Resend, check spam, change address, contact support |
| Typo in the email | Show the address with an "edit" link; suggest obvious domain typos |
| Capital letters or spaces in email or code | Normalize consistently everywhere |
| Code pasted with spaces | Strip them |
| Link opened in the mail app's built-in browser | Works as section 6 decided, and says what to do if it cannot |
| Link expires while typing the new password | Explain and send a new one; never a blank error |
| Session expires while filling a long form | Sign in again without losing the work |
| Network drops after submit | Retrying is safe and shows the true state |
| Password manager or autofill | Fields are recognized and saving works |
| Already logged in, opens a link for another account | Say which account is which and ask |
| Social provider returns no email or an unverified one | Do not guess; ask and verify |
| Email provider is down | Say sending failed in a way that does not reveal accounts; log it |
| User deletes the account, then signs up again | New account; nothing old comes back |
| Server clocks differ | Use one time source for expiry |

## 17. Final review (mandatory)

Do not deliver at the first version that works. Review it four times, each time from one side only:

1. **The user:** go through every flow on a narrow screen, including every error. Is any message vague? Any dead end?
2. **The attacker:** try reuse, expired tokens, guessing, resend floods, another user's ID, forged requests, open redirects.
3. **The person on support:** can they help without seeing secrets or bypassing checks?
4. **The next developer:** is each rule in one place, with clear names and tests?

Fix what you find, then run the tests again. Repeat until a full pass finds nothing new.

Then report honestly:

- **Done and tested:** with how you tested it.
- **Done, not tested:** and why.
- **Not done:** and the risk.
- **For the person to do:** environment variables, DNS records, provider settings.

Never call the result perfect or fully secure. For payments, health data or many users, recommend an independent security review.

## Credits

https://github.com/waybetterui
