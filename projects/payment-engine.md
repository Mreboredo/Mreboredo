# Payment engine

**The problem.** Payments were logged in a spreadsheet and every student was activated by hand. Every sale depended on someone paying attention, and students abroad had no easy way to pay.

**What I built.** An engine that takes payments through several methods and grants access to the course on its own, as soon as the payment is confirmed.

## What it does
- **Payment methods:** Mercado Pago, PayPal, bank transfer and digital wallets, for students in Argentina and abroad.
- **Pesos or dollars:** dollar prices based on the day's exchange rate.
- **Coupons** and buying several courses at once.
- **Plans per course** (basic, medium and complete), each with its own material and welcome email.
- **Automatic activation:** as soon as the payment is confirmed, the student gets into the course. A single access engine works for every payment method.
- **Bank transfers:** the student reports the transfer and it goes into a list to confirm with one click.

## How I made it secure
- The price is always calculated on the server, never in the browser, so nobody can pay less by tampering with the page.
- Every Mercado Pago payment notice is verified by checking with Mercado Pago before granting access.

## Result
- Sales are activated on their own, with no manual work.
- I turned it into public tools so others can set up secure payments in Argentina: [skills-cobros-argentina](https://github.com/Mreboredo/skills-cobros-argentina).
