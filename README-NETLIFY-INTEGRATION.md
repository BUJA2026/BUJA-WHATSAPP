# Integrating with your BUJA site on Netlify

This folder is built specifically to drop into your existing Netlify site.
Netlify runs backend code as serverless Functions rather than an always-on
server, so this version differs from a typical Node server: no `server.js`,
and leads are stored in Netlify Blobs (Netlify's built-in database) instead
of a local file, since Functions don't keep files between requests.

## 1. Copy these into your existing site's repo

```
your-existing-site/
├── netlify/
│   └── functions/          <- copy this whole folder in
│       ├── webhook.js
│       ├── leads.js
│       └── lib/
├── netlify.toml             <- merge with your existing one if you have it
└── public/ (or wherever your site publishes from)
    └── leads-dashboard.html <- copy this in, link to it from your site nav
```

If you already have a `netlify.toml`, just add the `[[redirects]]` blocks
from this one into yours, and set `functions = "netlify/functions"` under
`[build]`. If your `publish` folder is different (e.g. `dist`, `build`,
`_site`), move `leads-dashboard.html` there instead of `public`.

## 2. Install the two new dependencies

In your existing site's `package.json`, add:

```bash
npm install @netlify/blobs axios
```

## 3. Set environment variables in Netlify (not a .env file)

Netlify Functions read environment variables from your Netlify site
settings, not a local `.env` file (that's only for local dev). Go to:

**Site settings > Environment variables** and add:

| Key | Value |
|---|---|
| `WHATSAPP_TOKEN` | from Meta App > WhatsApp > API Setup |
| `WHATSAPP_PHONE_NUMBER_ID` | from the same screen |
| `WEBHOOK_VERIFY_TOKEN` | any random string you choose |
| `ANTHROPIC_API_KEY` | from console.anthropic.com |
| `HUMAN_HANDOFF_KEYWORDS` | `price,quote,bei,gharama,complain,malalamiko,refund` |

Netlify Blobs needs no extra keys, it works automatically once deployed on
Netlify's infrastructure.

## 4. Deploy

Push to the branch your Netlify site auto-deploys from, or run:

```bash
netlify deploy --prod
```

Netlify will pick up the functions automatically from the `functions`
directory set in `netlify.toml`.

## 5. Point Meta's webhook at your live site

In Meta App > WhatsApp > Configuration > Webhook:

- Callback URL: `https://yourbujasite.com/webhook`
  (the redirect in `netlify.toml` routes this to the function)
- Verify token: the same string you set as `WEBHOOK_VERIFY_TOKEN`
- Subscribe to the `messages` field

## 6. View your dashboard

Once deployed, visit `https://yourbujasite.com/leads-dashboard.html`
(or whatever path you placed it at). Consider linking it from an admin-only
section of your site, or leaving it unlinked and only accessible by direct
URL if you don't have auth set up on your site yet.

## Local testing before deploying

```bash
npm install -g netlify-cli   # if you don't have it
netlify link                 # connects this folder to your Netlify site
netlify dev                  # runs functions + your site locally, with Blobs working
```

`netlify dev` reads env vars from your linked site's settings automatically,
so you don't need a local `.env` for this part.

## Finding new customers

The prospect-research script from the standalone version works the same way
here, it's a local script you run yourself (not a deployed function), so
copy `lib/lead-research.js` from the original bundle and run it with
`node lead-research.js` whenever you want a fresh list. It writes a markdown
file locally rather than needing Blobs.
