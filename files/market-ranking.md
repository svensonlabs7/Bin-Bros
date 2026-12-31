# Bin Bros: US Market Ranking for Reusable Moving-Bin Rental

*Prepared December 30, 2026. Data was pulled from the linked sources on that date. Scores are my own calculations from the published inputs (**Estimates** in the sense that the weighting is a judgment call). Raw inputs are saved in `/workspace/binbros/src/`, and the scoring script is `/workspace/binbros/src/score.py`.*

## 1. Bottom line

| Rank | Market | Demand driver | Bin-rental competitors found | Score /100 |
|---|---|---|---|---|
| 1 | **Austin, TX** | Highest mover rate in the set (17.1%), 43.1% renters, +14.8% population since 2020, 30,943 apartments delivered in 2025 | 5: Stack, Bronko Box, ATX Moving Bins, HiveBoxx, Frogbox (listed) | 60.6 |
| 2 | **Huntsville, AL** | +2.64% population growth 2024–25, net domestic migration of 22.2 per 1k (highest in set), +13.2% since 2020 | **0 found** | 57.4 |
| 3 | **Boise, ID** | +2.23% growth, net domestic migration of 16.6 per 1k, U-Haul growth metro #12 | 1: Treasure Valley Tote Rentals | 56.4 |
| 4 | **Raleigh-Cary, NC** | +2.36% growth, #10 US metro by percent growth, net domestic migration of 12.5 per 1k, $102k median income | 3: Stack, Tote Day Co, UTotes | 56.1 |
| 5 | **Phoenix, AZ** | #2 metro by net domestic migration in 2025 (+22,256), 712k movers, U-Haul #5, 26,552 apartments delivered in 2025 | 3: Stack, HiveBoxx, Tote Relay | 53.3 |
| 6 | **Atlanta, GA** | 834k movers, #3 metro by numeric population growth, 22,026 apartments delivered in 2025 | 3: Stack, Bins On The Move, BoxValet | 52.3 |
| 7 | **Dallas-Fort Worth, TX** | U-Haul #1 growth metro, 1.14M movers, 40,666 apartments delivered in 2025 | 6: Stack, Bin There Storage Guys, Bin on the Move, Rentacrate, Rent Green Bin, Frogbox (listed) | 51.9 |
| 8 | **San Antonio, TX** | 16.3% mover rate, net domestic migration +18,763, U-Haul #21 | 3: Stack, Ship and Crate, Frogbox (listed) | 50.1 |
| 9 | **Columbus, OH** | 302k movers, 37.8% renters, modest growth | 1: Columbus Bin Rentals | 48.4 |
| 10 | **Orlando, FL** | 435k movers, 38.3% renters, 16,183 apartments delivered in 2025; domestic migration turned negative in 2025 | 3: Stack, MoveSmart Totes, KnightTotes | 48.3 |
| 11 | **Nashville, TN** | U-Haul #6, net domestic migration +16,967 | 4: Stack, Franklin Moving Bins/STOW, BlackCrate, Bin It | 46.2 |
| 12 | **Jacksonville, FL** | Net domestic migration +17,360 (9.7 per 1k), U-Haul #18 | 4: Stack, DropTote, Jax-Rent-A-Box, Day or Night Moves | 46.2 |
| 13 | **Houston, TX** | #1 metro by numeric growth, U-Haul #2, 1.02M movers | 6: Stack, Frogbox Houston, Bin & Back, Armadillo Crates, HiveBoxx, Rentacrate | 46.1 |
| 14 | **Charlotte, NC-SC** | #1 metro by net domestic migration in 2025 (+24,404), U-Haul #4 | 4: Stack, Bento Move, HiveBoxx, BinBox | 45.2 |
| 15 | **Greenville, SC** | Net domestic migration of 11.2 per 1k, +9.3% since 2020 | 1: Mobile Totes | 44.3 |

Ranks 16–26 are in the full table in §4: Cape Coral–Fort Myers, Oklahoma City, Charleston, Richmond, Lakeland, Tampa, Sarasota, Las Vegas, Minneapolis, Birmingham and Knoxville.

### Top 3 recommended launch markets
1. **Raleigh-Cary, NC (ranked #4).** It has the best balance of the top markets: fast growth (+2.36% in 2024–25, +12.9% since 2020), strong domestic in-migration (12.5 per 1k), the highest median income among the top five ($102,144), good density (753 per sq mi), and only 3 bin competitors, one of which is the national chain Stack.
2. **Huntsville, AL (ranked #2).** It is the only candidate where I found no delivery-based bin competitor, and it has very strong growth and in-migration. The trade-off is size: about 74k movers a year, roughly a third of Raleigh's.
3. **Boise, ID (ranked #3).** It has strong growth and in-migration and only one bin competitor. The trade-off is low density (73 per sq mi across a large metro area), which makes delivery routes longer, and a lower renter share (28.0%).

**Why not Austin, despite rank #1?** Austin has the strongest demand profile in the set, but it also has at least 5 bin-rental competitors, so it fails the "gap" half of the brief's definition. It is a good *second-wave* market if Bin Bros wants to compete on service, larger bin sizes or partnerships. If Adam weighs demand more heavily than competitive gap, Austin moves to the top of the launch list. See the sensitivity check in §3.

## 2. How "applicable market" was applied

The brief defines an applicable market as one with **strong and growing demand for moving services** and **either (a) a lack of local moving providers overall, or (b) a saturation of traditional movers that don't offer reusable bin rental.**

- **Demand** is measured by the number of people who moved, the mover rate, population growth, net domestic migration, and the U-Haul growth-metro rank.
- **Gap (a)**, few movers overall, is measured by moving-company establishments per 100k residents. In practice, no sizable growth metro is short of traditional movers. Among the candidates, the lowest counts are Houston (1.88 per 100k), Knoxville (1.96) and Columbus (2.05). So condition (a) rarely decides the ranking.
- **Gap (b)**, traditional movers present but no bin rental, is measured by the count of delivery-based reusable-bin competitors found in each metro, with entrenched markets marked down.
- **Fit** covers renter share (apartment churn), density (delivery route efficiency) and household income (ability to pay for convenience).

## 3. Scoring method

Each candidate gets up to **85 raw points**, rescaled to 100 (score = raw ÷ 85 × 100). Each metric is min-max normalized across the 26 candidates, so 0 = worst candidate and 1 = best.

| Pillar | Component | Points | Source |
|---|---|---|---|
| **Demand (45)** | Market size: people who moved in the prior year (log) | 15 | ACS 2024 1-year, table B07001 |
| | Mover rate: % of residents who moved | 10 | ACS 2024 B07001 |
| | Population growth, July 2024 to July 2025 | 8 | Census Vintage 2025 estimates |
| | Net domestic migration rate, 2025 (per 1k) | 7 | Census Vintage 2025 estimates |
| | U-Haul 2025 growth metro rank: top 5 = 5 pts, 6–10 = 4, 11–15 = 3, 16–20 = 2, 21–25 = 1, not listed = 0 | 5 | U-Haul |
| **Gap (25)** | Bin-competitor gap: 20 × (1 − n/5), minimum 0, where n = delivery bin competitors found | 20 | Web checks, §5 |
| | Traditional mover saturation: moving establishments (NAICS 484210) per 100k | 5 | Census County Business Patterns 2023 |
| **Fit (15)** | Renter share of households | 6 | ACS 2024 B25003 |
| | Population density (log) | 5 | Census 2025 population ÷ 2024 Gazetteer land area |
| | Median household income | 4 | ACS 2024 B19013 |

**Candidate screen.** I started from U-Haul's 2025 top growth metros, the Census top-10 lists for metro numeric and percent growth, and metros with the largest net domestic migration. I kept metros of roughly 550k+ people and checked bin competitors in each. I excluded the largest coastal metros with heavy domestic *out*-migration (New York, Los Angeles, Chicago, Miami, DC, Boston, SF) from scoring. They have large mover volumes but shrinking domestic bases and established bin operators, such as Boxbee in California, Gorilla Bins and Bin It in NYC, and Stack in most of them.

**Sensitivity check.** If the bin-gap weight rises from 20 to 30 points, the top five become Huntsville (58.8), Boise (56.0), Raleigh (51.7), Austin (51.5) and Phoenix (49.3) on the raw 85-point scale plus the extra weight. The recommended launch set stays the same, and Austin drops behind the markets with fewer bin competitors.

## 4. Full scored table (26 candidates)

| Rank | Market | Pop. 2025 | Growth 2024–25 | Growth since 2020 | Net dom. mig. 2025 (per 1k) | ACS 2024 movers (mover rate) | Renter share | Median HH income | Density per sq mi | Moving establishments 2023 (per 100k) | U-Haul 2025 metro rank | Bin competitors found | Demand /45 | Gap /25 | Fit /15 | **Score /100** |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Austin, TX | 2,620,945 | 2.10% | 14.8% | 19,860 (7.6) | 432,592 (17.1%) | 43.1% | $99,897 | 621 | 102 (3.89) | 3 | 5 | 33.1 | 5.0 | 13.4 | **60.6** |
| 2 | Huntsville, AL | 556,444 | 2.64% | 13.2% | 12,351 (22.2) | 74,163 (13.8%) | 31.2% | $87,049 | 408 | 14 (2.52) | not in top 25 | 0 | 19.7 | 21.6 | 7.6 | **57.4** |
| 3 | Boise, ID | 864,243 | 2.23% | 13.0% | 14,366 (16.6) | 122,307 (14.6%) | 28.0% | $88,695 | 73 | 32 (3.70) | 12 | 1 | 23.6 | 20.5 | 3.8 | **56.4** |
| 4 | Raleigh-Cary, NC | 1,595,720 | 2.36% | 12.9% | 19,974 (12.5) | 207,427 (13.5%) | 35.0% | $102,144 | 753 | 51 (3.20) | 8 | 3 | 24.9 | 11.3 | 11.5 | **56.1** |
| 5 | Phoenix, AZ | 5,228,938 | 1.14% | 7.8% | 22,256 (4.3) | 712,259 (13.9%) | 33.5% | $90,133 | 359 | 144 (2.75) | 5 | 3 | 26.8 | 10.2 | 8.4 | **53.3** |
| 6 | Atlanta, GA | 6,482,182 | 0.96% | 6.1% | 3,019 (0.5) | 833,635 (13.2%) | 33.2% | $92,344 | 738 | 196 (3.02) | 9 | 3 | 23.8 | 10.8 | 9.8 | **52.3** |
| 7 | Dallas-Fort Worth, TX | 8,477,157 | 1.48% | 11.0% | 18,197 (2.1) | 1,143,518 (13.8%) | 40.0% | $92,733 | 977 | 225 (2.65) | 1 | 6 | 29.8 | 1.9 | 12.4 | **51.9** |
| 8 | San Antonio, TX | 2,813,140 | 1.38% | 10.0% | 18,763 (6.7) | 444,838 (16.3%) | 36.9% | $78,112 | 385 | 65 (2.31) | 21 | 3 | 25.3 | 9.1 | 8.2 | **50.1** |
| 9 | Columbus, OH | 2,242,028 | 0.96% | 4.8% | 2,921 (1.3) | 302,392 (13.7%) | 37.8% | $82,938 | 467 | 46 (2.05) | not in top 25 | 1 | 15.3 | 16.4 | 9.4 | **48.4** |
| 10 | Orlando, FL | 2,957,672 | 1.29% | 10.6% | -1,785 (-0.6) | 435,164 (14.9%) | 38.3% | $81,044 | 847 | 92 (3.11) | not in top 25 | 3 | 19.7 | 11.1 | 10.3 | **48.3** |
| 11 | Nashville, TN | 2,197,416 | 1.60% | 9.1% | 16,967 (7.7) | 302,838 (14.2%) | 35.4% | $88,800 | 349 | 62 (2.82) | 6 | 4 | 24.2 | 6.3 | 8.8 | **46.2** |
| 12 | Jacksonville, FL | 1,785,500 | 1.49% | 11.2% | 17,360 (9.7) | 258,535 (14.8%) | 32.6% | $82,053 | 558 | 69 (3.86) | 18 | 4 | 22.4 | 8.9 | 8.0 | **46.2** |
| 13 | Houston, TX | 7,904,627 | 1.63% | 10.6% | 7,308 (0.9) | 1,022,046 (13.3%) | 39.2% | $81,417 | 894 | 149 (1.88) | 2 | 6 | 28.4 | 0.0 | 10.8 | **46.1** |
| 14 | Charlotte, NC-SC | 2,938,830 | 1.88% | 10.5% | 24,404 (8.3) | 343,583 (12.1%) | 33.9% | $85,938 | 525 | 79 (2.69) | 4 | 4 | 23.7 | 6.0 | 8.7 | **45.2** |
| 15 | Greenville, SC | 1,014,101 | 1.45% | 9.3% | 11,375 (11.2) | 133,898 (13.6%) | 29.6% | $75,881 | 374 | 22 (2.17) | not in top 25 | 1 | 15.3 | 16.7 | 5.7 | **44.3** |
| 16 | Cape Coral-Fort Myers, FL | 875,607 | 1.62% | 15.1% | 8,603 (9.8) | 116,872 (13.7%) | 23.5% | $83,602 | 1121 | 26 (2.97) | not in top 25 | 2 | 14.8 | 14.7 | 6.6 | **42.5** |
| 17 | Oklahoma City, OK | 1,512,813 | 0.92% | 6.1% | 6,581 (4.4) | 220,758 (14.9%) | 36.8% | $72,930 | 274 | 34 (2.25) | not in top 25 | 2 | 16.2 | 12.9 | 7.0 | **42.5** |
| 18 | Charleston, SC | 889,263 | 1.74% | 11.2% | 9,911 (11.1) | 117,990 (13.7%) | 30.3% | $90,307 | 343 | 32 (3.60) | 7 | 4 | 19.7 | 8.3 | 7.4 | **41.6** |
| 19 | Richmond, VA | 1,389,338 | 1.06% | 5.7% | 7,543 (5.4) | 175,992 (13.0%) | 33.7% | $83,460 | 318 | 43 (3.09) | not in top 25 | 2 | 12.8 | 15.0 | 7.5 | **41.6** |
| 20 | Lakeland, FL | 874,790 | 2.74% | 20.7% | 18,752 (21.4) | 98,069 (11.6%) | 27.8% | $66,779 | 486 | 18 (2.06) | 11 | 3 | 20.9 | 8.4 | 4.5 | **39.9** |
| 21 | Tampa, FL | 3,418,895 | 0.40% | 7.7% | -1,539 (-0.5) | 447,865 (13.2%) | 32.0% | $78,275 | 1359 | 101 (2.95) | not in top 25 | 3 | 14.3 | 10.7 | 8.9 | **39.9** |
| 22 | Sarasota-North Port, FL | 948,158 | 1.41% | 13.7% | 14,471 (15.3) | 122,540 (13.2%) | 23.6% | $82,106 | 730 | 35 (3.69) | not in top 25 | 3 | 15.4 | 12.5 | 5.7 | **39.5** |
| 23 | Las Vegas, NV | 2,407,226 | 0.90% | 6.2% | 8,465 (3.5) | 330,165 (13.9%) | 42.2% | $80,028 | 305 | 57 (2.37) | not in top 25 | 4 | 16.6 | 5.2 | 9.7 | **37.0** |
| 24 | Minneapolis-St. Paul, MN | 3,790,295 | 0.78% | 2.7% | 7,690 (2.0) | 420,395 (11.3%) | 30.1% | $97,928 | 538 | 86 (2.27) | 14 | 4 | 16.1 | 5.0 | 9.0 | **35.4** |
| 25 | Birmingham, AL | 1,197,766 | 0.29% | 1.5% | 599 (0.5) | 130,801 (11.1%) | 29.2% | $74,954 | 227 | 30 (2.50) | not in top 25 | 1 | 4.3 | 17.5 | 4.6 | **31.1** |
| 26 | Knoxville, TN | 968,137 | 0.90% | 7.2% | 8,855 (9.1) | 99,811 (10.5%) | 29.2% | $74,184 | 277 | 19 (1.96) | not in top 25 | 2 | 6.6 | 12.2 | 4.9 | **27.8** |

### Component scores (raw points)

| Rank | Market | Size /15 | Mover rate /10 | Growth /8 | Dom. mig. /7 | U-Haul /5 | Bin gap /20 | Trad. movers /5 | Renter /6 | Density /5 | Income /4 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Austin, TX | 9.7 | 10.0 | 5.9 | 2.5 | 5 | 0.0 | 5.0 | 6.0 | 3.7 | 3.7 |
| 2 | Huntsville, AL | 0.0 | 5.0 | 7.7 | 7.0 | 0 | 20.0 | 1.6 | 2.4 | 2.9 | 2.3 |
| 3 | Boise, ID | 2.7 | 6.2 | 6.3 | 5.3 | 3 | 16.0 | 4.5 | 1.4 | 0.0 | 2.5 |
| 4 | Raleigh-Cary, NC | 5.6 | 4.5 | 6.8 | 4.0 | 4 | 8.0 | 3.3 | 3.5 | 4.0 | 4.0 |
| 5 | Phoenix, AZ | 12.4 | 5.1 | 2.8 | 1.5 | 5 | 8.0 | 2.2 | 3.0 | 2.7 | 2.6 |
| 6 | Atlanta, GA | 13.3 | 4.0 | 2.2 | 0.3 | 4 | 8.0 | 2.8 | 3.0 | 4.0 | 2.9 |
| 7 | Dallas-Fort Worth, TX | 15.0 | 5.0 | 3.9 | 0.8 | 5 | 0.0 | 1.9 | 5.0 | 4.4 | 2.9 |
| 8 | San Antonio, TX | 9.8 | 8.7 | 3.6 | 2.2 | 1 | 8.0 | 1.1 | 4.1 | 2.8 | 1.3 |
| 9 | Columbus, OH | 7.7 | 4.9 | 2.2 | 0.6 | 0 | 16.0 | 0.4 | 4.4 | 3.2 | 1.8 |
| 10 | Orlando, FL | 9.7 | 6.7 | 3.3 | 0.0 | 0 | 8.0 | 3.1 | 4.5 | 4.2 | 1.6 |
| 11 | Nashville, TN | 7.7 | 5.6 | 4.3 | 2.6 | 4 | 4.0 | 2.3 | 3.6 | 2.7 | 2.5 |
| 12 | Jacksonville, FL | 6.8 | 6.5 | 3.9 | 3.2 | 2 | 4.0 | 4.9 | 2.8 | 3.5 | 1.7 |
| 13 | Houston, TX | 14.4 | 4.2 | 4.4 | 0.5 | 5 | 0.0 | 0.0 | 4.8 | 4.3 | 1.7 |
| 14 | Charlotte, NC-SC | 8.4 | 2.3 | 5.2 | 2.7 | 5 | 4.0 | 2.0 | 3.2 | 3.4 | 2.2 |
| 15 | Greenville, SC | 3.2 | 4.6 | 3.8 | 3.6 | 0 | 16.0 | 0.7 | 1.9 | 2.8 | 1.0 |
| 16 | Cape Coral-Fort Myers, FL | 2.5 | 4.8 | 4.3 | 3.2 | 0 | 12.0 | 2.7 | 0.0 | 4.7 | 1.9 |
| 17 | Oklahoma City, OK | 6.0 | 6.6 | 2.0 | 1.5 | 0 | 12.0 | 0.9 | 4.1 | 2.3 | 0.7 |
| 18 | Charleston, SC | 2.5 | 4.9 | 4.7 | 3.6 | 4 | 4.0 | 4.3 | 2.1 | 2.6 | 2.7 |
| 19 | Richmond, VA | 4.7 | 3.7 | 2.5 | 1.9 | 0 | 12.0 | 3.0 | 3.1 | 2.5 | 1.9 |
| 20 | Lakeland, FL | 1.5 | 1.6 | 8.0 | 6.8 | 3 | 8.0 | 0.4 | 1.3 | 3.2 | 0.0 |
| 21 | Tampa, FL | 9.9 | 4.1 | 0.4 | 0.0 | 0 | 8.0 | 2.7 | 2.6 | 5.0 | 1.3 |
| 22 | Sarasota-North Port, FL | 2.8 | 4.1 | 3.7 | 4.9 | 0 | 8.0 | 4.5 | 0.0 | 3.9 | 1.7 |
| 23 | Las Vegas, NV | 8.2 | 5.1 | 2.0 | 1.3 | 0 | 4.0 | 1.2 | 5.7 | 2.4 | 1.5 |
| 24 | Minneapolis-St. Paul, MN | 9.5 | 1.2 | 1.6 | 0.8 | 3 | 4.0 | 1.0 | 2.0 | 3.4 | 3.5 |
| 25 | Birmingham, AL | 3.1 | 0.9 | 0.0 | 0.3 | 0 | 16.0 | 1.5 | 1.7 | 1.9 | 0.9 |
| 26 | Knoxville, TN | 1.6 | 0.0 | 2.0 | 3.0 | 0 | 12.0 | 0.2 | 1.7 | 2.3 | 0.8 |

## 5. Bin-competitor check by market

I ran web searches for each metro ("moving bin rental [city]", "reusable moving bin rental [city]", and variants) and cross-checked them against Stack's locations page and the January 2026 Yahoo Local guide. Counts cover **delivery-based reusable bin, tote or crate rental businesses**. U-Haul's pickup-only plastic totes and PODS-type containers are not counted. Counts are a floor: small operators without websites may be missing.

| Rank | Market | Bin competitors found (delivery-based reusable bin/tote rental) | Count |
|---|---|---|---|
| 1 | Austin, TX | [Stack](https://www.stackmoves.com/rent-moving-boxes-austin/); [Bronko Box](https://bronkobox.com/); [ATX Moving Bins](https://www.atxmovingbins.com/); [HiveBoxx](https://hiveboxx.com/rent-moving-boxes/austin); [Frogbox (lists ATX)](https://frogboxusa.com) | 5 |
| 2 | Huntsville, AL | None found in web searches (only U-Haul pickup totes / PODS-type containers) | 0 |
| 3 | Boise, ID | [Treasure Valley Tote Rentals](https://tvtoterentals.com/) | 1 |
| 4 | Raleigh-Cary, NC | [Stack](https://www.stackmoves.com/rent-moving-boxes-raleigh/); [Tote Day Co](https://totedayco.com/); [UTotes](https://utotes.com/collections/all) | 3 |
| 5 | Phoenix, AZ | [Stack](https://www.stackmoves.com/rent-moving-boxes-phoenix/); [HiveBoxx](https://www.hiveboxx.com/moving-boxes-phoenix-az); [Tote Relay](https://toterelay.com/) | 3 |
| 6 | Atlanta, GA | [Stack](https://www.stackmoves.com/rent-moving-boxes-atlanta/); [Bins On The Move](https://binsonthemove.com/); [BoxValet](https://theboxvalet.com/) | 3 |
| 7 | Dallas-Fort Worth, TX | [Stack (Dallas, Fort Worth)](https://www.stackmoves.com/locations/); [Bin There Storage Guys](https://www.btstorageguys.com/); [Bin on the Move](https://www.binonthemove.com); [Rentacrate](https://local.yahoo.com/moving/article/where-to-rent-reusable-moving-boxes-130011951.html); [Rent Green Bin](https://dallas.rentgreenbin.com/commercial/); [Frogbox (lists DFW)](https://frogboxusa.com) | 6 |
| 8 | San Antonio, TX | [Stack](https://www.stackmoves.com/rent-moving-boxes-san-antonio/); [Ship and Crate](https://shipandcrate.com/rental-boxes/); [Frogbox (lists SATX)](https://frogboxusa.com) | 3 |
| 9 | Columbus, OH | [Columbus Bin Rentals](https://columbusbinrentals.com/) | 1 |
| 10 | Orlando, FL | [Stack](https://www.stackmoves.com/rent-moving-boxes-orlando/); [MoveSmart Totes](https://movesmarttotes.com/); [KnightTotes](https://knighttotes.com/) | 3 |
| 11 | Nashville, TN | [Stack](https://www.stackmoves.com/rent-moving-boxes-nashville/); [Franklin Moving Bins / STOW](https://franklinmovingbins.com/nashville-tn-moving-bins); [BlackCrate Co](https://nashville.blackcrateco.com/); [Bin It](https://binitmoving.com/nashville/) | 4 |
| 12 | Jacksonville, FL | [Stack](https://www.stackmoves.com/rent-moving-boxes-jacksonville/); [DropTote](https://droptote.com/); [Jax-Rent-A-Box](https://www.jaxrentabox.com); [Day or Night Moves crate rentals](https://www.dayornightmoves.com/jacksonville-crate-rentals) | 4 |
| 13 | Houston, TX | [Stack](https://www.stackmoves.com/locations/); [Frogbox Houston](https://frogboxusa.com); [Bin & Back](https://www.binandbackhouston.com/); [Armadillo Crates](https://armadillocrates.com/); [HiveBoxx](https://www.hiveboxx.com/moving-boxes-houston-tx); [Rentacrate](https://local.yahoo.com/moving/article/where-to-rent-reusable-moving-boxes-130011951.html) | 6 |
| 14 | Charlotte, NC-SC | [Stack](https://www.stackmoves.com/rent-moving-boxes-charlotte/); [Bento Move](https://www.bentomove.com/servicearea); [HiveBoxx](https://www.hiveboxx.com/moving-boxes-charlotte-nc); [BinBox Moving Rentals](https://www.binboxnc.com) | 4 |
| 15 | Greenville, SC | [Mobile Totes](https://mobiletotes.com/greenville-sc-moving-box-tote-rentals) | 1 |
| 16 | Cape Coral-Fort Myers, FL | [Bin Bros Storage Tote Rental (binbrosfl.com)](https://binbrosfl.com/); [Stack (Fort Myers)](https://www.stackmoves.com/locations/) | 2 |
| 17 | Oklahoma City, OK | [Okie Move Bins](https://www.okiemovebins.com/); [Blue Box Bins](https://blueboxbins.com/) | 2 |
| 18 | Charleston, SC | [Charleston Box Co.](https://charlestonboxco.com/); [Boxtrot Rentals](https://boxtrotrentals.com/about); [Ravenel Rentals (Massey Trailer)](https://masseytrailerrentals.com/moving-tote-rental); [Totesie (per social listings)](https://www.facebook.com/people/Totesie-Moving-Tote-Rentals/61550203543855/) | 4 |
| 19 | Richmond, VA | [Stack](https://www.stackmoves.com/rent-moving-boxes-richmond/); [RVA Totes (news, Oct 2026)](https://wisevoter.com/world/us/va/richmond/2026/10/07/richmond-entrepreneurs-launched-moving-box-rental) | 2 |
| 20 | Lakeland, FL | [Stack (Polk County)](https://www.stackmoves.com/rent-moving-boxes-polk/); [MoveMint Totes](https://moveminttotes.com/); [Tampa Bin Rental (Tampa Bay)](https://tampabinrental.com/) | 3 |
| 21 | Tampa, FL | [Stack](https://www.stackmoves.com/rent-moving-boxes-tampa/); [Tampa Bin Rental](https://tampabinrental.com/); [Tote Rentals Co.](https://toterentalsco.com/) | 3 |
| 22 | Sarasota-North Port, FL | [Stack (Manatee County)](https://www.stackmoves.com/rent-moving-boxes-manatee/); [Green-Packer](https://greenpackermovingboxes.com/reusable-moving-boxes-sarasota-fl/); [ReadyBin](https://readybinrentals.com/) | 3 |
| 23 | Las Vegas, NV | [Stack](https://www.stackmoves.com/rent-moving-boxes-las-vegas/); [Box Go](https://boxgobins.com/); [Las Vegas Bin Rental](https://lasvegasbinrental.com/); [Bin City](https://bincitylv.com/) | 4 |
| 24 | Minneapolis-St. Paul, MN | [Stack](https://www.stackmoves.com/rent-moving-boxes-minneapolis/); [Twin Cities Tote Co.](https://twincitiestoteco.com/); [Borrow Boxes](https://borrowboxes.com/); [Twin Cities Tote Rental](https://twincitiestoterental.com/) | 4 |
| 25 | Birmingham, AL | [Magic City Moving Totes (Yelp, Trussville)](https://www.yelp.fr/biz/magic-city-moving-totes-trussville) | 1 |
| 26 | Knoxville, TN | [Totesie Moving Tote Rentals (Yelp)](https://www.yelp.com/biz/totesie-moving-tote-rentals-knoxville); [Rent Plastic Moving Boxes (Yelp, Knoxville)](https://www.yelp.com/biz/rent-plastic-moving-boxes-knoxville-3) | 2 |

**Stack's footprint** ([Stack locations](https://www.stackmoves.com/locations/)) now includes Phoenix, Tucson, Los Angeles, the Bay Area, Sacramento, San Diego, Denver, Colorado Springs, Chicago, Jacksonville, Miami, Orlando, Tampa, Fort Myers, Naples, Atlanta, Indianapolis, Bloomington, Baltimore, DC, Boston, Minneapolis, Las Vegas, New York, Newark, Charlotte, Raleigh, Cleveland, Portland, Philadelphia, Memphis, Nashville, Austin, Dallas, Fort Worth, Houston, San Antonio, Salt Lake City, Seattle and Cheyenne. Stack is the closest thing to a national bin-rental chain. A January 2026 guide listed it in 14 metros ([Yahoo Local](https://local.yahoo.com/moving/article/where-to-rent-reusable-moving-boxes-130011951.html)), so it has expanded since.

## 6. Market notes (top 15)

1. **Austin, TX.** Demand is the best in the set: 17.1% mover rate, 43.1% renter share, +2.10% growth in 2024–25, +14.8% since 2020, U-Haul metro #3, and #2 in the US for multifamily deliveries in 2025 with 30,943 units ([Multi-Housing News/Yardi Matrix](https://www.multihousingnews.com/top-markets-for-multifamily-construction-in-2025/)). It is also the most contested bin market among large metros, with 5 competitors. Best treated as a later expansion.
2. **Huntsville, AL.** Population 556,444, +2.64% in 2024–25 (6th-fastest among US metros), +13.2% since 2020, and net domestic migration of +12,351 in 2025 (22.2 per 1k). I found no delivery bin-rental company; searches returned only U-Haul plastic totes, PODS and dumpsters ([U-Haul Huntsville plastic boxes](https://www.uhaul.com/Locations/Rent-Plastic-Moving-Boxes-near-Harvest-AL/Results/)). It has 14 moving establishments. This fits condition (a)/(b): growing demand with no bin service.
3. **Boise, ID.** +2.23% growth, net domestic migration of +14,366 (16.6 per 1k), U-Haul metro #12. North American Van Lines named Idaho among the states with the highest increase in inbound migration in 2025 ([NAVL](https://www.prnewswire.com/news-releases/north-american-van-lines-unveils-2025-migration-map-as-americans-shift-toward-affordable-midsized-cities-302645562.html)). One bin competitor found. Low density and renter share are the drawbacks.
4. **Raleigh-Cary, NC.** +2.36% growth (#10 US metro by percent growth), +12.9% since 2020, net domestic migration +19,974, U-Haul #8, median income $102,144. Three bin competitors, including Stack.
5. **Phoenix, AZ.** Net domestic migration +22,256 in 2025, second only to Charlotte among large metros. 712k movers, U-Haul #5, #3 for multifamily deliveries (26,552 units). Three bin competitors.
6. **Atlanta, GA.** 834k movers and #3 metro by numeric growth (+61,953), but net domestic migration was only +3,019 in 2025. Three bin competitors.
7. **Dallas-Fort Worth, TX.** U-Haul's #1 growth metro for 2024 and 2025, #1 for multifamily deliveries (40,666 units), 1.14M movers. At least 6 bin competitors, so it is saturated with bin services.
8. **San Antonio, TX.** 16.3% mover rate, net domestic migration +18,763, U-Haul #21. Three bin competitors, including Stack and Frogbox's listed expansion.
9. **Columbus, OH.** 302k movers, 37.8% renters, modest growth (+0.96%) and low in-migration. Only one bin competitor found, so it is a "gap" play rather than a growth play.
10. **Orlando, FL.** 435k movers, 38.3% renters, #10 metro by numeric growth, 16,183 apartments delivered. Net domestic migration turned negative in 2025 (−1,785). Three bin competitors.
11. **Nashville, TN.** U-Haul #6, net domestic migration +16,967. Four bin competitors.
12. **Jacksonville, FL.** Net domestic migration +17,360, U-Haul #18. Four bin competitors.
13. **Houston, TX.** #1 metro by numeric growth (+126,720) and U-Haul #2, but at least 6 bin competitors, including Frogbox's US base.
14. **Charlotte, NC-SC.** The largest net domestic migration of any large metro in 2025 (+24,404), U-Haul #4, #5 for multifamily deliveries (19,875 units). Four bin competitors.
15. **Greenville, SC.** Net domestic migration of 11.2 per 1k, +9.3% since 2020. One bin competitor found. Smaller market with lower income.

## 7. Key data points behind the ranking

- **Census Vintage 2025 metro estimates.** Top 10 metros by numeric growth, 2024–25: Houston (+126,720), Dallas–Fort Worth (+123,557), Atlanta (+61,953), Phoenix (+59,065), Charlotte (+54,122), Austin (+53,796), Washington (+50,206), Seattle (+43,068), San Antonio (+38,402), Orlando (+37,690). Top 10 by percent growth include Lakeland (2.7%), Huntsville (2.6%) and Raleigh (2.4%). Metro growth slowed from 1.1% to 0.6%. [Census release, Mar 26, 2026](https://www.census.gov/newsroom/press-releases/2026/2025-popest-metro-micro-counties.html); [CBSA data file](https://www2.census.gov/programs-surveys/popest/datasets/2020-2025/metro/totals/cbsa-est2025-alldata.csv)
- **U-Haul 2025 growth metros:** 1 Dallas, 2 Houston, 3 Austin, 4 Charlotte, 5 Phoenix, 6 Nashville, 7 Charleston, 8 Raleigh, 9 Atlanta, 10 Brownsville & McAllen, 11 Lakeland, 12 Boise, … 18 Jacksonville, 21 San Antonio. [U-Haul](https://www.uhaul.com/Articles/About/U-Haul-Growth-Index-Top-US-Growth-Metros-And-Cities-Of-2025-Announced-36558/). U-Haul growth states 2025: Texas, Florida, North Carolina, Tennessee, South Carolina. [U-Haul states](https://www.uhaul.com/Articles/About/U-Haul-Growth-Index-Texas-Back-ON-Top-As-No-1-Growth-State-Of-2025-36556/)
- **United Van Lines 2025:** top inbound states include Oregon (64.5% inbound), South Carolina (60.8%), North Carolina (57.8%), Idaho (57.8%), Alabama (57.1%) and Tennessee (56.0%). [UVL 2025 rankings PDF](https://cdn.factcheck.org/UploadedFiles/2025-Inbound-Outbound-State-Rankings.pdf)
- **Atlas 2025 top inbound states:** Arkansas, Idaho, North Carolina, Hawaii, DC, Tennessee, Washington, Alabama. [Atlas](https://www.atlasvanlines.com/company-news/atlas-van-lines-annual-migration-patterns-study-shows-affordability-as-the-top-factor-influencing-moves-in-2025)
- **North American Van Lines 2025:** Idaho, South Carolina, North Carolina, Tennessee and Florida saw the highest increase in inbound migration. [NAVL](https://www.prnewswire.com/news-releases/north-american-van-lines-unveils-2025-migration-map-as-americans-shift-toward-affordable-midsized-cities-302645562.html)
- **Multifamily deliveries 2025 (Yardi Matrix via Multi-Housing News):** Dallas 40,666; Austin 30,943; Phoenix 26,552; Atlanta 22,026; Charlotte 19,875; Denver 19,110; Houston 16,339; Orlando 16,183; Miami 15,216; LA 11,909. [MHN](https://www.multihousingnews.com/top-markets-for-multifamily-construction-in-2025/)
- **ACS 2024 1-year:** renter share (B25003), mobility (B07001) and median household income (B19013), from the [Census ACS table-based summary file](https://www2.census.gov/programs-surveys/acs/summary_file/2024/table-based-SF/data/1YRData/).
- **Moving establishments:** [Census County Business Patterns 2023, metro file](https://www2.census.gov/programs-surveys/cbp/datasets/2023/cbp23msa.zip), NAICS 484210.

## 8. Caveats

1. **Competitor counts are a point-in-time web check, not a census.** Operators without websites, or ones listed only on Google Maps, Yelp or Nextdoor, may be missed. Huntsville's zero means "none found," not "proven none." Verify with a Google Maps search and calls before committing.
2. **Movers ≠ households, and ACS movers include people moving into the metro.** ACS counts people who changed residence, which is a proxy for move volume.
3. **Weights are judgment calls.** Demand gets 45 of 85 points, the gap 25 and fit 15. Changing the weights changes the order at the top, as the sensitivity check shows.
4. **Migration is cooling.** Census reports metro growth slowed sharply in 2024–25 because of lower international migration. Orlando and Tampa had negative net domestic migration in 2025. Florida's migration advantage has weakened.
5. **Name conflict:** "Bin Bros Storage Tote Rental" ([binbrosfl.com](https://binbrosfl.com/)) advertises the same service in Cape Coral–Fort Myers. The domain was registered June 10, 2026, and the site shows placeholder contact details. Check trademark and brand availability.
6. **Density** uses total metro land area, which understates density in sprawling western metros such as Boise. Urban-core density would be a better route-efficiency measure.
7. Home sales volume by metro was not available in a consistent public table during this research. Demand relies on mover counts, migration, growth and multifamily supply instead.
