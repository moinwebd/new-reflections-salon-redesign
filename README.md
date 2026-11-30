# New Reflections Salon — Redesign Concept (MoinWeb demo)

**Unsolicited redesign concept by [MoinWeb](https://moinweb.info) — not the official website of New Reflections Salon LLC, and not affiliated with or endorsed by the salon.**

A modern 3-page concept for a family hair salon + tanning salon in Waynesboro, Pennsylvania, whose live site (last updated 13 October 2022, copyright 2014–2021) still uses image-based navigation ("Click picture for services"), a "Share on Twitter" button, no text menu, no online booking and no email address.

## Pages

| Page | Contents |
|---|---|
| `index.html` | Hero with arch-mirror visual, open-now status, quick facts, services marquee, full service menu (6 groups), why-us, real Birdeye reviews (4.5★ / 109), hours + location, FAQ accordion, call CTA |
| `about.html` | Story (founded 2011), at-a-glance fact rail, 3-date timeline, 3 working rules, owners Kelly Miller & Tangie Dunbar |
| `contact.html` | Full NAP, hours table with today highlighted, directions (Potomac Center landmarks), demo callback form (does **not** send), "before you call" checklist |

## Visual direction

Warm editorial salon, deliberately different from the other MoinWeb demos: cream paper `#FAF3E8`, espresso ink `#221A13`, copper accent `#B0512A` (a hair-colour echo), blush tint `#F1DDCF`. Type: **Fraunces** (display serif) + **Outfit** (body) + **JetBrains Mono** (eyebrow labels like `02 // THE SERVICE MENU`). Signature elements: an arch-shaped "mirror" monogram panel, a services marquee, a salon price-board menu with dotted leaders, numbered sections, staggered IntersectionObserver reveals, hover micro-interactions, `prefers-reduced-motion` respected. All icons are custom SVG line icons — **zero emoji**. Photos are the salon's own, downloaded into `assets/images/` (see "Photos" below) — never hotlinked, never stock. No gradients, no glassmorphism.

## Photos (the salon's own — added 30 November 2026)

All 8 photos were downloaded from the salon's own website, newreflectionssalonllc.com, into `assets/images/` and placed next to related content. No stock photos, no photos from any other business, no hotlinking.

| File | Shows | Source URL | Placed |
|---|---|---|---|
| `salon-interior.jpg` (831×440, 61 KB) | Salon floor — styling chairs, mirrors, purple "Be creative" wall | https://www.newreflectionssalonllc.com/wpimages/wp990c4523_05_06.jpg | index.html — "Inside the salon" gallery (lead photo) |
| `private-station.jpg` (533×400, 30 KB) | Private styling station — single chair on a round mat | https://www.newreflectionssalonllc.com/dscn0489-v2.jpg | index.html — "Inside the salon" gallery (hair-replacement fitting) |
| `fall-sign.jpg` (761×544, 41 KB) | Lightbox sign: "Fall into a new do" with pink lips | https://www.newreflectionssalonllc.com/wpimages/wp2e834a22_05_06.jpg | index.html — "Inside the salon" gallery |
| `scissors-comb.jpg` (203×106, 5 KB) | Hairdressing scissors on a pink comb | https://www.newreflectionssalonllc.com/wpimages/wp7db2f63b_05_06.jpg | index.html — "Cut, Style & Finish" service group |
| `reception-desk.jpg` (375×189, 14 KB) | Reception desk with certificates and product displays | https://www.newreflectionssalonllc.com/wpimages/wp9ca0851b_05_06.jpg | about.html — story; contact.html — visit info |
| `kids-chair.jpg` (203×106, 6 KB) | Ride-on car chair for children's cuts | https://www.newreflectionssalonllc.com/wpimages/wp26d270c1_05_06.jpg | about.html — "Everyone is welcome in the chair" rule |
| `joico-products.jpg` (148×129, 4 KB) | JOICO hair care bottles on the shelf | https://www.newreflectionssalonllc.com/wpimages/wp7f1c2260_05_06.jpg | about.html — fact rail, "On the shelf" |
| `woodys-gel.jpg` (300×400, 16 KB) | Woody's for Men Mega Firm Gel bottles | https://www.newreflectionssalonllc.com/dscn0453.jpg | about.html — fact rail, "On the shelf" |

Not usable, so not used: the salon's staff-page portraits and most gallery-page photos return a 1×1 placeholder from the server (files missing); one homepage image was blocked by a Cloudflare challenge page. No staff photos exist in the demo — the About page still names only the two owners, as before.

## Verified facts used (checked live 30 November 2026)

| Fact | Source |
|---|---|
| Name: New Reflections Salon LLC (& Tanning) | newreflectionssalonllc.com (homepage) |
| Address: 704 South Potomac Street, Waynesboro, PA 17268 — north corner of the Potomac Center, same plaza as Parlor House Restaurant & Save-A-Lot | newreflectionssalonllc.com/contact.html |
| Phone: (717) 387-5304 | Homepage, services, contact pages + all directories |
| Hours: Mon 10–3, Tue–Thu 10–7, Fri 9–3, Sat 9–2, Sun closed (printed twice on the site) | newreflectionssalonllc.com + Birdeye |
| Services: cuts (wet/buzz/shampoo/specialty/beard-bang trim/blow-dry-curl-roller set), perms + specialty wrap, facial waxing (brow/lip/chin), colour (all-over, cap highlights, foils, lightener, men's, glossing/Prisms, individual foils, toner, conditioning), extensions, custom hair pieces & wigs (men & women), tanning | newreflectionssalonllc.com/services.html |
| hairtalk extensions; New Image 100% hand-made replacement solutions, private-station fitting; JOICO products | Homepage |
| Founded 2011 by Kelly Miller & Tangie Dunbar; grown through two expansions | Giftly business profile |
| Kelly — 30 years behind the chair, celebrated Aug 2026; focus on colour & hair replacement | Salon Facebook page, 19 Aug 2026 |
| Rating 4.5★, 109 reviews; the 3 quotes on the homepage are verbatim public reviews from that page | reviews.birdeye.com/new-reflections-salon-llc-tanning-168127448194852 |
| Appointments recommended; walk-ins accepted; major credit cards; free lot parking; wheelchair-accessible entrance | Google/USCP/YellowPages listings |
| Facebook: facebook.com/newreflectionssalonwaynesboro | Salon Facebook posts |
| No email address published; no online booking; site copyright © 2014–2021; last update Thursday, October 13, 2022 | newreflectionssalonllc.com (all pages) |

## Deliberately left out / unverified

- **Prices** — the salon publishes none. The demo says so plainly ("call for prices") and invents no price list.
- **Email** — none exists publicly. The contact form is a demo that sends nothing; the site tells visitors to call.
- **Nails & massage** — mentioned only in a single Birdeye reviewer comment ("full service salon including nails, tanning, and massage"), not on the salon's own service list. Left out of the services menu.
- **Individual stylist names** (Michelle, Grace, Jill, Stacey, Tammy appear in reviews/Facebook posts) — the salon's own staff page lists no names or bios, and rosters change. Only the two owners are named; the About page says so.
- **"Nine stylists" headcount** — appears on the Giftly profile but is not confirmed by the salon's own site; not used on the site.
- **Friday hours conflict** — YellowPages lists Fri 10:00–17:00, but the salon's own site (three pages) and Birdeye say Fri 9:00 am–3:00 pm. The site's own hours were used.
- **No LinkedIn profile** found for the business.
- **Geo coordinates** (39.7472, −77.5898) in the JSON-LD come from a directory listing (qmberi), not the salon — approximate only.
- **Review counts vary by source/date** (Birdeye showed 107 in search snippets, 109 on the live page fetch; other aggregators show 83–105). The site uses the live Birdeye fetch of 30 Nov 2026 (109) and dates it.

## Copy note

All marketing copy was rewritten fresh for this concept. The salon's own sentences were not lifted as blocks; where a fact is quoted (e.g. the "customised to fit that particular individual" principle), it is paraphrased in the site's own voice and the source is noted here.

## Deploy

Static files only — no build step, no backend. `netlify.toml` publishes `.` (the folder root). The contact form is client-side only and sends nothing.
