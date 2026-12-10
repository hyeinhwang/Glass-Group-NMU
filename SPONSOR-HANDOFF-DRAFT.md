# NMU Program Operations — Sponsor Handoff

**Status:** Draft for a sponsor interested in deploying the system. The sponsor should not use real operational or participant information until the project team completes and documents a qualified security review, fixes any required findings, and the sponsor accepts the remaining risks. Copy this report into a shared Google Doc and complete the remaining named details before handoff.

## What is being handed over

NMU Program Operations is a web application for planning swim programs and coordinating their tasks. It uses Airtable as its only data store. The sponsor should own the GitHub repository, Airtable base, Railway service, billing, and credentials after handoff.

- Application repository: [jokingkingsley/Glass-Group-NMU](https://github.com/jokingkingsley/Glass-Group-NMU)
- Technical setup and environment-variable names: [Repository README](https://github.com/jokingkingsley/Glass-Group-NMU/blob/main/README.md)
- The project team will send the Airtable invite link directly to the sponsor. Keep the invite link out of the public GitHub repository and shared handoff document.
- Team testing site: [Open NMU Program Operations](https://glass-group-nmu-production.up.railway.app). The project team confirmed it uses a separate Airtable testing copy, not the clean handoff base. Testers should use fictional information only.
- Testing instructions: [Testing guide](https://github.com/jokingkingsley/Glass-Group-NMU/blob/main/TESTING-INSTRUCTIONS.md)

The team reports that the shared Airtable base is cleaned for handoff. It should contain the approved templates, their steps, required supporting roles, and the tables and fields used by the app. The team checked the final base and found no Airtable automations; confirm this remains true in the sponsor's copy. The sponsor should create their own administrator account; do not reuse a student account or password.

## Set up the sponsor's accounts

The sponsor should create and own each account below, using an organizational email address wherever possible. Do not send passwords, Airtable tokens, Railway variables, or recovery codes to students or put them in the project documents.

1. **GitHub:** Visit [github.com](https://github.com), create or sign in to the sponsor's organization/account, then ask the current repository owner to transfer the app repository or make a copy into the sponsor's account. Verify the sponsor can open the repository and manage its settings.
2. **Airtable:** Visit [airtable.com](https://airtable.com) and create/sign in to the sponsor's account. The project team will privately send an invitation to the clean handoff base. Open that invitation, then use Airtable's **Copy base** option to copy the whole base into the sponsor's own workspace. Do not copy and paste individual tables or rows: that can lose field types, formulas, links, views, and relationships. Keep the shared source base unchanged.
3. **Railway:** Visit [railway.com](https://railway.com), create/sign in to the sponsor's account, and add the sponsor's billing method. The team selected Railway; these instructions have not been verified for other hosting providers.

The sponsor should be the owner/admin for GitHub, Airtable, Railway, billing, and the credentials. Students should not remain the only people who can sign in or change the service.

## Deployment and verification

Follow these steps in order. Button names in provider websites may change; if the screen differs, use that provider's current help instructions rather than guessing.

### Step 1: Copy the application repository

1. Sign in to the sponsor-owned GitHub account or organization.
2. Open the project repository: [Glass Group NMU](https://github.com/jokingkingsley/Glass-Group-NMU).
3. Ask the current owner to transfer the repository to the sponsor's organization, or use GitHub's fork/copy option if the sponsor wants a separate copy. Confirm the sponsor is an owner/admin of the resulting repository.
4. Do not add passwords or service tokens to the repository. Keep source code and secrets separate.

### Step 2: Copy the Airtable base

1. Ask the project team for the Airtable invitation link privately. The invite is not included in this document because it grants access.
2. Open the invitation while signed in to the sponsor's Airtable account and accept it.
3. In Airtable, use **Copy base** and select the sponsor-owned workspace as the destination. Copy the whole base; do not manually copy and paste records or rebuild tables.
4. Open the copied base and review its `Template List`, `Steps`, and `Roles` tables. Confirm the approved templates and reusable steps are present.
5. Review the `Users` table. Remove student/demo accounts from the sponsor's copy before it is opened to staff. Do not remove the `Roles` records used by the templates.
6. Confirm no unintended test programs, tasks, messages, files, or personal data were copied. The team reports the source base was cleaned and contained no Airtable automations; check the sponsor's copy before use.
7. Copy the new base ID from the base's URL. It starts with `app`. This is the sponsor's `AIRTABLE_BASE_ID`; do not use the test site's base ID.

### Step 3: Create an Airtable access token

1. While signed in to the sponsor's Airtable account, open [Airtable's token page](https://airtable.com/create/tokens) and create a personal access token.
2. Give it access to the sponsor's copied base only.
3. Add these scopes: `data.records:read`, `data.records:write`, and `schema.bases:read`.
4. Create the token and copy it directly into a password manager. Airtable may only show it once. This is the value for `AIRTABLE_API_KEY`.
5. Do not email it, paste it into this document, or put it in GitHub. Do not enable `schema.bases:write` for normal operation. It is only needed temporarily if someone runs the optional setup tool to create missing Airtable fields.

### Step 4: Create the Railway app and connect GitHub

1. Sign in to the sponsor-owned Railway account.
2. Create a new project and choose the option to deploy from a GitHub repository.
3. Authorize Railway to access the sponsor's repository, then select that repository. Leave the repository root directory setting blank; the app starts from the repository root.
4. Open the created service's **Variables** page; you will add the values in Step 5.
5. Generate a public domain for the service in its settings/networking area. Copy that address; it is the sponsor's application link.

### Step 5: Enter the service variables

Use the sponsor's own token and base ID. Railway variable values are secrets or account-specific settings; enter them in Railway, not in this report.

- `AIRTABLE_API_KEY`: Airtable personal access token created in Step 3.
- `AIRTABLE_BASE_ID`: sponsor's copied base ID beginning with `app`.
- `NMU_AUTH_MODE`: enter `required` so sign-in is required.
- `NMU_ADMIN_EMAIL`: email address controlled by the sponsor, for the first administrator.
- `NMU_ADMIN_PASSWORD`: a unique initial password of at least 12 characters. Generate/store it in the sponsor's password manager and share it only with the initial administrator.
- `NMU_SESSION_SECRET`: a separate long random value generated and stored by the sponsor's password manager. Do not reuse the Airtable token or an account password. Changing this value later signs all users out.

`NMU_ADMIN_NAME` is optional. Railway supplies `PORT`; the sponsor does not need to set it. See the [README variable list](https://github.com/jokingkingsley/Glass-Group-NMU/blob/main/README.md) for all optional settings.

After adding the required variables, save them. Railway should deploy or restart the service. In the deployment logs, check that the app started and that the displayed Airtable base ID matches the sponsor's copied base. If the ID is wrong or startup reports an error, do not continue to sign-in; correct the variable values first.

### Step 6: Sign in and secure the first administrator

1. Before the service starts, ensure the copied Airtable `Users` table does not contain a demo account with the sponsor's administrator email.
2. Open the Railway domain and sign in with `NMU_ADMIN_EMAIL` and `NMU_ADMIN_PASSWORD`.
3. On startup, the app creates an administrator record if that email is not already in `Users`. If an administrator with that email already has a password, the app keeps the existing password; changing the Railway variable later does not reset it.
4. Immediately open **Settings → Change your password** and set a new unique password. The app does not force this change on first sign-in.
5. Store the new password in the sponsor's password manager. Do not send it to the whole team.
6. In **Admin settings**, create staff accounts with the appropriate role. Give each person their temporary password privately. Link staff to their job in Airtable's `Roles` table when task assignment by job role is needed.

### Step 7: Check the connection and test safely

The project team reports that a sponsor-guide dry run succeeded and that Administrator, Program Manager, and Employee role walkthroughs passed on the Railway test site on December 9, 2026. See [ROLE-WORKFLOW-TEST-RESULTS.md](./ROLE-WORKFLOW-TEST-RESULTS.md). These test-site results do not replace the sponsor's checks below on the sponsor-owned deployment. No Railway External Partner result was reported.

1. Sign in as the sponsor's administrator.
2. Open **Airtable data** and select **Check tables and fields**. Confirm that no required tables or fields are missing.
3. If tables or fields are missing, stop and contact the project team or the person's technical support contact. Do not give the running service extra Airtable schema-write access or guess at field names.
4. Confirm the Airtable connection uses the sponsor's copied base. Do not test against the team's test base or the clean shared source base.
5. Before real information is entered, test sign-in and the core program workflow using fictional records: create a program from a template, confirm its tasks and assignments, update a task, send a message, adjust a date, and inspect notifications.
6. Check role behavior with accounts for each role the sponsor plans to use. Confirm each person can access only the intended features and tasks.
7. Move test programs to Trash after testing. Do not permanently delete test data until the sponsor has confirmed it is safe to remove.
8. Do not enter real operational or participant information until the security review and go-live checks below are completed and accepted.

## Ongoing costs

The sponsor may incur Airtable and Railway subscription or usage costs. Exact charges depend on the sponsor's plans, data volume, and hosting usage; check current pricing with both providers before launch. A custom domain, monitoring, backups, or additional support services may add cost. No project-specific cost estimate has been verified.

## Security and known limitations

The app uses server-side role checks, password hashes, signed secure cookies in production, origin checks, and sign-in throttling. Its automated tests cover application behavior against a mock Airtable service, but they are not a penetration test. Hyein's merged [technical README](./NMU%20Program%20Management/README.md) documents these safeguards and explicitly describes the authentication layer as an MVP, not a formal security assessment. No separate security-review report was found in the repository.

**Production deployment is now being considered, but a qualified, independent security review has not been completed or documented in this repository. Do not treat the application as approved for production or enter real operational or participant data until the team completes the review, resolves required findings, and the sponsor explicitly accepts any remaining risks.**

The project team should arrange a reviewer with appropriate security experience and document:

1. **Review scope and reviewer:** reviewer name/role, date, app version/commit, hosting configuration reviewed, and what was in/out of scope.
2. **Authentication and accounts:** initial administrator setup, password storage and change, session cookies and expiry, sign-out, account disablement, and sign-in protections.
3. **Authorization and privacy:** test each role's access through both the user interface and direct server requests; check that users cannot view or change other people's restricted tasks, project data, or administrator functions.
4. **Airtable and secrets:** token scopes and base access are least-privilege; the token is only in Railway's protected Variables; base sharing is limited to intended people; no secret is present in GitHub or browser code.
5. **Deployment and operations:** HTTPS and secure cookies, sponsor ownership of GitHub/Railway/Airtable, access control for administrators, credential rotation, backup and restore, monitoring, and incident response.
6. **Findings and decision:** record each finding's severity, evidence, owner, fix, and retest result. The reviewer and sponsor should state whether unresolved findings block production and who accepts any remaining risk.

### Security review record to complete after assessment

- Reviewer and qualifications:
- Review date and application commit/version:
- Hosting configuration reviewed:
- Scope and exclusions:
- Methods and evidence reviewed:
- Findings, severity, owner, and remediation:
- Retest results:
- Open risks and who accepts them:
- Go-live decision and approver:

The app's existing safeguards include server-side role checks, scrypt password hashes, signed secure cookies in production, origin checks, and sign-in throttling. Automated tests cover application behavior against an in-memory mock Airtable API; they are not a penetration test or independent security review. The README's security checklist is a starting point for the review, not proof it has been completed.

Known limitations include no password-reset flow, no email or calendar reminders, and sign-in attempt limits and revoked-session tracking that reset when the server restarts. Airtable is the system of record; the application does not maintain a separate backup. Before launch, the sponsor and reviewer must decide whether these limitations are acceptable and document backup/recovery steps outside the app.

**Airtable automations:** The team checked the final base and found none. The sponsor should confirm the copied base also has none.

## Future support and showcase

- Student contacts willing to answer handoff questions: Joshua and Hyein. Contact details should be shared directly with the sponsor.
- Support period or availability: No ongoing support period or response-time commitment is promised.
- Showcase participation: The team does not plan to participate. Acknowledgment is still required; participation is optional.

## Handoff acceptance

The sponsor should confirm that they control the repository, Airtable base, Railway service, billing, and credentials; can sign in as their administrator; have reviewed security requirements and known limitations; and know how to request support.

**Sponsor contact/owner:** To be completed at handoff

**Handoff date:** To be completed at handoff

**Accepted by:** To be completed by the sponsor
