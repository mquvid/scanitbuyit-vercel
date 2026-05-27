# ScanItBuyIt — Next.js

Converted from plain HTML to Next.js 14 (App Router).

## Project structure

```
app/
  layout.js              ← replaces <head> — metadata, fonts, analytics
  page.js                ← replaces offer.html body
  globals.css            ← base styles
  page.module.css        ← hero section styles
  components/
    AnnouncementBar.js   ← top announcement strip
    Header.js            ← sticky nav with mobile menu (client component)
    Footer.js            ← footer with nav columns
    OffersSection.js     ← fetches + renders offer cards (client component)
  api/
    offers/
      route.js           ← GET /api/offers — replaces offers.js fetch
```

## Why the JSON error is fixed

The old `offers.js` did `await response.json()` directly.
If the server returned an empty response or crashed, this threw
`Unexpected end of JSON input`.

The new `OffersSection.js` does:
1. `await res.text()` first
2. Checks the text is not empty
3. Then parses it
4. Wraps everything in try/catch so errors show a friendly message

The API route (`/api/offers/route.js`) always returns valid JSON —
even on error it sends `{ error: "..." }` with status 500.

## Run locally

```bash
npm install
npm run dev
# open http://localhost:3000
```

## Deploy to Vercel

1. Push this folder to a GitHub repo
2. Go to vercel.com → Add New Project → import the repo
3. Vercel auto-detects Next.js — click Deploy
4. Done. Your URL: https://your-project.vercel.app

## Add your real data

Replace the mock array in `app/api/offers/route.js` with your
actual database query or Razorpay product fetch.
