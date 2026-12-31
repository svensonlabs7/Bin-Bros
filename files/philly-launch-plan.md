# Bin Bros: Greater Philadelphia Launch Plan

*Prepared December 30, 2026. Prices and stats were read from the linked sources on that date unless noted. Anything marked **Estimate** or **Assumption** is my own calculation or planning figure, not a published number. This is not legal, tax, or insurance advice.*

## Bottom line

- **Recommended starter fleet: Standard Launch, 400 bins** (about 8–10 simultaneous moves), **but only if the delivery vehicle is one Adam already owns.** Bought that way, startup CapEx is about **$12,245 (Estimate)**. Buying a used cargo van at the same time raises it to about **$34,933 (Estimate)**.
- **Base-case payback: about 25 months** from a March 2027 start for the 400-bin fleet without a van purchase, including a ramp-up and Philly seasonality (Estimate). With a purchased van it stretches to about 54 months. The Lean Pilot (200 bins, about $7,698) pays back in about 31 months.
- **Phase 1 delivery zone:** a hub around **City Avenue / Bala Cynwyd**, with **free delivery and pickup** across 28 zip codes covering Center City, Fishtown, Northern Liberties, Fairmount, Graduate Hospital, South Philly, University City, Manayunk, Roxborough, Chestnut Hill, the Main Line from Bala Cynwyd to Villanova, Conshohocken, and close-in Delaware County. Those 28 zips hold about **609,000 people and 116,000 movers a year** (ACS 2020–2024). An **extended zone** of 13 more zips (Wayne, King of Prussia, Media, Cherry Hill, Haddonfield, Collingswood and nearby) carries a proposed **$29 delivery fee**.
- **Positioning:** a **2-week standard rental** (Stack sells 1 week; Kit & Pack sells 3 days), free suburban delivery where Stack quotes extra mileage outside Philadelphia County, and referral partnerships with local movers.

## 1. Target submarkets and zip codes

### Counties (ACS 2020–2024 5-year; population July 2025 Census estimate)

| County | Pop. 2025 | Median HH income | Renter share | Movers in past year | Mover rate | Net domestic migration 2025 |
|---|---|---|---|---|---|---|
| Philadelphia | 1,574,281 | $61,953 | 48.2% | 210,784 | 13.5% | -9,726 |
| Montgomery | 877,643 | $113,915 | 28.6% | 84,536 | 9.8% | -75 |
| Chester | 557,116 | $127,208 | 24.9% | 55,991 | 10.3% | +158 |
| Delaware | 580,937 | $89,546 | 30.4% | 53,356 | 9.3% | -2,741 |
| Bucks | 647,828 | $114,764 | 22.2% | 51,803 | 8.1% | -729 |
| Camden, NJ | 535,799 | $88,755 | 35.3% | 51,404 | 9.9% | -146 |
| Burlington, NJ | 481,439 | $108,111 | 23.9% | 48,262 | 10.4% | +2,568 |
| Gloucester, NJ | 312,638 | $105,115 | 19.9% | 28,927 | 9.5% | +957 |
| Philadelphia MSA | 6,329,118 | $91,289 | 33.2% | 663,003 | 10.7% | -9,736 |

Sources: [ACS 2024 5-year table-based summary file](https://www2.census.gov/programs-surveys/acs/summary_file/2024/table-based-SF/data/5YRData/) (tables B01003, B19013, B25003, B07001, B25024); [Census 2025 county population estimates](https://www.census.gov/programs-surveys/popest.html) (local copy `/workspace/binbros/src/cbsa.csv`). "Movers" = people age 1+ who lived in a different residence one year earlier (B07001). Renter share = renter-occupied ÷ occupied housing units.

### Priority zip codes (ACS 2020–2024 5-year)

Straight-line miles are calculated from 2024 Census ZCTA centroids ([Gazetteer](https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2024_Gazetteer/2024_Gaz_zcta_national.zip)) to the Bala Cynwyd (19004) centroid. Driving distance is longer.

| ZIP | Area | Pop. | Median HH income | Renter share | Movers/yr | Mover rate | Miles from Bala Cynwyd | Zone |
|---|---|---|---|---|---|---|---|---|
| 19104 | University City | 55,172 | $38,814 | 83.1% | 19,101 | 34.8% | 3.9 | Free |
| 19122 | Fishtown west / Ludlow | 25,439 | $63,676 | 68.1% | 8,649 | 34.3% | 5.1 | Free |
| 19107 | Washington Sq. West | 14,825 | $69,105 | 83.8% | 5,189 | 35.0% | 5.6 | Free |
| 19103 | Rittenhouse / Logan Sq. | 25,900 | $99,644 | 69.3% | 6,508 | 25.3% | 4.9 | Free |
| 19130 | Fairmount / Art Museum | 30,116 | $112,037 | 62.5% | 7,027 | 23.7% | 4.2 | Free |
| 19127 | Manayunk | 5,664 | $102,106 | 57.0% | 1,371 | 24.7% | 1.4 | Free |
| 19428 | Conshohocken | 20,411 | $122,835 | 47.0% | 4,500 | 22.4% | 6.1 | Free |
| 19106 | Old City / Society Hill | 14,597 | $121,047 | 54.7% | 3,007 | 20.8% | 6.4 | Free |
| 19146 | Graduate Hospital / Pt. Breeze | 41,058 | $103,059 | 48.8% | 8,224 | 20.4% | 5.5 | Free |
| 19125 | Fishtown / Kensington | 25,140 | $109,554 | 41.4% | 4,987 | 20.2% | 6.1 | Free |
| 19123 | Northern Liberties | 19,681 | $102,106 | 64.9% | 3,837 | 19.8% | 5.6 | Free |
| 19147 | Queen Village / Bella Vista | 39,704 | $105,755 | 46.7% | 6,628 | 16.9% | 6.5 | Free |
| 19041 | Haverford | 6,308 | $151,989 | 32.7% | 994 | 15.9% | 4.7 | Free |
| 19118 | Chestnut Hill | 9,978 | $109,649 | 49.3% | 1,473 | 14.9% | 4.6 | Free |
| 19010 | Bryn Mawr | 21,827 | $144,471 | 32.6% | 3,167 | 14.6% | 5.3 | Free |
| 19128 | Roxborough | 38,039 | $93,173 | 42.1% | 5,438 | 14.4% | 2.7 | Free |
| 19148 | South Philly | 50,400 | $82,605 | 34.2% | 6,113 | 12.3% | 8.0 | Free |
| 19003 | Ardmore | 14,255 | $119,861 | 35.4% | 1,716 | 12.2% | 3.6 | Free |
| 19004 | Bala Cynwyd | 11,230 | $149,232 | 28.1% | 1,282 | 11.5% | 0.0 | Free |
| 19129 | East Falls | 11,937 | $80,606 | 51.5% | 1,920 | 16.3% | 2.5 | Free |
| 19119 | Mt. Airy | 28,356 | $92,651 | 37.2% | 2,903 | 10.4% | 3.7 | Free |
| 19026 | Drexel Hill | 32,725 | $89,234 | 34.9% | 3,077 | 9.6% | 5.6 | Free |
| 19066 | Merion Station | 5,839 | $250,000+ | 11.8% | 521 | 9.0% | 1.1 | Free |
| 19072 | Narberth | 10,129 | $172,550 | 29.0% | 894 | 8.9% | 1.7 | Free |
| 19050 | Lansdowne | 29,373 | $60,859 | 41.5% | 2,492 | 8.6% | 5.3 | Free |
| 19102 | Center City west | 6,195 | $102,093 | 80.1% | 1,895 | 30.6% | 5.3 | Free |
| 19085 | Villanova | 11,230 | $250,000+ | 0.6% | 2,211 | 19.7% | 6.5 | Free (college skew) |
| 19035 | Gladwyne | 3,937 | $250,000+ | 14.9% | 585 | 15.0% | 3.8 | Free |
| 19121 | Brewerytown | 41,574 | $38,516 | 68.1% | 8,706 | 21.1% | 3.3 | Free-zone adjacent, lower income |
| 19087 | Wayne | 33,528 | $171,179 | 26.4% | 4,904 | 14.8% | 9.6 | Extended |
| 19406 | King of Prussia | 30,362 | $116,847 | 49.7% | 4,722 | 15.8% | 10.1 | Extended |
| 08034 | Cherry Hill | 20,901 | $114,012 | 24.9% | 2,789 | 13.4% | 14.2 | Extended |
| 19063 | Media | 38,172 | $127,368 | 30.1% | 4,354 | 11.5% | 11.4 | Extended |
| 08043 | Voorhees | 31,191 | $105,473 | 38.0% | 3,469 | 11.2% | 18.5 | Phase 2 |
| 08002 | Cherry Hill | 24,015 | $100,951 | 32.0% | 2,459 | 10.4% | 12.1 | Extended |
| 19027 | Elkins Park | 20,420 | $106,066 | 35.5% | 2,030 | 10.0% | 7.2 | Extended |
| 08033 | Haddonfield | 17,763 | $151,181 | 25.6% | 1,469 | 8.4% | 13.1 | Extended |
| 08003 | Cherry Hill | 31,809 | $155,059 | 15.5% | 2,855 | 9.0% | 16.2 | Phase 2 |
| 19046 | Jenkintown | 19,640 | $109,818 | 32.7% | 1,606 | 8.3% | 9.2 | Extended |
| 19064 | Springfield (Delco) | 25,277 | $136,893 | 6.1% | 1,938 | 7.8% | 7.8 | Extended |
| 08108 | Collingswood | 18,654 | $108,151 | 36.3% | 1,379 | 7.5% | 11.1 | Extended |
| 19038 | Glenside | 32,296 | $117,683 | 16.3% | 2,380 | 7.4% | 7.4 | Extended |
| 19008 | Broomall | 20,697 | $119,698 | 15.7% | 1,434 | 7.0% | 7.3 | Extended |
| 19444 | Lafayette Hill | 11,065 | $147,418 | 23.1% | 700 | 6.4% | 5.5 | Extended |

"$250,000+" means the ACS top code. Villanova's low renter share and high mover rate reflect college students in group quarters, so treat it as a student-move pocket, not a homeowner market. 19121 is high-churn but low-income; serve it inside the free zone but don't target marketing there first.

**Zone totals (Estimate, summed from the zip rows):**
- Free zone, 28 zips: population 609,465; 279,869 households; 115,709 movers a year; 51.0% renters.
- Extended zone, 13 zips: population 312,790; 121,780 households; 32,164 movers a year; 28.3% renters.
- Combined: about 147,900 movers a year.

### Recommended Phase 1 footprint

- **Hub:** City Avenue / Bala Cynwyd / Manayunk side. It sits between the high-churn city neighborhoods and the Main Line, and every free-zone zip is within about 8 straight-line miles.
- **Free delivery and pickup:** the 28 free-zone zips above, roughly a 10-mile straight-line radius (about 12–15 driving miles).
- **Extended zone, proposed $29 round-trip delivery fee (Assumption):** Wayne, King of Prussia, Lafayette Hill, Elkins Park, Jenkintown, Glenside, Springfield, Broomall, Media, Cherry Hill (08002, 08034), Haddonfield, Collingswood.
- **Phase 2:** Voorhees, Marlton, Mount Laurel, Moorestown, Bucks County, Northeast Philadelphia.
- **Route rule:** batch deliveries and pickups by zone on set days (for example city runs two days a week, Main Line/Montco two days, extended zone one day) so each trip carries several orders.

## 2. Local competitor benchmarking

| Competitor | Pricing found | Rental length | Delivery zone | Notes |
|---|---|---|---|---|
| [Stack Moves Philadelphia](https://www.stackmoves.com/rent-moving-boxes-philadelphia/) | 1 week: Studio 15 bins $149; 1BR 25 bins $159; 2BR 35 bins $169; 3BR 50 bins $189; 4BR 75 bins $259; 5BR 100 bins $299. Extra week $60–$125 | 1 week | Free across Philadelphia County; outside, "we'll quote the added mileage and time up front" | Dollies and labels included. Bin 27" x 17" top, 13" tall. Lost bin $25, lost dolly $75. Extra bins $5 + $30 redelivery. Stairs $10/flight if they carry ([Stack pricing](https://www.stackmoves.com/pricing/)) |
| [Kit & Pack](https://kitandpack.com/) | Student Kit $39 + $15 delivery (10 medium bins); Starter Kit $59 + $20 delivery (15 medium + 5 large bins); Family Kit $149 + $35 delivery (35 medium + 15 large + 8 wardrobe bins). Standard Kit (2–3BR) price not visible | 3 days | Greater Philadelphia incl. Center City, South Philly, Northeast, Fishtown, Manayunk, and suburbs incl. Cherry Hill | Kits include blankets and packing supplies. Late returns $15–$35/day. Live site returned 403 to automated fetches on Dec 30, 2026; figures are from the search engine's indexed copy dated March 26, 2026, so re-check before publishing comparisons |
| Containers 4 Rent | No price found | Unknown | Philadelphia | [StorageCafe's Philadelphia guide](https://www.storagecafe.com/blog/where-to-get-moving-boxes-in-philadelphia/) says it provides reusable bins and carts, with heavy-duty 27-gallon totes and pickup included. I could not find its own website or confirm it is active |
| Bin It Philadelphia (also listed as phillybluebins.com) | No price found | Unknown | Essington / Philadelphia | Listed on [Yahoo Local](https://local.yahoo.com/info-206896013-bin-it-philadelphia-essington/); phillybluebins.com now shows a generic mover lead-generation page, so treat as unverified |
| [FlashTotes](https://www.flashtotes.com/moving-totes-montgomery-county-pa) | Studio $69/week; 1BR $89; 2BR $119 | 1 week | Says it is "expanding to Montgomery County soon" | Huntsville, AL-based; not yet operating locally |
| [Keep It Moving Services](https://keepitmovingservices.co/rent-plastic-moving-boxes-nj) | Quote only | 14-day cycle (drop 7 days before, pick up after) | All NJ counties; delivery fees apply | NJ mover that also rents 27x16x13 bins |

**How Bin Bros can position:**
1. **2-week standard rental.** A real move needs packing time before and unpacking time after. Stack's base is 1 week and Kit & Pack's is 3 days, so a 2-week default removes the "extra week" surprise.
2. **Free suburban delivery** in the Main Line, Montco and close-in Delco free zone, where Stack quotes added mileage outside Philadelphia County.
3. **Mover partnerships.** Offer local movers a referral fee or a co-branded bin add-on, and never haul customers' belongings, so Bin Bros stays a supplier to movers rather than a competitor.
4. **Rowhome-friendly service.** Carry bins up stairs at no charge inside the free zone (Stack charges $10 per flight for outside stairs), and offer evening/weekend delivery windows.
5. **Price near Stack's 2-week cost** (see packages below), not below Kit & Pack's 3-day student kits, which serve a different buyer.

## 3. Bin sizing, fleet sizing and wholesale sourcing

### Size comparison

| Container | Dimensions | Volume | Source |
|---|---|---|---|
| Home Depot medium box | 18 x 18 x 16 in | 3.0 cu ft | [Box Volume Calculator comparison](https://boxvolumecalculator.com/) (saved `/workspace/binbros/src/hdbox.md`) |
| Home Depot large box | 18 x 18 x 24 in | 4.5 cu ft | same |
| Standard attached-lid moving tote, 27 x 17 x 12 | 27-3/16 x 17-5/8 x 12-1/2 in | 2.50 cu ft (listed capacity) | [Global Industrial 257814](https://www.globalindustrial.com/p/distribution-container-with-hinged-lid-27-1-2x16-3-4x12-1-2) |
| Solo Products "plastic moving tote" 27 x 17 x 12 | 27.0 x 17.2 x 12.0 in | 18.7 gal; seller lists usable internal volume 1.7 cu ft | [Solo Products](https://www.soloproductsandcontainers.com/product/plastic-moving-tote/) |
| SYS 27 x 17 x 12 attached lid | 26.9 x 16.9 x 12.1 in | 2.3 cu ft | [SYS Crates](https://storeyourstuff.com/attached-lid/attached-lid-container-27-17-12/) |
| Stack's bin | 27 x 17 top, 13 in tall | not stated | [Stack pricing](https://www.stackmoves.com/pricing/) |
| Buckhorn attached lid 24 x 20 x 12 | 24.0 x 19.5 x 12.6 in | 2.3 cu ft | [Solo Products](https://www.soloproductsandcontainers.com/product/attached-lid-container-24-x-20-x-12-buckhorn/) |
| Bin it "Large Bin" | 24 x 20 x 12 in | 3.3 cu ft (their figure) | [Bin it](https://www.bin-it.com/) |
| 27-gallon storage tote | about 30 x 20 x 15 in | 27 gal = about 3.6 cu ft | [BinsFit](https://binsfit.com/27-gallon-tote-sizes/) |

**Recommendation:** Use the standard **27 x 17 x 12 attached-lid tote (about 2.3–2.5 cu ft)** as the core bin, plus an optional add-on of a few larger bins or rented wardrobe boxes for bulky, light items. Reasons:
- It is close to a Home Depot medium box in usable volume and is the size Stack and other rental operators use, so customers and movers already know it.
- Matching a Home Depot large box (4.5 cu ft) would make a packed bin much heavier. A 4.5 cu ft bin packed with books can exceed the 40–45 lb safe lifting range, and Philly rowhome stairs make that worse.
- Attached-lid totes stack on matching 4-wheel dollies and nest when empty, which 27-gallon snap-lid storage totes do not do as well.
- Count guidance: because each tote holds less than a large box, quote bin counts generously (packages below) and offer free extra bins up to a small buffer.

### Wholesale pricing found

| Item | Supplier | Price | Source |
|---|---|---|---|
| 27 x 17 x 12 attached-lid moving tote | Solo Products | $14.75 (1–99), **$14.00 (100–499)**, **$13.50 (500+)**; minimum order 25 | [Solo Products](https://www.soloproductsandcontainers.com/product/plastic-moving-tote/) |
| 27 x 17 x 12 attached-lid container | SYS Crates | "starting at $20.45 per container"; half pallet 50, full pallet 100 | [SYS Crates](https://storeyourstuff.com/attached-lid/attached-lid-container-27-17-12/) |
| 27 x 17 x 12 attached-lid container | Global Industrial | $26.95 (1–11), $25.95 (12), $24.50 (13+) | [Global Industrial](https://www.globalindustrial.com/p/distribution-container-with-hinged-lid-27-1-2x16-3-4x12-1-2) |
| 24 x 20 x 12 Buckhorn attached lid | Solo Products | $36.45 | [Solo Products](https://www.soloproductsandcontainers.com/product/attached-lid-container-24-x-20-x-12-buckhorn/) |
| 27 x 17 dolly for attached-lid totes | Reusable Transport Packaging | $64.00 (1–49), $59.00 (50–499), $57.00 (500+) | [RTP](https://reusabletranspack.com/product/27-x-17-attached-lid-containers-dolly/) |
| Numbered pull-up security seals, 100/pack | Uline | $35 (1–4), $32 (5–9), $29 (10+) | [Uline S-13675Y](https://www.uline.com/Product/Detail/S-13675Y/Truck-Seals-and-Security-Seals/Pull-Up-Seals-8-Yellow) |
| Removable 3/4" circle labels, 1,000/roll | Uline | $14 (1–2), $12 (3+) | [Uline removable labels](https://www.uline.com/BL_1284/Removable-Adhesive-Labels) |

**Freight:** none of these suppliers publishes freight to Philadelphia. Get quotes before ordering. The startup budgets below carry a contingency line that is meant to absorb freight, taxes and small gear; that contingency is an **Assumption**. [SupplyOne's Philadelphia location](https://www.supplyone.com/location-philadelphia-torresdale/) is a local packaging distributor worth asking for a quote, though I did not find tote pricing on its site.

### Startup fleet tiers and CapEx (Estimates built from the prices above)

| Line item | Lean Pilot (200 bins) | Standard Launch (400 bins) | Growth Fleet (750 bins) |
|---|---|---|---|
| Bins (Solo, $14.00 / $13.50) | $2,800 | $5,600 | $10,125 |
| Dollies (RTP, $64) | 10: $640 | 20: $1,280 | 36: $2,304 |
| Security seals (Uline, $35/100) | 3 packs: $105 | 5 packs: $175 | 8 packs: $280 |
| Removable labels | 2 rolls: $28 | 3 rolls: $42 | 5 rolls: $70 |
| Vehicle | $1,500 allowance to outfit a vehicle already owned (Assumption) | $22,688 used cargo van, only if needed ([Visor](https://visor.vin/research/used-car-prices/ford/transit/cargo-van): 2020 Transit avg. $22,688; all used Transits avg. $26,756) | $22,688 used cargo van |
| Storage | $0 home garage | $173 first month of a 10x20 unit if no garage ([Extra Space Philadelphia](https://www.extraspace.com/storage-tips/storage-unit-cost-philadelphia-pa/): 10x20 avg. $173) | $346 (two months / larger) |
| Sanitizing gear | $350 (Assumption) | $600 + $250 pressure washer (Assumption) | $900 + $300 (Assumption) |
| PA LLC filing | $125 | $125 | $125 |
| Insurance deposit / first premium | $600 (Assumption) | $900 (Assumption) | $1,200 (Assumption) |
| Website + booking setup | $300 (Assumption) | $600 (Assumption) | $900 (Assumption) |
| Initial marketing | $750 (Assumption) | $1,500 (Assumption) | $2,500 (Assumption) |
| Contingency incl. freight | $500 (Assumption) | $1,000 (Assumption) | $1,500 (Assumption) |
| **Total with van purchase** | — | **$34,933** | **$43,238** |
| **Total using a vehicle already owned** | **$7,698** | **$12,245** | **$20,550** |

Simultaneous moves: 200 bins ≈ 4–5 moves, 400 ≈ 8–10, 750 ≈ 15–18, at roughly 40 bins per average order.

## 4. Pricing packages and unit economics

### Proposed Bin Bros packages (recommended prices, not market data)

| Package | Bins | Dollies | 1 week | 2 weeks (standard) | Extra week | Lost bin |
|---|---|---|---|---|---|---|
| Studio/1BR | 25 | 2 | $149 | $179 | $45 | $25 |
| 2BR | 40 | 2 | $169 | $209 | $55 | $25 |
| 3BR | 55 | 3 | $199 | $249 | $65 | $25 |
| 4BR+ | 75 | 4 | $259 | $319 | $80 | $25 |

Comparison: Stack's 2-week cost (1-week price + one extra week) is Studio $209, 1BR $229, 2BR $239, 3BR $279, 4BR $359. Bin Bros' 2-week prices sit below those, include free suburban delivery in the free zone, and include stair carry. Delivery and pickup are included in the free zone; extended zone +$29 (Assumption). Lost dolly fee $75, matching Stack.

### Calculator logic

- Orders per month = fleet bins × turns per bin per month ÷ average bins per order.
- Monthly revenue = orders × average order value.
- Variable cost = orders × delivery fuel/labor/cleaning cost per order.
- Gross margin = (revenue − variable cost) ÷ revenue.
- Net monthly profit = revenue − variable cost − fixed monthly overhead.
- Months to payback = startup CapEx ÷ net monthly profit (only meaningful when net profit is positive).

**Base-case assumptions (Estimates):**
- Package mix: 35% Studio/1BR, 35% 2BR, 22% 3BR, 8% 4BR+, giving an average order value of **$216** and **40.9 bins per order** on 2-week pricing.
- Turns: a mature fleet averages **0.9 turns per bin per month** before seasonality (Assumption). A 2-week rental plus cleaning and idle days means a bin can realistically turn about 1.5 times a month at most.
- Variable cost per order: **$15** if Adam drives (fuel, seals, cleaning supplies; Assumption). $35 if a helper is paid.
- Fixed monthly overhead (Assumptions): Lean $560 (insurance ~$330, software/phone ~$80, marketing $150); Standard $1,000 (adds storage $173 and more marketing); Growth $1,700.

### Base-case 12-month ramp, Standard Launch (400 bins, no van purchase, $15 variable cost)

Seasonality index (Assumption, shaped by moveBuddha's finding that [peak season runs May–September and 41% of moves happen May–August](https://www.movebuddha.com/blog/peak-moving-season/)): Jan 0.60, Feb 0.70, Mar 0.85, Apr 1.00, May 1.30, Jun 1.40, Jul 1.35, Aug 1.30, Sep 1.00, Oct 0.75, Nov 0.60, Dec 0.55. Ramp share of mature demand: 25%, 40%, 55%, 70%, 85%, 95%, then 100%.

| Month | Turns/bin | Orders | Revenue | Variable | Fixed | Net | Cumulative net |
|---|---|---|---|---|---|---|---|
| Mar 2027 | 0.19 | 1.9 | $405 | $28 | $1,000 | -$623 | -$623 |
| Apr 2027 | 0.36 | 3.5 | $762 | $53 | $1,000 | -$291 | -$915 |
| May 2027 | 0.64 | 6.3 | $1,362 | $95 | $1,000 | $267 | -$647 |
| Jun 2027 | 0.88 | 8.6 | $1,866 | $130 | $1,000 | $737 | $89 |
| Jul 2027 | 1.03 | 10.1 | $2,185 | $152 | $1,000 | $1,034 | $1,123 |
| Aug 2027 | 1.11 | 10.9 | $2,352 | $163 | $1,000 | $1,189 | $2,312 |
| Sep 2027 | 0.90 | 8.8 | $1,904 | $132 | $1,000 | $772 | $3,084 |
| Oct 2027 | 0.68 | 6.6 | $1,428 | $99 | $1,000 | $329 | $3,413 |
| Nov 2027 | 0.54 | 5.3 | $1,143 | $79 | $1,000 | $63 | $3,477 |
| Dec 2027 | 0.50 | 4.8 | $1,047 | $73 | $1,000 | -$25 | $3,451 |
| Jan 2028 | 0.54 | 5.3 | $1,143 | $79 | $1,000 | $63 | $3,515 |
| Feb 2028 | 0.63 | 6.2 | $1,333 | $93 | $1,000 | $241 | $3,755 |

Year-1 revenue about **$16,930**, year-1 net about **$3,755**. Cumulative net reaches the $12,245 CapEx in **month 25** (Estimate). At steady state the fleet averages about 8.4 orders and $1,809 revenue a month, with about $684 net.

| Scenario | Startup CapEx | Year-1 revenue | Year-1 net | Steady net/month | Payback from launch |
|---|---|---|---|---|---|
| Lean Pilot, 200 bins, own vehicle | $7,698 | $8,465 | $1,158 | $282 | ~31 months |
| Standard, 400 bins, own vehicle | $12,245 | $16,930 | $3,755 | $684 | ~25 months |
| Standard, 400 bins, used van bought | $34,933 | $16,930 | $3,755 | $684 | ~54 months |
| Growth, 750 bins, used van bought | $43,238 | $31,744 | $9,141 | $1,457 | ~35 months |

None of these deducts pay for Adam's own time. Break-even is about 2.8 orders/month for Lean, 5.0 for Standard and 8.5 for Growth at $15 variable cost per order.

## 5. Operations, legal/brand check and 90-day plan

### Licensing and insurance basics (not legal advice)

- **LLC:** Pennsylvania Certificate of Organization fee is **$125**, plus a **$7 annual report** ([Pennsylvania LLC guide citing Dept. of State fees](https://www.pennsylvaniallc.org/start-llc/)).
- **Philadelphia taxes:** businesses operating in Philadelphia need a Commercial Activity License. The Business Income & Receipts Tax is 1.410 mills on gross receipts plus 5.71% on taxable net income, and the former $100,000 exemption no longer applies ([City of Philadelphia BIRT](https://www.phila.gov/services/payments-assistance-taxes/business-taxes/business-income-receipts-tax-birt/)).
- **Mover authority:** Pennsylvania PUC authority applies to carriers that transport household goods for compensation ([52 Pa. Code § 31.1](https://www.law.cornell.edu/regulations/pennsylvania/52-Pa-Code-SS-31-1)). A pure bin rental that delivers and picks up its own empty bins, while the customer or a licensed mover transports the packed bins, is generally a rental business rather than a mover. If Bin Bros ever moves customers' packed belongings, check PUC rules first, and NJ public-mover licensing for moves within NJ.
- **Insurance:** general liability, commercial auto on the delivery vehicle (personal auto policies often exclude business delivery use), and inland marine/equipment coverage for the bin fleet. Benchmarks: party-rental general liability about $131/month ([Reservety citing MoneyGeek](https://reservety.com/guides/rental-business/rental-business-insurance.html)); commercial van insurance often about $1,600–$3,500 a year ([Florin](https://florin.inc/blog/commercial-van-insurance-cost)).
- **Rental agreement:** written terms covering rental period, extensions, lost/damaged bin fees, cleaning, cancellation, and an optional damage waiver. Have a Pennsylvania attorney review it.
- **City logistics:** Center City buildings often require a certificate of insurance and elevator reservations; Philadelphia offers [temporary no-parking permits](https://www.phila.gov/services/cars-parking-transportation/apply-for-a-parking-permit/apply-for-a-temporary-no-parking-permit/) for loading.

### Brand conflict

[Bin Bros Storage Tote Rental](https://binbrosfl.com/) operates the same business in Cape Coral and Fort Myers, FL. Before ordering custom-stamped bins or printing, search the [USPTO trademark search system](https://www.uspto.gov/trademarks/search) for "Bin Bros" and check the [PA Department of State business search](https://www.pa.gov/agencies/dos/programs/business/information-services/record-searches). Consider a clearance opinion from a trademark attorney, and have a backup name ready.

### 30/60/90-day plan

**Days 1–30: Set up**
- Run the USPTO and PA name checks; form the LLC; get insurance quotes.
- Get freight quotes from Solo Products and one local distributor; order 400 bins, 20 dollies, seals and labels only after the name check.
- Pick storage (home garage first) and confirm the vehicle.
- Build a simple booking site with zone lookup by zip; draft the rental agreement.

**Days 31–60: Soft launch**
- Clean, label and seal-test the fleet; set up wash/sanitize station.
- Run 5–10 discounted friends-and-family or partner moves to time routes, stairs and cleaning.
- Start partner outreach (below); set up Google Business Profile and local reviews.

**Days 61–90: Launch before peak**
- Open paid bookings for April–May, ahead of the May–September peak.
- Launch neighborhood ads in Fishtown, Northern Liberties, Fairmount, University City and the Main Line.
- Review pricing, utilization and route costs weekly; decide on a van only after demand is proven.

**Partnership targets**
- Independent movers: [Samuel W. Smith Moving & Hauling](https://swsmithmoves.com/), [EverSafe Moving](https://www.eversafemoving.com/about-us/), [Superior Moving & Storage](https://www.superiormovinginc.com/), [Mooney's Moving & Storage](https://www.mooneysmoving.com/about/).
- Realtors: Main Line brokerages such as [Keller Williams Main Line in Ardmore](https://www.realtrends.com/brokerage-profile/keller-williams-main-line-ardmore-pa/), and Philadelphia brokerages.
- Apartment leasing offices in Northern Liberties, Fishtown, University City and Conshohocken (for example [Liberty Square](https://www.libertysquareliving.com/)).
- Self-storage facilities, such as [CubeSmart Philadelphia](https://www.cubesmart.com/pennsylvania-self-storage/philadelphia-self-storage/), for referral cards and possibly storage space.

## Sources

- Census ACS 2024 5-year tables: https://www2.census.gov/programs-surveys/acs/summary_file/2024/table-based-SF/data/5YRData/
- Census Gazetteer ZCTA 2024: https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2024_Gazetteer/2024_Gaz_zcta_national.zip
- Stack Moves Philadelphia: https://www.stackmoves.com/rent-moving-boxes-philadelphia/ and https://www.stackmoves.com/pricing/
- Kit & Pack: https://kitandpack.com/
- StorageCafe Philadelphia moving boxes guide: https://www.storagecafe.com/blog/where-to-get-moving-boxes-in-philadelphia/
- Solo Products moving tote: https://www.soloproductsandcontainers.com/product/plastic-moving-tote/
- Global Industrial attached-lid container: https://www.globalindustrial.com/p/distribution-container-with-hinged-lid-27-1-2x16-3-4x12-1-2
- Reusable Transport Packaging dollies: https://reusabletranspack.com/product/27-x-17-attached-lid-containers-dolly/
- Uline seals: https://www.uline.com/Product/Detail/S-13675Y/Truck-Seals-and-Security-Seals/Pull-Up-Seals-8-Yellow
- Uline removable labels: https://www.uline.com/BL_1284/Removable-Adhesive-Labels
- Extra Space Philadelphia storage prices: https://www.extraspace.com/storage-tips/storage-unit-cost-philadelphia-pa/
- Visor used Transit prices: https://visor.vin/research/used-car-prices/ford/transit/cargo-van
- moveBuddha peak season: https://www.movebuddha.com/blog/peak-moving-season/
- Philadelphia BIRT: https://www.phila.gov/services/payments-assistance-taxes/business-taxes/business-income-receipts-tax-birt/
- 52 Pa. Code § 31.1: https://www.law.cornell.edu/regulations/pennsylvania/52-Pa-Code-SS-31-1
- Bin Bros Storage Tote Rental (FL): https://binbrosfl.com/
