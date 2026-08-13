# bintel-04-warehouse

[![Workflow Guide](https://img.shields.io/badge/Pro--Guide-pro--analytics--02-green)](https://denisecase.github.io/pro-analytics-02/workflow-b-apply-example-project/)

[![Python 3.14](https://img.shields.io/badge/python-3.14%2B-blue?logo=python)](./pyproject.toml)

[![MIT](https://img.shields.io/badge/license-see%20LICENSE-yellow.svg)](./LICENSE)

> Professional Python project by James Webb: building and populating a smart sales data warehouse using ETVL.

## Project Description

This project focuses on designing a star schema data warehouse and loading prepared data into it using the ETVL process:

* Extract data from prepared CSV files
* Transform the data for the warehouse schema
* Verify row counts and data integrity
* Load the data into DuckDB

The project uses cleaned smart sales data containing customers, products, and sales records.

The project demonstrates how to:

* Create a DuckDB data warehouse programmatically
* Extract and transform prepared CSV data
* Organize business data using a star schema
* Verify warehouse tables and row counts
* Query the warehouse to confirm data integrity
* Analyze sales results by region and product category

## Project Data

The project uses prepared CSV files located in:

`data/prepared/`

The datasets contain customer, product, and sales information used to populate the warehouse.

## Data Warehouse

The completed DuckDB data warehouse is generated in the:

`artifacts/`

folder.

The warehouse uses a star schema containing:

* `dim_customers`
* `dim_products`
* `fact_sales`

The dimension tables contain descriptive customer and product information, while the fact table contains sales transaction information.

## VS Code and DuckDB

The project includes configuration for the DuckDB VS Code extension.

Relevant files include:

* `.vscode/extensions.json`
* `.vscode/settings.json`

The recommended DuckDB extension is published by `chuckjonas`.

After the warehouse is created, it can be explored through the DuckDB tab in VS Code.

![Explore DuckDB](docs/images/fig_duckdb_tab.png)

## Project Structure

Important project folders and files include:

* `.vscode/` - VS Code configuration
* `artifacts/` - generated DuckDB warehouse
* `data/prepared/` - prepared customer, product, and sales CSV files
* `docs/` - project documentation and images
* `src/bizintel/` - Python source code
* `tests/` - provided project tests
* `pyproject.toml` - Python project configuration
* `zensical.toml` - documentation site configuration
* `project.log` - generated application log

## Workflow

The project follows the professional analytics workflow provided for the course.

[Workflow: Apply Example](https://denisecase.github.io/pro-analytics-02/workflow-b-apply-example-project/)

The workflow includes:

1. Phase 1 - Start & Run
2. Phase 2 - Change Authorship
3. Phase 3 - Read & Understand
4. Phase 4 - Modify
5. Phase 5 - Apply

## Environment Setup

From a terminal, clone and open the project:

```shell
git clone https://github.com/jrwebb7/bintel-04-warehouse.git
cd bintel-04-warehouse
code .
```

Set up the local Python environment:

```shell
uv self update
uv python pin 3.14
uv lock --upgrade
uv sync --extra dev --extra docs --upgrade
```

Install and run the pre-commit hooks:

```shell
uvx pre-commit install
uvx pre-commit autoupdate
uvx pre-commit run --all-files
```

## Run the Project

Verify the environment:

```shell
uv run python -m bizintel.app_case
```

Create the data warehouse:

```shell
uv run python -m bizintel.dw_create_case
```

Run the ETVL process:

```shell
uv run python -m bizintel.etl_case
```

Run the standard project checks:

```shell
uv run ruff format .
uv run ruff check . --fix
uv run python -m pyright
uv run python -m pytest
uv run python -m zensical build
```

## Data Warehouse Results

The project successfully created and populated a DuckDB data warehouse using prepared customer, product, and sales data.

After the ETVL process completed, the warehouse contained:

* `dim_customers`: 200 rows
* `dim_products`: 100 rows
* `fact_sales`: 2,392 rows

The verification process confirmed that the dimension and fact tables were created successfully and populated with the expected records.

Example successful output:

```text
| INFO | BI | ========================
| INFO | BI | ROW COUNTS AFTER LOAD
| INFO | BI | ========================
| INFO | BI | PASS: dim_customers has 200 rows
| INFO | BI | PASS: dim_products has 100 rows
| INFO | BI | PASS: fact_sales has 2392 rows
| INFO | BI | Workflow 2-ETL complete
| INFO | BI | ========================
| INFO | BI | Executed successfully!
| INFO | BI | ========================
```

## Findings and Visuals

The completed project demonstrates how prepared sales data can be organized in a data warehouse and analyzed to identify useful business patterns.

The sales analysis showed that the **East region** had the highest total sales at approximately **$1,234,686.51**.

![Total Sales by Region](./docs/images/Figure_1.png)

The analysis also showed that the **Office** product category had the highest total sales by category at approximately **$1,420,376.39**.

![Total Sales by Product Category](./docs/images/Figure_2.png)

These results demonstrate how a structured data warehouse can support business intelligence by combining customer, product, and sales information into a format that can be queried and summarized efficiently.

## Troubleshooting

If the terminal displays:

```text
>>>
```

or:

```text
...
```

Python interactive mode may have been started accidentally.

Press `Ctrl+C` to exit.

If DuckDB reports that the database file is being used by another process, open the DuckDB tab in VS Code, right-click the database, and select **Detach Database**.

## Project Documentation

Additional project documentation is available here:

[docs/index.md](docs/index.md)

## Citation

[CITATION.cff](./CITATION.cff)

## License

[MIT](./LICENSE)
