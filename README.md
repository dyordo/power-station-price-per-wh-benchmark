# Portable Power Station Price-per-Wh Benchmark (2026)

This repository republishes the 2026 street-price benchmark table from EquipSave's guide [Portable Power Station $/Wh Price Benchmark: How to Spot Real Deals in 2026](https://equipsave.com/guides/power-station-price-per-wh-benchmark/), in CSV form.

Price per watt-hour ($/Wh) is the final checkout price of a portable power station divided by its rated battery capacity in Wh. It lets you compare deals across models and brands without relying on the "list price" discount a store shows.

## What the table contains

The source page publishes a tier-level benchmark, not a per-model price history. Each row is one capacity tier, with example models, the capacity range of those models, a typical street deal price range, and the target $/Wh range.

| Tier | Model example | Capacity | Typical street deal | Target $/Wh |
|---|---|---|---|---|
| 1kWh Value | Anker SOLIX C1000 / BLUETTI AC180 | 1,056–1,152Wh | $429–$549 | $0.40–$0.48/Wh |
| 1kWh Fast-Charge | Jackery 1000 v2 / EcoFlow DELTA 3 | 1,024–1,070Wh | $449–$599 | $0.42–$0.56/Wh |
| 2kWh Home Backup | EcoFlow DELTA 2 Max / BLUETTI AC200L | 2,048Wh | $999–$1,299 | $0.49–$0.63/Wh |
| 3.8kWh+ Whole-Home | Anker SOLIX F3800 | 3,840Wh | $2,499–$2,899 | $0.65–$0.75/Wh |

Brands named in the table: Anker SOLIX, BLUETTI, Jackery, EcoFlow.

### Summary figures from the same page

- For 1kWh–2kWh LiFePO4 units, the page describes $0.40–$0.55/Wh as a genuinely good sale price in 2026.
- Above $0.75/Wh is usually inflated MSRP, unless the unit includes a 240V split-phase inverter or solar panels.
- For mainstream 1,000Wh–2,000Wh LiFePO4 stations, the FAQ calls $0.40–$0.55/Wh a strong deal, and says under $0.42/Wh is typically a historic-low or refurbished bargain.
- Worked example on the page: a 1,000Wh station listed at $999 and "marked down" to $699 works out to $0.70/Wh.

## Files

- `data/power-station-wh-benchmark.csv`: the four benchmark rows. Ranges are kept as published (for example `1056-1152`, `$429-$549`). The en dash on the page is written as a hyphen.
- `METHODOLOGY.md`: how the benchmark is defined and what it does and does not cover.

### CSV columns

| Column | Meaning |
|---|---|
| `tier` | Tier name as shown on the page |
| `model_examples` | Example models listed for the tier |
| `capacity_wh` | Rated capacity or capacity range, in Wh |
| `typical_street_deal_usd` | Typical street deal price range, in USD |
| `target_usd_per_wh` | Target $/Wh range for the tier |
| `source_url` | Page the row was taken from |
| `source_updated` | "Updated" date shown on the page |

## Reuse

Load the CSV with any spreadsheet tool, pandas, or R. Because the values are ranges, treat them as bands for judging a deal rather than as single price points.

```python
import pandas as pd
df = pd.read_csv("data/power-station-wh-benchmark.csv")
print(df[["tier", "capacity_wh", "typical_street_deal_usd", "target_usd_per_wh"]])
```

To check a specific offer, divide its final checkout price by the rated capacity in Wh and compare the result with the tier that matches the unit.

## Source and updates

- Benchmark page: https://equipsave.com/guides/power-station-price-per-wh-benchmark/ (updated Dec 28, 2026, by Daniel Brooks, Lead Equipment & Power Analyst)
- EquipSave: https://equipsave.com/

Prices change often. Check the benchmark page for the current version before citing figures.

## License

No license file is included yet. Add one before publishing if you want to set reuse terms explicitly.
