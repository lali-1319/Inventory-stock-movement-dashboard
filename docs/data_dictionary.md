# Data Dictionary — Inventory Stock Data

Dataset: `data/inventory_stock_data.csv` and the `Inventory_Data` sheet of `data/inventory_stock_data.xlsx`

One row is one product held at one warehouse. `stock_in` and `stock_out` are the total units received and issued for that product in November 2026, and `movement_date` is the date of that product's most recent stock movement in that month. The dataset is synthetic and anonymised: product names are generic, the company is not named, and no supplier or internal company identifiers are included.

| Field | Data Type | Description | Example |
|---|---|---|---|
| `product_id` | Text | Unique product code for the row, in the format INV-001, INV-002, and so on | INV-001 |
| `product_name` | Text | Generic product name | Steel Sheet 2mm |
| `category` | Text | Product category: Raw Materials, Finished Goods, Packaging, Spare Parts or Consumables | Raw Materials |
| `warehouse` | Text | Warehouse holding the product: Central Warehouse, North Warehouse, South Warehouse or West Warehouse | Central Warehouse |
| `movement_date` | Date (yyyy-mm-dd) | Date of the product's most recent stock movement in November 2026 | 2026-11-26 |
| `stock_in` | Whole number | Total units received into stock for this product in November 2026 | 120 |
| `stock_out` | Whole number | Total units issued out of stock for this product in November 2026 | 85 |
| `current_stock` | Whole number | Units currently in stock for this product at this warehouse | 185 |
| `reorder_level` | Whole number | Stock level at or below which the product should be reordered | 50 |
| `unit_cost_inr` | Whole number (INR) | Cost per unit of the product, in Indian Rupees | 1450 |
| `stock_value_inr` | Whole number (INR), calculated | Value of the stock currently held: `current_stock x unit_cost_inr`. Stored as a formula in the Excel workbook | 268250 |
| `stock_status` | Text, calculated | `Out of Stock` when current_stock = 0; `Low Stock` when current_stock is above 0 and at or below reorder_level; otherwise `In Stock`. Stored as a formula in the Excel workbook | In Stock |

## Notes

- No quantity or cost value is negative, and every product has a category, warehouse, reorder level and unit cost.
- Each `product_id` appears exactly once — the same product name held at a different warehouse would be a separate row with its own product ID.
- Stock value figures are in Indian Rupees (INR) and are calculated from current stock, not from stock in or stock out.
