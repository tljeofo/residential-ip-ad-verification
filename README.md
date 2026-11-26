# Residential IP for Ad Verification: Why an Office Line Sees a Different Ad, When to Rotate vs Stick, and What a Fixed US Residential IP Really Costs

A placement check only counts if the request leaves from the market the ad was bought for. Ad servers choose creative from the viewer's country, city, network and device, so a run from your office line or a cloud host often returns an ad your audience never sees. The second rule is continuity: once you follow a click through redirects to a landing page, every hop has to come from the same IP, or you are testing a path no real user takes.

Below is how to build checks that hold up, how to decide between rotating and sticky sessions, the fraud patterns worth scanning for, and how SixtyNet's residential VPS plans compare on cost with per-GB proxy pools. SixtyNet sells fixed-IP VPS with residential addresses rather than a rotating pool, so a good part of this is about knowing when that fits the job and when it does not.

> **Quick pick:** for a US campaign you check every day, SixtyNet's **Residential-STARTER** at **$25/month** (or **$260/year**, listed down from $300) gives you a dedicated US residential IP, 2 cores, 2 GB RAM, 40 GB NVMe and 5 TB of traffic. Start on the smallest tier, run your actual script through it for a week, then decide whether to size up. 👉 [See the residential VPS plans and current prices](https://sixtynet.net/aff.php?aff=39)

## What SixtyNet's plans are, and what they are not

SixtyNet's catalogue is VPS hosting, and the residential line is a small part of it. Each residential plan is a virtual server whose outbound address is a residential ISP IP. You get root on the box, the IP is yours for the billing period, and the traffic allowance is measured in terabytes rather than gigabytes.

The four residential tiers and the two Irvine Pro tiers carry a residential IP. The LAX plans are ordinary datacenter VPS with DDoS protection and no residential address, so they do not help with verification.

| Plan | CPU / RAM / SSD | Traffic | Price (USD) | Order |
| --- | --- | --- | --- | --- |
| Residential-STARTER | 2 core / 2 GB / 40 GB NVMe | 5 TB | **$260/yr** (list $300) · $25/mo monthly | [ Order](https://sixtynet.net/aff.php?aff=39) |
| Residential-MICRO | 4 core / 4 GB / 80 GB NVMe | 10 TB | **$460/yr** (list $540) · $45/mo monthly | [ Order](https://sixtynet.net/aff.php?aff=39) |
| Residential-MEDIUM | 8 core / 8 GB / 160 GB NVMe | 20 TB | **$860/yr** (list $1,020) · $85/mo monthly | [ Order](https://sixtynet.net/aff.php?aff=39) |
| Residential-LARGE | 16 core / 16 GB / 320 GB NVMe | 40 TB | **$1,660/yr** (list $1,980) · $165/mo monthly | [ Order](https://sixtynet.net/aff.php?aff=39) |
| IRVINE-PRO-STARTER | 2 core / 2 GB / 40 GB NVMe | 5 TB | **$350/yr** (list $420) | [ Order](https://sixtynet.net/aff.php?aff=39) |
| IRVINE-PRO-MICRO | 4 core / 4 GB / 80 GB NVMe | 10 TB | **$550/yr** (list $660) | [ Order](https://sixtynet.net/aff.php?aff=39) |
| LAX-STARTER | 2 core / 2 GB / 40 GB NVMe | 5 TB | **$200/yr** (list $240) | [ Order](https://sixtynet.net/aff.php?aff=39) |
| LAX-MICRO | 4 core / 4 GB / 80 GB NVMe | 10 TB | **$400/yr** (list $480) | [ Order](https://sixtynet.net/aff.php?aff=39) |
| LAX-MEDIUM | 8 core / 8 GB / 160 GB NVMe | 20 TB | **$800/yr** (list $960) | [ Order](https://sixtynet.net/aff.php?aff=39) |
| LAX-LARGE | 8 core / 16 GB / 320 GB NVMe | 40 TB | **$1,600/yr** (list $1,920) | [ Order](https://sixtynet.net/aff.php?aff=39) |
| LAX-Storage-500G | 4 core / 4 GB / 300 GB + 200 GB RAID 10 | 10 TB | **$400/yr** (list $480) | [ Order](https://sixtynet.net/aff.php?aff=39) |
| LAX-Storage-1TB | 8 core / 8 GB / 700 GB + 300 GB RAID 10 | 15 TB | Shown at checkout | [ Order](https://sixtynet.net/aff.php?aff=39) |
| Los Angeles China Unicom-Premium | Specs not shown on the plan card | 100M base, 3x burst, 95th percentile billing | **$2,500/yr** (list $3,000) | [ Order](https://sixtynet.net/aff.php?aff=39) |

Three things in that table matter more than the specs.

**Ports 80 and 443 are closed on every residential plan.** The plan pages say this is for IP risk control, and it is what keeps the address classified as residential rather than as a server. It does not block outbound HTTP or HTTPS, so verification traffic through the box works normally. It does rule the residential tiers out as web hosts.

**IRVINE-PRO rejects external probes and scans** unless you have configured access, and its refund goes to account balance rather than back to your card. The residential tiers have no such note.

**Everything sits in California.** The residential and Irvine plans are US West Coast, and the price page offers no European, Asian or Latin American residential address. If your campaign runs in five markets, this product covers one of them.

## Why a check from the office never matches what the audience sees

Ad servers decide what to serve from the viewer's location, network and device. A request from an office line in the right country but the wrong city can pull a different creative, and a request from a datacenter range may be treated differently by the platform or the publisher, either served something else or blocked outright. Verification teams that only scan from cloud ranges end up with a picture of the ads that never reach real household connections.

The network has to match the device too. Desktop and web campaigns are checked from home ISP addresses. Mobile and in-app campaigns belong on carrier IPs, because that is the network the ad was bought against.

## Rotating or sticky: choose by the job, not by preference

Use rotation for breadth. A sweep across hundreds of publisher pages, markets or placements should spread across many IPs so no single address carries the whole scan and no publisher sees the same visitor forty times in an hour.

Use a sticky session for depth. Following one ad from click through the affiliate redirect, the UTM parameters and the app deep link to the final landing page is a single journey. Split it across two IPs and you are inspecting a redirect chain that no human ever produced.

Session ceilings differ enough between providers that it is worth checking before you commit to a long chain:

- ColdProxy offers rotating and sticky sessions from 5 seconds to 24 hours.
- QuanticData runs sessions up to 120 minutes on its Basic line and up to 24 hours on Premium, with the session ID and lifetime set in the username.
- ZentisLabs issues a new IP per request unless you pass a session string such as `session-a1b2_lifetime-30m`.

A residential VPS sits at the far end of that spectrum: the IP stays the same for months. That is ideal for a redirect walk and for a daily check of the same placement, since you can compare yesterday's render with today's from an identical address. It is poor for broad sweeps, because one address hitting dozens of pages in quick succession is exactly the pattern anti-fraud systems look for. If you need both, run the sweep on a per-GB pool and keep the VPS for the chain.

## The eight things you are actually looking for

Most verification work reduces to a short list of failure modes. Each has a different signature and a different check.

| Pattern | What it looks like | How to check |
| --- | --- | --- |
| Pixel stuffing | Your ad sits in a 1x1 iframe on an unrelated page to generate impressions | Render the page and compare the creative's rendered dimensions with the booked size |
| Ad stacking | Several ads layered in one slot; only the top one is visible | Inspect the DOM for overlapping creatives in a single container |
| Domain spoofing | A low-quality site presents itself as a premium publisher in the bidstream | Fetch the URL through a residential IP and compare the content served with the claimed inventory |
| Click and install fraud | Bots clicking, or installs attributed to devices that never installed anything | Cross-reference impression and click logs against delivery from independent IPs |
| Broken redirect chains | Affiliate redirects stripping UTM parameters, firing in the wrong country, or dropping the app deep link | Walk the full chain on one sticky session and log the final URL |
| Geo-mismatched delivery | Different creative by market, scanner type or publisher rule | Repeat the same check from the target market with matching IP and `Accept-Language` |
| SDK spoofing | Fake SDK-integrated apps reporting manipulated impression data | Check app-store presence and render the in-app ad from the app's target market |
| Brand-safety adjacencies | Creative running beside piracy, adult content, hate speech or fake news | Capture the surrounding page context, not just the ad slot |

Cloaking deserves its own line. Publishers that cloak serve a clean page to known VPN ranges and to anything that looks like a verification source, and the manipulated version only to real visitors. A residential exit in the target market is what gets you past that filter, which is the entire argument for paying for residential addresses in this workflow.

## Making the check itself valid

Most programmatic creative is injected by JavaScript, so an HTTP fetch that only reads the source HTML will report a missing ad that a real browser renders fine. Drive Playwright or Puppeteer through the proxy, wait for the DOM, then look for the creative.

Match the request headers to the market. A German campaign checked from a German IP still returns the wrong response if `Accept-Language` says `en-US`. Set the header to `de-DE` for Germany, and so on.

Hash the creative by region and alert on change. Creative that swaps mid-flight in one market and not another is either a deliberate test you did not schedule or a sign that someone else controls the slot.

Save full-page screenshots, not just status codes. When you file a make-good claim, a full-page capture taken from a residential IP in the target market carries far more weight than a text log showing a 200 response.

Keep an eye on bandwidth. Ad pages are heavy because the ads load their own media. Skipping video and images where the check still works cuts traffic substantially, which matters on a metered pool and matters less on a VPS with a 5 TB allowance.

Pace the checks like a reader. And never click ads you do not own: a proxy changes where your request comes from, not what an ad platform permits, and verification is for your own campaigns or publicly visible ones, never for generating clicks or impressions.

## What a fixed US residential IP costs against per-GB pools

This is where the two product types diverge sharply, and where the arithmetic is easy to get wrong.

Per-GB pools price by traffic. QuanticData starts at $1.00/GB on a 5 GB bundle ($5, valid 30 days) and falls to $0.80/GB at 1,000 GB on a 360-day term. ZentisLabs charges $4.79/GB for a single gigabyte, $3.59/GB at 50 GB ($179.50) and $2.39/GB at 1 TB, and its bandwidth does not expire. ColdProxy's page, dated January 2024, quotes daily and monthly packs alongside a 5-second to 24-hour session range and 195+ countries on a vendor-stated 70M+ IP pool.

A VPS prices by time and traffic allowance. Residential-STARTER is $25/month or $260/year for 5 TB. Spread over the full allowance, that is under a cent per gigabyte. The realistic comparison is the break-even point: at $1.00/GB, $25/month buys you 25 GB of pooled traffic. Against ZentisLabs' 50 GB tier at $3.59/GB, the same $25 buys about 7 GB.

So the crossover is low. If a US campaign needs more than roughly 25 GB a month of rendering, screenshots and DOM inspection from one location, the fixed VPS is cheaper by a wide margin. Below that, and especially if you need three or four countries, a per-GB pool is the more sensible buy: five SixtyNet residential VPS at the entry tier would run $125/month, and none of them would be outside the US.

Watch the validity terms when comparing headline rates. ZentisLabs bandwidth does not expire. QuanticData's bundles run on 30-day or 360-day windows, so unused gigabytes are lost at the end of the term. The same per-GB price is a different real cost depending on whether the clock is running.

## Mobile and in-app checks need carrier IPs

Mobile in-app verification is a separate purchase. SDK spoofing, click injection and device-ID abuse all happen on cellular traffic, and a home broadband address does not reproduce the conditions the ad was served under. QuanticData quotes mobile proxies from $5 for 1 GB with sticky sessions up to 24 hours, which is the usual shape of that market.

SixtyNet's catalogue also lists mobile VPS tiers in third-party plan summaries: a starter at around $50/year with 2 cores, 2 GB RAM and 50 GB of high-speed mobile data, and a larger tier around $100/year. Those summaries describe the mobile IP as dynamic and the hardware as suitable for light workloads rather than sustained scraping, which is the honest expectation for a cellular-backed box. Confirm current availability and pricing on the order page before counting on it for an in-app scan. 👉 [Check whether mobile VPS stock is available](https://sixtynet.net/aff.php?aff=39)

## Before you order

- **Confirm the market.** If your campaign is outside the US, this product cannot check it. No amount of configuration changes the geography of the IP.
- **Check city coverage against your DMA list.** There is no city or state selector on the residential line; you get a US West Coast address and that is the market you can verify from.
- **Count your parallel checks.** One VPS equals one IP. Five markets or five simultaneous publisher walks mean five boxes, or an internal proxy layer in front of one.
- **Read the port restriction against your script.** Inbound 80 and 443 are closed. Outbound requests are unaffected, so a Playwright job works and a hosted landing-page clone does not.
- **Check stock.** The residential order page has shown all four tiers at 0 available, so availability moves. Place the order when you see stock rather than planning a rollout around it.
- **Read the refund terms.** Third-party write-ups report a 3-day money-back window rather than the 30 days common with proxy subscriptions, and the Irvine Pro refund lands in account balance.
- **Confirm payment methods at checkout** before you rely on a card.

## FAQ

**Why do I see a different ad than my target audience?**

Because the ad server is answering a different question. It reads country, city, network and device from the request, so an office line or a datacenter address gets served whatever matches that profile. Run the check from an exit in the target market, on a home IP for desktop campaigns or a carrier IP for mobile, and hold one session for the entire click path.

**Can I use free proxies for ad verification?**

Public free proxy lists are shared addresses that have already sent thousands of queries, so challenge pages appear after a handful of requests, and the lists change daily. Anything you build on them breaks within weeks. A metered trial is the cheaper way to test a workflow: QuanticData offers 100 MB for 5 days without a card, and SixtyNet's entry residential VPS is $25 for a month, which is enough to run your real script and see what breaks.

**Residential or mobile for ad verification?**

Match the campaign. Desktop and web placements are checked from residential IPs, which is what a SixtyNet residential VPS provides. Mobile and in-app placements need carrier IPs, which means a mobile proxy plan or a mobile VPS.

**Does verifying ads through a proxy break platform rules?**

A proxy changes the network your traffic leaves from. It does not change an ad network's terms, and it does not license clicking ads you do not own or generating impressions. Verification is for your own campaigns or publicly visible ones.

## Which setup fits your job

**One US campaign, checked daily, with a full redirect walk.** Residential-STARTER at $25/month. The static IP gives you continuity for the chain and a clean baseline for day-over-day comparison, and 5 TB covers a lot of rendered pages.

**A US campaign plus heavy rendering.** Residential-MICRO at $45/month doubles the cores and the traffic. Rendering pages with Playwright is CPU-bound once you parallelise, and 2 GB of RAM gets tight with more than a couple of browser contexts.

**Multiple markets.** Buy a per-GB pool. SixtyNet covers the US West Coast only, and no configuration changes that.

**Mobile in-app.** A carrier-IP product, not a residential VPS.

Two things to settle before you pay: whether your target market is inside the US, and whether your script needs more than one IP at a time. Get both answers right and the entry tier is usually all you need to start. 👉 [Compare the residential VPS tiers and place an order](https://sixtynet.net/aff.php?aff=39)
