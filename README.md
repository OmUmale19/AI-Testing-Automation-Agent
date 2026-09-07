<div align="center">

# 🤖 AI-Test Automation

**An Enterprise-Grade, AI-Powered End-to-End Test Suite & Repository Analysis Platform**

[![Next.js](https://img.shields.io/badge/Next.js-15.1.7-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.0.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini_AI-2.5-8E75B2?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![Neon Postgres](https://img.shields.io/badge/Neon_Postgres-Serverless-00E599?style=for-the-badge&logo=postgresql&logoColor=black)](https://neon.tech/)
[![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-0.45-C5F74F?style=for-the-badge&logo=sqlite&logoColor=black)](https://orm.drizzle.team/)
[![Clerk Auth](https://img.shields.io/badge/Clerk-Authentication-6C47FF?style=for-the-badge&logo=clerk&logoColor=white)](https://clerk.com/)
[![Stripe](https://img.shields.io/badge/Stripe-Payments-008CDD?style=for-the-badge&logo=stripe&logoColor=white)](https://stripe.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

<br />

[Features](#-key-features) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [API Reference](#-api-reference) • [Database Schema](#-database-schema) • [Copyright](#-copyright--license)

---

</div>

## 📌 Overview

**AI-Test Automation** is an intelligent full-stack SaaS web application that automates the generation of end-to-end unit, integration, and UI test scripts for GitHub repositories. By integrating **Google Gemini 2.5 Flash / Pro** models directly with live repository structures, developers can import their GitHub projects, visualize repository architecture, automatically synthesize test suites, and execute automated browser test scripts.

---

## ✨ Key Features

- ⚡ **AI Test Case Generation**: Automatically generates comprehensive unit, integration, and E2E browser test cases using `@google/genai` (Gemini 2.5 models).
- 🗺️ **Repository Architecture Mapping**: Automatically parses imported GitHub repositories, identifying routes, target files, and component relationships.
- 🔒 **Enterprise Authentication**: User sign-in, multi-tenant session control, and access protection powered by **Clerk**.
- 🗄️ **Serverless Relational Database**: Built on **Neon Postgres** with **Drizzle ORM** for ultra-fast, type-safe queries and schema migrations.
- 💳 **Monetization & Credits Engine**: Stripe billing integration with credit balance tracking, subscription checkout workflows, and webhook event handling.
- 🎨 **Futuristic UI/UX Design**: Sleek dark mode glassmorphism user interface designed with **Tailwind CSS v4**, **Radix UI**, and custom animated micro-interactions.

---

## 🛠️ Tech Stack

| Domain | Technologies |
|---|---|
| **Core Framework** | Next.js 15 (App Router), React 19, TypeScript 5.6 |
| **Artificial Intelligence** | `@google/genai` (Google Gemini 2.5 Flash / Pro) |
| **Database & ORM** | Neon Serverless PostgreSQL, Drizzle ORM, Drizzle Kit |
| **Authentication** | Clerk Auth (`@clerk/nextjs`) |
| **Payment Gateway** | Stripe SDK (`stripe`, `@stripe/stripe-js`) |
| **Styling & Components** | Tailwind CSS v4, Radix UI Dialog & Slot, Lucide Icons, `clsx`, `tailwind-merge` |
| **HTTP & API** | Axios, Fetch API, Next.js Server Actions & API Routes |

---

## 🚀 Getting Started

### 1. Prerequisites

Make sure you have the following installed on your local system:
- **Node.js** (v18.0.0 or higher)
- **npm** (v9.0.0 or higher) or **pnpm** / **yarn**
- **Git**

```bash
node -v
npm -v
```

### 2. Repository Setup

Clone the repository and install dependencies:

```bash
git clone https://github.com/OmUmale19/AI-Testing-Automation-Agent.git
cd AI-Testing-Automation-Agent
npm install
```

### 3. Environment Configuration

Create a `.env.local` or `.env` file in the root directory and populate it with your API credentials:

```env
# Next.js App Config
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/workspace
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/workspace

# Google Gemini AI API Key
GEMINI_API_KEY=AIzaSy...

# Neon PostgreSQL Database
DATABASE_URL=postgresql://user:password@ep-sample-123456.us-east-2.aws.neon.tech/neondb?sslmode=require

# Stripe Integration
STRIPE_SECRET_KEY=sk_test_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

### 4. Database Initialization

Run Drizzle Kit to push the PostgreSQL schema directly to your Neon database instance:

```bash
# Push database schema to Neon Postgres
npm run db:push

# (Optional) Open Drizzle Studio to manage database rows visually
npm run db:studio
```

### 5. Running local development server

Launch the Next.js development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to interact with the app.

---

## 📂 Project Directory Structure

```
AI-Testing-Automation-Agent/
├── app/                        # Next.js 15 App Router structure
│   ├── api/                    # Serverless API endpoints
│   │   ├── checkout/           # Stripe payment session initialization
│   │   ├── generate-test/      # Google Gemini test generation route
│   │   ├── github/             # GitHub API integration & repo parsing
│   │   ├── repo-architecture/  # Architectural visualization backend
│   │   ├── testcases/          # Test case CRUD management
│   │   ├── user-repo/          # User repository sync endpoints
│   │   ├── users/              # User credits management
│   │   └── webhooks/           # Stripe Webhook event receiver
│   ├── pricing/                # Subscription plans & billing page
│   ├── provider.tsx            # Global UI context providers
│   ├── sign-in/                # Clerk Sign-In route
│   ├── sign-up/                # Clerk Sign-Up route
│   ├── workspace/              # Interactive user workspace dashboard
│   ├── layout.tsx              # Application layout root configuration
│   ├── page.tsx                # Main SaaS landing page
│   └── globals.css             # Tailwind CSS v4 design system styles
├── components/                 # React UI Components
│   └── ui/                     # Radix UI & custom UI elements
├── db/                         # Database schema & client config
│   ├── index.ts                # Neon PostgreSQL connection setup
│   └── schema.ts               # Users, Repos, and Test Cases schemas
├── lib/                        # Helper utilities & API helpers
├── middleware.ts               # Clerk Auth request protection middleware
├── drizzle.config.ts           # Drizzle ORM configuration file
├── next.config.ts              # Next.js configuration
├── package.json                # Project dependencies & npm scripts
└── README.md                   # Project documentation
```

---

## 📡 API Reference Overview

| Endpoint | Method | Description |
|---|---|---|
| `/api/user-repo` | `GET`, `POST`, `DELETE` | List, import, update, or remove user-linked repositories |
| `/api/repo-architecture` | `POST` | Analyze GitHub repo files & return architectural structure |
| `/api/generate-test` | `POST` | Invoke Gemini AI to generate automated test cases & scripts |
| `/api/testcases` | `GET`, `POST`, `DELETE` | Retrieve and manage saved test suites in Neon database |
| `/api/users` | `GET`, `POST` | Fetch or update user profile details and remaining credits |
| `/api/checkout` | `POST` | Create a Stripe checkout session for credit top-ups |
| `/api/webhooks` | `POST` | Handle Stripe webhooks (e.g., `checkout.session.completed`) |

---

## 📜 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the Next.js development server at `http://localhost:3000` |
| `npm run build` | Compiles the production build bundle |
| `npm run start` | Serves the optimized production build |
| `npm run lint` | Runs Next.js & ESLint code linting checks |
| `npm run dev:clean` | Clears local `.next` cache and starts dev server |
| `npm run clean` | Removes the local `.next` build cache directory |
| `npm run db:generate` | Generates SQL migration files via Drizzle Kit |
| `npm run db:push` | Synchronizes local Drizzle schema with Neon Postgres DB |
| `npm run db:studio` | Launches Drizzle Studio interactive database interface |

---

## ⚖️ Copyright & License

### Copyright Notice

```
Copyright (c) 2026 Om Umale. All rights reserved.
```

### License

This repository is licensed under the **MIT License**. Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
