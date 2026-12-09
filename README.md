# PaySplit

Salary-splitting fintech app for Nigerian earners.

When salary lands, PaySplit automatically splits it by rules:
- 10% to Savings
- ₦100,000 to Mother
- ₦50,000 to Brother

Stack: Next.js + REST API + PostgreSQL + Prisma + Docker + Paystack + Dojah

## Features
- Auth + KYC gating (unverified users cannot disburse)
- Beneficiaries + Split Rules (Fixed / Percentage)
- Collection Account + Automatic Split
- Transaction History + Audit Log
- Idempotent splits - never pays twice

Status: In active development
