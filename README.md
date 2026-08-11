# Coffee Shop Sales Dashboard

A Power BI dashboard analyzing transactional sales data for a 3-location coffee shop chain in New York City, covering January–June 2023.

## Business Question

Which products, stores, and time periods drive the most revenue, and how does customer purchasing behavior vary throughout the day?

## Dataset

- **Period:** January 1 – June 30, 2023
- **Store Locations:** Hell's Kitchen, Astoria, Lower Manhattan
- **Product Categories:** Coffee, Tea, Bakery, Drinking Chocolate, Coffee Beans, Branded, Loose Tea, Flavours, Packaged Chocolate
- **Fields:** Store Location, Product Category, Product, Date, Hour, Revenue

## Tools Used

- **Power BI Desktop** — data modeling, DAX measures, interactive dashboard with cross-filtering slicers (Store, Category, Date range)

## Dashboard Pages

| Page | Contents |
|---|---|
| **Overview** | 4 headline KPIs (Total Revenue, Transactions, Quantity, Avg. Order Value) + daily revenue trend, Jan–Jun 2023 |
| **Product & Time Details** | Top-selling products by revenue + revenue broken down by hour of day |
| **Store & Category Breakdown** | Revenue comparison across the three store locations + revenue share by product category |

See `/dashboard_screenshots/` for the full-page visualizations.

## Key Findings

**Total performance (Jan–Jun 2023):** $698.81K in revenue across 149K transactions and 214K units sold, for an average order value of $4.70.

**Revenue trended upward over the 6-month period.** Daily revenue started around $2.5K in January and climbed to peaks over $6K by June, with visible day-to-day volatility but a clear overall upward trajectory.

**Coffee dominates category revenue.** Coffee accounts for $269.95K (38.6%) of total revenue, with Tea a distant second at $196.41K (28.1%). Bakery ($82.32K) and Drinking Chocolate ($72.42K, 10.4%) make up most of the remainder, while Coffee Beans ($13.61K), Branded goods ($8.41K), and smaller categories (Loose Tea, Flavours, Packaged Chocolate) each contribute a modest share.

**Revenue is heavily concentrated in the morning rush.** Hourly revenue jumps from $22K at 6 AM to $83K by 8 AM, peaking at $89K around 10 AM — roughly 4x the opening-hour figure. After the morning rush, revenue settles into a steady band (~$34K–42K) through midday and afternoon, before dropping sharply in the evening (down to just $3K by 8 PM). This is a classic coffee-shop demand pattern, with clear implications for staffing and inventory planning around the morning peak.

**Store performance is evenly distributed.** All three locations generate very similar total revenue — Hell's Kitchen ($237K), Astoria ($232K), and Lower Manhattan ($230K) are within 3% of each other. No single store dominates, suggesting consistent operational performance across locations rather than one outlier location carrying the business.

**No single runaway bestselling product.** The top 10 products by revenue are tightly clustered between $15K and $21K, led by a Sustainably Grown coffee and a Dark Chocolate item (both ~$21K). Revenue is spread across a reasonably diverse product mix rather than concentrated in one or two hero products.

## Author

Sandhit — Data Analyst Portfolio Project
