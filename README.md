# S/4HANA Conversion Portal

One portal for tracking an SAP S/4HANA conversion project, with progress, migration and
cutover dashboards under a single URL.

> **Note:** Built at Bristlecone for client US Agribussiness. The code and project data belong to
> the company and the client, so this repository describes the project only.

---

## 📌 Overview

During an S/4HANA conversion, the cutover runbook and task lists live in large Excel files.
This portal turns those files into live dashboards, so the team can see progress, overdue
tasks and cutover status in one place without building reports by hand.

## 🧩 Dashboards

| Tab | What it shows |
|---|---|
| **Progress Tracker** | Progress by phase, and done / pending / overdue tasks per owner |
| **Migration Dashboard** | The cutover runbook as a filterable task list, with status-by-phase analytics |
| **Cutover Dashboard** | Cutover activities, with planning details, actual dates and hours, and QC status |

## ✨ Features

- **Configured through Excel, not code.** A config workbook decides for each runbook column:
  - load it or not, the heading to show, sort order, and hidden by default
  - which column group it belongs to (Excel-style groups that collapse and expand)
  - its role (Item ID, Status, Start date and so on), so KPIs, overdue checks and
    dependencies keep working even if the runbook renames a column
- **Live config:** edit the config in Excel and save, and the dashboard picks up the change in a few seconds
- **New columns are detected automatically** and added to the config, switched off by default
- **Upload button** on each dashboard to refresh the data from a new Excel or CSV file
- **One URL:** a wrapper starts the three apps and serves them together

## 🏗️ Architecture

```mermaid
flowchart LR
    A[Cutover runbook .xlsm<br/>Cutover working list .csv] --> B[Progress Tracker<br/>Flask]
    A --> C[Migration Dashboard<br/>Dash]
    A --> D[Cutover Dashboard<br/>Dash]
    E[Config workbooks .xlsx] --> C
    E --> D
    B --> F[Portal wrapper<br/>one URL, three tabs]
    C --> F
    D --> F
```

## 🛠️ Tech Stack

Python · Plotly Dash · Flask · Pandas · OpenPyXL · Docker

## 🚀 Deployment

Packaged as a **single Docker container**. The wrapper starts all three apps inside it and
serves them under one port.

