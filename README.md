# Wallace Mobile Services website
Static site, no build step. Local: `npx serve .` Deploy: import the folder in Vercel (Framework: Other), or run `npx vercel`.

## Settings (top of the script in index.html)
- `endpoint`: URL that accepts a multipart POST and returns 2xx (form service or serverless function with spam protection). Empty = nothing is sent.
- `showDiagnosticPrice`: true once $120 is confirmed.
- `reviews`: genuine reviews only.

## Before launch
- View every photo; confirm it is yours or licensed. Download copies into this folder: they currently load from the old Squarespace site and will break if it is closed.
- Confirm the FAQ's "insured and certified" and "same-day" claims (left off), and "fast response times" (left off).
- Add an og:image once photos are hosted here.
