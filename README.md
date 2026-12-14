# Umniah Enterprise – CCTV Selector tool (static site)

A single static web page. No build step, no server code, no framework.

## Files (keep them together)
- `index.html` – the whole tool (questions, product catalogue with selling prices, pricing, preview, exports)
- `template.b64.txt` – the Umniah Word offer template (base64-encoded .docx)
- `offer/*.jpg` – page images used to build the PDF offer
- `vercel.json` – basic security headers

## Deploy on Vercel
1. Create a new Vercel project and upload this folder (or push it to a Git repo and import it).
2. Framework preset: **Other**. Build command: *none*. Output directory: `.` (the folder root).
3. Deploy. The tool opens at the project URL.

Any static host works the same way (Netlify, Azure Static Web Apps, IIS, Nginx, SharePoint is not suitable).

## Needs internet access to
- cdn.jsdelivr.net, cdnjs.cloudflare.com – PDF, Word, Excel and screenshot libraries
- fonts.googleapis.com / fonts.gstatic.com – fonts
For an offline intranet, download those libraries/fonts and point the `<script>`/`<link>` tags in index.html to local copies.

## What is different from the version inside Claude
- **No offer log / Admin report.** Inside Claude, every download is recorded and the owner sees an Admin page. Outside Claude this part is switched off automatically; downloads still work.
- **No access control by itself.** Anyone who can open the URL can use the tool. Protect it with Vercel Deployment Protection (Vercel Authentication or Password Protection) or put it behind the company SSO.
- **Prices are inside index.html.** Anyone who can open the page can read the selling prices (13% markup on net cost is fixed in the page). Keep the URL internal.

## Bringing back the offer log (optional, needs a developer)
Each download already builds a full offer record in the function `logOffer(s, fmt)` in index.html.
Replace its body with a `fetch('/api/offers', {method:'POST', body: JSON.stringify(record)})` to a small
serverless function (e.g. Vercel Function + Postgres/Supabase), and add company sign-in (e.g. Microsoft Entra ID)
so the record carries the user's identity. An admin report page can then read the same table.

## Updating prices
Prices come from the Hikvision Jordan Price Book (Oct 2026), net of 16% sales tax, plus 13% markup.
To update, ask for the tool to be rebuilt from the new price book.
