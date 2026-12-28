# Escaping The Tooltrap — Book Site (thetooltrap.com)

Production files for the one-page book site for *Escaping The Tooltrap* by Julie M. Adams, MSDM (Big Hook Media). Staged locally only — not yet deployed.

## Contents

- `index.html` — the complete static page (no build step). Dark charcoal + red design, real cover, published book description, ESCAPE Method™ section, book-buyer bonus band (gated template library at julie-adams.com/resources), author bio, Kit reader-list embed, "Free on Kindle — January 12–14, 2027" promo banner with Google Calendar + .ics calendar links, and an Also by Julie strip linking to brandlikeagirl.com.
- `images/escaping-the-tooltrap-cover.jpg` — Julie's master cover file, byte-identical to `~/workspace/goals/escaping-the-tooltrap-book-launch/files/cover/escaping-the-tooltrap-cover.jpg`. Never modify the original.

## Deployment

- Static site, deployed as its **own Netlify project** (no build command; publish directory = repo root).
- Suggested GitHub repo: `julieadamsconsulting/escaping-the-tooltrap` under Julie's account.

## Domain — action required at launch

- thetooltrap.com currently **301-redirects to shop.sevenhats.com via Cloudflare**. That redirect must be **retired** at launch and the domain's DNS pointed at the new Netlify project, then the custom domain `thetooltrap.com` (and `www`) added in Netlify.
- Until the redirect is retired, the domain will keep sending visitors to the shop no matter what is deployed.

## Analytics — GA4 only, NO HappierLeads pixel

- **Do NOT add Google Tag Manager (GTM-5KM7HHWK) or the HappierLeads pixel to this site.** Julie has exactly one HappierLeads pixel and it stays on julie-adams.com.
- This site is **GA4-only**: at launch, create a GA4 property/stream for thetooltrap.com under julieadamsconsulting@gmail.com, then add the gtag snippet with that new measurement ID to `index.html`. The staged file intentionally ships with no analytics tag until that ID exists.
- The Kit form embed (julie-adams.kit.com/d752bfd3d3) is the reader-list signup — it is a form, not a tracker, and stays.

## Launch checklist

1. Create the GitHub repo and upload these files — the cover is a binary file, so upload it through the GitHub web UI (the connector can't push binaries).
2. Create the Netlify project from the repo; deploy.
3. Retire the Cloudflare 301 redirect (thetooltrap.com → shop.sevenhats.com).
4. Point thetooltrap.com DNS at Netlify and add the custom domain (+ www) in the new project; wait for HTTPS to provision.
5. Create the GA4 property/stream for thetooltrap.com and add the gtag to `index.html`; redeploy.
6. Verify live: page renders at https://thetooltrap.com/, the cover serves as image/jpeg, both Amazon buttons work (Kindle https://www.amazon.com/dp/B0HG6T1N5K, paperback https://www.amazon.com/dp/B0HFC3XSZV), the Kit form loads, and both calendar links work (Google Calendar pre-filled Jan 12–14, 2027; the .ics download).
