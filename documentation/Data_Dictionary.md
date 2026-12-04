# Data dictionary

All data is synthetic.

## components.csv — 797 rows

| Field | Definition |
|---|---|
| `component_id` | Unique component identifier |
| `order_id` | Associated order identifier |
| `part` | Hardware component type |
| `source` | New or recovered source |
| `actual_cost` | Actual cost (USD) |
| `new_equivalent_cost` | New equivalent cost (USD) |
| `estimated_savings` | Estimated procurement savings (USD) |

## orders.csv — 189 rows

| Field | Definition |
|---|---|
| `order_id` | Unique order identifier |
| `customer_id` | Customer identifier (synthetic) |
| `order_date` | Order placement date |
| `completion_date` | Completion date |
| `category` | Service category |
| `revenue` | Order revenue (USD) |
| `direct_cost` | Direct cost (USD) |
| `fulfillment_days` | Fulfillment duration in days |
| `channel` | Acquisition channel |
| `uses_recovered` | 1 if recovered components used, otherwise 0 |

## inventory_movements.csv — 1,597 rows

| Field | Definition |
|---|---|
| `movement_id` | Unique movement identifier |
| `component_id` | Associated component identifier |
| `movement_date` | Movement date |
| `part` | Hardware component type |
| `source` | Component source |
| `movement_type` | Movement type |
| `quantity` | Signed stock movement quantity |
| `unit_cost` | Unit cost (USD) |
| `order_id` | Associated order identifier when applicable |

## Relationships

- orders.order_id (1) → components.order_id (many).
- components.component_id (1) → inventory_movements.component_id (many).
- Local date tables support order, completion and movement dates.
- Five disconnected scenario tables provide independent assumption selections.
- Service Category is the display/model name for the source category column.
