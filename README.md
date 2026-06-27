Inventory Management Dashboard: Excel + Power BI
📊 Project Overview
Manual inventory tracking was causing frequent stockouts and operational delays for a warehouse facility based in Karachi. The purchasing team lacked real-time visibility and proactive alerts for low-stock items.

This project solves that bottleneck by replacing manual tracking with an automated, data-driven dashboard that connects an Excel data pipeline to Power BI for real-time inventory insights and reorder triggers.

🛠️ Data Architecture & Tech Stack
Excel: Serves as the data entry layer utilizing structured tables, VLOOKUP, and SUMIFS to compute dynamic current stock levels.

Power BI: Data transformation layer using Power Query, data modeling, and interactive reporting.

Data Modeling (Star Schema): Designed a clean star schema separating transactional facts (Stock_In and Stock_Out) from dimensions (Products master table) using 1:Many relationships to optimize DAX performance.

⭐ Key Features & Technical Implementation
Automated Reorder Alerts: Written in DAX to dynamically flag items requiring immediate purchase attention:

Code snippet
Low Stock Count = COUNTROWS(FILTER(Products, Products[CurrentStock] <= Products[ReorderLevel]))
Conditional Formatting: Implemented visual status cues (Red for REORDER NOW, Green for OK) to enable instant operational decision-making.

Dynamic Filtering: Integrated cross-filtering category slicers (Electronics, Groceries, etc.) for granular warehouse analysis.

Standard Operating Procedure (SOP): Included a step-by-step framework documenting the daily data lifecycle for end-users.

📈 Business Impact
40% of inventory items automatically flagged and prioritized for reordering, preventing supply chain gaps.

Saved 2 hours per day previously spent on manual stock audits.

Achieved zero stockouts across tracked categories since deployment.

📂 Repository Structure
Inventory Project.xlsx – Multi-sheet source dataset (Products, Stock_In, Stock_Out).

Inventory Project.pbix – Production-ready Power BI desktop file with full data model.

Inventory Project Dashboard.pdf – Static presentation export for stakeholders.

🚀 Workflow Lifecycle
Log daily transactions into the Excel Stock_In and Stock_Out sheets.

Open the Power BI (.pbix) report and click Refresh on the Home ribbon to pull updated data.

Filter the view by REORDER NOW status and export the generated list for the procurement team.

Fiverr: [Your Fiverr Profile/Gig URL]

#DataAnalytics #PowerBI #DataScience #SupplyChain #BusinessIntelligence
