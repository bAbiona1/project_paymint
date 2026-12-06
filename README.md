# PayMint

An invoice and client management workspace for freelancers, consultants and small businesses. PayMint brings billing, payment records and receipts into a consistent financial interface.

**[Live application](https://project-paymint.vercel.app/)**

## Product experience

The interface organizes the billing lifecycle around client records, invoice creation, outstanding balances and payment history. Dashboard summaries help users understand their billing activity without switching between separate tools.

## Features

- Client management and invoice creation, duplication and status tracking.
- Manual recording of full and partial payments.
- Receipt creation when an invoice is fully paid.
- Dashboard summaries and revenue trends.
- Invoice PDF export through browser printing.
- Account authentication and realtime refresh subscriptions.

## Technical architecture

```mermaid
flowchart TD
 U[React financial workspace] --> H[Feature-specific React hooks]
 H --> A[Supabase Auth]
 H --> D[PostgreSQL database]
 D --> R[Realtime subscriptions]
 R --> H
 U --> P[Browser print / PDF]
```

| Layer | Technologies |
| --- | --- |
| Interface | React, TypeScript, Tailwind CSS, shadcn/ui |
| Data and authentication | Supabase, PostgreSQL |
| Hosting | Vercel |

## Implementation highlights

Invoice hooks coordinate invoice items, payment records, balances and receipt creation. Dashboard hooks aggregate invoice and payment data, while realtime subscriptions trigger refreshes. The database schema is available in [the migration](supabase/migrations/20260524115052_paymint_initial_schema.sql).

## Local development

```bash
npm install
npm run dev
```

Configure the following environment variables using your own Supabase project:

```dotenv
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```

Apply the database migration and configure authentication before testing. Never expose a service-role key in the frontend.

## Scope and limitations

PayMint records payments; the reviewed code does not establish integrated payment processing. Invoice and payment mutations involve multiple database operations, so transaction integrity and concurrent updates require further validation. This review inspected source code but did not run builds or authenticated end-to-end tests.

