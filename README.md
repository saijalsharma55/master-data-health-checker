# Material Master Data Health Checker

A small browser tool that checks SAP-style material master data, fixes what is safe to fix, and shows what bad data costs the supply chain in euros.

**Live demo:** https://saijalsharma55.github.io/master-data-health-checker/

![Screenshot of the health checker](screenshot.png)

## The problem

In procurement, inventory and logistics, many day-to-day failures trace back to bad master data:

- **Duplicate material codes** split one product's stock across two records. Each record looks low, so the system triggers orders nobody needs and excess stock builds up.
- **Missing reorder points or lead times** mean the system never raises an order, or planning (MRP) can't schedule one, so stockouts arrive without warning.
- **Missing or wrong weights, barcodes and shelf life** break transport planning, goods receipt scanning and first-expiry-first-out (FEFO) picking.

Standard SAP ERP has no built-in duplicate check for material master data, and large companies buy dedicated tools such as SAP Master Data Governance (MDG). This project is a small, transparent version that shows the logic step by step.

## What the tool does

**Level 1: fixed automatically (formatting only, no approval needed)**
- Removes extra spaces and sets descriptions to one case
- Standardises units of measure (pcs, Pz, EA → PC)

**Level 2: suggested, then approved by a person (human-in-the-loop)**
- **Duplicates**, with an evidence score out of 5: same product group, same supplier, same net weight, same EAN, price within 20%
  - 4–5/5: strong match, merge · 3/5: check in SAP · 2/5 or less: ask the material owner
  - Merging keeps the oldest code, adds the stock together and fills empty fields from the duplicate
- **Missing reorder points**: suggests a value from similar items (reorder point ÷ lead time of the group × this item's lead time)
- **Price outliers**: flags prices more than 10× the median of similar products (typical decimal errors)
- **Invalid EAN-13 barcodes**: verifies the check digit
- **Gross weight below net weight**, **negative stock**, and **missing data** to request from suppliers
- **Shelf life** is only required where the product group normally has one (food, rubber parts, fluids, batteries), not for items like bolts or brake discs

**Business impact, in supply chain terms**
- Estimated value of unnecessary orders caused by duplicates (one reorder-point quantity × unit price)
- Items at silent stockout risk, items MRP cannot schedule, blocked purchase orders, overstated stock value

**Export**
- Clean CSV in the same column order
- Change log listing every change and who made it (`auto` or `approved`)

## Sample results (synthetic data)

| Sample | Materials | Planted errors | Detected | Health before → after auto-fixes | Estimated unnecessary orders |
|---|---|---|---|---|---|
| FMCG (food and drink) | 500 | 233 | 233 | 47% → 61% | ≈ €69,000 |
| Automotive spare parts | 500 | 236 | 236 | 47% → 61% | ≈ €346,000 |

After merging all 30 duplicates, the estimated unnecessary orders drop to €0 in both samples. Answer keys listing every planted error are included.

## How to use it

1. Open the live demo and click **FMCG sample** or **Automotive sample**, or upload your own CSV.
2. Read the health score, the euro estimate and the impact section.
3. Work through Level 2: merge duplicates, approve suggested values, type in missing data.
4. Download the clean CSV and the change log.

Your CSV needs these columns:

```
Material_No, Description, Material_Group, Base_Unit, Net_Weight_KG, Gross_Weight_KG,
EAN, Shelf_Life_Days, Supplier, Price_EUR, Lead_Time_Days, Stock, Reorder_Point, Plant
```

## Files

| File | What it is |
|---|---|
| `index.html` | The tool (one file, runs in any browser) |
| `sample.csv` | Synthetic FMCG material master, 500 records |
| `sample-automotive.csv` | Synthetic automotive spare parts material master, 500 records |
| `answer-key-fmcg.csv`, `answer-key-automotive.csv` | Every planted error, for testing |

## Limits

- Runs in the browser: data never leaves your computer, and nothing is uploaded to a server. It handles up to roughly 100,000 materials; larger volumes would need Python, a database or SAP MDG.
- Euro figures are **estimates**, not actual losses.
- Duplicate detection matches cleaned descriptions within the same product group; it does not catch duplicates with completely different wording.
- All sample data is synthetic. Supplier names are invented.

## About

Built by **Saijal Sharma**, MSc Business Economic Sciences (University of Palermo), as a portfolio project for supply chain, procurement and master data roles. I defined the problem, the checks and the business-impact logic; the code was written with AI assistance (Claude).

[LinkedIn](https://linkedin.com/in/saijal-sharma)
