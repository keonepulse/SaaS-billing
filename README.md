# CheckoutBridge

CheckoutBridge is a boilerplate for accepting card payments with Stripe Checkout using a React frontend and an Express backend. The frontend initiates a checkout session, the backend creates it with the Stripe API, and a webhook endpoint handles payment fulfillment — a clean, minimal foundation for adding payments to any web application.

## Table of Contents

- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [Stripe Registration and API Keys](#stripe-registration-and-api-keys)
  - [Frontend](#frontend)
  - [Backend](#backend)
- [Usage](#usage)
- [Testing](#testing)
- [License](#license)

## How It Works

```
┌──────────────┐  POST /payment/session-initiate  ┌──────────────┐
│   Frontend   │ ───────────────────────────────► │   Backend    │
│ React (3000) │ ◄─────────────────────────────── │Express (8888)│
└──────┬───────┘        checkout session          └──────▲───────┘
       │                                                 │
       │ redirect to Stripe Checkout          webhook on │ payment
       ▼                                      completion │
┌────────────────────────────────────────────────────────┴───────┐
│                        Stripe Checkout                         │
└────────────────────────────────────────────────────────────────┘
```

1. The React app loads Stripe.js with your **publishable key** and sends the line item, customer email, and success/cancel URLs to the backend.
2. The Express backend creates a Stripe Checkout session with your **secret key** and returns it; the frontend redirects the customer to Stripe's hosted checkout page.
3. After payment, Stripe calls the backend's webhook endpoint (verified with the **webhook secret**) so you can fulfill the order.

## Project Structure

```
.
├── backend/
│   └── src/
│       ├── constants/server.js   # Port and environment config
│       ├── routes/payment.js     # Session-initiate and webhook endpoints
│       ├── server.js             # Express app setup
│       └── index.js              # Entry point
└── frontend/
    ├── public/                   # index.html, manifest
    └── src/
        ├── App.js                # Checkout button + Stripe.js integration
        └── index.js              # Entry point
```

## Prerequisites

- Node.js and npm
- A Stripe account

> **Important:** Stripe webhooks cannot reach a localhost backend. For full payment fulfillment, the backend must be hosted somewhere reachable via a public IP or domain (or tunneled). The frontend can run locally either way.

## Installation

### Stripe Registration and API Keys

1. Register with Stripe and set up a payment account to access the dashboard.
2. Find your API keys in the dashboard and replace the placeholders in the code:

| Placeholder | Location | Value |
|---|---|---|
| `YOUR_STRIPE_PUBLIC_KEY` | `frontend/src/App.js` | Publishable key |
| `YOUR_STRIPE_SECRET_KEY` | `backend/src/routes/payment.js` | Secret key |
| `YOUR_STRIPE_WEBHOOK_SECRET` | `backend/src/routes/payment.js` | Webhook signing secret |

3. The webhook secret requires creating a webhook endpoint in your Stripe dashboard pointing to your deployed backend's webhook route.

### Frontend

```bash
cd frontend
npm install
npm start
```

Visit `http://localhost:3000/`.

### Backend

```bash
cd backend
npm install
npm start
```

Visit `http://localhost:8888/` — you should see a ping response from the checkout server.

## Usage

Click the checkout button in the frontend, and you'll be redirected to Stripe's hosted checkout page. On successful payment, Stripe redirects back to your success URL and (with webhooks configured) notifies the backend for fulfillment.

## Testing

In development (test mode), use Stripe's test credit card instead of a real one:

- **Email:** any email
- **Card number:** 4242 4242 4242 4242
- **Date:** any date in the future
- **CVC:** any 3 digits

In production, a real credit card is required.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
