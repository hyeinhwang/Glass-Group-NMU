# Role workflow verification

**Run date:** December 9, 2026

**Environment:** Local browser, `npm run dev:mock`, in-memory Airtable-compatible demo data. The walkthrough created temporary demo records only; the mock service was stopped after testing. No Railway service, real Airtable base, or real user data was used.

## Browser walkthrough

- **Administrator — passed for the walkthrough scope.** Opened the organization-wide program list and confirmed the program created by the Program Manager was visible. Opened the administrator-only Airtable data browser and read table and connection summaries. The data browser is read-only. Demo mode does not provide production account management, so account creation and access changes were not manually exercised in this walkthrough.
- **Program Manager — passed.** Created a program from the Community template and confirmed 16 tasks were generated. Added a clearly labeled demo-only task to the template and saved it; the template then showed 17 tasks. Reopened the program created before the template edit and confirmed it still had 16 tasks.
- **Employee — passed.** Selected Casey in the local demo identity selector, opened an assigned task, changed its status to In Progress, and sent a message. Reopened the task and confirmed the status and message persisted in the in-memory demo data.
- **External Partner — passed for an existing partner account.** Selected Alex in the local demo identity selector, confirmed My Tasks contained only one assigned task in one program, changed that task's status to In Progress, and sent a message. The app does not currently allow creating new External Partner accounts; this checks the existing-record experience only.

## Railway test-site report

**Reported by Joshua on December 9, 2026:** Administrator, Program Manager, and Employee role walkthroughs passed on the Railway test site. Joshua also reported that a dry run of the sponsor guide was successful. The report did not include tester names, individual test steps, or an External Partner result.

These are separate from the local mock walkthrough above. The Railway test site uses a separate Airtable testing copy and should only contain fictional test information. The reported results do not replace the sponsor's own checks after deploying to sponsor-owned accounts.

## Automated verification

Ran `npm test` with Node.js 22.20.0: **38 tests passed, 0 failed**.

Relevant test coverage includes:

- `enforces role permissions and partner project/task visibility`
- `requires production sign-in and protects administrator actions`
- `create with a team and a short lead time; trash, restore and delete for good`
- `managers remove a task from a program and restore it; the Airtable record stays`
- `template editor adds and removes steps; dependencies follow the steps, not their positions`

The automated tests use the in-memory Airtable mock. They validate server/API behavior and do not replace testing in a browser with authenticated accounts on the separate Railway test deployment.

## Still needed for sponsor acceptance

The sponsor should repeat the relevant role and core-workflow checks after deploying to sponsor-owned accounts, using fictional information. Record who tested each role, the date, pass/fail, and any issues. External Partner was passed in the local mock walkthrough for an existing account, but no Railway test-site result was reported for that role.
