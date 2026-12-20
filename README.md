# Jay Santoshi Watch: Website

The SEO-optimised website for **Jay Santoshi Watch**, a watch shop and watch & clock repair service at
Shop No. 1, Swapna Shilp Complex, Nigam Nagar, Chandkheda, Ahmedabad 382424.

It's a plain static site: fast HTML pages with no JavaScript framework, built by a small Python script.
The ready-to-deploy website is in the **`public/`** folder.

## What's inside (164 pages)

| Section | URL | Purpose |
| --- | --- | --- |
| Home | `/` | Main page for "watch shop / watch repair Chandkheda" |
| Services (16) | `/services/<service>/` | Repairs (watch, battery, strap, chain, glass, servicing, movement, clock, car-key battery) and shop pages (watches, wall clocks, accessories, smartwatch straps, batteries, gifts) |
| Areas (56) | `/areas/<area>/` | One page per locality in Ahmedabad and Gandhinagar ("watch shop in Motera", etc.), in 3 distance tiers |
| Area + service (48) | `/areas/<area>/<service>/` | Neighbouring areas × 4 key services ("watch battery replacement in Sabarmati"). Don't add more: they get very few searches |
| Brands (26) | `/brands/<brand>/`, `…/watches/`, `…/service/` | 12 brands; brands we sell also get a sales page and a service page |
| Guides (10) | `/guides/<guide>/` | Answer-first articles for Google, AI Overviews, ChatGPT and Perplexity |
| FAQ, About, Contact | `/faq/`, `/about/`, `/contact/` | |

**SEO / AEO / GEO features**
- JSON-LD on every page: `Store`/`LocalBusiness` (name, address, phone and hours exactly as on Google), `Service`, `FAQPage`, `BreadcrumbList`, `Article`, `WebSite`
- A "Quick answer" box at the top of each page, so AI answer engines can quote it
- `sitemap.xml`, `robots.txt` (explicitly allows Google, Bing, ChatGPT, Claude, Perplexity and other bots), `llms.txt`
- Canonical URLs, Open Graph / Twitter cards, a social share image, geo meta tags
- Gujarati and Hindi search phrases on every service and area page
- Mobile-first design with a sticky Call / WhatsApp / Directions bar, and a Google Map embed

## Deploy (pick one)

**Vercel (recommended):** go to vercel.com → Add New → Project → import this repo → Deploy.
`vercel.json` already points to `public/`, so you don't need to change any settings.

**Netlify:** go to app.netlify.com → Add new site → Import from Git → pick this repo. `netlify.toml` is already set up.

**GitHub Pages:** go to Settings → Pages → Source: *GitHub Actions*, then in the Actions tab run "Deploy to GitHub Pages".

## After deploying: important steps

1. **Domain:** the site lives at https://www.jaysantoshi.watch (`SITE_URL` in `src/data.py`). The old `jay-santoshi-watch.vercel.app` address still works; every page's canonical tag points to the custom domain, so search engines index only www.jaysantoshi.watch.
2. **Google Search Console:** add the site, verify it, and submit `https://<your-domain>/sitemap.xml`.
3. **Bing Webmaster Tools:** import from Search Console. ChatGPT search uses Bing's index.
4. **Google Business Profile:** put the website URL in the "Website" field of your Maps listing.
5. **Keep NAP identical** (Name, Address, Phone) on Google, Justdial and every other listing.
6. Keep asking happy customers for Google reviews. Reviews are the biggest local ranking factor.

## Analytics: counting calls, WhatsApps and direction requests

Google Analytics 4 is on (`GA4_ID = "G-NM9G1EMDLD"` in `src/data.py`; set it to `""` to switch it off).
The tag loads after the page has finished loading, so it doesn't slow the site down.
Don't also add the `GTM-5FNZ7ZWQ` snippet: it loads the same Google tag, and every visit would be counted twice.

Every page records these events, each with `link_location` (`sticky_bar`, `header`, `footer` or `page`) and `link_text`:

| Event | Fired when someone taps |
| --- | --- |
| `call_click` | a phone number |
| `whatsapp_click` | a WhatsApp button (`link_text` "WhatsApp a photo first" = the photo-quote button) |
| `directions_click` | Directions / Get directions |
| `write_review_click` | Write a review |
| `reviews_click` | the ★ rating link |
| `map_click` | Open in Google Maps (contact page) |

To finish setting up:
1. In GA4, open Admin → Events and mark `call_click`, `whatsapp_click` and `directions_click` as **key events**.
2. In GA4 Admin, link Search Console, so search queries and visits show up side by side.
3. In Google Business Profile, set the Website field to
   `https://www.jaysantoshi.watch/?utm_source=google&utm_medium=organic&utm_campaign=gbp`
   so visits from the Maps listing show up as their own campaign. The canonical tag still points to the clean URL.

The WhatsApp buttons pre-fill the page or area the visitor was on ("Hello, I am from Gandhinagar…"), so the shop can see where each chat came from.

## Reviews QR card

`https://www.jaysantoshi.watch/review/` forwards to the shop's Google "write a review" form (`write_review_url` in `src/data.py`).
Print it as a QR code for the counter. The page is `noindex` and isn't in the sitemap.

## Page dates in the sitemap

`src/lastmod.json` stores a fingerprint of each page's title, description and main content.
A page's `<lastmod>` (and the "Updated" date on guides) only moves when that content changes, not on every rebuild,
so Google can trust the dates. Commit `src/lastmod.json` together with the rebuilt `public/` folder.

## Editing content

All the shop details, services, areas and brands are in **`src/data.py`**. The guide articles are in **`src/guides.py`**.
After editing, rebuild the site:

```bash
python3 src/build.py      # needs Python 3; Pillow is optional (for PNG icons)
```

Then commit and push. Vercel and Netlify redeploy automatically.

To add a new area, copy one entry in `AREAS`, change it, and rebuild. Its page, links and sitemap entry are created automatically.

**Brand logos** live in `src/static/img/brands/` and are listed in `BRAND_LOGOS` in `src/data.py` (with where each came from). Sonata, Lamex and Ajanta show their name until a clean logo file is added: drop the file in that folder, add one line to `BRAND_LOGOS`, and rebuild. Only brands the shop sells get logos; service-only brands stay as text.

## Home-page video

The hero video (`src/static/video/`) is made from the shop photos by `python3 src/make_video.py` (needs Pillow and ffmpeg).
The page shows the poster image instantly and only downloads the ~0.9 MB video after the page has loaded and the video is on screen.
It is skipped for data-saver, 2G and reduced-motion visitors, so page speed isn't affected.
To use a real video instead, replace `shop-tour.mp4` / `shop-tour.webm` (keep them short, muted and under ~1–2 MB) and `shop-tour-poster.webp`.
