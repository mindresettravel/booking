# Mind Reset Travel — Tour Package Booking

Customer booking website code is in `index.html`. It connects to the existing Supabase project and supports six stable booking page slots via `?page=1` through `?page=6`.

## Deployment
A GitHub Actions workflow is included at `.github/workflows/pages.yml`. It builds and publishes the repository root to GitHub Pages when a workflow run is triggered by a push to `main` or manually from Actions.

Expected URL after a successful Pages deployment:
https://mindresettravel.github.io/booking/

## Existing backend
- Supabase project: `kyscotvdhnlxujldgxrs`
- Edge Function: `create-tour-booking`
- Browser code uses the public publishable key only. Never add service-role or secret keys to this repository.

## Required launch setup
The current Supabase tables are empty. Before taking real customer bookings:
1. Add active packages to `public.tour_packages` and set `booking_page_no` to 1–6.
2. Add buses and seats to `public.buses` and `public.bus_seats`.
3. Add open dates to `public.departures`.
4. Create an Admin user in Supabase Authentication and insert that Auth user's UUID into `public.admin_users`.
5. Test a booking end-to-end.

## Payment notes
Payment information submitted by customers is a claim only. An admin must verify the transaction in the actual bKash/Nagad/Bank merchant account before confirming a booking. No live merchant payment API is connected.

## Not included yet
Automatic invoice email, Google Drive invoice storage, payment gateway integration, and a complete payment-verification dashboard are not enabled in this version. The old Apps Script and Google Sheet are separate and remain untouched.


Deployment workflow is configured to publish the site from the main branch.
