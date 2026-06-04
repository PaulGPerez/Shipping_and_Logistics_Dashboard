![Dashboard Preview](Supply%20Chain%20and%20Logistics%20Dashboard.png)


### Dashboard Summary
* Analyzes e-commerce supply chain efficiency and identifies logistical bottlenecks.
* Tracks core operational KPIs including total shipment volume, on-time delivery rates, and average customer ratings.
* Evaluates the correlation between product weight, cost, and delivery delays across different warehouse blocks and transport modes.

### Dataset Source
* The raw dataset used to build this project is available on Kaggle: [Customer Analytics Dataset](https://www.kaggle.com/datasets/prachi13/customer-analytics)


## Data Cleaning & Transformation

Used Power Query to normalize the raw flat file into a relational Star Schema by generating surrogate keys (`Product_Key`, `Logistics_Key`) to link the dimension tables to the central `Fact_Shipping` table, optimizing the data model for DAX performance and reducing overall file size.

### Steps Taken
* Promoted headers and enforced correct data types.
* Extracted distinct product and logistics attributes into separate dimension tables.
* Removed duplicates to establish unique dimension keys.
* Merged surrogate keys back into the fact table.
* Dropped redundant text columns from the fact table.

