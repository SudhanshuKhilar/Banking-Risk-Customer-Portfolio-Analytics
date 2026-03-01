📊 **Retail Banking Risk & Customer Portfolio Analytics**
📌 Project Overview
This project presents a complete end-to-end Data Analytics workflow focused on risk analytics within the banking and financial services sector. The primary objective is to understand how customer data can be leveraged to minimize the risk of financial loss while lending. By analyzing a dataset of 188 clients encompassing diverse financial metrics—such as estimated income, credit card balances, bank loans ($139.9M total), and deposits ($111.49M total)—this project builds a framework to evaluate applicant profiles. The outcome simulates a real-world scenario where a bank's management needs to make data-driven decisions on loan approvals based on customer risk weighting, engagement longevity, and demographic segmentations.

🛠️ Tools & Technologies Used

Excel & Power Query – Initial data extraction, handling nulls, removing duplicates, and structuring raw CSVs.
Python (Jupyter Notebook, Pandas, Seaborn) – Exploratory Data Analysis (EDA), statistical modeling, and correlation analysis between personal and business banking habits.
MySQL – Relational database management and data integration for dashboarding.
Power BI – Creation of interactive executive dashboards, DAX calculations, and financial visualizations.
GitHub – Project documentation and version control.

🔍 Project Workflow
1️⃣ Data Preparation & Cleaning (Excel Power Query)
Extracted raw banking data from CSV files.
Handled missing values and removed duplicates to ensure data integrity.
Standardized columns (e.g., categorical encoding for gender).
Prepared clean datasets for seamless integration into Python and Power BI.

2️⃣ Feature Engineering & Transformation (Power BI DAX & Python)
Created a new Engagement Days metric to track customer timeline and loyalty from their bank joining date.
Developed Income Band bins categorizing Estimated Income (e.g., < 100,000 as Low, < 300,000 as Mid).
Calculated custom features like Processing Fees (dynamically assigned based on high/low fee structures).
Conducted correlation analysis in Python to isolate relationships between property ownership, deposits, and business lending.

3️⃣ Exploratory Data Analysis & Dashboarding (Power BI)
Designed an interactive Power BI interface featuring specialized views:
Home / Summary Dashboard: High-level KPIs showcasing Total Clients, Total Loans, Total Deposits, and Total Fees.
Loan Analysis: Granular breakdowns of lending distributions.
Deposit Analysis: Insights into Checking, Saving, and Foreign Currency Accounts.

📈 Key Insights
Income-Based Lending: The "Mid" Income band holds the highest proportion of bank loans, while the "High" Income band surprisingly holds the lowest.
Geographical Trends: European nationals possess the highest volume of loans, whereas Australian clients hold the lowest.
Business vs. Personal Overlap: EDA revealed that moderate business lending correlates with personal bank loans, indicating a specific subset of clients utilizing the bank for dual financial needs.
Overall Portfolio: The current dataset tracks a robust financial ecosystem with $139.9M in total loans against $111.49M in deposits across 188 key clients.

💡 Business Recommendations
Risk-Adjusted Lending: Implement stricter risk-weighting protocols for the Mid-Income band, as they constitute the largest segment of the loan portfolio.
Targeted Regional Campaigns: Since European nationals show high credit utilization, targeted marketing for premium banking services or wealth management can increase ROI in this demographic.
Customer Acquisition: Private banks hold a larger market share of these clients; competing banks should analyze this demographic layout to formulate aggressive client-acquisition strategies.

🎯 Project Outcome
This project demonstrates the ability to:
✔ Clean and transform raw financial data across multiple platforms.
✔ Perform risk and demographic segmentation to drive financial strategy.
✔ Engineer custom DAX metrics for accurate banking KPIs.
✔ Build executive-level dashboards that translate complex datasets into clear, strategic lending recommendations.
