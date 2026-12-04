# CustomRig | Business Intelligence & Scenario Analysis

A six-page Power BI portfolio project inspired by the operations of a custom PC building and repair business. It demonstrates data modeling, Power Query, DAX, KPI reporting and interactive financial sensitivity analysis.

**Data disclosure:** All records and financial outcomes are synthetic and illustrative, not actual business results. Coverage: May 2020–November 2026.

## Report pages

| Page | Business question |
|---|---|
| Executive Overview | How are revenue, profit and demand changing? |
| Sales and Customers | Which channels and services drive sales and repeat purchases? |
| Financial Performance | Which services contribute profit and how are margins changing? |
| Inventory and Procurement | Where can component reuse reduce procurement costs? |
| Operations | How long do orders take and how much work overlaps? |
| Business Scenario Analysis | How do pricing, costs, volume and reuse affect gross profit? |

## Open the project

1. Download or clone this repository and extract it locally.
2. Open `CustomRig.pbip` in a current version of Power BI Desktop supporting PBIP/PBIR/TMDL.
3. Refresh the model if prompted. Source CSVs are embedded in Power Query, so no absolute local data paths are required. The CSV copies in `data/` are provided for inspection; editing them alone does not refresh the embedded data.
4. Explore year and service filters. On the scenario page, select one value per assumption; clear selections to restore defaults.

## Documentation

- [Data dictionary](documentation/Data_Dictionary.md)
- [DAX measures](documentation/DAX_Measures.md)
- [Business insights](documentation/Business_Insights.md)
- [Scenario analysis and validation](documentation/Scenario_Analysis.md)

## Limitations

The scenario model is PC-only, holds demand constant when price changes, and excludes overhead, taxes and labor not included in direct costs. It is a sensitivity model, not a forecast. 2026 is incomplete; the fixed growth KPI compares 2025 with 2024. Ending stock is a full-ledger balance. V7 was visually confirmed in Desktop; final formatting changes have been statically checked but require a Desktop smoke test.
