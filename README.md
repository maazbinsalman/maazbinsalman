## Maaz Bin Salman

**Senior Data Analyst & Power BI Reporting Lead** · SQL · Power BI · DAX · Data Modeling · Python · Microsoft Fabric · Snowflake · DP-600 & DP-700 certified

I build reporting people can trust. Over the past 4+ years I've built SQL and Power BI reporting for US and UK organizations in wholesale, healthcare finance and healthcare quality reporting. A lot of it starts with one question: *"Can we trust this number?"*

[Portfolio](https://maazbinsalman.github.io) · [LinkedIn](https://www.linkedin.com/in/maazbinsalman/) · maaz.salman08@gmail.com

### Case studies

| | What I found | Built with |
| --- | --- | --- |
| [**Revenue up 16%, gross profit down 35%**](https://github.com/maazbinsalman/corbel-margin-audit) | A services group's FY2025 margin fell from 35.9% to 20.2%. Data & Analytics made 8.7%, $2.27M of contractor cost was missing from timesheets, and $2.55M of invoices weren't in the ledger. Ends in a one-page CEO memo. | Python, SQL, Power BI, DAX |
| [**Seen as often in search, chosen less**](https://github.com/maazbinsalman/alderleaf-amazon-analysis) | A supplements brand on Amazon kept its search visibility, but its share of purchases fell from 12.5% to 8.1%. The best seller wins the click and loses at the cart, generic ads return 2.87x, and a $1 price rise adds about $900 a month. | Python, Power BI, pricing model |
| [**Can we trust this number?**](https://github.com/maazbinsalman/report-trust-check) | A tool that checks a report against its source after every refresh and explains each difference. On made-up data it traced a $300K gap to four causes, including a join that loaded 1,943 lines twice, and matched 92 of 93 KPI cells in a migration check. | Python, SQL, pandas |
| [**Orders not filled in full**](https://github.com/maazbinsalman/order-fill-rate) | A daily report that ranks unfilled order lines by the sales they cost and names a likely cause and owner for each item. Over 120 days, $1.01M wasn't shipped; 36% came from items nobody had reordered, and 50 items caused 54% of it. | SQL, Python, Excel |
| [**A daily partner data feed that arrives every day**](https://github.com/maazbinsalman/partner-data-feed) | What it takes to make a simple query-save-upload feed reliable. Over 90 days of late loads, glitches and dropped connections, a basic script delivered 71% of days; the reliable feed delivered all of them, sent no wrong files and raised 6 alerts. | Python, SQL, SFTP |
| [**Sales held flat. Existing customers cut £2.1M.**](https://github.com/maazbinsalman/customer-retention-early-warning) | 1M real transactions from a UK online retailer. Existing customers ordered 38% less often; an early-warning rule I backtested flags customers twice as likely to stop buying. | Python, SQL, backtesting, Power BI |

The first two are case studies I did, with company details anonymised; the findings are as I found them. The next three are tools run on made-up data with real-world problems built in. The last uses real public data.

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
