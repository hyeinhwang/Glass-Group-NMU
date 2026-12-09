# NMU Program Operations — Testing Guide

Welcome. These instructions explain how to try the NMU Program Operations system and check what each account type can do.

**Team test site:** [Open NMU Program Operations](https://glass-group-nmu-production.up.railway.app)

**Project code:** [jokingkingsley/Glass-Group-NMU](https://github.com/jokingkingsley/Glass-Group-NMU)

## Before testing

The project team will provide your test account details separately. Do not share passwords or add them to this document. The test administrator account may be shared by the team and other testers: **do not change its password unless the project team specifically asks you to**. For a sponsor-owned deployment, the sponsor's first administrator signs in with the initial email and password configured in Railway, then changes that password in **Settings → Change your password**. The app does not force this change, and changing the Railway password variable later does not change an existing account's password.

Use fictional information only. Do not enter real participant, family, instructor, or partner information.

The project team has confirmed that this test site uses a separate Airtable testing copy. You may save fictional test data on this site. Do not use the sponsor’s original base or the clean handoff base for testing. If an action reports an error, check whether it succeeded before trying again.

## What to check

Use the test account for each role that the project team provides:

- **Administrator:** Check Overview and Programs. Open **Airtable data** and confirm the tables can be viewed but not changed. In **Settings**, check the account and Airtable connection controls. Open a program and review its Overview, Tasks, Timeline, Team, Activity, and Resources tabs.
- **Program Manager:** Open Templates. Add a task to a template or change a task’s timing, priority, planning phase, or role, then save. Confirm the template shows the change and existing programs keep their original tasks. Confirm Airtable data and administrator account controls are not available.
- **Employee:** Open **My tasks**. Update an assigned task and add a fictional comment or message. Confirm you cannot edit a task that is not assigned to you or access administrator controls.
- **External Partner:** Use this role only if the team provides a test account. Confirm it can access its assigned tasks but not unassigned work or other programs. If no account is provided, this role has not been tested; new partner accounts cannot currently be created in the app.

## Try a complete workflow

After the project team confirms the testing copy is ready, create a fictional program from a template. Check its generated tasks, assignments, and dates. Update a task, send a message, adjust the program start date, and check the schedule and notifications. When finished, move the test program to **Trash**. Do not permanently delete it unless the project team asks you to; that deletion cannot be undone.

## Report a problem

Send the project team the account type you used, the steps you took, what you expected, what happened, and a screenshot with personal information removed. Do not test on the sponsor’s original Airtable base.
