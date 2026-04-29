# Python Case Study: Cleaning Bank Marketing Campaign Data

## Overview

This case study supports a **UK bank** by cleaning and restructuring data collected during a recent **personal loan marketing campaign**, preparing it for import into a PostgreSQL database for future campaign analysis.

> *Personal loans are a lucrative revenue stream for banks — in September 2022 alone, UK consumers borrowed around £1.5 billion, generating approximately £300 million in interest over two years.*

***

## Objective

The bank requested a data cleaning pipeline to:

- **Subset** the raw dataset into three structured tables: `client`, `campaign`, and `economics`
- **Clean and reformat** columns to match the expected data types
- **Save** the three tables as CSV files ready for database ingestion

***

## Dataset

The raw file `bank_marketing.csv` contains a single flat table combining client demographics, campaign interaction history, and economic indicators.

| Column | Description |
|---|---|
| `client_id` | Unique client identifier |
| `age` | Client's age in years |
| `job` | Client's type of job |
| `marital` | Client's marital status |
| `education` | Client's level of education |
| `credit_default` | Whether the client's credit is in default |
| `mortgage` | Whether the client has an existing mortgage |
| `month` / `day` | Date of last contact |
| `contact_duration` | Last contact duration in seconds |
| `number_contacts` | Number of contact attempts in the current campaign |
| `previous_campaign_contacts` | Number of contacts in the previous campaign |
| `previous_outcome` | Outcome of the previous campaign |
| `campaign_outcome` | Outcome of the current campaign |
| `cons_price_idx` | Consumer price index (monthly) |
| `euribor_three_months` | Euribor three-month rate (daily) |

***

## Output Structure

The dataset is split into three clean CSV files:

### `client.csv`
Contains client demographic and financial profile data.

| Column | Type | Cleaning Applied |
|---|---|---|
| `client_id` | integer | — |
| `age` | integer | — |
| `job` | object | `"."` replaced with `"_"` |
| `marital` | object | — |
| `education` | object | `"."` → `"_"`, `"unknown"` → `NaN` |
| `credit_default` | bool | `True` if `"yes"`, otherwise `False` |
| `mortgage` | bool | `True` if `"yes"`, otherwise `False` |

### `campaign.csv`
Contains campaign interaction and outcome data.

| Column | Type | Cleaning Applied |
|---|---|---|
| `client_id` | integer | — |
| `number_contacts` | integer | — |
| `contact_duration` | integer | — |
| `previous_campaign_contacts` | integer | — |
| `previous_outcome` | bool | `True` if `"success"`, otherwise `False` |
| `campaign_outcome` | bool | `True` if `"yes"`, otherwise `False` |
| `last_contact_date` | datetime | Built from `day` + `month` + `2022`, format `YYYY-MM-DD` |

### `economics.csv`
Contains macroeconomic indicators per client record.

| Column | Type | Cleaning Applied |
|---|---|---|
| `client_id` | integer | — |
| `cons_price_idx` | float | — |
| `euribor_three_months` | float | — |

***

## Approach

The pipeline was structured in **3 clear steps**:

### Step 1 — Read and Rename

```python
marketing = pd.read_csv("bank_marketing.csv")

marketing.columns = [
    "client_id", "age", "job", "marital", "education", "credit_default",
    "mortgage", "month", "day", "contact_duration", "number_contacts",
    "previous_campaign_contacts", "previous_outcome", "cons_price_idx",
    "euribor_three_months", "campaign_outcome"
]
```

### Step 2 — Split and Clean

```python
# Split into three independent DataFrames
client = marketing[["client_id", "age", "job", "marital", "education", "credit_default", "mortgage"]].copy()
campaign = marketing[["client_id", "number_contacts", "contact_duration", "previous_campaign_contacts", "previous_outcome", "campaign_outcome", "month", "day"]].copy()
economics = marketing[["client_id", "cons_price_idx", "euribor_three_months"]].copy()

# Clean client
client["job"] = client["job"].str.replace(".", "_", regex=False)
client["education"] = client["education"].str.replace(".", "_", regex=False)
client["education"] = client["education"].replace("unknown", np.NaN)
client["credit_default"] = client["credit_default"].apply(lambda x: 1 if x == "yes" else 0).astype(bool)
client["mortgage"] = client["mortgage"].apply(lambda x: 1 if x == "yes" else 0).astype(bool)

# Clean campaign
campaign["previous_outcome"] = campaign["previous_outcome"].apply(lambda x: 1 if x == "success" else 0).astype(bool)
campaign["campaign_outcome"] = campaign["campaign_outcome"].apply(lambda x: 1 if x == "yes" else 0).astype(bool)
campaign["year"] = 2022
campaign["last_contact_date"] = pd.to_datetime(
    campaign["day"].astype(str) + "-" + campaign["month"] + "-" + campaign["year"].astype(str),
    format="%d-%b-%Y"
).dt.strftime("%Y-%m-%d")
campaign.drop(columns=["month", "day", "year"], inplace=True)
```

### Step 3 — Save

```python
client.to_csv("client.csv", index=False)
campaign.to_csv("campaign.csv", index=False)
economics.to_csv("economics.csv", index=False)
```

***

## Key Decisions

- **`.copy()`** was used when splitting to ensure each DataFrame is fully independent — changes in one won't affect the others
- **`lambda` functions** were used for boolean conversions to keep the logic readable and explicit
- **`last_contact_date`** required engineering a new column by combining three separate fields (`day`, `month`, hardcoded `2022`) before parsing with `pd.to_datetime()`
- **`index=False`** was passed to `.to_csv()` so pandas row numbers are not written into the output files

***

## Tools & Skills

- **Python / Pandas** — subsetting, string cleaning, type conversion, datetime engineering
- **NumPy** — `np.NaN` for missing value handling
- **DataCamp DataLab** — project environment

***

## What I Learned

- **Always use `.copy()`** when slicing a DataFrame — it avoids the `SettingWithCopyWarning` and keeps your data clean and independent
- **Boolean conversions with lambda** are simple and easy to read: `lambda x: 1 if x == "yes" else 0`
- **Date engineering** sometimes requires building a date from scratch — combining string columns before parsing is a common real-world pattern
- **Data cleaning is about consistency** — the goal here wasn't analysis, it was preparing data so a database could trust it

***

## Source

DataCamp Project — *Cleaning Bank Marketing Campaign Data*  
Data sourced from a fictional UK bank marketing campaign dataset.
