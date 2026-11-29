# alfredxp.com — The Alfred Experience

The public page for the Alfred Experience retreat (Costa Rica, in partnership with Vivara).
A static site: no build step, no framework. Vercel deploys every push to `main`.

## Files
- `index.html` — the whole page (styles and script inline).
- `media/` — the Vivara film, web encodes (720p plays in the hero, 1080p in the full-screen player, a tiny blurred copy behind the desktop hero) and its poster frames.
  These are cached for a year: when you replace one, give it a new file name (e.g. `-v2`) and update the path in `index.html`.
- `img/` — stills taken from the film, the Alfred Experience logo, the fleur-de-lis ornament.
- `404.html`, `robots.txt`, `sitemap.xml`, `site.webmanifest`, icons, `og-image.jpg` (link preview), `vercel.json` (cache + security headers).

## Invitation requests
The form sends each request straight from the browser to Klaviyo (client Subscriptions API, public key only):
- Klaviyo account public key: `Wc5XBq`
- List: **Alfred Experience Waitlist** (`VhVuLc`), single opt-in
- Email marketing consent only (no SMS consent is collected).
- Saved on the profile: first/last name, email, phone (also as `phone_number` when it is a valid international number), and custom properties
  `Alfred Experience - Guests`, `- Phone`, `- Society member`, `- Note`, `- Source`, plus any `utm_*` / `ref` from the link.

To change the list, edit `KLAVIYO` near the top of the script in `index.html`.

## Copy rules
No substance-specific language and no effect claims anywhere on this site. Prices and dates are not published; they go out with each invitation.
