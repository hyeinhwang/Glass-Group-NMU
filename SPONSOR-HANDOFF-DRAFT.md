# NMU Program Operations — Sponsor Handoff

**Status:** Prepared from the current repository and facts confirmed by the project team. Copy into a shared Google Doc before handoff, complete the sponsor owner and acceptance details, and send the Airtable invite link privately. This report is not a security audit or production approval.

## What is being handed over

NMU Program Operations is a web application for planning swim programs and coordinating their tasks. It uses Airtable as its only data store. The sponsor should own the GitHub repository, Airtable base, Railway service, billing, and credentials after handoff.

- Application repository: [jokingkingsley/Glass-Group-NMU](https://github.com/jokingkingsley/Glass-Group-NMU)
- Technical setup and environment-variable names: [Repository README](https://github.com/jokingkingsley/Glass-Group-NMU/blob/main/README.md)
- The project team will send the Airtable invite link directly to the sponsor. Keep the invite link out of the public GitHub repository.
- Team testing site: [Open NMU Program Operations](https://glass-group-nmu-production.up.railway.app). The project team confirmed it uses a separate Airtable testing copy, not the clean handoff base. Testers should use fictional information only.
- Testing instructions: [Testing guide](https://github.com/jokingkingsley/Glass-Group-NMU/blob/main/TESTING-INSTRUCTIONS.md)

The team reports that the shared Airtable base is cleaned for handoff. It should contain the approved templates, their steps, required supporting roles, and the tables and fields used by the app. The team checked the final base and found no Airtable automations; confirm this remains true in the sponsor's copy. Before copying it, confirm the template content and check that no demo accounts, test programs, tasks, messages, or unintended attachments remain. The sponsor should create their own administrator account; do not reuse a student account or password.

## Accounts and services

The sponsor needs:

1. A GitHub account or organization to own a copy or transfer of the application repository.
2. An Airtable workspace and base owned by the sponsor. Copy the shared base into that workspace.
3. A Railway account and billing method for hosting. Railway is the provider selected and documented by the team. The app may be adaptable to another Node.js hosting provider, but the team has not documented or verified another provider's setup.
4. An Airtable personal access token created by an account that will remain with the sponsor. Give it access only to the sponsor's copied base. The app requires record read/write and schema read scopes. Add schema write only temporarily if using the setup script to create missing fields.

Set the environment variables listed in the repository README in Railway's protected Variables settings. Never commit their values or put them in this document. Keep access to Railway, GitHub, Airtable, and the secrets manager limited to designated administrators. Rotate any credentials that were used by the student team.

## Deployment and verification

Follow the step-by-step instructions in the repository README. In brief: copy the repository, copy the Airtable base, create the Airtable token, create a Railway service from the sponsor's repository, set its environment variables, generate a domain, and provision a sponsor-controlled administrator.

Before entering real information, verify the Railway logs identify the sponsor's copied base, use the app's administrator-only Airtable check to confirm required tables and fields, and test sign-in and the core program workflow with fictional records. Keep any testing records in a separate testing copy. Once testing is accepted, remove those test records from the production base before entering operational data.

### Railway service variables

Set these in the sponsor's Railway service under **Variables**. Use values from the sponsor's own Airtable base and accounts; never paste secret values into this document, GitHub, or a message.

- `AIRTABLE_API_KEY` — the sponsor's Airtable personal access token, limited to the copied base with the required record read/write and schema read scopes.
- `AIRTABLE_BASE_ID` — the sponsor's copied Airtable base ID (starts with `app`).
- `NMU_AUTH_MODE` — set to `required` so sign-in is required.
- `NMU_ADMIN_EMAIL` — the sponsor-controlled first administrator's email.
- `NMU_ADMIN_PASSWORD` — a unique initial password of at least 12 characters. Store it securely and change it after the first sign-in.
- `NMU_SESSION_SECRET` — a long, unique random value used to sign sessions. Keep it private; changing it signs everyone out.

`NMU_ADMIN_NAME` is optional. Railway supplies `PORT`; the app does not require the sponsor to set it manually. The complete variable list and descriptions are in the repository README.

### Initial administrator sign-in

Before deploying, remove sample/demo people from the copied Airtable `Users` table. On startup, the app creates an administrator using `NMU_ADMIN_EMAIL` and `NMU_ADMIN_PASSWORD` if that email is not already present. If an account with that email already exists as an administrator and already has a password, the app keeps its existing password; changing the Railway variable later does not reset it.

The sponsor's initial administrator should sign in with the configured initial credentials and promptly change the password in **Settings → Change your password**. The app does not force a password change on first sign-in. This sponsor-owned account is separate from the team's shared test administrator account; test credentials are provided privately, and testers should not change the shared test password unless the team asks them to.

## Ongoing costs

The application has no paid runtime AI calls and no npm runtime dependencies. The sponsor may incur Airtable and Railway subscription or usage costs. Exact charges depend on the sponsor's plans, data volume, and hosting usage; check current pricing with both providers before launch. A custom domain, monitoring, backups, or additional support services may add cost. The team does not have a verified project-specific cost estimate; confirm expected charges and billing ownership with the providers before launch.

## Security and known limitations

The app uses server-side role checks, password hashes, signed secure cookies in production, origin checks, and sign-in throttling. Its automated tests cover application behavior against a mock Airtable service, but they are not a penetration test. Hyein's merged [technical README](./NMU%20Program%20Management/README.md) documents these safeguards and explicitly describes the authentication layer as an MVP, not a formal security assessment. No separate security-review report was found in the repository.

**The repository does not establish that an independent, comprehensive security review was completed.** If the team has a separate review report, provide it to the sponsor and link or attach it here; otherwise, the sponsor should arrange a qualified security review before production use. Confirm the requirements in the README's “Security status before production” section. In particular, review account permissions, Airtable sharing and token scope, secret handling, backups and recovery, logging and monitoring, and incident response. Do not use real participant data until the sponsor accepts the review findings and remaining risks.

Known limitations include no password-reset flow, no email or calendar reminders, and sign-in attempt limits and revoked-session tracking that reset when the server restarts. Airtable is the system of record; the application does not maintain a separate backup. Review the current README for the full feature and limitation list.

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
