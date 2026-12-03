# Company Project: Inventory & Stock Movement Dashboard

**This is a company project prepared for an anonymised company's operations / warehouse team.**

This company project was built to help an anonymised company's operations and warehouse team track stock levels, stock movement and reorder alerts in one place, instead of checking separate stock registers for each warehouse. The project uses **Microsoft Excel** for data cleaning and KPI calculation and **Microsoft Power BI** for the interactive dashboard.

> Privacy note: The company name, supplier details and any internal identifiers are removed. The dataset in this repository is a clearly labelled **synthetic, anonymised dataset** created for this project — it uses generic product names and product IDs only (INV-001 to INV-048), contains no real company records, and does not represent any real company's actual stock.

![Dashboard Preview](images/dashboard_preview.png)

## Key Results (calculated from the dataset in this repository)

| KPI | Value |
|---|---|
| Total products | 48 |
| Categories | 5 |
| Warehouses | 4 |
| Period covered | November 2026 (most recent movement date per product) |
| Total current stock | 2,908 units |
| **Total stock value** | **INR 2,503,410** |
| Total stock in — November 2026 | 5,173 units |
| Total stock out — November 2026 | 4,179 units |
| Net stock movement | 994 units |
| **Low-stock items** | **8** |
| **Out-of-stock items** | **5** |
| In-stock items | 35 |
| Items needing reorder (low + out of stock) | 13 (27.08% of products) |
| Average unit cost | INR 1,931.88 |
| Highest-value product in stock | Electric Motor 1HP (INR 306,000) |

Stock status rule: a product is **Out of Stock** when `current_stock = 0`, **Low Stock** when `current_stock` is above 0 and at or below its `reorder_level`, and **In Stock** when `current_stock` is above its `reorder_level`. Stock value = `current_stock x unit_cost_inr`.

### Category-wise stock

| Category | Products | Stock In | Stock Out | Current Stock | Stock Value | Low Stock | Out of Stock |
|---|---:|---:|---:|---:|---:|---:|---:|
| Raw Materials | 10 | 1,215 | 910 | 967 | INR 750,000 | 1 | 1 |
| Finished Goods | 12 | 638 | 487 | 367 | INR 1,174,390 | 3 | 1 |
| Packaging | 8 | 1,680 | 1,425 | 931 | INR 169,200 | 1 | 1 |
| Spare Parts | 10 | 900 | 745 | 341 | INR 185,760 | 2 | 1 |
| Consumables | 8 | 740 | 612 | 302 | INR 224,060 | 1 | 1 |

### Warehouse-wise stock

| Warehouse | Products | Stock In | Stock Out | Current Stock | Stock Value | Low Stock | Out of Stock |
|---|---:|---:|---:|---:|---:|---:|---:|
| Central Warehouse | 14 | 1,705 | 1,416 | 1,046 | INR 1,075,140 | 0 | 3 |
| North Warehouse | 12 | 1,493 | 1,161 | 965 | INR 676,830 | 3 | 0 |
| South Warehouse | 11 | 975 | 777 | 453 | INR 442,160 | 2 | 1 |
| West Warehouse | 11 | 1,000 | 825 | 444 | INR 309,280 | 3 | 1 |

### Products needing reorder

| Product ID | Product | Category | Warehouse | Current Stock | Reorder Level | Status |
|---|---|---|---|---:|---:|---|
| INV-003 | Copper Wire Coil 50m | Raw Materials | Central Warehouse | 0 | 25 | Out of Stock |
| INV-005 | Rubber Sheet 5mm | Raw Materials | West Warehouse | 36 | 40 | Low Stock |
| INV-013 | Control Panel Unit | Finished Goods | South Warehouse | 0 | 5 | Out of Stock |
| INV-016 | Power Cable Assembly 10m | Finished Goods | North Warehouse | 38 | 40 | Low Stock |
| INV-018 | Air Filter Unit | Finished Goods | West Warehouse | 18 | 20 | Low Stock |
| INV-020 | Gearbox Assembly | Finished Goods | North Warehouse | 6 | 6 | Low Stock |
| INV-027 | Packaging Tape Roll | Packaging | Central Warehouse | 0 | 60 | Out of Stock |
| INV-029 | Foam Insert Sheet | Packaging | South Warehouse | 30 | 35 | Low Stock |
| INV-033 | Mechanical Seal Kit | Spare Parts | South Warehouse | 14 | 15 | Low Stock |
| INV-035 | Fuse Assortment Box | Spare Parts | Central Warehouse | 0 | 20 | Out of Stock |
| INV-040 | Spring Assortment Kit | Spare Parts | North Warehouse | 12 | 20 | Low Stock |
| INV-043 | Cleaning Solvent 10L | Consumables | West Warehouse | 15 | 18 | Low Stock |
| INV-047 | Cotton Waste Bag 10kg | Consumables | West Warehouse | 0 | 30 | Out of Stock |

## Project Structure

```
inventory-stock-movement-dashboard/
├── README.md
├── LICENSE
├── .gitignore
├── data/
│   ├── inventory_stock_data.csv
│   └── inventory_stock_data.xlsx
├── docs/
│   ├── data_dictionary.md
│   └── power_bi_setup.md
├── powerbi/
│   └── dax_measures.txt
└── images/
    └── dashboard_preview.png
```

## Excel Workbook

`data/inventory_stock_data.xlsx` contains four sheets:

| Sheet | What it contains |
|---|---|
| `KPI_Summary` | Headline KPIs — every value is a live Excel formula linked to `Inventory_Data` |
| `Inventory_Data` | The cleaned product-level stock table, with formula-driven `stock_value_inr` (= current_stock x unit_cost_inr) and `stock_status` columns |
| `Category_Summary` | Products, stock in, stock out, current stock, stock value and alert counts by category, built with `COUNTIF`, `SUMIF` and `COUNTIFS` formulas |
| `Warehouse_Summary` | The same summary by warehouse, built with `COUNTIF`, `SUMIF` and `COUNTIFS` formulas |

### Excel cleaning steps

1. Standardised the column names to a single naming pattern (`product_id`, `product_name`, `category`, `warehouse`, `movement_date`, `stock_in`, `stock_out`, `current_stock`, `reorder_level`, `unit_cost_inr`).
2. Trimmed extra spaces from product names, category names and warehouse names, and standardised their capitalisation so each category and warehouse appears exactly once in summaries.
3. Converted `movement_date` to a real Excel date in `yyyy-mm-dd` format and checked that every date falls in November 2026.
4. Converted all quantity and cost columns to numbers, removed duplicate product IDs, and checked that no quantity or cost is negative.
5. Checked for missing values — every product has a category, warehouse, reorder level and unit cost.
6. Added the calculated `stock_value_inr` column (= `current_stock x unit_cost_inr`) as an Excel formula, not a typed value.
7. Added the calculated `stock_status` column with an `IF` formula that flags each product as In Stock, Low Stock or Out of Stock from its current stock and reorder level.
8. Built the KPI, category and warehouse summaries with formulas only (`SUM`, `COUNTA`, `AVERAGE`, `COUNTIF`, `SUMIF`, `COUNTIFS`), so the summaries update automatically if the data changes.
9. Applied filters and frozen header rows on the data sheet, and formatted quantities with thousand separators.

## Power BI Dashboard

The Power BI dashboard has three pages. Full step-by-step recreation instructions and every DAX measure are in [docs/power_bi_setup.md](docs/power_bi_setup.md) and [powerbi/dax_measures.txt](powerbi/dax_measures.txt).

| Page | What it shows |
|---|---|
| 1. Inventory Overview | KPI cards for total products, total current stock, total stock value, total stock in and total stock out; stock value by category; current stock by warehouse; stock movement for November 2026; slicers for category and warehouse |
| 2. Low-Stock Alerts | KPI cards for low-stock, out-of-stock and reorder items; a table of every product needing reorder with its current stock, reorder level and stock status, with red / orange conditional formatting; alert counts by warehouse and category |
| 3. Category & Warehouse Analysis | Stock value and current stock by category and by warehouse, stock in vs stock out by category, stock status share, and a product-level detail table |

## How to Use This Project

1. Download or clone this repository.
2. Open `data/inventory_stock_data.xlsx` in Microsoft Excel to review the cleaned data, the formula-driven KPI summary and the category and warehouse summaries.
3. Open Microsoft Power BI Desktop and follow [docs/power_bi_setup.md](docs/power_bi_setup.md) to connect to `data/inventory_stock_data.csv` (or the `Inventory_Data` sheet of the workbook), add the DAX measures from `powerbi/dax_measures.txt`, and build the three dashboard pages.
4. Use the category and warehouse slicers on Page 1, and the alert table on Page 2, to identify which products need reordering first.

## Tools Used

- Microsoft Excel — data cleaning, calculated columns and formula-driven KPI, category and warehouse summaries
- Microsoft Power BI Desktop — data modelling, DAX measures and the three-page interactive dashboard

## Data Dictionary

See [docs/data_dictionary.md](docs/data_dictionary.md) for the definition, data type and example value of every field.

## License

This project is released under the MIT License — see [LICENSE](LICENSE) for details.
