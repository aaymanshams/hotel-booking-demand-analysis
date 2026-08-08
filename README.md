# Hotel Booking Demand Analysis

A small analytics project I put together to practice turning raw booking-level
data into something a hotel business would actually act on — cancellation
patterns, pricing seasonality, and where revenue is really coming from.

## Why this dataset

Hospitality data is a nice sandbox for analytics practice because a single
row (one booking) touches so many business questions at once: pricing, lead
time, channel mix, customer type. I didn't have access to a live booking
system, so I generated a dataset of 2,000 bookings with the same fields and
realistic distributions as the well-known public "Hotel Booking Demand"
dataset on Kaggle (hotel type, arrival month, lead time, market segment,
customer type, ADR, cancellation status). It's synthetic, not scraped —
built for practice, not presented as real historical data from any property.

## What's in the workbook

`hotel_booking_analysis.xlsx` has three tabs:

- **Raw Data** — the 2,000-row booking table.
- **Summary** — five tables built entirely with formulas (COUNTIFS,
  SUMIFS, AVERAGEIFS) off the raw data: cancellation rate by hotel type,
  cancellation rate by lead-time bucket, average daily rate by month,
  revenue by market segment, and booking volume by customer type.
- **Dashboard** — charts for each of the above, plus a short written
  takeaway and a pricing recommendation.

Everything is formula-driven on purpose — no pasted-in numbers — so if you
swap in a different dataset with the same column structure, the whole thing
recalculates.

## What the data shows

- Cancellation rate climbs steadily with lead time: ~15% for bookings made
  within 30 days of arrival, up to ~35% for bookings made 180+ days out.
- Resort bookings cancel slightly more often than city hotel bookings
  (~21% vs ~19%).
- ADR is clearly seasonal, peaking in June–August (~$122) versus the
  shoulder months (~$105–108).
- Group bookings have the highest cancellation rate of any segment (~28%),
  while Online Travel Agency bookings bring in the largest single share of
  realized revenue.

Given that, the obvious lever is lead time and channel: a deposit or
non-refundable rate policy for long-lead-time and group bookings would cut
a meaningful chunk of cancellation risk without touching the
shorter-lead-time bookings that barely cancel at all.

## Tools

Excel (formulas + native charts). No BI tool or external library — kept
deliberately simple so the logic is visible in the cells rather than hidden
behind a dashboard tool.
