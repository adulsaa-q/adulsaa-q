<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img src="./assets/banner-dark.svg" alt="Adul Saa (Q) - Data & BI Developer" width="100%">
</picture>

<br/>

<a href="https://adulsaa-q.pages.dev/"><img src="https://img.shields.io/badge/Portfolio-adulsaa--q.pages.dev-1E293B?style=for-the-badge&labelColor=0F172A&logo=cloudflarepages&logoColor=F38020" alt="Live portfolio" /></a>&nbsp;
<a href="https://www.linkedin.com/in/adulsaa"><img src="https://img.shields.io/badge/LinkedIn-adulsaa-0A66C2?style=for-the-badge&labelColor=0F172A" alt="LinkedIn" /></a>

</div>

---

Data &amp; BI developer in Bangkok. I build Power BI models on SQL Server and PostgreSQL, write DAX, and run Python ETL so dashboard numbers trace back to the source. Data modeling and data-quality checks are part of every build.

Coding agents sit in the same daily workflow: exploring schemas, drafting SQL and DAX, and running reusable skills for Power BI and frontend work. The public repos below cover both the BI case studies and the tools.

---

### Technical Stack

<table width="100%">
<tr>
<td width="24%"><b>BI &amp; semantic models</b></td>
<td>
  <img src="https://img.shields.io/badge/%20-Power_BI-1E293B?style=flat-square&labelColor=F2C811" alt="Power BI" />
  <img src="https://img.shields.io/badge/%20-DAX-1E293B?style=flat-square&labelColor=F2C811" alt="DAX" />
  <img src="https://img.shields.io/badge/%20-Power_Query-1E293B?style=flat-square&labelColor=009688" alt="Power Query" />
  <img src="https://img.shields.io/badge/%20-PBIP_%2B_TMDL-1E293B?style=flat-square&labelColor=F2C811" alt="PBIP and TMDL" />
</td>
</tr>
<tr>
<td width="24%"><b>SQL &amp; Python ETL</b></td>
<td>
  <img src="https://img.shields.io/badge/%20-SQL_Server-1E293B?style=flat-square&labelColor=CC292B" alt="SQL Server" />
  <img src="https://img.shields.io/badge/%20-T--SQL-1E293B?style=flat-square&labelColor=CC292B" alt="T-SQL" />
  <img src="https://img.shields.io/badge/%20-PostgreSQL-1E293B?style=flat-square&labelColor=4169E1" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/%20-DuckDB-1E293B?style=flat-square&labelColor=FFF000" alt="DuckDB" />
  <img src="https://img.shields.io/badge/%20-SQLite-1E293B?style=flat-square&labelColor=0F80CC" alt="SQLite" />
  <img src="https://img.shields.io/badge/%20-Python-1E293B?style=flat-square&labelColor=3776AB" alt="Python" />
</td>
</tr>
<tr>
<td width="24%"><b>AI workflows &amp; tooling</b></td>
<td>
  <img src="https://img.shields.io/badge/%20-Claude_Code-1E293B?style=flat-square&labelColor=D97757" alt="Claude Code" />
  <img src="https://img.shields.io/badge/%20-MCP-1E293B?style=flat-square&labelColor=64748B" alt="MCP" />
  <img src="https://img.shields.io/badge/%20-FastAPI-1E293B?style=flat-square&labelColor=009688" alt="FastAPI" />
  <img src="https://img.shields.io/badge/%20-sqlglot-1E293B?style=flat-square&labelColor=E05D44" alt="sqlglot" />
  <img src="https://img.shields.io/badge/%20-GitHub_Actions-1E293B?style=flat-square&labelColor=2088FF" alt="GitHub Actions" />
</td>
</tr>
</table>

---

### Featured Projects

<table>
<tr>
<td width="50%" valign="top">

#### [shopee-thailand-analytics](https://github.com/adulsaa-q/shopee-thailand-analytics)
Power BI and SQL case study on 300,000 simulated Shopee Thailand orders (2022-2025, 7 tables): star schema, sales seasonality, customer retention, campaign lift, and fulfillment SLA.

<kbd>Power BI</kbd> <kbd>DAX</kbd> <kbd>SQL</kbd>

</td>
<td width="50%" valign="top">

#### [ai_brand_tracker](https://github.com/adulsaa-q/ai_brand_tracker)
Measures how generative AI answers recommend brands to Thai consumers. Stores each run in a DuckDB star schema and reports Share of Voice and source citations on a FastAPI dashboard.

<kbd>Python</kbd> <kbd>DuckDB</kbd> <kbd>FastAPI</kbd>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [schema-compass](https://github.com/adulsaa-q/schema-compass)
MCP server that gives coding agents compact schema contracts, finds multi-table join paths (Steiner tree + Kimball heuristics), and validates SQL with an AST-based read-only guard (`sqlglot`). Supports SQLite and offline JSON metadata.

<kbd>Python</kbd> <kbd>MCP</kbd> <kbd>sqlglot</kbd>

</td>
<td width="50%" valign="top">

#### [claude-bi-flow](https://github.com/adulsaa-q/claude-bi-flow)
One-shot Claude Code setup for BI teams: 13 Power BI skills (`pbi-cli`), 9 SQL/ETL/Kimball/design skills, shared rules, and a project scaffold with pre-commit and `.env` guard hooks. No admin rights needed.

<kbd>PowerShell</kbd> <kbd>Claude Code</kbd> <kbd>Power BI</kbd>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [housemark](https://github.com/adulsaa-q/housemark)
Claude Code skill defining a frontend technical floor (OKLCH theming, fluid type, Thai/Latin font pairing, tabular numerals, accessibility) plus a checklist for catching AI-generated UI tells.

<kbd>Claude Code</kbd> <kbd>HTML / CSS</kbd>

</td>
<td width="50%" valign="top">

#### [ai-command-center](https://github.com/adulsaa-q/ai-command-center)
Multi-agent operating model, authority boundaries, and local SQLite + Git memory architecture for running coding agents across projects without config conflicts.

<kbd>Markdown</kbd> <kbd>SQLite</kbd> <kbd>Git</kbd>

</td>
</tr>
</table>

<div align="center">
  <sub>Also: <a href="https://github.com/adulsaa-q/schema-map"><b>schema-map</b></a> (PostgreSQL schema to Obsidian Graph View) · <a href="https://github.com/adulsaa-q/AIE-Pulse-Meridian"><b>AIE-Pulse-Meridian</b></a> (experimental market-signal pipeline) · <a href="https://github.com/adulsaa-q/aether-peq"><b>aether-peq</b></a> (Web Audio 8-band parametric EQ extension)</sub>
</div>

---

### Contact

Open to freelance BI and reporting work after office hours (Bangkok, UTC+7).

[Portfolio](https://adulsaa-q.pages.dev/) · [LinkedIn](https://www.linkedin.com/in/adulsaa)
