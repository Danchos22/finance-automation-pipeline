<!-- TODO: add 2-3 Power BI dashboard screenshots here, above the title. -->

# Finance Automation Pipeline

> **Status: Work in Progress.** The repository structure is in place; the pipeline and dashboard are not built yet.

An automated path from raw finance data to a Power BI dashboard, using Python, SQL and Power BI.

## At a glance

| | |
|---|---|
| **Problem** | Manual finance reporting is repetitive and prone to errors |
| **Approach** | Clean the data with Python, model it with SQL, report on it in Power BI |
| **Planned result** | A repeatable reporting workflow that ends in a dashboard |

## How it will work

```mermaid
flowchart LR
    A[Raw data] --> B[Python cleaning] --> C[Processed data] --> D[SQL models] --> E[Power BI dashboard]
```

## Repository structure

```text
finance-automation-pipeline/
├── data/
│   ├── raw/          # Source files, unchanged
│   └── processed/    # Cleaned data
├── src/              # Python scripts
├── sql/              # SQL queries and models
└── powerbi/          # Power BI report files
```

## Roadmap

- [x] Set up the repository structure
- [ ] Add a sample dataset
- [ ] Build the Python cleaning step
- [ ] Write the SQL models
- [ ] Build the Power BI dashboard
- [ ] Add dashboard screenshots and setup instructions
