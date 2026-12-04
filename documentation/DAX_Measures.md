# DAX measures

Source: final orders.tmdl.

## Selling Price per PC

```dax
Selling Price per PC = SELECTEDVALUE('Scenario Price'[Selling price], 1000)
```

## Unit Cost Before Reuse

```dax
Unit Cost Before Reuse = SELECTEDVALUE('Scenario Cost'[Cost before reuse], 700)
```

## Annual PC Orders

```dax
Annual PC Orders = SELECTEDVALUE('Scenario Volume'[Annual PC orders], 25)
```

## Scenario Build Reuse Rate

```dax
Scenario Build Reuse Rate = DIVIDE(SELECTEDVALUE('Scenario Reuse'[Build reuse percent], 60), 100)
```

## Savings per Reused Build

```dax
Savings per Reused Build = SELECTEDVALUE('Scenario Savings'[Savings per reused build], 35.56)
```

## Projected Revenue

```dax
Projected Revenue = [Selling Price per PC] * [Annual PC Orders]
```

## Projected Reuse Savings

```dax
Projected Reuse Savings = [Annual PC Orders] * [Scenario Build Reuse Rate] * [Savings per Reused Build]
```

## Projected Direct Cost

```dax
Projected Direct Cost = [Unit Cost Before Reuse] * [Annual PC Orders] - [Projected Reuse Savings]
```

## Projected Gross Profit

```dax
Projected Gross Profit = [Projected Revenue] - [Projected Direct Cost]
```

## Projected Gross Margin

```dax
Projected Gross Margin = DIVIDE([Projected Gross Profit], [Projected Revenue])
```

## Gross Profit With Reuse

```dax
Gross Profit With Reuse = [Projected Gross Profit]
```

## Gross Profit Without Reuse

```dax
Gross Profit Without Reuse = ([Selling Price per PC] - [Unit Cost Before Reuse]) * [Annual PC Orders]
```

## Total Revenue

```dax
Total Revenue = SUM(orders[revenue])
```

## Direct Cost

```dax
Direct Cost = SUM(orders[direct_cost])
```

## Gross Profit

```dax
Gross Profit = [Total Revenue] - [Direct Cost]
```

## Gross Margin

```dax
Gross Margin = DIVIDE([Gross Profit], [Total Revenue])
```

## Total Orders

```dax
Total Orders = DISTINCTCOUNT(orders[order_id])
```

## Average Order Value

```dax
Average Order Value = DIVIDE([Total Revenue], [Total Orders])
```

## Total Customers

```dax
Total Customers = DISTINCTCOUNT(orders[customer_id])
```

## Average Fulfillment Days

```dax
Average Fulfillment Days = AVERAGE(orders[fulfillment_days])
```

## Procurement Savings

```dax
Procurement Savings = SUM(components[estimated_savings])
```

## Component Cost

```dax
Component Cost = SUM(components[actual_cost])
```

## Components Used

```dax
Components Used = COUNTROWS(components)
```

## PC Builds

```dax
PC Builds = CALCULATE([Total Orders], KEEPFILTERS(orders[Service Category] IN {"Gaming PCs", "Custom desktop PCs"}))
```

## Recovered Builds

```dax
Recovered Builds = CALCULATE([PC Builds], orders[uses_recovered] = 1)
```

## Build Reuse Rate

```dax
Build Reuse Rate = DIVIDE([Recovered Builds], [PC Builds])
```

## Net Stock Movement

```dax
Net Stock Movement = SUM(inventory_movements[quantity])
```

## Repeat Customers

```dax
Repeat Customers = COUNTROWS(FILTER(VALUES(orders[customer_id]), CALCULATE([Total Orders]) > 1))
```

## Repeat Customer Rate

```dax
Repeat Customer Rate = DIVIDE([Repeat Customers], [Total Customers])
```

## Average PC Build Days

```dax
Average PC Build Days = CALCULATE([Average Fulfillment Days], KEEPFILTERS(orders[Service Category] IN {"Gaming PCs", "Custom desktop PCs"}))
```

## Savings per Recovered Build

```dax
Savings per Recovered Build = DIVIDE([Procurement Savings], [Recovered Builds])
```

## Prior Year Revenue

```dax
Prior Year Revenue = VAR Y = SELECTEDVALUE(orders[Year]) RETURN IF(NOT ISBLANK(Y), CALCULATE([Total Revenue], REMOVEFILTERS(orders[Year], orders[Month], orders[order_date]), orders[Year] = Y - 1))
```

## Revenue Growth

```dax
Revenue Growth = VAR Y = SELECTEDVALUE(orders[Year], 2025) VAR CurrentRevenue = CALCULATE([Total Revenue], REMOVEFILTERS(orders[Year], orders[Month], orders[order_date]), orders[Year] = Y) VAR PreviousRevenue = CALCULATE([Total Revenue], REMOVEFILTERS(orders[Year], orders[Month], orders[order_date]), orders[Year] = Y - 1) RETURN IF(Y >= 2022 && Y <= 2025, DIVIDE(CurrentRevenue - PreviousRevenue, PreviousRevenue))
```

## 2025 YoY Revenue Growth

```dax
2025 YoY Revenue Growth = VAR CurrentRevenue = CALCULATE([Total Revenue], REMOVEFILTERS(orders[Year], orders[Month], orders[order_date]), orders[Year] = 2025) VAR PreviousRevenue = CALCULATE([Total Revenue], REMOVEFILTERS(orders[Year], orders[Month], orders[order_date]), orders[Year] = 2024) RETURN DIVIDE(CurrentRevenue - PreviousRevenue, PreviousRevenue)
```

## Ending Stock Units

```dax
Ending Stock Units = CALCULATE(SUM(inventory_movements[quantity]), REMOVEFILTERS(orders), REMOVEFILTERS(components))
```

## Peak Concurrent Orders

```dax
Peak Concurrent Orders = VAR SelectedOrders = orders RETURN MAXX(SelectedOrders, VAR D = orders[order_date] RETURN COUNTROWS(FILTER(SelectedOrders, orders[order_date] <= D && orders[completion_date] > D)))
```

