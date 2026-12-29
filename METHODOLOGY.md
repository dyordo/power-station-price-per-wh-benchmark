# Methodology

This note describes how the benchmark in `data/power-station-wh-benchmark.csv` is defined, based only on what the source page states: [Portable Power Station $/Wh Price Benchmark: How to Spot Real Deals in 2026](https://equipsave.com/guides/power-station-price-per-wh-benchmark/), updated Dec 28, 2026.

## Definition

The page defines the check as: divide the final checkout price by the rated battery capacity (Wh).

    $/Wh = final checkout price / rated battery capacity (Wh)

"Final checkout price" means the price after the promo code or sale is applied, not the displayed list price.

## Why list price is not used

The page notes that major power station brands routinely show permanent "40% OFF" banners against high list prices. Its example: a 1,000Wh station listed at $999 and marked down to $699 is $0.70/Wh, which it describes as well above real street sale pricing. EquipSave's [editorial policy](https://equipsave.com/editorial-policy/) likewise says its comparison tables benchmark typical street sale prices and unit economics such as $/Wh.

## Structure of the data

The source is a tier table with five columns: Tier, Model Example, Capacity, Typical Street Deal, Target $/Wh. It has four rows:

1. 1kWh Value: Anker SOLIX C1000 / BLUETTI AC180
2. 1kWh Fast-Charge: Jackery 1000 v2 / EcoFlow DELTA 3
3. 2kWh Home Backup: EcoFlow DELTA 2 Max / BLUETTI AC200L
4. 3.8kWh+ Whole-Home: Anker SOLIX F3800

The page does not publish per-model prices, dates of individual price checks, retailer names, or sample sizes. None of those are added here. Ranges are copied as published.

The published Target $/Wh ranges are tier-level figures from the page. They are not recomputed in this repository from the street deal and capacity columns, and the two are not guaranteed to line up exactly at the endpoints, because a tier can group models with different capacities.

## Reference thresholds stated on the page

- 1kWh–2kWh LiFePO4 units: $0.40–$0.55/Wh is described as a genuinely good sale price in 2026.
- Above $0.75/Wh: usually inflated MSRP, unless the unit includes a 240V split-phase inverter or solar panels.
- Mainstream 1,000Wh–2,000Wh LiFePO4 stations: under $0.42/Wh is typically a historic-low or refurbished bargain.

## Related buying notes on the page

These are not columns in the table, but they affect how the page says to read a price:

- Official refurbished stores: the page says EcoFlow, BLUETTI, and Jackery run factory-tested refurbished stores that retain multi-year warranties while undercutting holiday sales by 15%–30%. The table itself does not separate refurbished and promotional prices.
- Solar bundles: compare the bundle price difference against a standalone 200W–400W N-Type panel (such as ZOUPW), which the page prices around $0.95–$1.10/W. The FAQ says that unless an OEM bundle prices the panel near $1.00/W or less, buying the station on sale and adding a third-party N-Type MC4 panel usually saves $100–$300.
- Prior-generation models: the page says prior-generation LiFePO4 models such as the DELTA 2 Max deliver nearly identical backup capacity at significantly lower $/Wh than new flagship releases, and suggests stacking member or welcome codes on clearance generations.

## Scope and limits

- Currency is USD as shown on the page.
- The page date is Dec 28, 2026. Street prices move, so the bands are a snapshot.
- EquipSave is reader-supported and may earn affiliate commissions on purchases made through its links, as stated on the site.

## Source

- https://equipsave.com/guides/power-station-price-per-wh-benchmark/
- https://equipsave.com/
