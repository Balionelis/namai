# euromaga.lt: SEO audit (prospect review)

**Date of research:** 29 Nov 2026
**Market:** Google Lithuania (Semrush `lt` database)
**Sources:** Semrush (domain, keyword, SERP and competitor reports) + a direct fetch of euromaga.lt (homepage, robots.txt, sitemaps, inner pages)
**Status:** internal working notes, not client-ready

All traffic, volume and ranking figures are Semrush estimates. Semrush shows small Lithuanian searches as a floor of 20–30/mo and undercounts local intent, so real demand is likely a bit higher.

---

## 1. Summary

- Euromaga is a real metal fabrication and powder-coating business in Kretinga (Klaipėda region) with a website that is almost invisible on Google.
- **Organic traffic is currently zero.** It peaked at ~84–90 visits/mo in the first half of 2026 from 3–5 keywords, then fell to 0 by Sep–Oct 2026.
- The site has **2 real pages** (home and gallery, plus English copies). Services exist only as one paragraph each on the homepage, so nothing can rank for service searches.
- Their niche has about **7,000 searches/mo** across relevant keywords, with keyword difficulty of **0–19/100** (very easy).
- **Competition is weak.** Directories (skelbiu.lt, rekvizitai.vz.lt, paslaugos.lt, info.lt) take most top spots. The best specialist competitor gets fewer than 300 visits/mo.
- **No signs of anyone doing SEO:** no H1, default homepage title, auto-generated meta description, images without alt text, no service pages, no local SEO.
- **Verdict:** a good prospect with an easy win. The upside is modest in traffic terms (realistic target 200–500 visits/mo in 6–12 months), but B2B metalwork orders are high-value.

---

## 2. The business

| | |
|---|---|
| What they do | Custom metal products and structures, powder coating (miltelinis dažymas), design/engineering, transport/delivery |
| Customers | B2B (custom metal parts for the furniture industry) and exterior/interior metal products |
| Location | Kretinga, Lithuania. Two sites: powder-coating shop at Klaipėdos g. 127D, office and production at Pasieniečių 33R |
| Hours | Mon–Fri 8:00–17:00 |
| Products seen in gallery | Furniture/armchair legs, sheet-metal tables, round coffee tables, glass holders, metal frames, exterior metalwork |
| Contacts on site | Separate contacts for director, production, powder-coating shop and sales |

Homepage copy (in Lithuanian), quoted from the site:
> METALO KONSTRUKCIJOS IR MILTELINIS DAŽYMAS. Aukščiausios kokybės metalo gaminiai interjerui ir eksterjerui.
> Services: Metalo gaminiai · Miltelinis dažymas · Projektavimas · Transportavimas

---

## 3. Current search visibility

### Domain overview
Semrush's current `domain_rank`, `resource_organic` and organic competitors reports all return **no data** for euromaga.lt, because the domain ranks for nothing right now.

### Traffic history (Semrush, Google Lithuania)

| Month | Semrush rank | Keywords | Organic visits/mo |
|---|---|---|---|
| Oct 2026 | 0 | 0 | 0 |
| Sep 2026 | 0 | 0 | 0 |
| Aug 2026 | 128,424 | 3 | 5 |
| Jul 2026 | 130,054 | 3 | 5 |
| Jun 2026 | 43,273 | 3 | 84 |
| May 2026 | 42,720 | 3 | 84 |
| Apr 2026 | 41,235 | 5 | 90 |
| Mar 2026 | 41,208 | 5 | 90 |
| Feb 2026 | 41,690 | 3 | 87 |
| Jan 2026 | 42,417 | 3 | 87 |
| Apr–Dec 2025 | 0 | 0 | 0 |
| Dec 2024–Mar 2025 | 451k–917k | 1–2 | 0 |

- No Google Ads activity at any point (0 paid keywords).
- The drop to zero lines up with a page update on **8 Sep 2026** (page-sitemap `lastmod`). Worth asking them what changed then.
- Your Semrush plan blocks historical keyword reports, so I couldn't see **which** keywords they lost.
- Google Site Kit is installed, so they very likely have Search Console and Analytics. Ask for access to get real numbers.

---

## 4. Technical and on-page findings

Site stack: WordPress 7.1.5, Elementor 4.4.1 (+ Header Footer Elementor), OceanWP theme, All in One SEO 5.0.5.1, Weglot (EN translation), Omnisend, Google Site Kit.

| # | Issue | Detail | Severity |
|---|---|---|---|
| 1 | Only 2 indexable pages | Sitemap lists only `/` and `/galerija/` (+ `/en/` copies). No service, contact or location pages. `/paslaugos/` and `/kontaktai/` return 404 | High |
| 2 | No H1 on any page | Homepage, gallery and EN pages all have 0 H1. Homepage H2s: "METALO KONSTRUKCIJOS IR MILTELINIS DAŽYMAS", "MŪSŲ PASLAUGOS", "GALERIJA", "KONTAKTAI" | High |
| 3 | Default title | Homepage title is `Pagrindinis - euromaga.lt` ("Home"). EN: `Home - euromaga.lt`. Gallery: `Galerija - euromaga.lt`. No service, no location, no brand name | High |
| 4 | Auto-generated meta description | AIOSEO pulled raw page text, cut off mid-sentence, including button labels: "METALO KONSTRUKCIJOS IR MILTELINIS DAŽYMAS Aukščiausios kokybės… Susisiekti MŪSŲ PASLAUGOS Metalo gaminiaiGaminame…". Same text used for og:description | High |
| 5 | Thin content | Homepage has ~151 words of visible text | High |
| 6 | Images without alt text | 14 of 19 homepage images have no alt. Gallery files have names like `1000002432.jpg`, `IMG_2658-2-edited.webp`, Facebook exports (`428598453_788128033336497_…_n.jpg`). ~90 gallery images are their best content and get no image-search value | Medium |
| 7 | No local SEO | Schema is only Organization/WebSite/WebPage/Breadcrumb. No LocalBusiness schema, no city pages, despite two physical sites in Kretinga | Medium |
| 8 | No blog/FAQ | Competitors (lauresta.lt, betriolis.lt) rank with "kas yra miltelinis dažymas" explainer articles | Medium |
| 9 | Header/footer templates in sitemap | `elementor-hf-sitemap.xml` exposes Elementor header/footer templates to search engines | Low |
| 10 | Duplicate gallery URL | Homepage links to both `/galerija` and `/galerija/` | Low |

What's fine: HTTPS works, `robots.txt` is clean (blocks only `/wp-admin/`) and points to the sitemap, canonical tags are self-referencing, `lang="lt-LT"` is set, and there is an English version.

---

## 5. Keyword potential

All Semrush Lithuania, monthly searches. KD = Semrush keyword difficulty (0–100). Intent codes from Semrush: 0 commercial, 1 informational, 3 transactional.

### 5.1 Powder coating (core service), ~850/mo

| Keyword | Volume | CPC € | KD |
|---|---|---|---|
| miltelinis dazymas | 480 | 0.67 | 10 |
| miltelinis dažymas | 170 | 0.70 | 10 |
| miltelinis dazymas klaipeda | 40 | 0.30 | 0 |
| metalo dažymas | 40 | 0.66 | 0 |
| metalo dazymas milteliniu budu | 30 | – | 0 |
| miltelinio dazymo technologija | 30 | 0.22 | 0 |
| miltelinis dazymas spalvos | 30 | – | 0 |
| miltelinis dazymas kaunas | 30 | 0.74 | 0 |
| miltelinis dazymas vilnius | 30 | 0.74 | 0 |
| miltelinis dažymas šiauliai | 20 | 0.33 | 0 |
| dazymas milteliniu budu (+ klaipeda / kaunas) | 20 each | 0–0.57 | 0 |
| metalo dazymas milteliniu budu kaina | 20 | 0.43 | 0 |
| milteliniai dazai metalui | 20 | 0.27 | 0 |

Adjacent: miltelinio dažymo įranga 140, milteliniai dažai 110 (equipment and paint buyers, lower fit).

### 5.2 Rim coating (only if they offer it), ~600/mo

| Keyword | Volume | CPC € | KD |
|---|---|---|---|
| ratlankiu dazymas | 590 | 0.42 | 19 |
| miltelinis ratlankiu dazymas kaina | 30 | 0.28 | 0 |

### 5.3 Metal fabrication, ~1,600/mo

| Keyword | Volume | CPC € | KD |
|---|---|---|---|
| metalo gaminiai | 590 | 0.45 | 16 |
| metalo apdirbimas | 390 | 0.86 | 11 |
| metalo konstrukcijos | 260 | 1.42 | 10 |
| suvirinimo darbai | 210 | 0.47 | 13 |
| metalo pjovimas lazeriu* | 210 | 0.50 | 9 |
| metalo lankstymas | 90 | 0.44 | 0 |
| metalo gaminiai kaunas | 50 | 0.44 | 0 |
| metalo gaminiai vilnius | 40 | 0.52 | 0 |
| metalo gaminiai klaipėda / klaipedoje / klaipeda | 30 / 30 / 20 | 0–0.23 | 0 |
| kalviski metalo gaminiai klaipeda | 30 | 0.31 | 0 |
| nestandartiniai metalo gaminiai | 30 | 0.33 | 0 |
| metalo gaminių gamyba | 30 | 0.83 | 0 |
| dekoratyviniai metalo gaminiai | 30 | 0.20 | 0 |
| metalo darbai | 20 | 0.34 | 0 |

\* Only if they do laser cutting. Not stated on the site.

### 5.4 Products (from their gallery), ~4,000/mo

| Keyword | Volume | CPC € | KD |
|---|---|---|---|
| stalo kojos | 1,000 | 0.17 | 5 |
| metalinės tvoros | 880 | 0.39 | 10 |
| metaliniai laiptai | 480 | 0.17 | 9 |
| tvoros vartai | 480 | 0.25 | 14 |
| turėklai | 320 | 0.31 | 11 |
| metalinės lentynos | 320 | 0.60 | 11 |
| metalinės stalo kojos | 260 | 0.21 | 2 |
| smėliavimas (sandblasting, if offered) | 260 | 0.59 | 3 |
| baldų kojos | 140 | 0.13 | 0 |
| metalinis stalas | 110 | 0.39 | 0 |
| metaliniai turėklai | 110 | 0.36 | 0 |
| metaliniai vartai | 110 | 0.23 | 0 |
| metaliniai baldai | 30 | 0.46 | 0 |

No measurable volume: metalo karkasai, loft baldai, metalo konstrukcijos klaipėda, suvirinimo darbai klaipėda, smėliavimas klaipėda, ratlankių miltelinis dažymas, miltelinis dažymas klaipėda (with diacritics).

### 5.5 Potential summary

| Cluster | Searches/mo | Fit |
|---|---|---|
| Powder coating | ~850 | Core, best fit |
| Metal fabrication | ~1,600 | Core |
| Products | ~4,000 | Partial: depends what they make for end customers vs. B2B only |
| Rim coating | ~600 | Only if offered |
| **Total addressable** | **~7,000** | |

- KD across the board is 0–19, so pages can rank without heavy link building.
- CPCs of €0.40–1.40 look low, but one B2B metalwork or coating order is worth hundreds to thousands of euros.
- **Realistic target:** 200–500 organic visits/mo within 6–12 months, which would make them the top specialist site in this niche.

---

## 6. Competitors

### 6.1 Who ranks today

**miltelinis dazymas (480/mo):**

| Pos | Domain |
|---|---|
| 1 | m.skelbiu.lt (classifieds) |
| 2 | rekvizitai.vz.lt (directory) |
| 3 | lauresta.lt (article: "kas yra miltelinis dažymas") |
| 4 | miltmega.lt |
| 5 | achatas.lt |
| 6 | paslaugos.lt (directory) |
| 7 | facebook.com (Šiauliai coating page) |
| 8 | politeca.lt |
| 9 | miltelena.lt |
| 10 | betriolis.lt (article) |
| 13 | miltelinisdazymas.lt |
| 14 | anarmega.lt |
| 15 | nudazyk.lt |

**metalo gaminiai (590/mo):**

| Pos | Domain |
|---|---|
| 1 | metalo-gaminiai.lt |
| 2 | m.skelbiu.lt |
| 3 | online.depo-diy.lt |
| 4 | rekvizitai.vz.lt |
| 5 | lankava.lt |
| 6 | jsm.lt |
| 7 | emerlana.lt |
| 8 | metaloprekyba.lt |
| 9 | gamonta.lt |
| 10–11 | paslaugos.lt |
| 12 | politeca.lt |
| 13 | lt.wikipedia.org |
| 14 | rpmetal.lt |
| 15 | info.lt |

**metalo konstrukcijos (260/mo):** dominated by directories and portals: skelbiu.lt (#1, #8), fez.lt (#2), facebook.com (#3), forgedot.com (#4), info.lt, rekvizitai, auto.lt, dirba.lt, kainos.lt, statyba.lt, paslaugos.lt, butina.lt, builderis.lt.

**metalinės stalo kojos (260/mo):** retailers: joldija.lt, furnitura.lt, skelbiu.lt, leggi.lt, simart.lt, namuideja.lt, kainos.lt, liramtabaldai.lt, farbina.lt, vidaxl.lt. This is a retail market, separate from Euromaga's B2B furniture-industry work.

**Local searches:** Semrush has no SERP data for "metalo gaminiai klaipėda" or "miltelinis dazymas klaipeda". Nobody clearly owns the Klaipėda-region results.

### 6.2 Specialist competitors' traffic

| Competitor | Visible for | Organic keywords | Visits/mo | Traffic value € |
|---|---|---|---|---|
| achatas.lt | miltelinis dazymas #5 | 8 | 285 | 12 |
| emerlana.lt | metalo gaminiai #7 | 59 | 141 | 31 |
| politeca.lt | both (#8, #12) | 63 | 113 | 38 |
| miltmega.lt | miltelinis dazymas #4 | 7 | 42 | 23 |
| metalo-gaminiai.lt | metalo gaminiai #1 | 43 | 42 | 14 |
| rpmetal.lt | metalo gaminiai #14 | 15 | 30 | 4 |
| miltelinisdazymas.lt | miltelinis dazymas #13 | 10 | 16 | 10 |
| miltelena.lt | miltelinis dazymas #9 | 4 | 6 | 3 |
| anarmega.lt | miltelinis dazymas #14 | 6 | 1 | 0 |
| gamonta.lt | metalo gaminiai #9 | 2 | 0 | 0 |

None of them runs Google Ads (0 paid keywords). The bar is low: a well-built site with 6–10 service and location pages would beat every specialist on this list.

---

## 7. Recommended plan (pitch outline)

### Quick wins (month 1)
- Rewrite titles and meta descriptions (e.g. "Miltelinis dažymas ir metalo konstrukcijos Kretingoje | Euromaga").
- Add one H1 per page.
- Build separate pages: Miltelinis dažymas, Metalo konstrukcijos, Metalo gaminiai baldų pramonei, Projektavimas, Kontaktai.
- Add LocalBusiness schema for both Kretinga sites; set up or optimise Google Business Profile.
- Rename gallery images and add alt text; group the gallery by product type.
- Remove the Elementor header/footer sitemap.

### Months 2–6
- Location pages: Klaipėda, Kretinga, Palanga (and possibly Šiauliai/Telšiai).
- Product pages from the gallery: furniture legs and frames, tables, stairs, railings, gates.
- 4–6 articles: powder-coating prices (miltelinio dažymo kaina), what powder coating is, colour/RAL options, coating vs. painting.
- Directory listings and citations: rekvizitai.vz.lt, paslaugos.lt, info.lt, skelbiu.lt.
- Connect Search Console and track rankings for the core 15–20 keywords.

---

## 8. Open questions for the prospect

1. What changed on the site around 8 Sep 2026? Traffic went to zero at the same time.
2. Can we get Search Console and Analytics access (Site Kit is installed)?
3. Do they offer rim coating, sandblasting or laser cutting? Each adds a keyword cluster.
4. Do they sell finished products (tables, legs, railings, gates) to end customers, or only B2B?
5. Which regions do they serve: Klaipėda region only, all of Lithuania, or export (they have an English site)?
6. Is a Google Business Profile set up for each address?

---

## 9. What wasn't checked

- Page speed / Core Web Vitals.
- Backlink profile of euromaga.lt (not pulled).
- Historical keyword list (blocked by the Semrush plan).
- Real traffic (needs their Search Console / Analytics).
- Full gallery page content and the EN pages beyond title/H1/meta.
