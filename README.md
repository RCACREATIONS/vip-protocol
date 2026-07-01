# VIP Protocol — vercel-ready static site

A single-page static site (no framework, no build step). All CSS/JS is inline in `public/index.html`; fonts load from Google Fonts.

## Deploy to Vercel

**Option A — Vercel CLI**
```bash
npm i -g vercel
cd vip-protocol-vercel
vercel        # first deploy, follow prompts
vercel --prod # production deploy
```

**Option B — GitHub + Vercel dashboard**
1. Push this folder to a GitHub repo.
2. Go to vercel.com → New Project → import the repo.
3. Framework preset: "Other" (or leave auto-detect — it'll find the static `public/` folder).
4. Deploy.

No environment variables or build command needed.

## Known placeholders to update before going live

In `public/index.html`:
- Phone: `+234 000 000 0000` (search `tel:`)
- WhatsApp: `wa.me/2340000000000` (search `wa.me`)
- Email: `info@vipprotocol.ng` (search `mailto:`)

## Booking form

The booking flow (`submitBooking()` in the `<script>` block) is currently **front-end only** — it generates a fake reference number and shows a success screen, but doesn't send data anywhere (no email, no database, no WhatsApp message). Let me know if you want it wired up to actually deliver bookings (e.g. via Resend, Formspree, or a WhatsApp deep link with prefilled details) and I'll add it.
