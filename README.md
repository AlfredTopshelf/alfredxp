# alfredxp.com — The Alfred Experience

The public page for the Alfred Experience retreat (Costa Rica, in partnership with Vivara).
A static site: no build step, no framework. Hosted on GitHub Pages from the `main` branch (root): every push to `main` goes live.
The custom domain is set by the `CNAME` file; `.nojekyll` tells Pages to serve the files as they are.

## Files
- `index.html` — the whole page (styles and script inline).
- `media/` — the Vivara film, web encodes (720p plays in the hero, 1080p in the full-screen player, a tiny blurred copy behind the desktop hero) and its poster frames.
  When you replace one, give it a new file name (e.g. `-v2`) and update the path in `index.html`, so no visitor keeps an old copy.
- `img/` — stills taken from the film, the Alfred Experience logo, the fleur-de-lis ornament.
- `img/xp/` — JayBe's Costa Rica photos (Feb 2026) used in the day-by-day agenda. `d4-shore` is an AI edit of his beach photo (a bystander removed).
- `media/clips/` — short silent loops (540×960, about 3–6 s) cut from JayBe's own videos, with a poster frame each. They load and play only while on screen, each has a pause button, and nothing autoplays for visitors who ask for reduced motion or data saving.
  Cuts were chosen so that guides and makers are not identifiable (hands and tables only), and the number plate in `d3-ride` is blurred.
- `img/vivara/` — estate and villa photos from Vivara's own pages; `media/vivara-film-*` is Vivara's trailer, trimmed.
- `404.html`, `robots.txt`, `sitemap.xml`, `site.webmanifest`, icons, `og-image.jpg` (link preview).
- `vercel.json` only matters if the site ever moves to Vercel (cache + security headers); GitHub Pages ignores it.

## Invitation requests
The form sends each request straight from the browser to Klaviyo (client Subscriptions API, public key only):
- Klaviyo account public key: `Wc5XBq`
- List: **Alfred Experience Waitlist** (`VhVuLc`), single opt-in
- Email marketing consent only (no SMS consent is collected).
- Saved on the profile: first/last name, email, phone (also as `phone_number` when it is a valid international number), and custom properties
  `Alfred Experience - Guests`, `- Phone`, `- Society member`, `- Note`, `- Source`, plus any `utm_*` / `ref` from the link.

To change the list, edit `KLAVIYO` near the top of the script in `index.html`.

## Copy rules
No substance-specific language and no effect claims anywhere on this site. Vivara's brand book also keeps these words off anything carrying its name: ceremony, retreat, journey, healing, sacred, sanctuary, transformational, mindfulness, bespoke, detox. Prices and dates are not published; they go out with each invitation.

## DNS (GoDaddy)
- `A` records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- `CNAME` for `www`: alfredtopshelf.github.io
