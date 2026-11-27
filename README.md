# Hajj Savings Scheme: product case study

A savings product at TAJBank that lets people save towards Hajj over several years. I planned the application, designed its flows, built the entire frontend in React and Next.js, and presented it to the board of the National Hajj Commission. It is now live. The code belongs to the bank and is not public.

## A note on the visual design

These screens use the bank's existing design scheme, which was a fixed requirement for this project. My work here was the product itself: what it does, how people move through it, and the frontend that runs it. For visual design that is my own, see the [Open Banking Portal](https://github.com/Nailbg/TAJ-Open-Banking), which I designed afterwards to replace this style.

## The problem

Hajj is expensive and has to be planned years ahead. Pilgrims needed a simple way to save towards a specific Hajj year, and the Commission needed one place to see who is saving, with which bank, and how close they are to their target.

## What I did

- **Planned the product.** Worked with other departments in the bank to agree what could be built, and how it could grow.
- **Designed the flows.** Sign-up, identity verification, account creation, saving and payments for pilgrims, and oversight for the Commission.
- **Built the frontend.** All of it, working with one backend developer.
- **Presented it.** Demonstrated each stage to the Commission's board, answered their questions and turned their feedback into requirements.

## Pilgrim portal

**Onboarding in three steps.** Sign up, verify identity with BVN and NIMC ID by one-time code, then create the account. The form can be saved and finished later.

![Identity check](screens/identity-check.png)

![Account creation](screens/account-creation.png)

**Dashboard.** Progress towards the chosen Hajj year, deposits (manual or automated), and beneficiaries the pilgrim is saving for.

![Pilgrim dashboard](screens/pilgrim-dashboard.png)

## Commission portal

One view across every participating bank: total contributions against target, time to the next Hajj, contributions by bank, departures by state, and pilgrims per bank.

![Commission portal](screens/commission-portal.png)

All names, account numbers and amounts shown are sample data.

## Outcome

The scheme launched and is in use by the bank's customers.
