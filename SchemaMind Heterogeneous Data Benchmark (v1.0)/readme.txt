The file records a 95-question evaluation run (B001–B095) conducted on 1 December 2026 for SchemaMind. Rather than testing simple single-table SQL queries, it evaluates how well the engine discovers, joins, and reasons across heterogeneous enterprise data sources typical of a banking/financial organization:

9 SQL Databases: CoreBankingDB, CRMDB, LoansDB, BranchDB, CardsDB, HRDB, GLDB, DigitalDB, and RiskDB.

CSV Files (15+ distinct files seen in selected sources): Including geography/reference files (cities, states, countries, regions), operational/transaction files (interest_payouts, standing_orders, swift_messages, upi_transactions, cheque_clearing, dormant_accounts_report, customer_addresses, campaign_responses, campaigns, mcc_codes, merchant_category_map), and quarterly ATM transaction files (atm_txn_2025_Q3, atm_txn_2025_Q4, atm_txn_2026_Q1, atm_txn_2026_Q2).

Excel Spreadsheets (9 files seen in selected sources): Including atm_cash_loading, audit_findings, branch_staffing, fee_waivers, pos_terminals, product_catalogue, rm_incentives, sme_financials, and wealth_portfolios.

2. How the Two Tabs Are Organized
Summary Tab: Aggregates performance and cost from Per question across four areas:

Results by source type: Counts questions requiring each source type (SQL, CSV, Excel), passed counts, pass rates, total sources needed vs. sources used by the engine.

Results by source mix: Breaks down questions, passed counts, and pass rates by exact combination needed (SQL + CSV, SQL + CSV + Excel, SQL, SQL + Excel, CSV).

Cost — 1 Dec 2026 (from the usage file): Tracks total cost ($5.32351), total tokens (3,796,702), total requests (3,917), question count (95), average cost per question, cost per passed question, and cost per million tokens.

Cost by outcome: Splits question counts, estimated cost, share of cost, and average cost per question across Passed, Plan failed, Refused, and Wrong answer.

Per question Tab: Contains 95 rows (B001–B095) with 15 columns capturing question ID, execution Status, reasoning Hops (ranging from 2 up to 19), a plain-text summary of sources (Sources used (simple)), estimated per-question cost in USD, counts of SQL DBs / CSV files / Excel files used vs. needed, source type strings (Source types used vs. Source types needed), the natural-language Question, and the exact Sources selected by the engine.

3. Important Accounting & Measurement Caveats in the Data
Source Counting Rule: A single question can appear in more than one source-type row if it requires multiple formats (e.g., a SQL + CSV + Excel question counts under SQL, CSV, and Excel). SQL counts databases, while CSV and Excel count files.

Estimated Per-Question Cost: Individual question costs are estimates derived by taking the day's total cost and weighting by each question's recorded tokens plus an equal share of 2,115,054 unrecorded tokens (primarily from table selection), under the assumption that all 1 December usage belonged to this run.

Unselected Sources on Non-Passed Rows: For 11 of the 12 non-passed questions (Plan failed and Refused), Sources selected by the engine is blank/null because the run did not complete source selection/execution for those items.