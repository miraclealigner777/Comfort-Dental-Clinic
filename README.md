# Comfort Dental Clinic — Website

A Next.js (App Router) website for Comfort Dental Clinic, Siliguri.

## Run it locally

You'll need [Node.js](https://nodejs.org) 18+ installed.

```bash
npm install
npm run dev
```

Then open http://localhost:3000

## Deploy it

The easiest free option is **Vercel** (made by the creators of Next.js):

1. Push this folder to a GitHub repo
2. Go to vercel.com → "New Project" → import the repo
3. Click Deploy — no configuration needed

You'll get a live URL immediately, and can attach your own domain later for free.

## Still to fill in

- **Clinic hours** — currently a placeholder in the Contact section (`app/components/Contact.js`)
- Swap in higher-resolution photos if you have them — the uploaded images are phone-camera size, which is fine for web but won't look crisp if displayed very large

## Structure

```
app/
  layout.js          — fonts, page metadata
  page.js             — assembles all sections
  globals.css         — design tokens & styles
  components/         — one file per section (Header, Hero, Services, etc.)
public/images/         — clinic photos + logo.svg
```

## Notes

- Phone number (070981 68009) is wired up as both a tap-to-call link and a WhatsApp link (`wa.me/917098168009`) throughout the site, including a floating WhatsApp button.
- The "Get Directions" and "See all reviews" links go directly to Google Maps — nothing routes through any third party.
