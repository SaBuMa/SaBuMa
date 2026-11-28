<h1 align="center">Hi, I'm Santiago Burgos 👋</h1>
<h3 align="center">Data Engineer · Electronics Engineer (FPGA & Digital Design) · Bogotá, Colombia</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/santiagoburgosm"><img src="https://img.shields.io/badge/LinkedIn-santiagoburgosm-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/English-C1%20(IELTS)-1F3864" alt="English C1">
  <img src="https://img.shields.io/badge/Español-Native-1F3864" alt="Spanish native">
</p>

I work on two sides of the stack: **data pipelines** and **digital hardware**. Whether it's a Spark job or an FPGA design, I care about the same thing: results that are **verified, not just run**. In data, every project here reconciles its row counts, cross-checks results with an independent method and runs its tests in CI. In hardware, my thesis design was validated on the FPGA itself with a logic analyzer.

- 🔎 **Professional background:** nearly two years in production data work, including seven months querying **Amazon Redshift** and **Amazon Athena** over a high-volume IoT telemetry platform, investigating data discrepancies to root cause and documenting them for the team.
- 🛠️ **Building now:** a cloud pipeline on **BigQuery + dbt** (Olist e-commerce data): Python ingestion with tests, dbt sources with freshness checks, and staging models.
- 📚 **Completing:** the IBM Data Engineering Professional Certificate (SQL, ETL/ELT, warehousing, NoSQL, Spark, Airflow, Kafka).
- ⚡ **Hardware:** BEng in Electronics Engineering (Pontificia Universidad Javeriana), honorable-mention thesis on a RISC-V processor debugger on FPGA, plus continued study in FPGA design and VLSI CAD (details [below](#-hardware--digital-design)).

---

## 🧰 Tech Stack

**Data platforms**
![Amazon Redshift](https://img.shields.io/badge/Amazon%20Redshift-8C4FFF?logo=amazonredshift&logoColor=white)
![Amazon Athena](https://img.shields.io/badge/Amazon%20Athena-232F3E?logo=amazonwebservices&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?logo=googlebigquery&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?logo=dbt&logoColor=white)

**Pipelines & processing**
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?logo=apacheairflow&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)
![Apache Spark](https://img.shields.io/badge/PySpark%20%26%20Spark%20ML-E25A1C?logo=apachespark&logoColor=white)
![Parquet](https://img.shields.io/badge/Parquet-50ABF1?logo=apache&logoColor=white)

**Databases**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Apache Cassandra](https://img.shields.io/badge/Apache%20Cassandra-1287B1?logo=apachecassandra&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

**Languages & tooling**
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?logo=postgresql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

**BI**
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?logo=looker&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![IBM Cognos](https://img.shields.io/badge/IBM%20Cognos-052FAD?logo=ibm&logoColor=white)

---

## 🚀 Featured Projects

| Project | What it does | Stack |
|---|---|---|
| [**spark-ml-airfoil-noise-pipeline**](https://github.com/SaBuMa/spark-ml-airfoil-noise-pipeline) | Cleans a messy CSV into Parquet with full row reconciliation, trains a leakage-free Spark ML pipeline predicting airfoil noise in dB, and proves the saved model reproduces every prediction | PySpark, Spark ML, Parquet, pytest, CI |
| [**toll-data-etl-airflow**](https://github.com/SaBuMa/toll-data-etl-airflow) | Airflow DAG that collects toll data in three file formats (CSV, TSV, fixed-width), cleans and consolidates it; rebuilt with PythonOperator in [toll-data-etl-python-operator](https://github.com/SaBuMa/toll-data-etl-python-operator) | Airflow, Python, pandas, Bash |
| [**toll-traffic-streaming-kafka**](https://github.com/SaBuMa/toll-traffic-streaming-kafka) | Streaming pipeline carrying toll events through Kafka into MySQL, with tested parsing and validation | Kafka, Python, MySQL, CI |
| [**pyspark-employee-analytics**](https://github.com/SaBuMa/pyspark-employee-analytics) | PySpark DataFrames and Spark SQL analysis with every result cross-checked against an independent Python recomputation | PySpark, Spark SQL, pytest, CI |
| [**nosql-mongodb-cassandra-pipeline**](https://github.com/SaBuMa/nosql-mongodb-cassandra-pipeline) | Data moved from MongoDB to Cassandra, reconciled across both systems, with a report of 6 data quality issues | MongoDB, Cassandra, Python, CI |
| [**waste-management-data-warehouse**](https://github.com/SaBuMa/waste-management-data-warehouse) | Star-schema warehouse loading 106,400 trips, with GROUPING SETS, ROLLUP, CUBE and a materialized view | PostgreSQL, dimensional modeling |

More: [BI dashboards in Cognos & Looker Studio](https://github.com/SaBuMa/bi-dashboards-cognos-looker) · [coffee shop RDBMS design](https://github.com/SaBuMa/coffee-shop-rdbms-project) · [Chicago data SQL analysis](https://github.com/SaBuMa/chicago-data-sql-analysis) · [ETL with web scraping](https://github.com/SaBuMa/ETL-largest-banks-python) · [Bash backup script](https://github.com/SaBuMa/linux-backup-script)

---

## 🔌 Hardware & Digital Design

![VHDL](https://img.shields.io/badge/VHDL-6E4C9F)
![Verilog](https://img.shields.io/badge/Verilog-6E4C9F)
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-learning-9C7FD1)
![Intel Quartus](https://img.shields.io/badge/Intel%20Quartus-0071C5?logo=intel&logoColor=white)
![FPGA](https://img.shields.io/badge/FPGA-DE2--115%20%7C%20DE10--Lite-0071C5?logo=intel&logoColor=white)
![RISC-V](https://img.shields.io/badge/RISC--V-RV32I-283272?logo=riscv&logoColor=white)

**Thesis (honorable mention):** hardware modules of a **debugger for a RISC-V RV32I processor**, written in VHDL with Intel Quartus: a UART transport link to the host and a breakpoints block, implemented on a **DE2-115 FPGA** and validated with an **Agilent 16802A logic analyzer**.

```
Host PC ──UART──► [ debug transport ] ──► [ breakpoints block ] ──► RV32I core on DE2-115
                                                          probed with a logic analyzer ◄──┘
```

**Other projects:** a VHDL-based processor · an FPGA design portfolio on the DE10-Lite · Pong on an FPGA with VGA output.

**Continued study:**
- FPGA Design for Embedded Systems Specialization · University of Colorado Boulder
- VLSI CAD Part I: Logic and Part II: Layout · University of Illinois Urbana-Champaign
- Verilog HDL (Basics & Advanced) · Intel

**Up next:** a five-stage pipelined **RV32I core in SystemVerilog** with hazard detection, forwarding and a self-checking testbench, on the way to SystemVerilog verification and UVM.

---

## ✅ How I Work

```
predict  ──►  run  ──►  cross-check with a second method  ──►  reconcile the totals  ──►  automate it in CI
```

- **Measure before cleaning, reconcile after:** every removed row is explained (e.g. 1522 − 19 duplicates − 4 nulls = 1499).
- **Two witnesses:** results recomputed independently, by hand in SQL or Spark, or in plain Python.
- **Idempotent by default:** overwrite modes, `IF NOT EXISTS`, explicit keys, so re-runs never duplicate data.
- **Documented decisions:** every repo has a README with design choices, a debugging log and the lessons learned.

---

<p align="center">📫 Open to Data Engineering opportunities · reach me on <a href="https://www.linkedin.com/in/santiagoburgosm">LinkedIn</a></p>
