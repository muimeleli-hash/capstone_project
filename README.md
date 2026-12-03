# Customer 360 Data Engineering Pipeline

An end-to-end data engineering project that turns customer activity extracts into a cleaned, analysis-ready PostgreSQL warehouse. The pipeline is built with Python, PostgreSQL, and Apache Airflow, with SQL analyses organized around customer, product, transaction, and CRM questions.

![Python](https://img.shields.io/badge/Python-ETL%20%26%20Airflow%20DAG-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-PostgreSQL%20queries-4169E1?logo=postgresql&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-Configuration-CB171E?logo=yaml&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-Run%20commands-4EAA25?logo=gnubash&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-Documentation-000000?logo=markdown&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-Orchestration-017CEE?logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Local%20environment-2496ED?logo=docker&logoColor=white)

## Project at a glance

- **Ingestion:** Load a CSV activity extract into a raw PostgreSQL staging table.
- **Transformation:** Standardize text, email addresses, phone numbers, dates, numeric fields, and resolution flags; remove exact duplicate rows.
- **Warehouse:** Build customer, account, date, event, channel, and transaction-type dimensions and an activity fact table.
- **Orchestration:** Run the pipeline as a sequence of Airflow tasks or execute it directly with Python.
- **Analytics:** Explore the SQL analyses in [`business_analytics/`](business_analytics/).

For the detailed project report, see [Customer 360 project documentation](docs/customer360-project-documentation.pdf).

## Architecture

The pipeline uses Bronze, Silver, and Gold layers:

1. **Bronze (`stg.stg_activity_extract`)** — raw CSV rows are loaded as text.
2. **Silver (`stg.stg_dim_*`, `stg.stg_fact_activity`)** — values are cleaned and typed, and the staging dimensions and fact are rebuilt from the current extract.
3. **Gold (`dwh.dim_*`, `dwh.fct_activity`)** — dimension tables and the activity fact are loaded for analysis. The fact load includes records with a valid event date.
4. **Validation** — the standalone ETL reports row counts for staging and warehouse tables.

### End-to-end pipeline

The pipeline can be started manually from the command line or triggered/scheduled by Airflow. Each arrow represents the order of execution:

```mermaid
flowchart LR
    CSV["activity_extract.csv<br/>project root or data/raw/"]
    CLI["Standalone run<br/>python scripts/customer360.py"]
    AIRFLOW["Airflow trigger<br/>manual or scheduled at 08:00"]
    DAG["customer360_etl_pipeline"]
    SCHEMA["1. Create schemas<br/>and tables"]
    BRONZE["2. Bronze<br/>Load CSV to raw staging"]
    CLEAN["3. Clean and deduplicate<br/>Normalize values; write Parquet"]
    SILVER["4. Silver<br/>Rebuild typed staging dimensions and fact"]
    GOLD["5. Gold<br/>Load warehouse dimensions and fact"]
    CHECK["Standalone validation<br/>Report table row counts"]
    ANALYTICS["Business analytics<br/>SQL queries and segmentation"]

    CSV --> BRONZE
    CLI --> SCHEMA
    AIRFLOW --> DAG --> SCHEMA
    SCHEMA --> BRONZE --> CLEAN --> SILVER --> GOLD
    GOLD --> CHECK
    GOLD --> ANALYTICS

    subgraph POSTGRES["PostgreSQL"]
        BRONZE
        SILVER
        GOLD
    end
```

In Airflow, the first four processing stages map to the tasks `run_sql_script`, `load_csv_to_staging`, `clean_staging`, and `load_to_dwh`. The standalone script additionally runs pipeline validation and prints row counts. The Airflow UI provides task states and per-task logs; see [Run with Docker Compose and Airflow](#run-with-docker-compose-and-airflow).

The warehouse is a star schema. Each fact row represents a cleaned, non-duplicate source activity with an event date. The fact links to six dimensions; account records also relate to customers through `client_number`.

```mermaid
erDiagram
    DIM_CUSTOMER ||--o{ FCT_ACTIVITY : "customer_key"
    DIM_ACCOUNT ||--o{ FCT_ACTIVITY : "account_key"
    DIM_DATE ||--o{ FCT_ACTIVITY : "date_key"
    DIM_EVENT ||--o{ FCT_ACTIVITY : "event_key"
    DIM_CHANNEL ||--o{ FCT_ACTIVITY : "channel_key"
    DIM_TRANSACTION_TYPE ||--o{ FCT_ACTIVITY : "transaction_type_key"
    DIM_CUSTOMER ||--o{ DIM_ACCOUNT : "client_number"

    DIM_CUSTOMER {
        int customer_key PK
        string client_number UK
        string full_name
        string email
        string mobile_number
        date date_of_birth
        string province
        string city
        date signup_date
    }
    DIM_ACCOUNT {
        int account_key PK
        string account_number UK
        string client_number FK
        string product_type
        string account_status
        decimal credit_limit
        decimal loan_amount
        decimal account_balance
    }
    DIM_DATE {
        int date_key PK
        date full_date UK
        int year
        int month
        int quarter
    }
    DIM_EVENT {
        int event_key PK
        string event_type
        string interaction_type
    }
    DIM_CHANNEL {
        int channel_key PK
        string channel_name UK
    }
    DIM_TRANSACTION_TYPE {
        int transaction_type_key PK
        string transaction_type UK
    }
    FCT_ACTIVITY {
        int activity_key PK
        int customer_key FK
        int account_key FK
        int date_key FK
        int event_key FK
        int channel_key FK
        int transaction_type_key FK
        timestamp event_date
        boolean resolved_flag
        decimal amount
        decimal credit_limit
        decimal loan_amount
        decimal account_balance
    }
```

The original [star-schema diagram](data%20modelling/Star%20schema/customer360_activity_extract.png) and [modelled activity extract](data%20modelling/activity_extract_data_modelling.csv) are also available in the repository. Table definitions are in [`scripts/Script-16.sql.sql`](scripts/Script-16.sql.sql).

## Languages and tools

| Logo | Language or tool | How it is used |
|---|---|---|
| ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) | **Python 3.10+** | ETL logic, data cleaning, database loading, and the Airflow DAG (`scripts/customer360.py`, `dags/customer360_dag.py`). |
| ![SQL](https://img.shields.io/badge/SQL-4169E1?logo=postgresql&logoColor=white) | **SQL (PostgreSQL)** | Schema/table definitions, warehouse operations, and business analytics (`scripts/Script-16.sql.sql`, `business_analytics/`). |
| ![YAML](https://img.shields.io/badge/YAML-CB171E?logo=yaml&logoColor=white) | **YAML** | Docker Compose service configuration (`plugins/docker-compose.yaml`, `airflow-docker/docker-compose.yaml`). |
| ![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white) | **Bash** | Shell commands for environment setup and pipeline execution. |
| ![Markdown](https://img.shields.io/badge/Markdown-000000?logo=markdown&logoColor=white) | **Markdown** | Project and setup documentation (`README.md`). |
| ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) | **PostgreSQL 15** | Relational database for Bronze/Silver staging and the Gold warehouse. |
| ![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?logo=apacheairflow&logoColor=white) | **Apache Airflow 2.9.0** | Scheduling and monitoring the ETL DAG in the local Compose setup. |
| ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) | **Docker Compose** | Running the local Airflow and PostgreSQL services. |

## Requirements

- Python 3.10+
- PostgreSQL 15+
- PostgreSQL client tools (`psql`) on `PATH` for the standalone pipeline
- Docker and Docker Compose for the containerized setup

Install Docker Desktop or another Docker Compose distribution if you plan to use the containerized setup.

## Run locally

### 1. Install Python dependencies

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 2. Start PostgreSQL and configure the connection

Start a local PostgreSQL 15+ server. The pipeline defaults to `localhost:5432`, database `customer360_db`, user `postgres`, and password `4462`. Set environment variables to match your local PostgreSQL configuration:

```bash
export DB_HOST=localhost
export DB_PORT=5432
export DB_NAME=customer360_db
export DB_USER=postgres
export DB_PASSWORD='<your-local-postgres-password>'
```

The database user must be able to connect to the `postgres` database and create the project database if it does not exist, as well as create schemas and tables within it.

### 3. Run the ETL

The loader checks for `activity_extract.csv` in the repository root first, then in `data/raw/`. Run:

```bash
python scripts/customer360.py
```

The script creates the database if needed, applies the SQL in [`scripts/Script-16.sql.sql`](scripts/Script-16.sql.sql), loads and cleans the source data, populates the warehouse, and reports table counts.

## Run with Docker Compose and Airflow

The development Compose stack is defined in [`plugins/docker-compose.yaml`](plugins/docker-compose.yaml). From the repository root, start it with:

```bash
docker compose -f plugins/docker-compose.yaml up --build
```

When the services are ready:

1. Open the Airflow UI at [http://localhost:8081](http://localhost:8081).
2. Sign in with the local development account `admin` / `admin`.
3. Find and trigger the `customer360_etl_pipeline` DAG. The DAG is configured to run daily at 08:00 (Airflow's configured timezone).
4. Follow the task logs in Airflow to check each stage.

The Compose stack publishes PostgreSQL on host port `5433` and Airflow on port `8081`. The containers communicate with PostgreSQL on port `5432`. Stop the services with:

```bash
docker compose -f plugins/docker-compose.yaml down
```

To also delete the local PostgreSQL volume and its data:

```bash
docker compose -f plugins/docker-compose.yaml down -v
```

> **Development configuration only:** the Compose file contains hard-coded demo credentials and exposes local service ports. Do not expose this stack to an untrusted network or use these settings in production. Replace the credentials and configure secrets management before adapting it for a shared environment.

## Airflow task flow

The DAG in [`dags/customer360_dag.py`](dags/customer360_dag.py) runs these tasks in order:

1. `run_sql_script` — create the staging and warehouse schemas and tables.
2. `load_csv_to_staging` — load the activity extract into the Bronze staging table.
3. `clean_staging` — clean and deduplicate rows, then write a temporary Parquet file.
4. `load_to_dwh` — populate Silver tables and load the Gold dimensions and fact.

The DAG is scheduled daily at 08:00 with catchup disabled and one retry per task.

## Analytics

SQL analyses in [`business_analytics/`](business_analytics/) cover:

- Customer distribution, age, signup trends, and data quality
- Product holdings, balances, cross-sell opportunities, and credit utilization
- Transaction value, channel comparisons, active customers, and top customers
- CRM interaction volume, channel usage, and resolution rates
- Customer value tiers, lifecycle, retention, and CRM-to-transaction analysis
- Transaction anomaly exploration

## Repository layout

```text
.
├── business_analytics/       SQL analyses by business domain
├── dags/                     Airflow DAG
├── data/raw/                 Source activity extract
├── data modelling/           Modelled extract and star-schema diagram
├── docs/                     Project report
├── plugins/                  Local Airflow and PostgreSQL Compose stack
├── scripts/                  Python ETL and warehouse DDL
├── requirements.txt          Python dependencies
└── README.md                 Project guide
```

## Data privacy

The source extract contains personal-data-shaped columns, including names, contact details, and dates of birth, and the CSV is tracked in this repository. Before distributing the project publicly or using real data, verify that the extract is synthetic or appropriately anonymized and that you are authorized to share it. Never add production credentials or real customer data to source control.

## License

This project is distributed under the [MIT License](LICENSE).
