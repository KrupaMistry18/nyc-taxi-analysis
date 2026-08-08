# NYC Taxi Pricing & Demand Analytics

A real-data pricing and demand analysis built to demonstrate the kind of analytical
work relevant to an Advanced Analytics role at Avis Budget Group — pricing by
market, peak vs. off-peak demand, and utilization patterns across time and
geography.

## Data Source

Real, public trip-level data from the **NYC Taxi & Limousine Commission (TLC)**:
[nyc.gov/tlc/about/tlc-trip-record-data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page).
No synthetic data, no scraping — official government data, downloaded directly.

Month analyzed: **March 2026** · Yellow Taxi + Green Taxi (~3.8M cleaned trips)

## What's Here

- `nyc_taxi_pricing_analytics.ipynb` — full analysis notebook (run in Google Colab)
- `visuals/` — exported chart images

## How to Run

Open the notebook in [Google Colab](https://colab.research.google.com), then
**Runtime → Run all**. It downloads the TLC data directly (no manual steps),
cleans it, and produces all four visualizations below.

## Visualizations & Findings

### 1. Average Fare by Borough

EWR (Newark Airport) leads at $94.93/trip, over 5x **Manhattan's $17.73** — the
lowest of any borough despite handling the overwhelming majority of demand (see
below). This isn't Manhattan being "cheap" — it reflects trip-length mix:
Manhattan's average trip is short (dense grid, lots of sub-mile rides), while
EWR and Queens ($48.85) are dominated by long-haul airport trips. **Raw average
fare by market conflates price with trip-type mix** — a real lesson for any
city-level pricing comparison: normalize by distance or duration before
concluding a market is under- or over-priced.

### 2. Trip Volume by Hour of Day

Weekday demand troughs overnight (~500 trips/day at 3–4am), spikes sharply at
the morning commute (5–8am), dips slightly mid-morning, then climbs through the
day to an evening peak. Weekend demand follows a different shape entirely —
very high right at midnight (~7,000, reflecting Friday/Saturday night activity
bleeding into early hours), a deep early-morning trough, then a steady climb
through the day. **The single busiest hour system-wide, weekday and weekend
alike, is 6pm (248,750 trips)** — a stable anchor point for any peak-pricing
strategy.

### 3. Peak vs Off-Peak Fare per Mile

This is the most striking finding in the dataset. **Yellow taxi fare-per-mile
nearly triples at peak** ($16.30 → $44.58, +174%), while **Green taxi fare-per-mile
actually drops at peak** ($15.77 → $11.26, −29%). This is very unlikely to be
deliberate surge pricing — NYC taxi meters charge partly by wait time, so
Yellow's peak-hour trips (concentrated in dense, congestion-heavy Manhattan)
rack up fare while barely moving, inflating $/mile without any pricing
algorithm involved. Green operates mostly in outer boroughs with lighter peak
congestion, so its peak trips may simply be faster and longer per fare dollar.
**The mechanism matters**: this isn't a demand-elasticity signal to copy
directly — it's a reminder that "peak premium" needs to be decomposed by cause
(congestion cost vs. true demand pricing) before acting on it.

### 4. Demand Heatmap by Borough and Day of Week

Manhattan dominates at 400K–518K trips/day, roughly **85.7% of all trips** in
the dataset despite being one of six boroughs. Staten Island and EWR are
negligible (dozens of trips/day). Two borough-specific weekly patterns stand
out: **Brooklyn demand climbs ~43% on weekends** (Sat/Sun avg ~28,900 vs.
weekday avg ~20,200) — a leisure/nightlife pattern — while **Queens spikes
specifically on Sunday** (65,487, vs. a weekday average of ~47,800) without a
matching Saturday lift, plausibly reflecting Sunday return-travel through
JFK/LaGuardia rather than general weekend leisure.

## Business Recommendations

1. **Concentrate density where the demand actually is.** One market (Manhattan)
   accounts for ~86% of total volume; the two smallest markets (Staten Island,
   EWR) combined account for under 0.02%. Fleet/resource planning that spreads
   evenly across a metro area is very likely misallocating capacity relative to
   where trips actually happen — the data argues for aggressive concentration
   in the highest-density core, with marginal investment elsewhere justified
   only by verified local demand.
2. **Don't compare markets on raw average price — normalize by trip length
   first.** Manhattan looks "cheapest" only because its trips are short; taken
   at face value this metric would send pricing decisions in the wrong
   direction. Any pricing-by-market comparison should use a normalized metric
   (price per mile or per minute) rather than raw average transaction value.
3. **Segment "peak" by actual cause before pricing against it.** The huge
   Yellow-taxi peak premium looks like a demand signal but is more likely a
   congestion/time-metering artifact — and Green taxi's peak *discount* proves
   peak timing alone doesn't guarantee higher realized price. A pricing model
   that assumes peak = higher demand = raise price, without checking the
   underlying driver, risks getting the two services backwards.
4. **Weekend demand lift is market-specific and sometimes day-specific.** A
   flat "weekend surcharge" would overshoot Queens on Saturday (no real lift)
   and undershoot it on Sunday (biggest spike in the dataset) — while Brooklyn
   genuinely lifts across both weekend days. Segment weekend pricing/fleet
   rules by borough and even by specific day rather than treating "weekend" as
   one bucket.
5. **6pm is the most reliable peak to design around.** It's the single busiest
   hour system-wide across both weekday and weekend data — a stronger anchor
   for core pricing/availability strategy than more speculative multi-window
   schemes.

## Methodology Notes

- Single month of data (March 2026), Yellow + Green taxi only — doesn't capture
  app-based rideshare (Uber/Lyft) volume, which is a large share of NYC's
  for-hire market. Findings describe this dataset, not the full NYC mobility
  picture.
- "Demand" is trip count, not vehicle availability — TLC data captures
  completed trips, not idle inventory, so this is a demand-side proxy only.
- Peak-hour windows (weekday 7–9am/5–7pm, weekend 11am–4pm) were set as a
  reasonable assumption, not fit empirically from this data.
- Taxi (point-to-point, on-demand, metered) and Zipcar/carshare (round-trip,
  reservation-based, flat hourly) are structurally different businesses. This
  project demonstrates the analytical *framework* — pricing normalization,
  demand segmentation, peak-cause decomposition — using real, public data,
  not a direct substitute for Zipcar's actual numbers.
- Data cleaning removed invalid rows (negative fares, zero/extreme-distance
  trips, bad timestamps); the notebook prints exact counts removed for
  transparency.

## Tech Stack

Python · pandas · NumPy · matplotlib · seaborn · Google Colab

## About Me

MS in Computer Science, with hands-on experience in Python, pandas, SQL, and
Power BI. Built this project to demonstrate an end-to-end analytics workflow —
from real data acquisition through cleaning, visualization, and business
recommendation — relevant to the pricing and fleet-utilization.
