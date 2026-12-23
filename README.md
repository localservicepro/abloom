# Abloom Tree Care — Website

Static marketing site for **Abloom Tree Care** (abloomtreecare.com.au), a Canberra arboriculture company servicing the ACT and the surrounding NSW districts.

Positioned as an **arboriculture / tree management** company per the client change doc (26 & 28 Aug, then 2–5 Sep 2026 amendments; 116 items applied). Built to the Local Service Pro SEO strategy: keyword-targeted pages, LocalBusiness / Service / FAQPage / BreadcrumbList schema, business name, postal address and phone plus 11 service areas as on-page text, descriptive alt text on every image, self-referencing canonicals, `og:locale` `en_AU`, sitemap and robots.

## Structure

```
index.html                          → /            arborist canberra / tree management (primary)
services/tree-removal/index.html    → /services/tree-removal/    tree removal canberra
services/tree-pruning/index.html    → /services/tree-pruning/    tree pruning canberra (incl. cable bracing & planting)
services/stump-grinding/index.html  → /services/stump-grinding/  stump grinding canberra
services/hedge-trimming/index.html  → /services/hedge-trimming/  hedge trimming canberra (labelled "Hedge Pruning")
services/emergency-tree-removal/index.html → /services/emergency-tree-removal/  emergency tree removal canberra
services/arborist-reports/index.html → /services/arborist-reports/  arborist report canberra (consultancy arm)
about/index.html / contact/index.html / thank-you/index.html
assets/css/styles.css               → shared design system (source of truth, inlined into each page)
assets/js/main.js                   → nav, scroll-reveal animations, counters, form, video facade
assets/fonts/                       → self-hosted Bricolage Grotesque + Public Sans (latin, woff2)
tools/                              → inline-css.py, build-image-variants.py, build-srcset.py
assets/img/                         → optimized client photos (webp) + logo + favicons
assets/img/icons/                   → client-supplied service icons (webp, 256px, transparent)
sitemap.xml / robots.txt
```

URLs are extensionless: every page lives as `index.html` inside its own directory
(`/about/`, `/services/tree-removal/`, …), which every static host serves without
configuration. `index.html` (home) stays at the root.

No bundler, no framework — deploy the folder to any static host. Pages use root-absolute paths (`/assets/...`), so serve from the domain root.

## Performance: generated assets

The site is tuned for Core Web Vitals on a throttled mobile connection, which
means some assets are generated rather than hand-written. **Each has a single
source of truth; run the matching script after editing it.**

| You edited | Run | Why |
| --- | --- | --- |
| `assets/css/styles.css` | `python3 tools/inline-css.py` | The stylesheet is minified and inlined into all 10 pages. An external stylesheet is a render-blocking round trip worth roughly a second of First Contentful Paint on mobile. The `.css` file is the source of truth and is no longer requested by the browser. |
| Added or replaced a photo | `python3 tools/build-image-variants.py` then `python3 tools/build-srcset.py` | Builds the `-400w`/`-550w`/… renditions and rewrites every `srcset`, `sizes` and the homepage LCP preload from whatever is on disk. |

Both scripts are idempotent, so running them when nothing changed is a no-op.

Other deliberate performance choices, in case they look odd:

- **Fonts are self-hosted** in `assets/fonts/` (latin subset, variable woff2) and preloaded. Google Fonts cost a render-blocking third-party stylesheet plus two extra TLS handshakes.
- **The homepage video is a click-to-play facade.** Nothing is requested from YouTube, and no third-party cookies are set, until the visitor presses play. Playback then uses `youtube-nocookie.com`. The poster is `assets/img/video-poster.webp`.
- **Leads go through Sales Brain.** Every quote form posts (`multipart/form-data`) to `https://app.salesbrain.com.au/api/lead/b8dd8fc5-f71c-476c-9283-743a0744f1a2` with hidden `source_page`, `redirect` (`/thank-you/`) and the `_hp_url` honeypot. Sales Brain puts the lead into the CRM. The CRM external tracking script was removed (Dec 2026): do not add it back.
- **Logos and service icons are sized for their slot** (190x86 and 96x96), not scaled-down large files.

## Forms & lead capture

Every quote form (inline on `/` and `/contact/`, and the pop-up on every other page) posts to Sales Brain:

- `method="post"`, `enctype="multipart/form-data"`, `action="https://app.salesbrain.com.au/api/lead/b8dd8fc5-f71c-476c-9283-743a0744f1a2"`.
- Field names unchanged: `full_name`, `email`, `phone`, `service_needed`, `property_address`, `property_size`, `job_notes`, plus hidden `source_page` (the page path), `redirect` (`https://www.abloomtreecare.com.au/thank-you/`) and the `_hp_url` honeypot (hidden, never filled by people).
- Sales Brain maps the fields into the client's GoHighLevel account (Lead Source and contact source set) and redirects to `/thank-you/?name=<first name>`, which greets by first name.
- No GHL external-tracking script or form embed on any page: it was removed in Dec 2026 so each enquiry reaches the CRM once.

## Google reviews

The four reviews on the homepage, the 5.0 rating and the review count are
written into `index.html` and `about/index.html` by hand. They are real Google
reviews supplied by the client as screenshots, quoted verbatim.

Nothing updates them automatically, so **when the review count changes it has
to be edited in four places**:

- `index.html` — the rating badge in the hero, the `agg-rating` line in the
  reviews section, the "Read All 58 Reviews" button, and `reviewCount` in the
  LocalBusiness JSON-LD
- `about/index.html` — the rating badge in the hero

Grep for `58` to find them all. Keep the JSON-LD `reviewCount` in step with the
visible number: Google treats structured data that disagrees with the page as
a markup problem.

A live version was built and then removed at the client's request (commit
`04ab9ab`, reverted in the commit that follows it). If it is ever wanted back,
the Places API returns at most five reviews and does not let you choose which,
so handpicked testimonials cannot be live.

## Client copy rules (from the change doc)

These apply site-wide. Keep them in mind for any future copy:

- **No em dashes.** The client reads them as AI-written. Use full stops, commas or an en dash in definition lists.
- **No personal name and no street address.** Equipment-theft risk. Postal address only: P.O. Box 4429 Kingston ACT 2604. Location is always "Canberra", never a specific suburb base.
- **Arboriculture first.** The business manages trees; removal is one service, not the positioning. "Tree Removal Canberra" must not appear as the homepage title, H1 or meta.
- **Credentials matter.** AQF 5 (consulting) and AQF 3 (climbing) arborists, AS 4373-2007 for pruning, VALID for risk assessments, Urban Forest Act 2023 for ACT tree protection.
- **No "lopping" as a service.** It appears only on the tree pruning page, where it is explained as poor practice.
- **No powerline work claims.** Removed site-wide.
- **Legislation is linked, not just named.** ACT legislation referenced on the arborist consultancy page links to legislation.act.gov.au.
- **Consulting arborists are AQF Level 5, climbing arborists AQF 3.** Write them out in full rather than abbreviating in body copy.

## Launch checklist

- [x] **GA4**: measurement id `G-XZVPM07RCF`, installed on all 10 pages. On `/thank-you/` the tag passes an explicit stripped `page_location`, because the quote forms submit by GET and the visitor's name, email and phone are in the query string. Do not remove that override.
- [ ] **Search Console**: verify the domain and submit `sitemap.xml`.
- [ ] **Opening hours**: add `openingHoursSpecification` to the LocalBusiness schema on `index.html` once confirmed with the client (left out rather than guessed).
- [ ] **About page photo 2**: the change doc asks for `About Photo 2`, which is not in the Drive `New Photos` folder. The existing rigging photo is still in that slot.
- [ ] Confirm the hero/section photo choices with the client. All photos come from their Drive folder and can be swapped in `assets/img/`.
- [ ] `assets/video/` still holds the two self-hosted encodes (14 MB). Nothing references them now that the homepage is back on YouTube — delete them if the client is sure.
- [ ] The video facade poster is a frame from the client's own footage. If the YouTube video is different footage, swap `assets/img/video-poster.webp` for a still from it.
