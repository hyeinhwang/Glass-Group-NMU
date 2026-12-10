# Glass Group · NMU Program Operations

A web app for No More Under (NMU) to plan and run swim programs. Staff create a program from a template, and the app turns each template step into a task with an owner and a due date. The team then tracks those tasks through the program: status, deadlines, files and links, notes, messages and activity.

**Airtable is the system of record.** The app has no database of its own. It reads the Airtable base live and writes every change straight back to it, so people can work in Airtable and in the app at the same time.

- **Test deployment:** https://glass-group-nmu-production.up.railway.app (deployed by Railway from `main`)
- **Technical details of the code:** [`NMU Program Management/README.md`](./NMU%20Program%20Management/README.md)
- **Testing instructions:** [TESTING-INSTRUCTIONS.md](./TESTING-INSTRUCTIONS.md)
- **Role workflow test evidence:** [ROLE-WORKFLOW-TEST-RESULTS.md](./ROLE-WORKFLOW-TEST-RESULTS.md)
- **Sponsor handoff report:** [SPONSOR-HANDOFF-DRAFT.md](./SPONSOR-HANDOFF-DRAFT.md) (copy into a shared Google Doc before sending to the sponsor)
- **Team handoff tasks:** [HYEIN-HANDOFF.md](./HYEIN-HANDOFF.md)

Contents: [What the app does](#what-the-app-does) · [How the system is built](#how-the-system-is-built) · [How we built it with AI](#how-we-built-it-with-ai) · [Deploying on NMU's own accounts](#deploying-on-nmus-own-accounts) · [Environment variables](#environment-variables) · [Run locally](#run-locally) · [Working on the code](#working-on-the-code) · [Current status](#current-status)

## What the app does

| Page | What it's for |
|---|---|
| **Overview** | Active programs, tasks due this week, overdue tasks and overall completion (click a number to see the list), and the programs table. |
| **My tasks** | The signed-in person's tasks, with filters (due soon, overdue, blocked…), search and sorting. |
| **Programs** | Every program, with search, filters, CSV export and the Trash. Each program page has the tabs **Overview, Tasks, Timeline, Team, Activity and Resources**, plus **Add task**, **Adjust dates**, **Export** and **Move to trash**. |
| **Task details** | Status, owners (one or more), due date, priority, name and description, prerequisites, files and links, and notes. Managers can **Remove from program** (restorable from the Tasks tab). |
| **Schedule** | Every task deadline on a month/week calendar or a timeline, color-coded by program. |
| **Templates** | Edit a template's tasks: add or remove tasks, and set each one's name, details, how many days before or after the start it's due, priority, planning phase and who does it. Changes apply to programs created afterwards. |
| **Notifications** | Task assignments and program updates, and messages between teammates (send, reply, see what you sent). |
| **Airtable data** | Admins only: browse every table in the base (read-only) and check that all needed tables and fields exist. |
| **Settings** | Change your password. Admins also create accounts, choose roles and turn off access. |

Other behaviour:
- Creating a program from a template creates every task with an owner, due date and prerequisites. If the program starts sooner than the template expects, the early steps are fitted between today and the start date so nothing starts out overdue.
- Moving a program's start date shifts its open tasks' dates with it.
- A task can't be completed until its prerequisites are done; an admin can override this and give a reason.

## How the system is built

```
 Browser (staff)                Railway                          Airtable
┌──────────────────┐  HTTPS  ┌────────────────────────┐  REST API ┌──────────────────────┐
│ Front end        │ ──────▶ │ Back end               │ ────────▶ │ Database             │
│ public/          │ ◀────── │ server.js (Node.js 22) │ ◀──────── │ the shared base      │
│ HTML, CSS, JS    │  JSON   │ sign-in, permissions,  │  token    │ (Users, Session,     │
└──────────────────┘         │ API, date planning     │           │  Work, Steps, …)     │
                             └────────────────────────┘           └──────────────────────┘
```

| Part | What it is |
|---|---|
| **Front end** | A single page in `NMU Program Management/public/` (`index.html`, `app.js`, `styles.css`). Plain HTML, CSS and JavaScript: no framework and no build step. It talks only to our back end, never to Airtable directly. |
| **Back end** | `NMU Program Management/server.js`, a Node.js 22 web server with **no npm dependencies**. It serves the front end, signs people in, checks every permission, plans task dates from templates, and reads and writes Airtable. |
| **Database** | **Airtable only.** `airtable-store.js` turns Airtable records into programs and tasks; `airtable-client.js` handles the Airtable API (10 records per write, about 5 requests per second, automatic retries). Every table and field name is in `airtable-schema.js`. Nothing is stored on the server's disk. |
| **Hosting** | Railway runs `npm start` from the repository root and redeploys whenever `main` changes. |
| **Automations** | The team checked the final Airtable base and found no Airtable automations. The sponsor should confirm this remains true in the copied base. The app's own automatic behaviour runs inside the server when someone acts: generating tasks from a template, fitting dates to a short lead time, shifting dates when a start date moves, and sending in-app notifications. There are no scheduled jobs and no email. |

## How we built it with AI

**Tools**
- **Claude** (Anthropic), used through Claude Code: most of the code, tests and documentation in this repository.
- **GitHub Copilot:** used by a teammate while writing code in their editor.

The first prototype was generated with AI. It kept its own SQLite database and treated Airtable as a secondary copy that had to be synced by hand, which caused conflicts and drift. We removed SQLite and made Airtable the only data store.

**Rules we gave the AI agent**
- Airtable is the only place data lives. No local database and no second copy.
- Tokens and secrets go only in environment variables. Never in code, Git, the browser, or the chat.
- Never store a password. Store only a scrypt hash.
- Never commit `.env`.
- Never write Airtable's formula or lookup fields, and never delete or rename existing tables or fields.
- Don't claim an integration works unless it is implemented and tested.
- Run the full test suite after every change, and check UI changes in a real (headless) browser before committing.
- One change per branch, opened as a pull request. A teammate reviews and merges it; merging deploys.
- Explain results to the team in plain language.

People made the decisions. We reviewed every pull request, tested the app ourselves, and decided what to build from the RFP and NMU's feedback.

## Security status before production

The sponsor is interested in deployment, so treat this application as a **production candidate**. The student team has **not completed or documented an independent, comprehensive security review**. The application is not approved for real operational or participant data until the team arranges and documents a qualified review, required findings are fixed and retested, and the sponsor accepts the remaining risks.

The team should select a qualified reviewer and record the reviewer, date, exact commit and deployment configuration examined, scope, exclusions, evidence, findings, fixes, retest results, and remaining-risk decision. The review should cover:

- Authentication and account lifecycle: initial administrator setup, password storage and change, session-cookie flags and expiry, sign-out, account disablement, and sign-in protections.
- Authorization and data separation: every role's access through both the user interface and direct server requests, including access to another person's tasks, programs, messages, and administrator functions.
- Airtable and secrets: least-privilege token scopes limited to the sponsor's copied base, base sharing permissions, secrets only in Railway's protected Variables, and no secret in GitHub or browser code.
- Deployment and operations: HTTPS, sponsor ownership and administrator access, credential rotation, backup and restore, monitoring, and incident response.
- Findings and go-live decision: severity, evidence, owner, fix, retest result, and explicit decision about whether unresolved findings block launch and who accepts remaining risk.

The sponsor must own the GitHub repository, Railway service, Airtable base/token, billing, and credentials; use `NMU_AUTH_MODE=required` and a unique strong `NMU_SESSION_SECRET`; and verify the launch configuration. These setup checks do not replace the independent review.

Known limitations requiring explicit review include no password-reset flow, no email or calendar reminders, and sign-in attempt limits and revoked-session tracking held in server memory that reset on restart. Airtable is the system of record; the app does not provide a separate backup. The sponsor must decide on an independent backup/recovery process. Automated tests against the in-memory Airtable mock are useful evidence of expected behavior, but are not a penetration test or independent security review.

## Handoff status — December 9, 2026

### Done or prepared

- The team reports that the Airtable base is cleaned and has been checked for automations; none were found. The sponsor should confirm the copied base still has none.
- The latest code on `main` is `cbb5a5b` (Hyein's merged template-steps work). `npm test` was rerun on December 9, 2026: all 38 tests passed.
- A local role walkthrough was completed against disposable in-memory demo data. See [ROLE-WORKFLOW-TEST-RESULTS.md](./ROLE-WORKFLOW-TEST-RESULTS.md); it is not a substitute for sponsor/tester walkthroughs on Railway.
- Joshua reports that the sponsor-guide dry run was completed on December 9, 2026.
- Joshua reports that Administrator, Program Manager, and Employee role walkthroughs passed on the Railway test site on December 9, 2026. External Partner results were not reported; do not mark that role passed unless separately tested.
- The team test-site URL and clean Airtable handoff invite have been provided. The Airtable invite is shared privately, not stored in this public repository.
- Joshua confirmed on December 8, 2026 that the Railway test site uses a separate Airtable testing copy. Testers may save fictional test data there; do not use the clean sponsor handoff base for testing.

### Still to finish before calling the handoff complete

- **Hyein — items to close:** Review [HYEIN-HANDOFF.md](./HYEIN-HANDOFF.md), check the handoff docs for application-specific accuracy, and lead/complete the qualified security review with evidence, fixes, and retesting. Clarify External Partner test status if that role is in scope. Do not put credentials or sensitive findings in GitHub.
- **Joshua and team — handoff materials:** Merge this documentation update, copy the sponsor handoff report into a shared Google Doc, fill in sponsor ownership/acceptance details, and share it with the sponsor. Send the Airtable invite link privately; it grants access and must not go in the public repository.
- **Hyein and team — security:** Hyein will conduct and document the review if she can provide a qualified, independent assessment; otherwise, help arrange an outside reviewer. The team should fix and retest required findings and record a go/no-go and remaining-risk decision before production use with real operational or participant data. Do not treat automated tests or documented safeguards as the review.
- **Sponsor — account ownership and launch:** The sponsor still needs to own the GitHub repository, Airtable base/token, Railway service, billing, and secrets; deploy using their own service variables; change the initial administrator password; and verify the core workflows with fictional data before entering real data.
**Still outstanding:** security review, shared Google Doc completion and sponsor details, and sponsor-owned deployment/verification.

## Deploying on NMU's own accounts

These steps start from nothing and use only NMU's own accounts. Nothing depends on a student's account.

### 1. Copy the code to NMU's GitHub

1. Create (or sign in to) NMU's GitHub account or organization.
2. Ask the current owner to **transfer** the repository to NMU (Settings → Danger Zone → Transfer ownership), or open the repository and click **Fork** to copy it into NMU's account.
3. The repository contains no credentials. Keep it that way.

### 2. Copy the Airtable base to NMU's Airtable

1. Open the shared base link the team provided and choose **Copy base** into NMU's workspace. This copies the tables, fields and template data; it contains no real staff data.
2. Note the new base's ID: it is the part of the base's URL that starts with `app`.
3. Create a personal access token at https://airtable.com/create/tokens:
   - Scopes: `data.records:read`, `data.records:write`, `schema.bases:read`.
   - Access: only the new base.
   - Copy the token once; Airtable won't show it again. Keep it in a password manager.
   - Create it from an account that will stay at NMU (not a personal or student account).
4. Remove the sample people from the `Users` table and add real staff through the app instead (step 5).

### 3. Deploy on Railway

1. Create (or sign in to) NMU's Railway account and add a payment method if needed.
2. **New Project → Deploy from GitHub repo** and choose NMU's copy of the repository. Leave **Root Directory** empty.
3. Open the service's **Variables** and add the required variables listed in [Environment variables](#environment-variables). In particular, use the Airtable token and base ID from the sponsor's own Airtable account, not the team's test deployment.
4. **Settings → Networking → Generate Domain** to get a public web address.
5. Railway builds and starts the app. In **Deployments → View logs**, look for `Using Airtable base app…` with the new base ID.

### 4. Check the Airtable connection

Sign in (step 5), open **Airtable data**, and click **Check tables and fields**. It should report nothing missing. If something is missing, add it in Airtable with exactly the name shown (see [Preparing a different base](#preparing-a-different-base)).

### 5. First sign-in

1. Remove sample/demo people from the sponsor's copied `Users` table before deployment. Open the Railway web address and sign in with the initial `NMU_ADMIN_EMAIL` and `NMU_ADMIN_PASSWORD` set in the service variables. On start-up the app creates this administrator in `Users` if that email is not already present.
2. The initial administrator should promptly go to **Settings → Change your password** and replace the initial password with a unique one kept in a password manager. The app does not force a first-login password change. Changing `NMU_ADMIN_PASSWORD` in Railway later does not change an existing account's password; change it through **Settings** instead.
3. In **Settings (Admin settings)**, create an account for each teammate with the role they need (Employee, Program Manager or Administrator), and share each temporary password privately.
4. In Airtable, link each teammate in `Users` to their job in the `Roles` table. Template steps are assigned by role, so this decides who gets each task when a program is created.

Railway is the hosting provider selected and documented for this handoff. The app is a Node.js server and could potentially be adapted to another host that supports the required Node.js version, persistent environment variables, and public HTTP service, but other providers have not been documented or verified by the team.

### Updating the app later

Merge a change into `main` in NMU's repository; Railway redeploys automatically. If the change adds an Airtable field, add the field in Airtable **before** merging.

### Preparing a different base

To connect the app to another base (for example, NMU's existing one), the base needs the tables and fields the app uses. With that base's token in `NMU Program Management/.env`:

```sh
cd "NMU Program Management"
npm run airtable:setup              # lists missing tables and fields; changes nothing
npm run airtable:setup -- --apply   # creates them (never deletes or renames anything)
```

`--apply` also needs the `schema.bases:write` scope and **Creator** permission on the base. Without that, a Creator can add the listed fields by hand; names must match exactly. Table and field names can also be changed in `airtable-schema.js` if the base uses different ones.

## Environment variables

Set these in Railway → Variables (or in `NMU Program Management/.env` for local runs). Names only; never put values in the repository.

| Variable | Required | What it is |
|---|---|---|
| `AIRTABLE_API_KEY` | Yes | Airtable personal access token for the base (scopes above). |
| `AIRTABLE_BASE_ID` | Yes | The base ID, starting with `app`. |
| `NMU_AUTH_MODE` | Yes | Set to `required` so everyone must sign in. |
| `NMU_ADMIN_EMAIL` | Yes | Email of the first administrator. |
| `NMU_ADMIN_PASSWORD` | Yes | That administrator's first password (12+ characters). Changing it later doesn't reset an existing password. |
| `NMU_SESSION_SECRET` | Yes | A long random string that signs sign-in cookies (for example, the output of `openssl rand -hex 32`). Changing it signs everyone out. |
| `NMU_ADMIN_NAME` | No | Display name for the first administrator. |
| `NODE_ENV` | No | `production` also turns on required sign-in. |
| `PORT` | No | Set by Railway automatically. Locally it defaults to 3000. |
| `NMU_AIRTABLE_CACHE_MS` | No | How long a table is reused before it's re-read. Default 15000 (15 seconds). |
| `NMU_AIRTABLE_MIN_INTERVAL_MS` | No | Minimum gap between Airtable requests. Default 210 (stays under Airtable's 5 requests per second). |

## Run locally

Requires Git and Node.js 22.13 or newer. There are no npm dependencies to install.

```sh
git clone https://github.com/jokingkingsley/Glass-Group-NMU.git
cd "Glass-Group-NMU/NMU Program Management"
npm run dev:mock
```

`dev:mock` runs the app against an in-memory copy of the base filled with fictional demo data, so you need no token, and nothing is saved when it stops. Open http://localhost:3000. In this mode you aren't asked to sign in, and the top bar lets you switch between demo people to see each role.

To run the app against a real base:
1. Copy `.env.example` to `.env`.
2. Fill in `AIRTABLE_API_KEY` and `AIRTABLE_BASE_ID`.
3. Run `npm start`.

`.env` is ignored by Git. Never commit it, and never paste a token into code or chat.

From the repository root, `npm start` and `npm test` also work. The root `package.json` is only there so Railway can detect Node.js and start the app from its subfolder.

## Working on the code

Work on your own branch. Never work directly on `main`.

```sh
git switch main
git pull --ff-only origin main
git switch -c feature/short-description
# …make changes…
cd "NMU Program Management" && npm test
git add path/to/changed-file
git commit -m "Describe the change"
git push -u origin feature/short-description
```

Open a pull request into `main` and have someone review it. Railway deploys `main`, so **merging changes the live site**.

The tests (`npm test`) run the whole app against a fake Airtable API that behaves like the real one, so they need no token. They cover:
- programs, tasks, templates and permissions for each role
- sign-in and accounts
- files and links, messages, trash and removed tasks
- that the app never writes Airtable's formula fields

## Current status

**Working (December 2026)**
- Airtable-only data with live sync
- Email and password sign-in with three roles for new accounts: Administrator, Program Manager and Employee
- Programs created from templates, with tasks, multiple owners, prerequisites, date fitting and timeline shifts
- Adding tasks, and removing and restoring tasks
- Schedule calendar and timeline
- Files (up to 5 MB, stored as Airtable attachments) and links, per program and per task
- In-app notifications and messages between teammates
- CSV export of one program, a list of programs, or their tasks
- Trash for programs, with restore

**Not built yet**
- Email or calendar reminders (notifications appear only inside the app)
- Password reset. Neither the person nor an admin can reset a forgotten password in the app yet; people can only change a password they know.
- Asking a teammate to cover your tasks while you're away (managers can reassign tasks)
- Creating, duplicating or deleting whole templates in the app (do this in Airtable)
- Pages for external partners (the role exists in the code, but new accounts can't be given it)
- Google sign-in

**Known limitations**
- Only the Learn to Swim (non-YMCA) template has steps in the shared base. Other templates create no tasks until their steps are added in Airtable.
- "Today" is calculated in UTC, so after 4 p.m. Pacific time, due-today and overdue labels can be one day early.
- Sign-in attempt limits and sign-out records are kept in the server's memory and reset when the server restarts.

**Safeguards**
- The app never writes Airtable's formula or lookup fields: `Session Name`, `End Date`, `Due Date`, `Status`, `Assignee` and `Effective Due Date`.
- Deleting a program moves it to the **Trash** (Programs → Trash): it's hidden from everyone but stays in Airtable and can be restored. Only an admin can delete a trashed program for good, which removes its Session, Work and Resources records.
- Removing a task only marks it `Removed`; the Work record stays and can be restored.
- Removing a file or link deletes only that `Resources` record.
- Demo data from `dev:mock` or `npm run airtable:seed -- --demo` is fictional.
