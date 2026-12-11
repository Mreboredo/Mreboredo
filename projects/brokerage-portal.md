# Insurance brokerage portal

**The problem.** The brokerage's whole operation lived in a huge spreadsheet, emails and WhatsApp. Quotes, policies and producers' commissions were tracked by hand, and the spreadsheet broke with every change.

**What I built.** A web portal where every case, policy and commission statement lives in one place, with what corresponds to each role. The business rules were defined by the brokerage's partners.

## What it does
- **Quotes:** a step-by-step guide to quote in 9 lines of insurance, with the fields each one needs.
- **Cases:** a board with the status of each case and an internal chat per case, from quote to issued policy.
- **The client decides from a link:** they get a link that expires on its own, see the proposals, choose one or ask for changes, without creating an account.
- **Policies and renewals:** policies with their PDF, renewal notices by email and bulk upload from Excel.
- **Producers' commissions:** invoices, approval, payments and messages for each statement.
- **Claims and collections**, with attachments.
- **Production reports** by producer, insurer and line.
- **Roles:** producers, staff, admins, payments, lawyer and the end client; each one sees only what's theirs. An admin can see the system the way another user sees it, to help them.

## How I worked
- Security lives in the database, with row-level rules: even if someone tampers with the page, they can't see what isn't theirs.
- Every change went through review before release, with versions to roll back to.

## Result
- More than 50 server functions and 30 screens, built in less than three weeks.
- In use: the brokerage's producers started with their commission statements.
