# Kaggle dataset: Restaurants & Members & Orders

| | |
|---|---|
| Title | Restaurants & Members & Orders Dataset |
| Author | Vainero (2022) |
| URL | https://www.kaggle.com/datasets/vainero/restaurants-customers-orders-dataset |
| Type | Synthetic relational dataset for an online food-ordering platform in the Tel Aviv area (Israel), 1 Jan to 1 Jul 2020. Prices are in Israeli shekels (ILS). |
| Downloaded | 10 September 2026, single snapshot shared by the whole group |
| Original ERD / SQL | None. The dataset ships only CSV files, with no ERD, schema or SQL script. |

All 10 files in this folder are the **original, unchanged Kaggle download**.
Every cleaning step happens inside `etl_load.py`, so these files are never edited by hand.

## Files

| File | Size (bytes) | Rows | Cols | Columns (type) | Loaded? |
|---|---|---|---|---|---|
| cities.csv | 77 | 5 | 2 | id (int), city (text) | Yes → `cities` |
| restaurant_types.csv | 75 | 5 | 2 | id (int), restaurant_type (text) | Yes → `restaurant_types` |
| meal_types.csv | 52 | 4 | 2 | id (int), meal_type (text) | Yes → `meal_types` |
| serve_types.csv | 44 | 3 | 2 | id (int), serve_type (text) | Yes → `serve_types` |
| restaurants.csv | 859 | 30 | 5 | id (int), restaurant_name (text), restaurant_type_id (int), income_persentage (float), city_id (int) | Yes → `restaurants` |
| members.csv | 9,872 | 200 | 7 | id (int), first_name (text), surname (text), sex (text), email (text), city_id (int), monthly_budget (float) | Yes → `members` |
| meals.csv | 10,757 | 350 | 7 | id (int), restaurant_id (int), serve_type_id (int), meal_type_id (int), hot_cold (text), meal_name (text), price (float) | Yes → `meals` |
| orders.csv | 1,752,162 | 36,000 | 6 | id (int), date (text), hour (text), member_id (int), restaurant_id (int), total_order (float) | Yes → `orders` |
| order_details.csv | 1,142,832 | 70,577 | 3 | id (int), order_id (int), meal_id (int) | Yes → `order_details` (reshaped) |
| monthly_member_totals.csv | 145,149 | 1,200 | 14 | member_id, first_name, surname, sex, email, city, year, month, order_count, meals_count, monthly_budget, total_expense, balance, commission | **No** |

## Why one file is not loaded

`monthly_member_totals.csv` is a **derived summary**: monthly totals per member that are calculated from `orders.csv`.
It is not a source record, and storing it would duplicate data we can compute with a query (see Query 03).
Its `monthly_budget` values also don't match `members.csv`, which shows it is a computed file.

In Phase I we merged `cities.csv` into the members and restaurants files to stay within the 8-file limit.
After the Phase I feedback (update anomaly: the same city name stored in many rows) we **restored `cities` as its own master table**.
So Phase II loads 9 Kaggle tables.

## Cleaning done by `etl_load.py`

1. `serve_types.csv`: spelling fix `Desert` → `Dessert`.
2. `restaurants.csv`: header typo `income_persentage` → column `income_percentage`.
3. `orders.csv`: `date` → `order_date` (DATE); `hour` such as `11:00:00.0000000` → `order_time` (TIME); `total_order` rounded to 2 decimals.
4. `order_details.csv`: one row per meal *portion* → one row per order line.
   * Identical (order_id, meal_id) rows are merged into `quantity`. There are 5,340 such pairs, with up to 4 copies each. They account for 5,618 extra rows, so 70,577 rows become 64,959 lines.
   * `line_no` = 1, 2, 3… inside each order (partial key of the weak entity).
   * `unit_price_at_order` = `meals.price`. Check: for 100% of orders, `total_order` = SUM(quantity × unit_price_at_order).
5. Every Kaggle `id` is kept unchanged as the primary key, so every foreign key between the files still matches.
6. Restaurant and meal names are anonymised in the Kaggle source (`Restaurant 1`–`Restaurant 30`, `Meal 1`–`Meal 350`). We kept them unchanged to preserve the original dataset.
7. 5,218 orders have no lines and `total_order = 0`. They are kept as **empty orders**. Because the data has no order-status column, we assume they were abandoned.
