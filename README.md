# Mind Reset Travel — Tour Booking Website

This repository contains the static customer booking website for Mind Reset Travel, connected to the existing Supabase project.

## Pages
- Customer booking: `?page=1` through `?page=6`
- Admin panel: `?admin=1`

## Stack
- GitHub Pages for static hosting
- Supabase Database, Auth, Row Level Security and Edge Functions

## Before launch
1. Configure Supabase Auth and create an admin user.
2. Add that user's UUID to `public.admin_users` with role `admin`.
3. Add tour packages, buses, seats and departures in Supabase Table Editor.
4. Test a booking and verify payment manually against the actual merchant account.
5. Enable GitHub Pages from Settings → Pages, branch `main`, folder `/ (root)`.

## Payment and invoice notes
Payment status is not automatically successful from a screenshot or transaction suffix. Admin must verify receipt in the actual bKash/Nagad/Bank merchant account. This initial version provides an Admin-side PDF download. Automatic Google Drive filing and customer email delivery are not configured yet.

## Security
Never commit Supabase service-role or secret keys. `config.js` must contain only the public publishable key. The old Apps Script project and spreadsheet remain separate and are not changed by this repository.
