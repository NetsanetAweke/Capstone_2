
## Emporium Sales Territory Analysis
A Python and pandas analysis evaluating Emporium’s in-store sales performance across Connecticut and South Carolina from January 2022 through December 2025.
Project Overview
This project compares retail performance across two distinct sales territories with different store footprints:
Connecticut: 8 stores (Managed by Ellen Lemon)
South Carolina: 2 stores (Managed by Len Jensen)
The analysis explores monthly revenue trends, individual store efficiency, customer loyalty (Rewards ID) usage, and product category performance to identify growth opportunities.
Business Questions
Who manages each territory, and which stores are included in each?
How did monthly revenue compare between Connecticut and South Carolina over time?
Which individual stores generated the highest total revenue and per-store efficiency?
Who were the top Rewards customers in each territory?
Which product categories drove the highest transaction volume and total revenue?
Where should future marketing and promotional efforts be focused?
Key Findings
Total vs. Per-Store Revenue: Connecticut generated $2.39 million in total revenue compared to $649,000 in South Carolina. However, South Carolina achieved higher efficiency with an average monthly revenue of $6,758 per store, outpacing Connecticut’s $6,230 per store.
Strong 2025 Growth: Both territories saw substantial year-over-year revenue growth in 2025 compared to 2024, increasing by 59% in Connecticut and 68% in South Carolina.
Top Performing Store: The Greenville location (South Carolina) generated the highest total revenue of any individual store across both territories.
Core Revenue Drivers: Technology and Accessories accounted for the vast majority of sales, generating 71.4% of total revenue in Connecticut and 72.8% in South Carolina.
Loyalty Program Opportunity: Only ~10% of transactions in either territory were linked to a recorded Rewards ID, highlighting a major gap in customer data capture and retention.
Strategic Recommendation
Launch a Targeted Bundle & Loyalty Pilot in Underperforming CT Stores
Target Locations: The four Connecticut stores with the lowest average transaction value—Old Saybrook, Darien, New Haven, and Litchfield County.
Action: Introduce a "Tech & Study Essentials" bundle pairing high-performing technology accessories with lower-share items like stationery or textbooks, paired with an instant point-of-sale incentive for Rewards program sign-ups.
Success Metrics: Track changes in average order value (AOV), total transaction count, overall revenue, and Rewards ID attachment rate before and during the promotional period.
Repository Structure
awake_sales_analysis.ipynb — Main Jupyter Notebook containing data cleaning, exploratory analysis, and visualizations
StoreSales.csv — Transaction-level sales records
StoreDetail.csv — Store locations, territory assignments, and manager details
Products.csv — Product catalog and pricing details
ProductCategories.csv — Category mapping for products
customer_list.csv — Registered customer records for Rewards ID matching
Tech Stack
Language: Python
Libraries: pandas, NumPy, Matplotlib
How to Run
Clone this repository or download all project files into the same local directory.
Ensure Python and Jupyter Notebook (along with pandas, numpy, and matplotlib) are installed.
Open awake_sales_analysis.ipynb and run all cells sequentially from top to bottom.
