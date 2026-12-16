# Awesome-Data-Quality-Cleansing

## Top Data Quality & Cleansing Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Automated Data Profiling, Schema & Anomaly Validation, Entity Deduplication & Fuzzy Matching, Interactive Data Wrangling & Pipeline Circuit-Breakers*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Quality & Cleansing**. These tools profile messy datasets, enforce declarative schema and freshness assertions, detect statistical anomalies before bad data reaches downstream dashboards or ML models, standardize addresses and phone numbers, and deduplicate fuzzy entity records.



**Examples** include Oracle Enterprise Data Quality (EDQ), Talend Data Quality (Qlik), Informatica Data Quality, Ataccama ONE, Monte Carlo, Soda Cloud, Great Expectations Cloud, OpenRefine, Trifacta (Alteryx Designer Cloud), and Validity DemandTools (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for declarative data quality & pipeline validation (`Great Expectations`, `Soda Core`, `Elementary`, `Pandera`, `PyDeequ`), interactive data wrangling & cleansing (`OpenRefine`, `DataPrep`), probabilistic deduplication & record linkage (`Splink`, `Zingg`, `dedupe`, `Record Linkage Toolkit`), and international address/contact standardization (`libpostal`, `phonenumbers`) — ideal for data engineers, analytics engineers, and data stewards building sovereign data quality stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Free Trial Limits |
| --- | --- | --- | --- |
| **[Informatica Cloud Data Quality (IDMC)](https://informatica.com)** | AI-powered enterprise data quality and cleansing suite providing automated profiling, standardization rules, address verification, and duplicate record consolidation across hybrid clouds. | ~$100,000+/year (IPU consumption-based enterprise bundles) | 30-day free trial (sandbox meter/capacity caps; non-production PoC use only) |
| **[Talend Data Quality (by Qlik)](https://talend.com)** | Comprehensive data integrity and cleansing platform combining visual data preparation, Trust Score health metrics, semantic pattern matching, and real-time API validation. | ~$10,000–$12,000+/year (Qlik Talend Cloud Premium tier required for Data Quality) | 14-day free trial (no credit card; sandbox volume limits; data retained 30 days post-trial) |
| **[Ataccama ONE](https://ataccama.com)** | AI-driven data quality, master data management (MDM), and governance fabric automating anomaly detection, rule generation, and self-healing data pipelines. | ~$90,000–$130,000+/year (Essential/Professional/Enterprise tiers) | No self-serve free trial; guided PoC/demo scoped to internal data |
| **[Oracle Enterprise Data Quality (EDQ)](https://oracle.com)** | Enterprise data profiling, parsing, standardization, and match-and-merge cleansing platform built for customer/supplier mastering and regulatory compliance. | ~$50,000–$100,000/processor (or ~$900–$1,000+/Named User Plus) | No free tier or self-serve trial; sales-led PoC/evaluation license only |
| **[Monte Carlo](https://montecarlodata.com)** | End-to-end Data + AI Observability platform detecting freshness, volume, schema, and distribution anomalies automatically across cloud warehouses and lakes. | ~$50,000+/year (Monte Carlo Credits consumption model) | No free tier or self-serve trial; 2–4 week guided PoC on limited tables |
| **[Soda Cloud](https://soda.io)** | Collaborative data quality platform pairing human-readable SodaCL validation rules with machine-learning anomaly detection and self-service incident workflows. | $750/month (Team plan, ~20 production datasets, unlimited users) | Free Forever ($0/month): up to 3 production datasets/month, unlimited users; 14-day Team trial |
| **[Great Expectations Cloud (GX Cloud)](https://greatexpectations.io)** | Managed collaborative data quality platform built atop open-source Great Expectations for authoring, scheduling, and sharing automated data validation suites. | Sunset/Shut down (previously custom Team/Enterprise pricing) | Managed SaaS shut down (previously 5 Data Assets, 3 users); OSS GX Core is free forever |
| **[Alteryx Designer Cloud (formerly Trifacta)](https://alteryx.com)** | Intelligent visual data wrangling and preparation cloud helping analysts clean, structure, and enrich messy datasets with AI-suggested transformations. | $250/user/month ($3,000/user/year, Starter edition, 0 automation runs) | 30-day free trial (no credit card; up to 10 invited users; Enterprise features, no prod scheduling) |
| **[Validity DemandTools](https://validity.com)** | CRM data quality and cleansing suite engineered for Salesforce and Microsoft Dynamics teams to deduplicate, standardize, mass-update, and verify customer records. | ~$2.67–$11/month (Elements/entry packages; full suites custom per CRM seats) | DemandTools Free/Elements tier (basic import/export/delete only); trials allow Sandbox execution but block Production commits |
| **[Elementary Cloud](https://elementary-data.com)** | dbt-native data observability and quality platform uniting automated volume/freshness/distribution anomaly tests with column-level lineage and Slack alerts. | ~$650–$1,600+/month (historical starting tiers; now custom quote by seats & tables) | 30-day free trial (all core features, no seat/table caps); OSS dbt package is free forever |



## Open-Source GitHub Projects



- **[Great Expectations (GX Core)](https://github.com)**  

  The most widely adopted open-source Python framework for defining, validating, and documenting data quality assertions ("Expectations") across pandas, Spark, and SQL warehouses.



- **[OpenRefine](https://github.com)**  

  Powerful, desktop-and-browser open-source workbench for exploring, cleaning, transforming, and reconciling messy tabular data using GREL expressions and clustering algorithms.



- **[Soda Core](https://github.com)**  

  Open-source Python library and CLI using human-readable YAML (`SodaCL`) to run automated data quality checks, schema validations, and freshness rules across SQL engines.



- **[Elementary (dbt Package & CLI)](https://github.com)**  

  Open-source dbt-native data observability toolkit capturing dbt artifacts, running statistical anomaly tests, and generating interactive HTML and Slack quality reports.



- **[Pandera](https://github.com)**  

  Expressive, type-safe open-source Python library for runtime schema and statistical validation of pandas, Polars, Dask, and PySpark DataFrames via clean decorators.



- **[Splink (UK Ministry of Justice)](https://github.com)**  

  High-speed open-source probabilistic record linkage and entity deduplication library capable of deduplicating millions of messy customer/entity records using Fellegi-Sunter models.



- **[Zingg](https://github.com)**  

  Open-source machine-learning entity resolution and master data deduplication engine built on Apache Spark for matching, linking, and cleansing records across silos.



- **[PyDeequ (AWS)](https://github.com)**  

  Open-source Python and Apache Spark library created by AWS for running scalable unit tests, constraint verification, and metric profiling on billion-row data lake tables.



- **[dedupe](https://github.com)**  

  Python library leveraging active machine learning to perform fuzzy matching, record deduplication, and entity resolution on structured spreadsheets and databases.



- **[libpostal](https://github.com)**  

  Fast, statistical NLP C library (with Python/Node/Go bindings) trained on OpenStreetMap data for parsing and normalizing international street addresses worldwide.



- **[phonenumbers (Google libphonenumber port)](https://github.com)**  

  Standard open-source library for parsing, formatting, validating, and standardizing international telephone numbers into E.164 format.



- **[YData Profiling](https://github.com)**  

  Popular open-source automated exploratory data analysis (EDA) and data quality profiling toolkit generating rich statistical HTML/JSON reports in one line of Python.



- **[OpenMetadata](https://github.com)**  

  Unified open-source metadata repository featuring a native no-code Data Quality profiler, test-suite runner, and table-health dashboards.



- **[Cleanlab](https://github.com)**  

  Data-centric AI open-source library automatically finding label errors, outliers, near-duplicates, and corrupted samples inside machine learning and NLP/vision datasets.



- **[Data-diff / Recce](https://github.com)**  

  Open-source data validation and PR impact-review toolkit for dbt projects comparing row counts, schema diffs, and value distributions between dev and prod branches.



- **[DataPrep](https://github.com)**  

  Open-source Python library accelerating exploratory data profiling, regex cleaning, and standardization (`clean_email`, `clean_country`, `clean_date`) on pandas and Dask DataFrames.



- **[dbt-expectations (Calogica / Metaplane)](https://github.com)**  

  Essential open-source dbt package bringing Great Expectations-style statistical, regex, and multi-column validation tests directly into SQL transformation pipelines.



- **[Data Contracts CLI (`datacontract-cli`)](https://github.com)**  

  Open-source CLI for defining, linting, and enforcing YAML data contracts covering schema types, quality SLAs, and freshness rules in CI/CD pipelines.



### Additional Strong Open-Source Options



- **[Pydantic](https://github.com)** for fast Rust-backed runtime schema validation, type coercion, and cleansing of incoming JSON/API payloads in Python.

- **[RapidFuzz](https://github.com)** for ultra-fast C++/Python Levenshtein, Jaro-Winkler, and token-sort fuzzy string matching in cleansing pipelines.

- **[Apache Griffin](https://github.com)** for distributed big-data quality measurement across Apache Spark and Hadoop batch/streaming datasets.

- **[dbt Core](https://github.com)** and **[SQLMesh](https://github.com)** for building reusable SQL cleansing, deduplication (`qualify row_number()`), and standardization staging models.

- Many community **Airflow / Dagster Write-Audit-Publish (WAP)** templates using **Apache Iceberg / LakeFS** to quarantine failing data batches before promoting them to production tables.



**Frameworks for building custom systems**: Combine **Great Expectations / Soda Core / Pandera** (automated quality assertions), **OpenRefine** (interactive ad-hoc cleansing), **Splink + libpostal + phonenumbers** (deduplication & contact normalization), **OpenMetadata** (data quality dashboards), and **Dagster / Airflow** (Write-Audit-Publish circuit-breakers) for a sovereign Data Quality & Cleansing stack.



## How to Contribute



1. Fork the repo.
