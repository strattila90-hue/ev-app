🇬🇧 English · [🇭🇺 Magyar](README.hu.md)

# EVAPP – Sole Proprietor App

> An installable, offline-capable order tracker and bookkeeping helper for sole proprietors
> (Hungarian UI): multi-item orders, expenses, profit, inventory and a tax-authority (NAV) income report.

Share the link or QR code; anyone can open it, sign up with their own email and install it on
their phone. Everyone only sees their own data (Supabase row-level security).

- **Multi-item orders**, each item with its own name, type, quantity and price; totals per item and per order.
- Expenses, fixed costs, monthly/yearly profit, calendar with deadlines, photo inventory, materials stock.
- NAV income report (print / PDF / CSV), business data with document storage.
- Works offline, syncs across devices. Brushed rose-gold design with bold tiles, light and dark mode.

**Deploy:** import the repo in Vercel (preset *Other*, no build), then add
`https://<your-domain>/**` to Supabase → Authentication → URL Configuration → Redirect URLs.
For a new Supabase project run `schema.sql` and fill `config.js`. Empty `config.js` = local-only mode.

No build step. MIT licensed.
