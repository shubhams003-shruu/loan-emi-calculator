# Loan EMI Calculator

A responsive React component that calculates monthly loan EMI, total interest, and total repayment.

## Features
- Inputs for loan amount, annual interest rate, and tenure in years
- Validation for positive loan amount, 0–100% interest rate, and tenure up to 40 years
- Handles a 0% interest rate
- INR currency formatting
- Accessible labels and live result announcements
- Responsive layout

## Run locally
1. Install Node.js (18 or later).
2. In this folder, run `npm install`.
3. Run `npm run dev`.
4. Open the local URL printed by Vite.

## Calculation
For monthly rate `r`, principal `P`, and number of monthly payments `n`:

`EMI = P × r × (1 + r)^n / ((1 + r)^n − 1)`

When the interest rate is 0%, EMI is `P / n`.

## Tech
React, Vite, JavaScript, CSS. No UI or calculation libraries.
