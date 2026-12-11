# NMU Program Operations – Sponsor Handoff

Updated December 11, 2026 · Shared with NMU as a Google Doc.

## Overview

NMU receives a web app that plans and tracks swim programs, plus everything needed to run it on NMU's own accounts. Staff pick a template and a start date, and the app creates every task with an owner and a due date. All data stays in NMU's Airtable; the app has no database of its own.

NMU receives three things:

- **The code** in a GitHub repository, with step-by-step setup instructions in its README.
- **An Airtable base** to copy. It has every table and field the app needs, filled with NMU's sample data as examples.
- **This document:** the accounts to create, what they cost, who can help, and what to check before staff start using the app.

Before real use, NMU replaces the sample data with its own: the real steps for all four templates, job roles, sites, regions, instructors and staff accounts.

## Accounts and services

The app needs three accounts, all owned by NMU. Create each one with a shared NMU address (for example, tech@nomoreunder.org) rather than a personal or student account, so access doesn't leave with one person.

| Service | What it does | How NMU sets it up | Who should have access |
| --- | --- | --- | --- |
| **GitHub** | Stores the code | Create an NMU account or organization. Ask the student team to transfer the repository, or fork it into NMU's account. | One or two staff, plus any developer NMU hires later |
| **Railway** | Runs the app on the web | Create an NMU account, choose **Deploy from GitHub repo**, and add the settings listed in the README. | The same one or two staff |
| **Airtable** | Stores all the data | Copy the shared base into NMU's workspace, then create an access token for the app. | Staff who edit data directly in Airtable |

Staff who only use the app don't need GitHub, Railway or Airtable accounts. An admin creates their app accounts on the app's **Admin settings** page.

### Where credentials go

| Credential | Where it is stored | Who can see it |
| --- | --- | --- |
| Airtable access token | Railway → Variables (`AIRTABLE_API_KEY`) and NMU's password manager | Whoever manages Railway |
| First admin's email and password | Railway → Variables (`NMU_ADMIN_EMAIL`, `NMU_ADMIN_PASSWORD`) | Whoever manages Railway. Change the password in the app after the first sign-in. |
| Sign-in secret | Railway → Variables (`NMU_SESSION_SECRET`) | Whoever manages Railway |
| Staff passwords | Nowhere in readable form. Airtable keeps only a scrambled version (hash). | No one |

Never put a credential in the code, in GitHub, in an email or in a chat. If one is shared by mistake, replace it: create a new Airtable token, or change the Railway variable.

## Ongoing costs

Expect about **$17–$29 a month** to start: Railway Hobby ($5) plus one Airtable Team seat ($12 with the nonprofit discount, $24 without). Exact costs depend on how much the app is used. Prices checked on 2026-12-07.

| Service | Plan we recommend | Cost | Why |
| --- | --- | --- | --- |
| **Railway** (hosting) | Hobby | $5/month, which includes $5 of usage. You pay more only if usage goes over. | A small app like this should stay near $5. The Free plan ($1 of usage, app sleeps when idle) is too small. Pro ($20/month) is only needed to add other people to the Railway workspace. |
| **Airtable** (data) | Team | $24 per editor per month, or $12 with Airtable's nonprofit discount (50%) | The Free plan is too small: it allows 1,000 records per base and 1,000 API calls a month. One program from the sample template alone adds 141 tasks, and the app makes many API calls. Team allows 100,000 API calls a month. |
| **GitHub** (code) | Free | $0 | Enough for one private repository. |
| **AI or other services** | None | $0 | The app doesn't call any AI or paid service, so there are no token costs. |

Only people who edit data inside Airtable need an Airtable seat. At minimum that's one seat: the account that owns the app's access token. Staff who only use the app don't need one.

**Airtable API calls.** The app reads Airtable whenever someone has it open, so the 100,000-call monthly allowance can run out with heavy daily use. If it does, Airtable doesn't stop the app; it slows Airtable requests to 2 per second until the next month, so pages load more slowly. To use fewer calls, raise the Railway variable `NMU_AIRTABLE_CACHE_MS` (for example, to `60000`, one minute); edits made directly in Airtable then take up to a minute longer to appear in the app. Check **Airtable → workspace settings → Usage** during the first weeks.

Sources: [Railway pricing plans](https://docs.railway.com/reference/pricing), [Railway bill explained](https://docs.railway.com/reference/pricing/understanding-your-bill), [Airtable API call limits](https://support.airtable.com/docs/en/managing-api-call-limits-in-airtable), [Airtable nonprofit discount](https://support.airtable.com/hc/en-us/articles/360008649233-Nonprofit-and-educational-plans-FAQs), [Airtable plans](https://support.airtable.com/docs/airtable-plans).

## Future support and showcase

Joshua and Hyein are willing to answer handoff questions after the course ends; they will share contact details with NMU directly. No support period or response time is promised. For anything about the code, start with the README in the repository.

| Name | Can help with |
| --- | --- |
| Joshua | Deployment on Railway, the Airtable base, testing |
| Hyein Hwang | The app's features and code, templates, security |

**Showcase:** Our team won't take part in the showcase. We acknowledge the invitation; participation is optional.

## Security

The app is built so that only signed-in staff can see NMU's data, and each person can only do what their role allows. Before staff start using it, NMU should complete the checklist below.

### Before going live

- [ ] All three accounts (GitHub, Railway, Airtable) belong to NMU and use a shared NMU address with two-step verification turned on.
- [ ] No student still has access to NMU's GitHub repository, Railway project or Airtable base.
- [ ] The Airtable token was created by NMU, gives access to **only** the app's base, and has only the read and write permissions listed in the README.
- [ ] In Railway, `NMU_AUTH_MODE` is `required`, so everyone must sign in.
- [ ] `NMU_SESSION_SECRET` is a new long random value made by NMU, not one from the student project.
- [ ] After the first sign-in, the admin changed the password from the one in Railway.
- [ ] The sample people and test data are gone from Airtable, and each real staff member has their own account with the lowest role they need.
- [ ] The app opens only over `https://` (Railway does this by default).
- [ ] GitHub's secret scanning is on for the repository, and it reports no secrets.

### How we reviewed security

We reviewed the app against the [OWASP Top 10 (2025)](https://top10.owasp.org/2025/0x01_2025-About_OWASP/), the standard list of the most critical web application risks. For each category we checked the code (`server.js`, `airtable-store.js`, `public/app.js`) and, where possible, wrote automated tests that run on every change (39 tests, all passing on 2026-12-10). The **Status** column says whether the risk is handled or still open.

| OWASP 2025 category | What the app does | How we checked | Status |
| --- | --- | --- | --- |
| [A01 Broken Access Control](https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/) | Deny by default: every `/api/` route requires a valid session, and the server checks the role (Admin, Program Manager, Employee) and program membership on every request, not just in the UI. Records outside a person's access return 404 rather than revealing they exist. | Tests call each restricted route as each role (for example, an employee removing a task, editing a template or creating an account) and confirm it is refused. | Handled |
| [A02 Security Misconfiguration](https://top10.owasp.org/2025/A02_2025-Security_Misconfiguration/) | Sign-in is forced on when `NMU_AUTH_MODE=required` or `NODE_ENV=production`. Secrets come only from environment variables; `.env` is git-ignored. Browser requests are limited to the app's own origin. | Code review of the start-up settings; deployment checklist above. | Handled. Every response sends Content-Security-Policy, X-Frame-Options: DENY, X-Content-Type-Options: nosniff, Referrer-Policy and HSTS headers (checked in a browser on 2026-12-10). |
| [A03 Software Supply Chain Failures](https://top10.owasp.org/2025/A03_2025-Software_Supply_Chain_Failures/) | The server has **no npm dependencies**; it uses only Node.js 22 built-in modules, and the front end loads no third-party scripts. | Checked `package.json` (no dependencies) and `index.html` (no external scripts). | Handled. Keep Node.js updated on Railway. |
| [A04 Cryptographic Failures](https://top10.owasp.org/2025/A04_2025-Cryptographic_Failures/) | Passwords are stored as salted **scrypt** hashes (16-byte random salt, 64-byte key) and compared in constant time. Sessions are **HMAC-SHA256**-signed tokens. Cookies are `Secure`, and Railway serves the app only over HTTPS. | Code review of the hashing and signing functions. | Handled |
| [A05 Injection](https://top10.owasp.org/2025/A05_2025-Injection/) | All user text is HTML-escaped (`escapeHtml`) before it is shown, so it can't run as script (XSS). Links must start with `http:` or `https:`. Airtable is reached only through its REST API with fixed field names; user input is never placed in Airtable formulas. | Code review of every place user text is displayed or sent to Airtable. | Handled |
| [A06 Insecure Design](https://top10.owasp.org/2025/A06_2025-Insecure_Design/) | Safe defaults built in: no public sign-up, least-privilege roles, deleted programs go to a trash, removed tasks are kept, and the app refuses to write Airtable formula and lookup fields. | Tests cover trash, restore, permanent delete permissions and the formula-field write guard. | Handled |
| [A07 Authentication Failures](https://top10.owasp.org/2025/A07_2025-Authentication_Failures/) | Passwords need 12+ characters. After 8 failed sign-ins, sign-in is blocked for 15 minutes. Sessions expire after 7 days; changing a password or signing out ends existing sessions. Disabled accounts can't sign in. | Tests cover sign-in, accounts and password changes; code review of the rate limit, session expiry and disabled accounts. | Partly: no multi-factor sign-in or password reset; the failed-attempt count resets when the server restarts. |
| [A08 Software or Data Integrity Failures](https://top10.owasp.org/2025/A08_2025-Software_or_Data_Integrity_Failures/) | Session tokens are signed, so a changed cookie is rejected. Changes must come from the app's own site (origin check). Every write goes through server-side validation; uploads are capped at 5 MB and JSON bodies at 1 MB. | Code review; tests send invalid input and check it is refused. | Handled |
| [A09 Security Logging and Alerting Failures](https://top10.owasp.org/2025/A09_2025-Security_Logging_and_Alerting_Failures/) | Program changes are recorded in the Airtable **Activity Log** (who, what, when). Server errors are written to Railway's logs. | Code review. | Open: failed sign-ins and permission denials aren't logged or alerted on. |
| [A10 Mishandling of Exceptional Conditions](https://top10.owasp.org/2025/A10_2025-Mishandling_of_Exceptional_Conditions/) | One error handler catches every failure and returns a clear status (400, 403, 404, 413, 429, 502, 503). Airtable rate limits are retried automatically, and a failed program creation removes what it had written. | Tests cover Airtable rate-limit retries and missing fields. | Handled. Unexpected and Airtable errors return a generic message; the details go only to the server log. |

### Review record

| Item | Detail |
| --- | --- |
| Reviewer | Hyein Hwang (student team). She also built much of the app, so this is not an independent review. |
| Date and version | 2026-12-10, `main` at commit `8f41b4e` |
| Scope | Server (`server.js`, `airtable-store.js`, `airtable-client.js`), front end (`public/`), Railway settings and Airtable token scopes. Not in scope: Airtable's and Railway's own security, and a penetration test. |
| Fixed and retested | A02 security headers and A10 error messages: fixed in commit `1dd13b1`, checked in Chrome and by the test suite (39 passing). |
| Open findings | **Medium:** no password reset or multi-factor sign-in (A07). **Low:** failed sign-ins aren't logged or alerted on (A09); the sign-in lockout resets on restart (A07). |
| Recommendation | **Go** for NMU staff and program planning data once the checklist above is complete. Before storing participant or family personal information, NMU should add multi-factor sign-in or have an outside reviewer assess the open findings. |
| Risk accepted by | NMU, at handoff (see Handoff acceptance) |

### Known limits

- **No formal security audit.** This review was done by the student team; it isn't a professional penetration test.
- **No password reset.** A person who forgets their password can't reset it in the app yet.
- **Sign-in limits reset on restart.** The count of failed sign-ins is kept in memory and clears when Railway restarts the app.
- **No sign-in alerts.** Failed sign-ins and refused requests aren't logged or reported to anyone (OWASP A09). Railway's logs show server errors only.
- **Airtable editors bypass the app's roles.** Anyone with edit access to the base in Airtable can change any data directly, so keep that group small.

## Handoff acceptance

NMU confirms that it controls the GitHub repository, the Airtable base and token, the Railway service, billing and all credentials; can sign in as its own administrator; and has reviewed the security checklist and known limits.

| Item | Detail |
| --- | --- |
| NMU contact and owner |  |
| Handoff date |  |
| Accepted by |  |

Related links: [code and README](https://github.com/jokingkingsley/Glass-Group-NMU) · [testing instructions](https://github.com/jokingkingsley/Glass-Group-NMU/blob/main/TESTING-INSTRUCTIONS.md) · [test site](https://glass-group-nmu-production.up.railway.app). The Airtable base invite is sent to NMU privately, because it grants access.
