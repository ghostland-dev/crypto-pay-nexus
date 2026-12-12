# Crypto Pay Nexus

A dashboard and marketing front end for a crypto payment gateway aimed at merchants. It brings wallets, transactions, customers, integrations and analytics together in one interface, alongside public pages for pricing, documentation and compliance.

> This repository contains the frontend only. No payment backend is included.

## Features

- **Merchant dashboard**: sidebar navigation, header, notification center, recent transactions and a transaction chart.
- **Wallets, transactions and customers**: dedicated areas for managing a merchant account.
- **Integrations and analytics**: connect services and follow payment activity.
- **Payment demo**: an interactive demo page to try the checkout experience.
- **Authentication flow**: login, forgot password and protected routes.
- **Public website**: landing page with hero, features, pricing, testimonials and call to action, plus About, Contact, Docs and Compliance pages.
- **Theming**: light and dark modes.

## Tech stack

| Area | Technology |
| --- | --- |
| Build tool | Vite |
| Framework | React, TypeScript |
| Styling | Tailwind CSS, shadcn/ui (Radix UI), next-themes |
| Data and routing | TanStack Query, React Router |
| Forms | React Hook Form |
| Charts | Recharts |
| Linting | ESLint |

## Getting started

### Prerequisites

- Node.js 18 or later
- npm

### Installation

```bash
git clone https://github.com/ghostland-dev/crypto-pay-nexus.git
cd crypto-pay-nexus
npm install
npm run dev
```

### Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Project structure

```text
src/
  components/
    auth/         Protected routes
    contact/      Contact form and information
    dashboard/    Layout, sidebar, header, notifications, charts
    demo/         Payment demo
    home/         Landing page sections
    layout/       Navbar and footer
    shared/       Shared UI blocks
    ui/           shadcn/ui components
  contexts/       Authentication context
  hooks/          Reusable hooks
  pages/          Route-level pages
  lib/            Utilities
```

## Deploy

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fghostland-dev%2Fcrypto-pay-nexus)

## License

No license file is included yet. Please contact the author before reusing this code.

## Author

**Ismail Mouyahada**, Software Engineer and DevOps

- GitHub: [@ghostland-dev](https://github.com/ghostland-dev)
- Website: [ismail-mouyahada.com](https://www.ismail-mouyahada.com)
