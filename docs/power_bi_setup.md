# Power BI Setup Guide — Inventory & Stock Movement Dashboard

**Company project:** This dashboard was prepared for an anonymised company's operations / warehouse team. Follow the steps below in Microsoft Power BI Desktop to recreate it exactly from the files in this repository. No other data source is needed.

## 1. Get the data

1. Open Microsoft Power BI Desktop and start a new report.
2. Select **Home > Get Data > Text/CSV**, choose `data/inventory_stock_data.csv` from this repository, and select **Load**.
   - Alternative: select **Home > Get Data > Excel workbook**, choose `data/inventory_stock_data.xlsx`, tick the `Inventory_Data` sheet, and select **Load**. Use one source only, not both.
3. In the Fields pane, right-click the loaded table, select **Rename**, and rename it to `Inventory`. The DAX measures in `powerbi/dax_measures.txt` use this table name.

## 2. Check the data in Power Query

1. Select **Home > Transform Data** to open Power Query Editor.
2. Confirm the column types: `product_id`, `product_name`, `category`, `warehouse` and `stock_status` as Text; `movement_date` as Date; `stock_in`, `stock_out`, `current_stock`, `reorder_level`, `unit_cost_inr` and `stock_value_inr` as Whole Number.
3. Confirm the first row was used as headers. If it was not, select **Home > Use First Row as Headers**.
4. Check for errors and empty rows with **View > Column Quality** — every column should show 100% valid and 0% empty.
5. Select **Close & Apply**.

No relationships are needed: this report uses the single `Inventory` table, and every visual below is built from its columns and measures.

## 3. Format the measures and columns

1. Select the `stock_value_inr` column, then in **Column tools** set the format to Whole Number and turn on the thousand separator.
2. Repeat for `stock_in`, `stock_out` and `current_stock`.
3. Select `unit_cost_inr` and set its format the same way. Values are in Indian Rupees (INR) — add "INR" in the card titles on the report pages instead of changing the number format.
4. Select `movement_date` and set its format to `yyyy-mm-dd`.

## 4. Add the DAX measures

1. Select **Home > New Measure**.
2. Paste each formula from `powerbi/dax_measures.txt`, one measure at a time, naming each measure exactly as written in that file: Total Products, Total Current Stock, Total Stock Value, Total Stock In, Total Stock Out, Net Stock Movement, Low Stock Items, Out of Stock Items, In Stock Items, Items Needing Reorder, Reorder Alert Share %, Average Unit Cost, Average Current Stock per Product, Stock Value per Product and Low Stock Value.
3. Select the **Reorder Alert Share %** measure and set its format to Decimal Number with 2 decimal places. Set every other measure to Whole Number with the thousand separator on.

## 5. Page 1 — Inventory Overview

Rename the first page to **Inventory Overview**.

1. **KPI cards:** add five **Card** visuals across the top of the page, one for each measure, with these exact titles: Total Products, Total Current Stock, Total Stock Value (title: "Total Stock Value (INR)"), Total Stock In and Total Stock Out. Drag the measure into the card's **Fields** well and set the title under **Format visual > General > Title**.
2. **Stock value by category:** add a **Clustered bar chart**. Put `category` in the **Y-axis** well and the **Total Stock Value** measure in the **X-axis** well. Sort descending by Total Stock Value using **More options (...) > Sort axis**.
3. **Current stock by warehouse:** add a **Clustered column chart**. Put `warehouse` in the **X-axis** well and the **Total Current Stock** measure in the **Y-axis** well. Turn on **Data labels** in the Format pane.
4. **Stock movement:** add a **Clustered column chart**. Put the **Total Stock In**, **Total Stock Out** and **Net Stock Movement** measures in the **Y-axis** well and leave the X-axis empty, so the chart compares the three November 2026 movement totals. Turn on **Data labels**.
5. **Stock status share:** add a **Donut chart**. Put `stock_status` in the **Legend** well and the **Total Products** measure in the **Values** well.
6. **Slicers:** add two **Slicer** visuals, one for `category` and one for `warehouse`, and place them on the left of the page. Selecting a category or warehouse must filter every visual on the page — this is the default behaviour; check it under **Format > Edit interactions** if a visual does not respond.

## 6. Page 2 — Low-Stock Alerts

Add a new page and rename it to **Low-Stock Alerts**.

1. **KPI cards:** add four **Card** visuals across the top: Low Stock Items, Out of Stock Items, Items Needing Reorder and Reorder Alert Share % (title: "Reorder Alert Share %").
2. **Reorder table:** add a **Table** visual with these columns in this order: `product_id`, `product_name`, `category`, `warehouse`, `current_stock`, `reorder_level`, `stock_status`.
3. Filter the table to alert items only: drag `stock_status` into the **Filters on this visual** pane, untick **In Stock**, and leave **Low Stock** and **Out of Stock** ticked. Sort the table by `current_stock` ascending using the column header.
4. **Conditional formatting:** select the table, then in **Format visual > Cell elements**, select `stock_status` in the **Series** dropdown, turn on **Background color**, and set the rules: if value is equal to "Out of Stock" use a red background; if value is equal to "Low Stock" use an orange background.
5. **Alerts by warehouse:** add a **Clustered bar chart** with `warehouse` in the **Y-axis** well and the **Items Needing Reorder** measure in the **X-axis** well.
6. **Alerts by category:** add a **Clustered column chart** with `category` in the **X-axis** well, and the **Low Stock Items** and **Out of Stock Items** measures in the **Y-axis** well.

## 7. Page 3 — Category & Warehouse Analysis

Add a new page and rename it to **Category & Warehouse Analysis**.

1. **Stock value by category and warehouse:** add a **Clustered bar chart** with `category` in the **Y-axis** well, the **Total Stock Value** measure in the **X-axis** well and `warehouse` in the **Legend** well.
2. **Stock in vs stock out by category:** add a **Clustered column chart** with `category` in the **X-axis** well and the **Total Stock In** and **Total Stock Out** measures in the **Y-axis** well. Turn on **Data labels**.
3. **Current stock by warehouse:** add a **Clustered column chart** with `warehouse` in the **X-axis** well and the **Total Current Stock** measure in the **Y-axis** well. Turn on **Data labels**.
4. **Stock status by category:** add a **100% Stacked bar chart** with `category` in the **Y-axis** well, `stock_status` in the **Legend** well and the **Total Products** measure in the **X-axis** well.
5. **Product detail table:** add a **Table** visual with `product_id`, `product_name`, `category`, `warehouse`, `current_stock`, `unit_cost_inr` and `stock_value_inr`, sorted by `stock_value_inr` descending.
6. **Slicers:** add two **Slicer** visuals, one for `category` and one for `warehouse`, at the top of the page.

## 8. Formatting used on all pages

- Page size: 16:9 (the Power BI Desktop default).
- Card titles and chart titles use the exact names given in the steps above.
- Quantity values use whole numbers with a thousand separator; money values are whole numbers and their titles state INR.
- Donut and bar colours: keep the Power BI default theme colours, except for the red and orange alert backgrounds set in Step 6 of Page 2.

## 9. Save and share

1. Select **File > Save As** and save the report as `inventory-stock-movement-dashboard.pbix` in the root folder of this repository, next to `README.md`.
2. To share it, select **Home > Publish**, choose your workspace, and share the published report link with the operations / warehouse team. Anyone viewing the published report needs a Power BI account with access to that workspace.
3. To refresh the figures with a new month of stock data, replace the rows in `data/inventory_stock_data.csv` (keeping the same column names), then select **Home > Refresh** in Power BI Desktop and publish again.

## 10. Checks before sharing

- Page 1 cards match the KPI values in the README: total products, total stock value, low-stock items and out-of-stock items.
- Page 2's reorder table lists only Low Stock and Out of Stock products, sorted by current stock ascending.
- Every slicer filters the other visuals on its page.
