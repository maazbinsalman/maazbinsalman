## Maaz Bin Salman

**Senior Data Analyst & Power BI Reporting Lead** · SQL · Power BI · DAX · Data Modeling · Python · Microsoft Fabric · Snowflake · DP-600 & DP-700 certified

I build reporting people can trust. Over the past 4+ years I've built SQL and Power BI reporting for US and UK organizations in wholesale, healthcare finance and healthcare quality reporting. A lot of it starts with one question: *"Can we trust this number?"*

[Portfolio](https://maazbinsalman.github.io) · [LinkedIn](https://www.linkedin.com/in/maazbinsalman/) · maaz.salman08@gmail.com

### Case studies

| | What I found | Built with |
| --- | --- | --- |
| [**Revenue up 16%, gross profit down 35%**](https://github.com/maazbinsalman/corbel-margin-audit) | A services group's FY2025 margin fell from 35.9% to 20.2%. Data & Analytics made 8.7%, $2.27M of contractor cost was missing from timesheets, and $2.55M of invoices weren't in the ledger. Ends in a one-page CEO memo. | Python, SQL, Power BI, DAX |
| [**Sales held flat. Existing customers cut £2.1M.**](https://github.com/maazbinsalman/customer-retention-early-warning) | 1M real transactions from a UK online retailer. Existing customers ordered 38% less often; an early-warning rule I backtested flags customers twice as likely to stop buying. | Python, SQL, backtesting, Power BI |
| [**Can you trust USDA's calorie numbers?**](https://github.com/maazbinsalman/usda-nutrition-data-audit) | 13,225 USDA foods against eight validation rules: 197 fail, 26 look like real errors. Rebuilding calories with 4-9-4 puts 1 in 9 foods more than 10% off. | Python, SQL, data quality |
| [**A $5 price rise, and ads that paid for sales already won**](https://github.com/maazbinsalman/ecommerce-search-ads-pricing) | An Amazon brand's price rise cut its share of generic-search purchases from 12.1% to 7.9%, and its branded ads returned 1.8x, not the 9.3x reported. | Python, SQL, regression, Power BI |

The first is a take-home case study I did, with the company, names and amounts changed; the findings are as I found them. The next two use real public data, and the last uses synthetic data I generated.

### From my day job

The code for this work belongs to my employers, so it isn't here, but this is what it does:

- Built my company's first central reporting model on SQL Server and Power BI: 150M+ sales records and 100+ KPIs, refreshed daily. It saves an estimated 30–40 hours of manual work a week.
- After every refresh, a SQL and Python check compares 25 key measures in Power BI with the source data and flags any difference.
- Migrated our main report's 40+ queries to Snowflake, with a 99.9% match across 25+ KPIs.
- Built a claims reconciliation covering £14M+ across 15 UK healthcare practices. It surfaced a £3.2M gap, and finance later recovered most of it.
- Redesigned a nightly refresh across 10+ SQL Server environments, cutting a 6–8+ hour job that often failed to 2–3 hours.

### Tools

- **BI:** Power BI, DAX, Power Query, data modeling, row-level security, paginated reports
- **Data:** SQL Server (stored procedures, CTEs, window functions, query tuning), Snowflake, Microsoft Fabric
- **Automation:** Python (pandas, SQLAlchemy), SFTP, Excel

### Certifications

Microsoft Certified: Fabric Data Engineer Associate (DP-700) · Microsoft Certified: Fabric Analytics Engineer Associate (DP-600) · Google Advanced Data Analytics · McKinsey Forward Program
