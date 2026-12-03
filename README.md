# 🔍 Subscription X-Ray

**Find the subscriptions hiding in your transactions.**

Subscription X-Ray is a privacy-focused subscription discovery application that helps users identify recurring payments in transaction CSV files. The scanner is designed to process raw transaction data in the browser, helping users review likely subscriptions and understand estimated recurring costs without uploading the raw statement as part of the scanner flow.

---

## 🚀 Features

- **CSV Transaction Import** — Import supported bank or payment-provider transaction CSV files.
- **Recurring Payment Detection** — Identify likely recurring charges using merchant and transaction-pattern logic.
- **Spending Estimates** — Review estimated monthly and annual subscription costs.
- **Subscription Review** — Inspect detected matches before deciding whether they are actual subscriptions.
- **Privacy-First Scanner** — Process raw CSV data in the browser in the scanner flow.
- **Account & Billing Routes** — Includes login and Supabase client integration, plus a Razorpay webhook route for the configured payment workflow.
- **Supporting Pages** — Includes privacy, terms, refund, and scanner-related routes.

> Detection is heuristic. Always review matches and confirm recurring charges with the merchant or payment provider. CSV formats differ across banks and services.

---

## 🧰 Tech Stack

- **Framework:** Next.js 15.5
- **UI:** React 19
- **Language:** JavaScript / TypeScript project tooling
- **Database & Client Integration:** Supabase JavaScript client
- **Payments:** Razorpay webhook integration
- **Deployment:** Compatible with Next.js hosting platforms such as Vercel

---

## 📁 Project Structure

```
subscription-x-ray/
├── app/                         # Application routes and global layout
│   ├── scanner/                 # Transaction scanner page
│   └── api/
│       └── razorpay/
│           └── webhook/         # Payment webhook endpoint
├── components/
│   └── Scanner.tsx              # Scanner interface
├── lib/
│   ├── detection.ts             # Recurring-payment detection logic
│   └── supabaseClient.ts        # Supabase client setup
├── supabase/
│   └── schema.sql               # Database schema
├── .env.example                 # Environment variable template, if present
└── package.json
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Node.js compatible with Next.js 15
- npm
- Supabase project credentials for features that use Supabase
- Razorpay credentials for the configured payment webhook workflow

### 1. Clone the repository

```bash
git clone https://github.com/Rayyankhaan/subscription-x-ray.git
cd subscription-x-ray
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a local environment file and add the credentials required by the integrations you intend to use. Keep all secrets private and never commit populated environment files.

### 4. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

---

## 🛠️ Available Commands

| Command | Description |
|---|---|
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create a production build |
| `npm start` | Run the production server |
| `npm run lint` | Run the configured Next.js lint command |

---

## 📄 Main Application Areas

| Area | Purpose |
|---|---|
| Home | Introduces the subscription discovery product |
| Scanner | Imports transaction CSV files and displays recurring-payment matches |
| Login | Account access flow |
| Privacy | Explains the application's privacy approach |
| Terms | Product terms |
| Refund | Refund policy information |
| API / Webhook | Handles the configured Razorpay webhook workflow |

---

## 🔒 Privacy & Data Handling

The scanner is designed to process raw CSV transaction data locally in the browser.

- Do not introduce statement uploads without updating the privacy policy and security model.
- Do not log or expose raw transaction records.
- Store only the account and billing information required by enabled features.
- Keep Supabase service-role keys and payment secrets server-side.
- Verify Razorpay webhook signatures before processing payment events.

---

## 🌐 Deployment

Subscription X-Ray is a Next.js application and can be deployed to Vercel or another compatible hosting provider.

1. Push the repository to GitHub.
2. Import the project into your hosting provider.
3. Configure the required Supabase and payment environment variables.
4. Verify database configuration and webhook settings.
5. Deploy and test the scanner and configured account or billing flows.

---

## ⚠️ Disclaimer

Subscription matches and spending totals are estimates. They are not financial, banking, or tax advice. Review every detected merchant and confirm recurring charges with the relevant provider before taking action.

---

## 🤝 Contributing

Suggestions, bug reports, and pull requests are welcome. Please avoid including real bank statements, personal transaction data, or credentials in issues and pull requests.

---

Built with 🔍 to help people understand where their recurring money goes.
