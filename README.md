<p align="center">
  <img src="assets/banner.svg" alt="Awesome Data Quality & Cleansing Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Quality-Cleansing/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Data-Quality-Cleansing?style=social" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🧹 Awesome Data Quality & Cleansing

## 🏆 Top Data Quality, Data Cleansing & Data Observability Ecosystem

**Curated List of SaaS Data Quality Platforms & Open-Source GitHub Projects**  
*Automated Data Profiling, Schema & Anomaly Validation, Entity Deduplication & Fuzzy Matching, Interactive Data Wrangling & Pipeline Circuit-Breakers*  

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Quality, Data Cleansing, and Data Observability**. These tools profile messy datasets, enforce declarative schema and freshness assertions, detect statistical anomalies before bad data reaches downstream BI dashboards or AI/ML models, standardize international addresses and phone numbers, and deduplicate fuzzy entity records.

**Open-source emphasis**: Includes leading open-source projects for declarative data quality & pipeline validation (`Great Expectations`, `Soda Core`, `Elementary`, `Pandera`, `PyDeequ`, `DQOps`), interactive data wrangling & cleansing (`OpenRefine`, `DataPrep`, `ydata-profiling`), probabilistic deduplication & record linkage (`Splink`, `Zingg`, `dedupe`, `Record Linkage Toolkit`, `RapidFuzz`), and international address/contact standardization (`libpostal`, `phonenumbers`).

Contributions welcome! Open a PR to add or update entries.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **data quality software market** is estimated at **$2.8 billion to $3.5 billion in 2026** (up from ~$2.6B–$2.8B in 2025), driven by cloud warehouse migrations, stricter data privacy regulations, and surging demand for clean, AI-ready training and RAG datasets.

The sector is **moderately fragmented with ongoing consolidation**: while legacy enterprise giants (Oracle, Informatica, IBM, SAP) and well-funded cloud-native observability/MDM vendors capture large enterprise budgets, a vibrant ecosystem of specialized SaaS tools and open-source frameworks continues to thrive across niche workflows.

---

## ☁️ SaaS / Hosted Platforms

*Sorted descending by company size (annual revenue / valuation).*

| Platform | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Free Trial Limits |
| --- | --- | --- | --- | --- |
| **[Oracle Enterprise Data Quality (EDQ)](https://oracle.com)** | Enterprise data profiling, parsing, standardization, and match-and-merge cleansing platform built for customer/supplier mastering and regulatory compliance. | ~$53B+ annual revenue (Oracle Corp.) | ~$50,000–$100,000/processor (or ~$900–$1,000+/Named User Plus) | No free tier or self-serve trial; sales-led PoC/evaluation license only |
| **[Informatica Cloud Data Quality (IDMC)](https://informatica.com)** | AI-powered enterprise data quality and cleansing suite providing automated profiling, standardization rules, address verification, and duplicate record consolidation across hybrid clouds. | ~$1.6B annual revenue (~$8B Salesforce acquisition) | ~$100,000+/year (IPU consumption-based enterprise bundles) | 30-day free trial (sandbox meter/capacity caps; non-production PoC use only) |
| **[Talend Data Quality (by Qlik)](https://talend.com)** | Comprehensive data integrity and cleansing platform combining visual data preparation, Trust Score health metrics, semantic pattern matching, and real-time API validation. | ~$1B+ annual revenue (Qlik) | ~$10,000–$12,000+/year (Qlik Talend Cloud Premium tier required for Data Quality) | 14-day free trial (no credit card; sandbox volume limits; data retained 30 days post-trial) |
| **[Alteryx Designer Cloud (formerly Trifacta)](https://alteryx.com)** | Intelligent visual data wrangling and preparation cloud helping analysts clean, structure, and enrich messy datasets with AI-suggested transformations. | ~$970M annual revenue (~$4.4B acquisition) | $250/user/month ($3,000/user/year, Starter edition, 0 automation runs) | 30-day free trial (no credit card; up to 10 invited users; Enterprise features, no prod scheduling) |
| **[Monte Carlo](https://montecarlodata.com)** | End-to-end Data + AI Observability platform detecting freshness, volume, schema, and distribution anomalies automatically across cloud warehouses and lakes. | ~$1.6B valuation | ~$50,000+/year (Monte Carlo Credits consumption model) | No free tier or self-serve trial; 2–4 week guided PoC on limited tables |
| **[Ataccama ONE](https://ataccama.com)** | AI-driven data quality, master data management (MDM), and governance fabric automating anomaly detection, rule generation, and self-healing data pipelines. | ~$150M+ funding / ~$200M+ valuation | ~$90,000–$130,000+/year (Essential/Professional/Enterprise tiers) | No self-serve free trial; guided PoC/demo scoped to internal data |
| **[Validity DemandTools](https://validity.com)** | CRM data quality and cleansing suite engineered for Salesforce and Microsoft Dynamics teams to deduplicate, standardize, mass-update, and verify customer records. | ~$100M+ annual revenue (PE-backed) | ~$2.67–$11/month (Elements/entry packages; full suites custom per CRM seats) | DemandTools Free/Elements tier (basic import/export/delete only); trials allow Sandbox execution but block Production commits |
| **[Elementary Cloud](https://elementary-data.com)** | dbt-native data observability and quality platform uniting automated volume/freshness/distribution anomaly tests with column-level lineage and Slack alerts. | ~$30M+ funding | ~$650–$1,600+/month (historical starting tiers; now custom quote by seats & tables) | 30-day free trial (all core features, no seat/table caps); OSS dbt package is free forever |
| **[Soda Cloud](https://soda.io)** | Collaborative data quality platform pairing human-readable SodaCL validation rules with machine-learning anomaly detection and self-service incident workflows. | ~$26M+ funding | $750/month (Team plan, ~20 production datasets, unlimited users) | Free Forever ($0/month): up to 3 production datasets/month, unlimited users; 14-day Team trial |
| **[Great Expectations Cloud (GX Cloud)](https://greatexpectations.io)** | Managed collaborative data quality platform built atop open-source Great Expectations for authoring, scheduling, and sharing automated data validation suites. | Sunset (previously ~$65M+ funding) | Sunset/Shut down (previously custom Team/Enterprise pricing) | Managed SaaS shut down (previously 5 Data Assets, 3 users); OSS GX Core is free forever |

---

## 🛠️ Open-Source GitHub Projects

*Sorted descending by GitHub Stars_Count.*

- **[Pydantic](https://github.com/pydantic/pydantic)** [![GitHub_Stars](https://img.shields.io/github/stars/pydantic/pydantic?style=social&color=white)](https://github.com/pydantic/pydantic/stargazers)  
  Fast Rust-backed runtime schema validation, type coercion, and cleansing of incoming JSON/API payloads and Python data structures.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata, data quality, and observability platform with built-in data profiling, no-code quality tests, and column-level lineage.

- **[dbt Core](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Industry-standard SQL transformation framework with built-in schema tests (`unique`, `not_null`, `accepted_values`, `relationships`) for warehouse data quality.

- **[ydata-profiling](https://github.com/ydataai/ydata-profiling)** [![GitHub_Stars](https://img.shields.io/github/stars/ydataai/ydata-profiling?style=social&color=white)](https://github.com/ydataai/ydata-profiling/stargazers)  
  One-line exploratory data analysis and quality profiling for pandas and Spark DataFrames, detecting missingness, duplicates, skewness, and alerts.

- **[OpenRefine](https://github.com/OpenRefine/OpenRefine)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenRefine/OpenRefine?style=social&color=white)](https://github.com/OpenRefine/OpenRefine/stargazers)  
  Powerful desktop-and-browser open-source workbench for exploring, cleaning, transforming, and reconciling messy tabular data using GREL expressions and clustering algorithms.

- **[Great Expectations (GX Core)](https://github.com/great-expectations/great_expectations)** [![GitHub_Stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Widely adopted open-source Python framework for defining, validating, and documenting data quality assertions ("Expectations") across pandas, Spark, and SQL warehouses.

- **[libpostal](https://github.com/openvenues/libpostal)** [![GitHub_Stars](https://img.shields.io/github/stars/openvenues/libpostal?style=social&color=white)](https://github.com/openvenues/libpostal/stargazers)  
  Fast C library using statistical NLP trained on OpenStreetMap data for parsing and normalizing international street addresses.

- **[Pandera](https://github.com/unionai-oss/pandera)** [![GitHub_Stars](https://img.shields.io/github/stars/unionai-oss/pandera?style=social&color=white)](https://github.com/unionai-oss/pandera/stargazers)  
  Expressive, type-safe open-source Python library for runtime schema and statistical validation of pandas, Polars, Dask, and PySpark DataFrames.

- **[dedupe](https://github.com/dedupeio/dedupe)** [![GitHub_Stars](https://img.shields.io/github/stars/dedupeio/dedupe?style=social&color=white)](https://github.com/dedupeio/dedupe/stargazers)  
  Open-source Python library using active machine learning to perform fuzzy matching, record deduplication, and entity resolution on structured datasets.

- **[RapidFuzz](https://github.com/rapidfuzz/RapidFuzz)** [![GitHub_Stars](https://img.shields.io/github/stars/rapidfuzz/RapidFuzz?style=social&color=white)](https://github.com/rapidfuzz/RapidFuzz/stargazers)  
  Ultra-fast C++/Python Levenshtein, Jaro-Winkler, and token-sort fuzzy string matching library for high-throughput cleansing pipelines.

- **[phonenumbers](https://github.com/daviddrysdale/python-phonenumbers)** [![GitHub_Stars](https://img.shields.io/github/stars/daviddrysdale/python-phonenumbers?style=social&color=white)](https://github.com/daviddrysdale/python-phonenumbers/stargazers)  
  Python port of Google's `libphonenumber` for parsing, formatting, and validating international phone numbers in customer datasets.

- **[SQLMesh](https://github.com/TobikoData/sqlmesh)** [![GitHub_Stars](https://img.shields.io/github/stars/TobikoData/sqlmesh?style=social&color=white)](https://github.com/TobikoData/sqlmesh/stargazers)  
  Next-generation SQL data transformation and virtual data environment framework with built-in unit tests, audits, and column-level lineage.

- **[Splink (UK Ministry of Justice)](https://github.com/moj-analytical-services/splink)** [![GitHub_Stars](https://img.shields.io/github/stars/moj-analytical-services/splink?style=social&color=white)](https://github.com/moj-analytical-services/splink/stargazers)  
  High-speed open-source probabilistic record linkage and entity deduplication library capable of deduplicating millions of records using Fellegi-Sunter models.

- **[Soda Core](https://github.com/sodadata/soda-core)** [![GitHub_Stars](https://img.shields.io/github/stars/sodadata/soda-core?style=social&color=white)](https://github.com/sodadata/soda-core/stargazers)  
  Open-source Python library and CLI using human-readable YAML (`SodaCL`) to run automated data quality checks, schema validations, and freshness rules across SQL engines.

- **[Elementary (dbt Package & CLI)](https://github.com/elementary-data/elementary)** [![GitHub_Stars](https://img.shields.io/github/stars/elementary-data/elementary?style=social&color=white)](https://github.com/elementary-data/elementary/stargazers)  
  Open-source dbt-native data observability toolkit capturing dbt artifacts, running statistical anomaly tests, and generating interactive HTML and Slack quality reports.

- **[DataPrep](https://github.com/sfu-db/dataprep)** [![GitHub_Stars](https://img.shields.io/github/stars/sfu-db/dataprep?style=social&color=white)](https://github.com/sfu-db/dataprep/stargazers)  
  Open-source Python library accelerating exploratory data profiling, regex cleaning, and standardization (`clean_email`, `clean_country`, `clean_date`) on pandas and Dask DataFrames.

- **[Zingg](https://github.com/zinggAI/zingg)** [![GitHub_Stars](https://img.shields.io/github/stars/zinggAI/zingg?style=social&color=white)](https://github.com/zinggAI/zingg/stargazers)  
  Open-source machine-learning entity resolution and master data deduplication engine built on Apache Spark for matching, linking, and cleansing records across silos.

- **[Apache Griffin](https://github.com/apache/griffin)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/griffin?style=social&color=white)](https://github.com/apache/griffin/stargazers)  
  Distributed big-data quality measurement solution across Apache Spark and Hadoop batch and streaming datasets.

- **[Data Contracts CLI (`datacontract-cli`)](https://github.com/datacontract/datacontract-cli)** [![GitHub_Stars](https://img.shields.io/github/stars/datacontract/datacontract-cli?style=social&color=white)](https://github.com/datacontract/datacontract-cli/stargazers)  
  Open-source CLI for defining, linting, and enforcing YAML data contracts covering schema types, quality SLAs, and freshness rules in CI/CD pipelines.

- **[Record Linkage Toolkit](https://github.com/J535D165/recordlinkage)** [![GitHub_Stars](https://img.shields.io/github/stars/J535D165/recordlinkage?style=social&color=white)](https://github.com/J535D165/recordlinkage/stargazers)  
  Python toolkit for linking records within or between data sources using indexing, string similarity comparison, and classification algorithms.

- **[PyDeequ (AWS)](https://github.com/awslabs/python-deequ)** [![GitHub_Stars](https://img.shields.io/github/stars/awslabs/python-deequ?style=social&color=white)](https://github.com/awslabs/python-deequ/stargazers)  
  Open-source Python and Apache Spark library created by AWS for running scalable unit tests, constraint verification, and metric profiling on billion-row data lake tables.

- **[DQOps](https://github.com/dqops/dqo)** [![GitHub_Stars](https://img.shields.io/github/stars/dqops/dqo?style=social&color=white)](https://github.com/dqops/dqo/stargazers)  
  Open-source data quality platform with 140+ built-in data quality checks, anomaly detection, and YAML-driven rule management for cloud data warehouses.

- **[dbt-expectations](https://github.com/metaplane/dbt-expectations)** [![GitHub_Stars](https://img.shields.io/github/stars/metaplane/dbt-expectations?style=social&color=white)](https://github.com/metaplane/dbt-expectations/stargazers)  
  Essential open-source dbt package bringing Great Expectations-style statistical, regex, and multi-column validation tests directly into SQL transformation pipelines.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add or update an entry (keep descriptions factual, link to official sites/repos, and maintain sorting).
3. Open a Pull Request.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Quality-Cleansing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Quality-Cleansing&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data Quality & Cleansing**! If you found this curated list helpful:
- ⭐ **Star** this repository
- 🍴 **Fork** it for your own data engineering stack
- 📢 **Share** it with your team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
