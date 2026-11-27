# PRIORIS — Cyber Risk Prioritization using Big Data

PRIORIS is our Big Data capstone project. The idea is to use vulnerability information from sources such as NVD and CISA, along with software inventory data, to identify and prioritize possible risks in an organization's assets.

We are using Python and PySpark for data processing, and the project also includes a local Streamlit dashboard to explore the results.

> **Note:** The asset inventories used in the experiments are synthetic. The project is a prototype and does not represent the confirmed vulnerabilities of a real organization.

## What the project does

- Downloads and stores vulnerability data from NVD and the CISA Known Exploited Vulnerabilities (KEV) catalog.
- Keeps raw data, processed records, and manifests so the snapshots can be traced.
- Uses PySpark for the initial CVE data join.
- Matches software inventory CPEs against NVD vulnerability configurations.
- Keeps track of confirmed candidate matches, unsupported comparisons, missing configuration information, and cases that need manual review.
- Includes a synthetic risk-scoring experiment.
- Provides a Streamlit dashboard for viewing risk-related information and analyzing an uploaded inventory locally.

## My contribution

I worked on the **CPE Dictionary 2.0 and CPE Match 2.0 data-processing pipeline**.

My work involved processing the CPE data and supporting the matching workflow that connects software inventory information with vulnerability-related product criteria. This is important because a CVE alone does not tell us whether a particular software installation is affected—the product and version information also need to be checked.

## Project workflow

The project has several parts:

1. **Data collection:** Download vulnerability information from NVD and CISA KEV and save the original data with a manifest.
2. **Data processing:** Convert the data into simplified formats that can be used by the pipeline.
3. **Initial join:** Use PySpark to join vulnerability records based on CVE IDs.
4. **Software and vulnerability matching:** Compare inventory CPEs with NVD configuration criteria.
5. **Risk-scoring experiment:** Apply a configurable scoring formula to eligible relationships in a synthetic inventory.
6. **Dashboard:** Explore the results and run a local analysis using uploaded asset and software inventory CSV files.

## Technologies used

- Python
- PySpark
- Pandas
- CPE 2.3
- NVD CVE data and CPE Match information
- CISA KEV
- Parquet
- Streamlit

## Matching and validation

The matcher evaluates software inventory information against the staged NVD vulnerability configurations. It also produces audit and coverage reports so that the results are not just a list of matches.

The output distinguishes between:

- Candidate matches evaluated using the available configuration
- Cases evaluated with no match
- Unsupported version comparisons
- Missing configuration data
- Cases that require manual review

Unsupported or unresolved cases are not treated as safe or automatically scored. A local match is only a candidate match based on the available data—it does not confirm that a real organization's asset is vulnerable.

The repository also includes golden-case validation for the matcher and separate experiments for NVD configuration enrichment and affected-product information.

## Risk-scoring experiment

The project includes a configurable scoring prototype using CVSS, KEV membership, asset criticality, and exposure.

The experiment uses synthetic assets and software installations. The values and rankings are meant to demonstrate the workflow, not to act as a calibrated risk model for a real organization.

The scoring pipeline also withholds relationships when required evidence is missing or when the matching result is unresolved.

## Dashboard

The local Streamlit dashboard has different modes for exploring the project:

- **Try Demo:** Explore the available demonstration data and reports.
- **Risk Intelligence:** View the generated risk-related summaries, rankings, distributions, and audit information.
- **Analyze My Data:** Upload asset and software inventory CSV files and run the matching and analysis locally against the staged data.

Uploaded inventories are processed locally by the application. The analysis does not make new NVD or CISA API calls, and it does not overwrite the existing project results.

## Running the project

The project was developed using Python and PySpark in a local environment.

### 1. Verify Spark

From the project root in PowerShell:

```powershell
.\.venv\Scripts\python.exe src\verify_spark.py
```

### 2. Download the data

```powershell
.\.venv\Scripts\python.exe src\download_data.py
```

The downloader saves the raw data and processed files for a dated snapshot.

### 3. Run the initial join

Use the date printed by the downloader:

```powershell
.\.venv\Scripts\python.exe src\first_join.py --date YYYY-MM-DD
```

### 4. Run the tests

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

### 5. Run the vulnerability matcher

```powershell
.\.venv\Scripts\python.exe src\match_vulnerabilities.py --date YYYY-MM-DD
```

### 6. Start the dashboard

```powershell
.\.venv\Scripts\python.exe -m streamlit run src\risk_dashboard.py
```

The repository contains additional commands for the synthetic inventory experiments, matcher validation, NVD configuration enrichment, and risk-scoring prototype. Refer to the relevant sections in the source code and experiment reports for those workflows.

## Project structure

```text
src/
  data download and processing scripts
  PySpark join
  vulnerability matcher
  validation and experiment scripts
  risk scoring
  Streamlit dashboard

data/
  raw/
  processed/
  synthetic/

results/
  dated pipeline outputs
  matching reports
  validation reports
  experiment results
```

Raw data, generated inventories, and experiment outputs are not all committed to Git. They are created locally during the workflow.

## Limitations

- The project uses synthetic asset and software inventories for its experiments.
- The current Spark setup uses local execution; multi-node scaling has not been demonstrated.
- The pipeline is batch-based and does not currently use continuous streaming.
- CPE matching does not cover every vendor-specific version format.
- Unsupported version comparisons and configuration cases are kept separate for review instead of being treated as confirmed matches or safe results.
- The risk-scoring formula is an illustrative prototype and has not been calibrated using a real organization's risk data.
- A candidate match does not confirm real-world asset exposure.

## Data sources

- [NVD Vulnerability Data](https://nvd.nist.gov/developers/vulnerabilities)
- [NVD Products and CPE Match Criteria](https://nvd.nist.gov/developers/products)
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

---

This project has been a good opportunity for me to work with a large amount of real-world security data, PySpark, data processing, and the challenges of matching product and version information accurately.
