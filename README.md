# Munshi — Digital Udhaar Register

Munshi is a digital khata (credit ledger) app for Pakistani shopkeepers to
track customer udhaar (credit), supplier payables, and send WhatsApp
reminders — a digital replacement for the traditional paper udhaar register.

**Live app:** https://munshi.hyp.app

## Features

- Track customer balances (udhaar given / payments received)
- **Supplier Khata** — track maal liya / payment diya to your own suppliers, separate from customer accounts
- **Daily / Monthly Sale & Profit counter** on the dashboard (profit estimated from a configurable margin %)
- **Offline mode** — add/edit customers, suppliers, and transactions with no internet; everything syncs automatically once you're back online
- **Trash / Restore** — deleted customers and suppliers are recoverable for 30 days
- Itemized transactions (name, quantity, price)
- WhatsApp payment reminders sent directly to customers
- AI assistant for quick queries and receipt scanning
- Installable as a PWA (Android/iOS/desktop)
- Urdu and English support

## Tech stack

- Frontend: plain HTML/CSS/JS (PWA), offline-first via IndexedDB
- Backend: [Supabase](https://supabase.com) (Postgres + Auth + Edge Functions)
- Auth: Google Sign-In
- Hosting: Cloudflare Pages

## Setup — Supabase migrations

The `migration-*.sql` files must be run **once** in the Supabase project's
SQL Editor (Dashboard → SQL Editor → New query), in this order. Skip any
you've already applied to your project.

1. `migration-items.sql` — itemized transaction support
2. `migration-soft-delete.sql` — soft-delete (`deleted_at`) on customers, enables Trash/Restore
3. `migration-rate-limits.sql` — AI assistant rate limiting
4. `migration-activity-log.sql` — activity/audit log
5. `migration-suppliers.sql` — creates the `suppliers` and `supplier_transactions` tables (Supplier Khata feature)
6. `migration-profit-margin.sql` — adds `profit_margin_pct` to `profiles` (Sale & Profit counter)

After running the migrations, confirm Row Level Security (RLS) is **enabled**
on every table (Dashboard → Authentication → Policies) — each table should
have a policy scoping rows to `auth.uid() = user_id`.

> Note: the `ai-assistant` Supabase Edge Function (Gemini-powered AI chat +
> receipt scanning) is intentionally **not** included in this public repo,
> since it contains the AI prompt/logic. It's managed directly in the
> Supabase Dashboard under Edge Functions.

## About the developer

Munshi is built and maintained by **AdCraft Studio**.

- **Website:** https://adcraftstudosite.vercel.app/
- **WhatsApp / Phone:** +92 313 8511109
- **Official email:** info.adcraft.studio@gmail.com
- **Support / help email:** info.helpcenter.adcstudio@gmail.com

## License

© AdCraft Studio. All rights reserved.
