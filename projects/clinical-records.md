# Clinical records panel

**The problem.** A health professional needed to keep her patients' clinical records, attendance and payments. This is some of the most sensitive information there is, and the law requires keeping it for years and giving patients a copy.

**What I built.** A private panel, separate from any other system, where data is encrypted on the device itself before it leaves.

## What it does
- Weekly schedule, a file for each patient, a record of each session, payments and monthly closing.
- An AI suggests filling in empty fields from what was written and shows which sentence it took it from. The professional decides whether to use it or discard it.
- Printed records in the professional's own format.

## How it protects the data
- **Strong encryption on the device:** the server only stores unreadable text. Not even whoever runs the server can read it.
- **What's written can't be deleted or changed:** a correction is added alongside, with date and author, as the law requires.
- **Two-step sign-in:** a code by email and an authenticator app on the phone. There's no open sign-up: accounts are created by hand.
- **Daily backup**, also encrypted, with an alert if it fails.
- Tested with more than 100 automated checks, including attempts to get in with someone else's account or a half-authorized one.

## Result
- Published and tested with made-up data, about to start being used with real patients.
