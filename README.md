# Subscription X-Ray

**Find the subscriptions hiding in your transactions.**

Subscription X-Ray is a privacy-focused subscription discovery app. It scans supported transaction CSV files in the browser, looks for recurring payment patterns, and helps users understand estimated subscription spending without uploading the raw statement as part of the scanner flow.

## Features

- Import a transaction CSV into the scanner.
- Detect likely recurring payments using merchant and transaction-pattern logic.
- Estimate monthly and annual subscription costs.
- Review detected subscriptions.
- Landing page and supporting privacy, terms, refund, login, and scanner routes.
- Supabase client integration and a Razorpay webhook route for the configured payment workflow.

Detection is heuristic. Users should review matches before treating them as confirmed subscriptions. CSV formats vary by bank and payment provider.

## Privacy approach

The scanner is designed to process raw CSV data in the browser. Do not add statement uploads without updating the privacy disclosures and security model. Limit cloud-stored account and billing data to what the application needs.

## Technology

Next.js 15.5, React 19, TypeScript, Supabase JavaScript client, and Razorpay webhook integration.

## Local development

Requirements: Node.js and npm.

1. Clone this repository.
2. Run npm install.
3. Copy .env.example to .env.local.
4. Configure the services you use.
5. Run npm run dev and open http://localhost:3000.

## Commands

- npm run dev — development server
- npm run build — production build
- npm start — production server

## CSV input

The scanner recognizes common transaction-column names and variations for dates, descriptions or merchant narration, and amounts or debits. For best results, export a CSV from your bank or payment provider and verify that these fields are present.

## Project structure

- app — application routes and global layout
- app/scanner — transaction scanner page
- components/Scanner.tsx — scanner interface
- lib/detection.ts — recurring-payment detection logic
- lib/supabaseClient.ts — Supabase client setup
- app/api/razorpay/webhook — payment webhook endpoint
- supabase/schema.sql — database schema

## Security

Keep service-role keys private, verify Razorpay webhook signatures server-side, and never commit credentials or transaction exports.

## Disclaimer

Subscription matches and spending totals are estimates, not financial, banking, or tax advice. Verify detected merchants and recurring charges with the relevant provider.
