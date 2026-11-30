# Market scout — sources

Where to look each week. Built from the first run (2026-10-13). The weekly run adds what proved productive and moves what died to the dead-ends lists. Listing sites and aggregators are **leads, not facts**: verify dates and fees on the organiser's own page.

**Check these by hand in a browser.** Automated fetches have failed for several runs:
- Altrincham Market
- Stockport Vintage Village
- Camden Passage enquiry page
- Ruby Lane fees
- The Vintage Bar partner page
- Catawiki's 17 Aug 2026 fee table

web.archive.org is also blocked for WebFetch, and curl to it resets.

Contents: [London](#london) · [Manchester, Bristol, Glasgow, Brighton](#manchester-bristol-glasgow-brighton) · [Online marketplaces](#online-marketplaces)

---

## London

### Organiser pages to re-check weekly
- Frock Me! dates: https://www.frockmevintagefashion.com/fair-dates and exhibitors https://www.frockmevintagefashion.com/exhibitors (watch for "applications on hold" changing)
- Modern Shows (Midcentury Modern, Dulwich): https://www.modernshows.com/ and monthly newsletters at /newsletters/ (dealer calls for March 2027 announced there)
- Alfies dealer recruitment: https://alfiesantiques.com/dealers-at-alfies/ ; blog post sitemap https://alfiesantiques.com/post-sitemap.xml (Church Street Antiques Fair announcements appear here, usually in April)
- Camden Passage (Pierrepont / Charlton Place): https://www.camdenpassageislington.co.uk/market-stall-enquiry.html
- Old Spitalfields: https://oldspitalfieldsmarket.com/become-a-trader (trader pack PDF under /cms/<year>/<month>/)
- King's Cross what's on (Shotengai, Lower Stable Street, Canopy): https://www.kingscross.co.uk/whats-on ; Kiosk N1C https://kioskn1c.com/pages/market
- Sunbury/Sandown/Wimbledon/Denbies dates and pitch prices: https://www.sunburyantiques.com/ (Wimbledon outdoor fair 2027 dates "coming soon")
- Decorative Fair: https://decorativefair.com/ (Autumn 2027 dates TBC)
- Classic Car Boot Sale: https://www.classiccarbootsale.co.uk/trader-applications/
- Judy's London dates: https://judysvintagefair.com/traders/
- Urban Makers forms (all exclude resellers; check if that changes): https://urbanmakers.co.uk/sell-with-us
- Crafty Fox: https://www.craftyfoxmarket.co.uk/applytotrade (handmade-only)
- Grays: https://www.graysantiques.com/contact
- Greenwich Market rules/prices: https://greenwichmarket.london/become-a-trader/
- RBKC Portobello casual trading: https://www.rbkc.gov.uk/markets (jewellery excluded; re-check the "check back" notice)
- Appear Here London: https://www.appearhere.co.uk/destinations/london (listings are JS-rendered; homepage shows example day rates)
- Lou Lou's London (Canada Water): https://eventaly.com/event/lou-lous-london-canada-water/ and dates on https://www.loulousvintagefair.com/ (added run 2; run 1 missed it)
- Lazy Flea: /traders and /calendar-1 pages on the Lazy Flea site (applications closed at run 2; watch for reopening)
- Netil Market units with live prices: https://eatworkart.com/netil-market
- Truman Brewery markets: https://www.trumanbrewery.com/web/markets.pl
- Flea London at Hackney Bridge: booking form with dates and prices https://form.jotform.com/FleaLondon/flea-hackney-bridge-date-request (WebFetch reaches flealondon.com even where curl through the proxy resets)
- Craft & Flea London (Corner Corner, Canada Water): find it on the Craft & Flea Eventaly organiser page

### Aggregators that were useful as leads (verify before trusting)
- **Go East Vintage** (young, vintage-only markets across East London): https://linktr.ee/go.east.vintage lists every booking Google Form with prices and dates; https://ma.to/venue/go.east.vintage has the date list. goeastvintage.co.uk is dead; goeast.uk refuses curl.
- **Truman Markets** (Brick Lane): https://linktr.ee/bricklanetrumanmarkets, https://www.trumanbrewery.com/web/upcoming-events.pl, Eventbrite organiser https://www.eventbrite.co.uk/o/31510426709. Contact markets@trumanbrewery.com.
- **Camden Market:** the trader route is https://camdenmarket.com/join-camden (a Typeform, plus a trader-pack PDF).
- **Second Life Markets** (curated vintage pop-ups, Brick Lane): https://secondlifemarkets.com. Each event links to its MarketMate application form.
- **So Last Century** (vintage fairs at Goldsmiths, Dulwich, Deptford and Beckenham): https://www.solastcenturyfair.co.uk/traders shows every date's open or sold-out status through Oct 2027. Apply at info@solastcenturyfair.co.uk.
- **Hackney Flea Market / Thriftmas / Giant London Flea / Big South London Flea** (one organiser): active, despite run 2's dead-end note. Its own site gives 403. Instead, curl the Eventbrite organiser page https://www.eventbrite.co.uk/o/hackney-flea-maket-4527233341 and regex `"name","url","start_date"`; that lists the next three months of events, with the venue in the JSON just after each. Contact hackneyfleamarket@gmail.com.
- **Kingston First** (Ancient Market and Christmas): markets@kingstonfirst.co.uk. Start the hunt in summer.
- **Other trader pages:**
  - Salad Days: https://www.saladdaysmarket.co.uk/apply-for-the-market (maker-leaning)
  - SoLo: https://www.solocraftfair.com/applications (makers)
  - Wembley Park antiques: https://wembleyantiquesmarket.com/stallholders
  - Love Wimbledon: https://lovewimbledon.org/the-bid/trade-at-our-markets/
- **Peer calendar:** https://www.sorrelljewels.com/market-dates. A vintage-jewellery dealer's list of the pop-ups it trades at, which shows which ones take vintage jewellery. It lists Salad Days repeatedly.
- **Better Things London** (Forest Hill week-long shop takeovers): check its availability page monthly. Apply at hello@betterthingslondon.com.
- **Ginger Biscuit Events** (Vintage Home Shows, on TicketTailor): interiors only, so skip.
- **Unverified leads:**
  - Jumble & Pearls Valentine's Fayre (Book Club, Shoreditch): jumbleandpearls@gmail.com, per a Time Out listing; check their Instagram by hand.
  - Wanstead Vintage Fashion & Brocante Fair (E11): no organiser site found.
- **Searches that don't work:** Valentine's and Mother's Day queries mostly return undated Time Out lists plus Greenwich.
- **Lead list:** https://londonaire.co.uk/best-independent-christmas-markets-london (Londonist returns 403). Useful query: `"So Last Century" vintage Christmas traders`.
- fleamapket.com event pages (dates for Frock Me!, Sunbury)
- whereisthemarket.com (Kempton dates)
- Time Out London listings, londonist weekend guides
- Antiques Trade Gazette fairs/markets news (antiquestradegazette.com/news/fairs-and-markets/)
- localpage.uk ("Britain Does Vintage" fair, Chelsea Old Town Hall, 13 Sep 2026: organiser unidentified, not verified)
- ma.to / eventslist.co.uk (Hackney Flea Market, Flea London at Hackney Bridge, Lazy Flea): not followed up

### Search queries that worked
- Eventaly organiser pages: WebFetch summaries give event names only; curl the HTML and grep the `/event/` links to get every slug and date page
- "<organiser> become a trader" / "trade with us" / "exhibitors apply"
- "<market> stallholder booking 2026 pitch price"
- "Old Truman Brewery markets" leads to trumanbrewery.com/web/markets.pl (Backyard Market, Upmarket, Artisan, Brick Lane Vintage Market; no application route found yet)
- Fetching an organiser's sitemap.xml (e.g. Alfies) surfaced recruitment posts that search did not.
- Google Form og:description text gives full rules/prices (Urban Makers).
- `London vintage market January 2027 traders wanted pop-up "2027" vintage fair stall booking` surfaced Pimlico and the Hackney Flea January dates (run 6).
- For a linktree, curl it and pull the title/url pairs. For a Google Form, the `FB_PUBLIC_LOAD_DATA_` blob holds the full price list (run 5).
- `London Christmas market December 2026 "vintage" traders wanted apply` surfaced the Christmas leads in run 4.

### Blocked or unverifiable (retry with a different method)
- pa-antiques.co.uk (London/Hammersmith Vintage Fashion Fair, P&A): 403; no evidence of 2025-26 editions
- jubileemarket.co.uk: 403/empty; Covent Garden equator-live contact page is 404
- rbkc.gov.uk/node/4051 (street trading fees): Cloudflare 403
- hackneyfleamarket.com: 403
- sundayupmarket.co.uk, vintage-market.co.uk, backyardmarket.co.uk: TLS failures via proxy
- Classic Car Boot Sale trade deck (Adobe-hosted PDF): unreadable

### Leads not yet researched
- Judy's now takes new traders through Local Stalls (an org-application link on judysvintagefair.com/traders) (run 8)
- Playing Outside (Corner Corner, Canada Water): makers-led, but takes "considered vintage". Waitlist form https://forms.gle/16bkzx3XKozoUTgH8 (run 8)
- Christmas 2026, checked at runs 5–6 with no trader route: Mercato Metropolitano, Westfield, Boxpark, Carnaby/Kingly Court, Brockley, Islington (the council takes proposals from organisers only), Duke of York Square (food only), Herne Hill (food and crafts). Check these again from June 2027.
- Unchecked city leads: BAaD Festive Market at the Barras, Glasgow (2 Dec); Bristol Folk House Craft & Flea; Zion Craft & Vintage, Bishopsworth
- Satanic Flea AntiChristmas Fayre, UNLOCKED Shoreditch, 13 Dec (vintage stalls)
- A Current Affair (high-end vintage fair, London debut March 2026): acurrentaffair.com is blocked by this environment's network rules
- Not yet covered: student-union vintage fairs; So Last Century (Dulwich, Catford); Wembley Park; Go East's Ropewalk Festive Fridays form
- Truman's Sunday Upmarket (now 7 days) and Backyard Market (arts and crafts): sites return 503 and no trader route is published (run 5)
- Lou Lou's Midcentury Home Market, Canada Water (The Nest, Sun 1 Nov 2026): homeware-led, not on Lou Lou's Eventaly list

### Dead ends (don't re-check)
- Antiques Anonymous: last held 2019; the Church Street Antiques Fair replaced it (run 2)
- Clerkenwell Vintage Fashion Fair (clerkenwellvintagefashionfair.co.uk): its own site says 13 Apr 2025 was "our final show" (run 4)
- Royal Greenwich Christmas huts: council page 403; check by hand in summer for the 2027 cycle (run 4)
- Many app-registration markets announce trader calls only on Instagram, which can't be fetched; check those by hand

---

## Manchester, Bristol, Glasgow, Brighton

First run 2026-10-13. These are the pages and searches that actually gave verifiable data.

### Organiser pages (check weekly)
- **Judy's Vintage Fair** (now "Vintage Furniture & Flea"; the old judysvintagefair.co.uk and vintagefair.co.uk are dead):
  - Trader event list with booking links: https://judysvintagefair.com/traders/
  - All events: https://judysvintagefair.com/events/
  - Sitemap, which reveals Bristol, Manchester and Brighton event slugs before they are promoted: https://judysvintagefair.com/sitemap/
  - Per-event stall prices are public at `https://judysvintagefair.com/trader-bookings/?eventid=<id>`
- **Lou Lou's Vintage Fair**: https://www.loulousvintagefair.com/ (dates) and https://eventaly.com/organiser/lou-lous-vintage-market/ (applications; Manchester event is /event/lou-lous-manchester/)
- **Craft & Flea**: https://eventaly.com/organiser/craft-flea/ (Manchester, Glasgow and Brighton events; no Bristol edition) and https://www.thecraftandflea.com/pages/trader-faqs (prices)
- **Textile Society fairs**: https://www.textilesociety.org.uk/event/manchester-antique-vintage-textile-fair (book via fairs@textilesociety.org.uk)
- **Love Fairs Brighton**: https://lovefairs.com/brighton_exhibitors/ (dates and pitch prices)
- **Bristol St Nicholas Markets**: https://www.bristol.gov.uk/st-nicholas-markets/trade-with-us. Vacancies are posted on @stnicksmarket (Instagram/Facebook). The Christmas market page is …/trade-at-st-nicks-christmas-market
- **Tobacco Factory Sunday Market**: https://eventaly.com/event/tobacco-factory-sunday-market/ (dates and pitch prices)
- **JAC Fairs Glasgow**: https://www.jacfairs.com/glasgow-sell-with-us. Watch for the jewellery ban being lifted.
- **Snoopers Paradise**: https://snoopersparadise.co.uk/trade-with-us. Watch for the "closed to clothes and jewellery traders" notice being removed.
- **Brighton Etsy Team**: https://www.brightonetsyteam.com/christmas-market (the application window has historically been early to late July)
- **Brighton Open Market**: https://www.brightonopenmarket.co.uk/prices--stall-map.html
- **Brighton Flea Market (Kemptown)**: https://www.flea-markets.co.uk/
- **Afflecks**: https://afflecks.com/pages/space-to-let
- **The Barras**: https://market.barrowland.co.uk/blogs/the-barras/pop-up-permanent

### Listing and aggregator sites (leads only)
- **Eventaly** (trader platform used by Lou Lou's, Craft & Flea and Tobacco Factory). Event pages show dates and often prices without a login.
- **Antiques Atlas**: city fair lists at https://www.antiques-atlas.com/listings/greater-manchester/?type=af, /listings/bristol/?type=af and /listings/west-scotland/?type=af, plus monthly calendars at /dbevents/. This is how Vintage@The Monastery (Decorative Fairs, 07809 236 607) turned up.
- **whatsonglasgow.co.uk**: Glasgow market listings (Craft & Flea, Thrift & Flea, Merchant Square, Wasps).
- **Eventbrite**: organiser pages for ticketed fairs, used to confirm Judy's and kilo-sale dates.

### Productive search queries
- `"<city> vintage fair 2026 traders wanted"` / `"<city> vintage fair stallholders apply"`
- `"Judy's Vintage Fair" 2025 OR 2026` (this is how the rebrand turned up)
- `"<market name> trader application stall fee"` (Barras, Levenshulme, St Nicholas, Tobacco Factory)
- `"Vintage at The Monastery" Gorton` / `Decorative Fairs vintage fair Monastery`
- `Textile Society Manchester Antique and Vintage Textile Fair <year> exhibitors`
- `Brighton Etsy Christmas Market <year> sellers apply`

### Unresolved leads (worth one more check)
- **Vintage@The Monastery, Manchester** (Decorative Fairs): the venue site loads via WebFetch (run 3) and shows no vintage fair since 2022. Probably discontinued; one phone call settles it.
- **Altrincham Market**: altrinchammarket.co.uk unreachable at runs 1–3; check by hand. Applications go to iwanttotrade@marketoperations.co.uk.
- **Stockport Vintage Village** (2nd Sunday monthly, Stockport Market Hall): tracked since run 2, but the official site failed at runs 1–3; check by hand. Contact is info@vintagevillagestockportmarket.co.uk.
- **Levenshulme**: the original Levenshulme Market paused in 2023, and levymarket.com was down. The Levy Artisan Market (Independent Street plus the council, 2nd Sunday) is artisan-led and its rules are unverified.
- **Craft & Flea Brighton**: tracked since run 3; no bookable date on Eventaly yet.
- **Manchester City Council specialist markets / Christmas Markets**: council pages return 403 to fetches, so use search-engine extracts or a manual browser check.

### Dead ends (don't re-check)
- judysvintagefair.co.uk and vintagefair.co.uk are dead; judysvintage.com is an unavailable Shopify store.
- makersmarket.co.uk is a domain for sale (the Makers Market brand is gone).
- prelovedkilo.com does not resolve.
- bazaarbrighton.co.uk does not resolve.
- "Vintage Fashion Fair" (Frock Me!, Farnham, Wanstead) is London and the South East only, with no editions in these four cities.
- Glasgow Vintage & Flea Market: no sign of it since 2018 and the site is unreachable (run 2).
- Kinning Park Antique Centre, Glasgow: no website and no dealer-letting information (run 2).
- Merchant Square and Wasps (Glasgow): researched at run 2 and ruled out as makers-only; tracked at fit 1.
- Ashton Court Antique & Vintage Fair, Bristol: nothing since 2024, no organiser site (run 4).
- Stockport Vintage Spectacular (So Retro Events): Facebook-only organiser; last held 12 Jul 2026 (run 4).
- Jingle Bell-a-houston, Glasgow: listings only, bargain format (past stalls £27) (run 4).

---

## Online marketplaces

First run: 2026-10-13. Re-check these for fee, eligibility or status changes. Where a page blocks automated fetch, the workaround that worked is noted.

### Highest priority (fit 4, or the fee drives the fit score)
- **Vestiaire Collective pro commission sheet (PDF, by currency):** https://assets.vestiairecollective.com/email/CRM/2026/Commission+management+B2C.pdf. Its filename changes with each update, so find the current link from the next item.
- **Vestiaire pro commission FAQ:** https://faq.vestiairecollective.com/hc/en-gb/articles/11538017492241-Professional-seller-Commission
- **Vestiaire becoming a Professional Seller:** https://faq.vestiairecollective.com/hc/en-gb/articles/4408896527633-Becoming-a-Professional-Seller
- **Vestiaire seller catalogue rules (jewellery: unsigned, hallmarks, materials):** https://faq.vestiairecollective.com/hc/en-gb/articles/16480403093393
- **Catawiki seller success fee table.** The new table applies to lots submitted from 17 Aug 2026 and could not be read (403): https://www.catawiki.com/en/help/seller-success-fee-vat/how-does-the-seller-success-fee-work-and-how-is-it-calculated
- **Catawiki Seller Terms PDF** (fetchable; the 31 Oct 2025 version is cached): https://cdn.catawiki.net/assets/marketing/terms/2025/web/seller-terms/seller-terms-en.pdf
- **Catawiki professional seller policy:** https://www.catawiki.com/en/help/seller-terms/professional-seller-policy
- **1stDibs monthly fee article.** Readable via the Zendesk API: https://support.1stdibs.com/api/v2/help_center/en-us/articles/17416136155291.json
- **1stDibs 10-K** (commission range 5–50% plus about 3% processing; re-check at the next annual filing): https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001600641&type=10-K

### Fee pages (open platforms and fixed-fee directories)
- **Etsy UK fees policy.** Blocked (403); use the Wayback snapshot: https://web.archive.org/web/2026/https://www.etsy.com/uk/legal/fees/ (live page: https://www.etsy.com/uk/legal/fees/)
- **Etsy payment processing (UK 4% + £0.20):** https://help.etsy.com/hc/en-gb/articles/115015628847
- **Etsy regulatory operating fee (UK 0.48% from 22 Jun 2026):** https://help.etsy.com/hc/en-us/articles/1500011073202
- **eBay UK business seller fees** (Jewellery 14.9% + £0.40 + 0.35%): https://www.ebay.co.uk/help/selling/fees-credits-invoices/fees-business-sellers-activated-managed-payments?id=4809
- **Ruby Lane fees.** Behind reCAPTCHA, so this run read search-indexed text only; check manually in a browser: https://www.rubylane.com/info/fees
- **Ruby Lane seller requirements:** https://www.rubylane.com/info/lanereqs
- **Vinted price list:** https://www.vinted.co.uk/pricelist
- **Vinted Pro guide:** https://www.vinted.co.uk/pro-guide
- **Depop fees.** depop.com returns 403; the help-centre article "Seller fees and charges" is unverified. Fallback: https://news.depop.com/company-news/evolving-our-fee-structure-with-zero-selling-fees-on-depop/
- **Antiques Atlas packages:** https://www.antiques-atlas.com/selling/packages/
- **Sellingantiques join and pricing:** https://www.sellingantiques.co.uk/joinus.asp
- **Sellingantiques jewellery dateline (pre-1970):** https://www.sellingantiques.co.uk/dateline.asp
- **Trocadero join:** https://www.trocadero.com/join/

### Application and seller-programme pages (for status changes)
- **1stDibs application:** https://www.1stdibs.com/dealer/application-form/
- **1stDibs vetting:** https://www.1stdibs.com/about/vetted-sellers/
- **The Vintage Bar partner programme** (timed out this run; commission "settled individually"): https://thevintagebar.com/partner/become-a-partner
- **Pamono vendor application** (≥20 pieces recommended; jewellery is the only fashion exception): https://www.pamono.com/becomeavendor-2
- **Chairish plans and commission.** The page returns 403; read it via the Zendesk API: https://support.chairish.com/api/v2/help_center/articles/44165603442321.json
- **Chairish curatorial guidelines** (jewellery is invitation-only): https://support.chairish.com/api/v2/help_center/articles/44202947822993.json
- **HEWI selling page.** Watch for "accepting new listings" returning: https://www.hardlyeverwornit.com/how-it-works/selling
- **HEWI company status:** https://find-and-update.company-information.service.gov.uk/company/07002732 and /company/16812843
- **Reluxe.** Shopify store unavailable (402); check whether it comes back: https://reluxefashion.com/
- **Reselfridges** (403 to fetch; watch for a partner or dealer route): https://www.selfridges.com/GB/en/inspiration/reselfridges-corner-shop
- **ASOS vintage sellers** (no public route found after the 2025 migration): https://www.asosplc.com/news-and-media/latest-news/asos-finalises-integration-of-vintage-and-boutique-marketplace-sellers-onto-asoscom/
- **Not On The High Street seller FAQ** (joining fee amount and commission not shown): https://www.notonthehighstreet.com/join/faqs
- **Collector Square terms** (35.004% consignment): https://www.collectorsquare.com/conditions-utilisation
- **Selency seller help:** https://help.selency.com/en/articles/6045634

### FX reference used for conversions
- **ECB daily reference rates:** https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml. On 2026-10-13: EUR/GBP 0.8446, EUR/USD 1.1188.
