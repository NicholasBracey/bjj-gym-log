# BJJ gym log

A two-day strength plan for Brazilian jiu-jitsu, with a phone-friendly tracker. No build step and no server.

## Run it

Locally: `python3 -m http.server` in this folder, then open http://localhost:8000.

To use it on a phone it needs HTTPS hosting. Cloudflare Pages or Netlify can deploy from a private repository
(no build command; publish the root folder). GitHub Pages from a private repository needs GitHub Pro or higher.
The hosted site is public unless the host protects it, but your log is never uploaded.

Then open the site and use "Add to Home Screen".

## Data

Sessions are stored in the browser on your device. Use "Download backup" now and then.
A different address or browser starts with an empty log until you restore a backup.

## Change the plan

Edit `PLAN` near the top of the script in `index.html`. Keep the short ids, as saved sessions use them.
