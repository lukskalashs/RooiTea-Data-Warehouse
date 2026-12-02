# RooiTea Data Warehouse & Business Intelligence

An end-to-end data warehousing and analytics project for a fictional rooibos tea business. The solution integrates farming, sales, and distribution data into a dimensional warehouse and presents business-focused insights through Power BI.

## Project highlights

- **ETL:** SQL Server Integration Services (SSIS) packages load dimensions before facts.
- **Warehouse:** SQL Server star schema with sales, production, and inventory fact tables.
- **Data quality:** SSIS error outputs capture rejected records for investigation.
- **Analytics:** Power BI views for executive, sales, production, inventory, and warehouse modeling.

## Dashboard previews

### Executive overview

![Executive overview dashboard](images/executive-overview.png)

Revenue, units sold, yield, inventory value, annual revenue trends, customer locations, and top products.

### Sales analytics

![Sales analytics dashboard](images/Sales%20Analytics.png)

Monthly revenue, local/export market mix, product performance, and sales volumes.

### Production analytics

![Production analytics dashboard](images/Production%20Analytics.png)

Harvest volume, production runs, processing hours, monthly production, and farm-level measures.

### Warehouse model

![RooiTea data warehouse model](images/Screenshot%202026-06-23%20143715.png)

The dimensional model connects sales, production, and inventory facts to shared dimensions including date, product, farm, batch, customer, and geography.

## Architecture

```text
Farming database ─────┐
Sales database ───────┼──> SSIS extraction and transformation ──> SQL Server warehouse ──> Power BI
Distribution database ┘
```

The SSIS entry point is `CSIS6853_PartC\MasterPackage.dtsx`. It runs the dimension load before the fact load.

## Repository contents

```text
.
|-- CSIS6853_PartC.sln
|-- CSIS6853_PartC/             SSIS project and packages
|-- database/
|   |-- create-warehouse.sql
|   `-- warehouse-schema.sql
|-- data/ExchangeRates.example.csv
|-- images/                     Dashboard and model screenshots
|-- RooiTea.pbix                Power BI report (Git LFS)
|-- .gitattributes
`-- .gitignore
```

The SQL schema script creates the warehouse tables only. Source database schemas, source data, and database backups are not included. The exchange-rate CSV is a header-only template; add the required data locally before running the relevant package. Local exchange-rate data is ignored by Git.

## Run locally

### Requirements

- SQL Server and SQL Server Management Studio
- Visual Studio 2022 with SQL Server Integration Services Projects installed
- Power BI Desktop
- Git LFS to download the Power BI report

### Setup

1. Install Git LFS, then clone the repository and fetch the report:

   ```powershell
   git lfs install
   git lfs pull
   ```

2. Create and populate the source databases expected by the SSIS packages: `RooiTea_Farming`, `RooiTea_Sales`, and `RooiTea_Distribution`. Their schema and data are not included in this repository.
3. In SQL Server Management Studio, run `database/create-warehouse.sql`, followed by `database/warehouse-schema.sql`, to create the warehouse and its tables.
4. Copy `data/ExchangeRates.example.csv` to `data/ExchangeRates.csv` and populate it with the exchange-rate rows needed by your environment. The flat-file connection manager is set to `data\ExchangeRates.csv`; update it if your execution working directory resolves relative paths differently.
5. Open `CSIS6853_PartC.sln` in Visual Studio. Update the project connection managers for your SQL Server instance and local files. The packages also write error rows to `C:\SSISTemp\Errors`; create that directory or change the error-output paths.
6. Build the SSIS project and execute `MasterPackage.dtsx`.
7. Open `RooiTea.pbix` in Power BI Desktop and configure its warehouse connection if prompted.

The ETL solution expects SQL Server Native Client 11 (`SQLNCLI11`) in its current connection managers. Update the provider to one available in your environment if needed.

## Large files

The Power BI report is tracked with Git LFS because it exceeds GitHub's 100 MB regular-file limit. Run `git lfs install` before staging or committing it; use `git lfs pull` after cloning to download it. The 1.5 GB project demonstration video is hosted externally rather than stored in this repository; [watch the project demonstration on Google Drive](https://drive.google.com/file/d/1lgh5KASrcocdzgqc5j3xA7ijSUFF99wR/view?usp=drive_link). Dashboard screenshots are included as previews.

## Technologies

| Area | Technology |
|---|---|
| Database | Microsoft SQL Server, T-SQL |
| ETL | SQL Server Integration Services |
| Modeling | Dimensional modeling, star schema, surrogate keys |
| Business intelligence | Power BI, DAX |

## Author

**Lukhanyo Kalashe**  
Data warehousing | ETL | Business intelligence
