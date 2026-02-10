# IPUMS Data Access Documentation

Complete reference for all data accessible through the ACS agent's IPUMS
integration. This supplements the existing Census Bureau API access (ACS
summary tables and PUMS microdata) with historical and domain-specific
survey microdata via the ipumspy library.

**Available collections:** usa, cps, nhis, meps

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Data Sources at a Glance](#data-sources-at-a-glance)
3. [Microdata Collections](#microdata-collections)
4. [Tool Reference](#tool-reference)
5. [Variable Naming](#variable-naming)
6. [Sample ID Format](#sample-id-format)
7. [Latency and Performance](#latency-and-performance)
8. [Configuration](#configuration)
9. [Choosing the Right Data Source](#choosing-the-right-data-source)

---

## Architecture Overview

The agent now has three data backends:

```
                     ┌─────────────────────────┐
                     │     ACS Agent (Claude)   │
                     │       15 total tools     │
                     └────┬────────┬────────┬───┘
                          │        │        │
              ┌───────────┘        │        └───────────┐
              ▼                    ▼                    ▼
   ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
   │  Census Bureau   │ │  Census Bureau   │ │   IPUMS (via     │
   │  ACS API         │ │  PUMS API        │ │   ipumspy)       │
   │                  │ │                  │ │                  │
   │  7 tools         │ │  3 tools         │ │  5 tools         │
   │  Summary tables  │ │  Microdata API   │ │  Historical +    │
   │  2005-2024       │ │  Recent years    │ │  health/labor    │
   │  Real-time       │ │  Real-time       │ │  data            │
   │                  │ │                  │ │  Extract-based   │
   └──────────────────┘ └──────────────────┘ └──────────────────┘
```

**Census Bureau API** (existing): Real-time access to published ACS summary
tables and PUMS microdata. Instant responses. Best for current data.

**IPUMS via ipumspy** (new): Extract-based access to harmonized historical
microdata, health surveys, and labor force data. Responses
range from instant (metadata) to minutes (microdata extracts).

---

## Data Sources at a Glance

### Microdata Collections (individual-level records)

| Collection | ID | Time Span | Geography | Records |
|---|---|---|---|---|
| IPUMS USA | `usa` | 1850-present | State, county, metro, PUMA | U.S. Census + ACS |
| IPUMS CPS | `cps` | 1962-present | State, metro | Monthly labor force survey |
| IPUMS NHIS | `nhis` | 1963-present | Region | National Health Interview Survey |
| IPUMS MEPS | `meps` | 1996-present | Region | Medical Expenditure Panel Survey |

---

## Microdata Collections

### IPUMS USA (`usa`)

The flagship collection. Harmonized individual and household records from
every U.S. Census (1850-2010) and the American Community Survey
(2000-present). Variables are coded consistently across decades, so
"EDUC" means the same thing in 1940 as in 2022.

**Key topics:** Demographics, income, education, employment, housing,
migration, disability, health insurance, ancestry, commuting, fertility

**Why use this over the direct Census PUMS API?**
- Historical data: Census microdata back to 1850 (the PUMS API only covers recent years)
- Harmonized variables: IPUMS standardizes coding across decades
- Linked records: Some samples include linked person records across censuses
- Full-count data: 100% samples available for some historical censuses

**Common samples:**

| Sample ID | Description |
|---|---|
| `us2024a` | 2024 ACS 1-year |
| `us2023a` | 2023 ACS 1-year |
| `us2022a` | 2022 ACS 1-year |
| `us2024b` | 2020-2024 ACS 5-year |
| `us2023b` | 2019-2023 ACS 5-year |
| `us2010a` | 2010 Census 10% |
| `us2000a` | 2000 Census 5% |
| `us1990a` | 1990 Census 5% |
| `us1980a` | 1980 Census 5% |
| `us1970a` | 1970 Census 1% |
| `us1960a` | 1960 Census 5% |
| `us1950a` | 1950 Census 1% |
| `us1940a` | 1940 Census 1% |

The full list has hundreds of samples including full-count files,
linked data, and specialized subsets. Use `ipums_search_samples` to
browse the complete list.

---

### IPUMS CPS (`cps`)

The Current Population Survey — the U.S. government's primary labor force
survey. Monthly data since 1962. The March Annual Social and Economic
Supplement (ASEC) provides the most detailed income and poverty data.

**Key topics:** Employment, unemployment, earnings, labor force
participation, work hours, industry, occupation, union membership,
program participation

**Common samples:**

| Sample ID | Description |
|---|---|
| `cps2024_03s` | March 2024 CPS (ASEC) |
| `cps2023_03s` | March 2023 CPS (ASEC) |
| `cps2022_03s` | March 2022 CPS (ASEC) |
| `cps2021_03s` | March 2021 CPS (ASEC) |
| `cps2020_03s` | March 2020 CPS (ASEC) |

Monthly basic files also available (format: `cps{year}_{month}b`).

---

### IPUMS NHIS (`nhis`)

The National Health Interview Survey — the principal source of information
on the health of the U.S. civilian non-institutionalized population.

**Key topics:** Health status, chronic conditions, healthcare access,
health insurance coverage, health behaviors, disability, mental health,
preventive care

**Time span:** 1963-present

**Geography:** Region only (limited geographic detail for confidentiality)

---

### IPUMS MEPS (`meps`)

The Medical Expenditure Panel Survey tracks healthcare utilization,
expenditures, and insurance coverage at the person level.

**Key topics:** Healthcare expenditures, health insurance, medical
conditions, prescribed medicines, healthcare utilization, out-of-pocket
costs

**Time span:** 1996-present

**Geography:** Region only (limited geographic detail)

**Special features:** Round-level data structure tracks individuals over
time within the survey panel

---

## Tool Reference

### Tier 1 — Instant (no extract processing)

| Tool | Purpose | When to Use |
|---|---|---|
| `ipums_list_collections` | List all IPUMS collections with descriptions | Discovering what data is available |
| `ipums_search_samples` | List sample IDs for a collection | Before building a microdata extract |
| `ipums_read_extract_data` | Read a previously downloaded extract | Re-examining downloaded data |
| `ipums_check_extract_status` | Check if an extract is done | After a timeout or interruption |

### Tier 3 — Minutes (2-30 minutes)

| Tool | Purpose | When to Use |
|---|---|---|
| `ipums_get_microdata` | Submit + download microdata extract | Historical/health/labor microdata |

---

## Variable Naming

IPUMS uses its own **harmonized variable names**, which are distinct from
Census Bureau variable codes. This is a key difference from the direct
Census API tools.

### Census Bureau codes (used by ACS/PUMS tools)

```
B01001_001E    →  Total population (table B01001, variable 001, Estimate)
B19013_001E    →  Median household income
AGEP           →  Age (PUMS)
HINCP          →  Household income (PUMS)
```

### IPUMS harmonized names (used by IPUMS tools)

```
AGE            →  Age (consistent coding 1850-present)
SEX            →  Sex
RACE           →  Race (general categories, harmonized across decades)
RACED          →  Race (detailed categories)
EDUC           →  Educational attainment (general)
EDUCD          →  Educational attainment (detailed)
INCTOT         →  Total personal income
INCWAGE        →  Wage and salary income
HHINCOME       →  Total household income
EMPSTAT        →  Employment status
OCC            →  Occupation
IND            →  Industry
```

### Common IPUMS variables by category

**Demographics:**

| Variable | Label | Record Type |
|---|---|---|
| `AGE` | Age | Person |
| `SEX` | Sex | Person |
| `RACE` | Race (general) | Person |
| `RACED` | Race (detailed) | Person |
| `HISPAN` | Hispanic origin (general) | Person |
| `HISPAND` | Hispanic origin (detailed) | Person |
| `BPL` | Birthplace (general) | Person |
| `CITIZEN` | Citizenship status | Person |
| `MARST` | Marital status | Person |
| `FERTYR` | Children born in past year | Person |

**Education:**

| Variable | Label | Record Type |
|---|---|---|
| `EDUC` | Educational attainment (general) | Person |
| `EDUCD` | Educational attainment (detailed) | Person |
| `SCHOOL` | School attendance | Person |

**Employment:**

| Variable | Label | Record Type |
|---|---|---|
| `EMPSTAT` | Employment status (general) | Person |
| `EMPSTATD` | Employment status (detailed) | Person |
| `OCC` | Occupation | Person |
| `IND` | Industry | Person |
| `CLASSWKR` | Class of worker | Person |
| `WKSWORK2` | Weeks worked | Person |
| `UHRSWORK` | Usual hours worked per week | Person |

**Income:**

| Variable | Label | Record Type |
|---|---|---|
| `INCTOT` | Total personal income | Person |
| `INCWAGE` | Wage and salary income | Person |
| `INCEARN` | Total personal earned income | Person |
| `POVERTY` | Poverty status (% of poverty line) | Person |
| `HHINCOME` | Total household income | Household |

**Housing:**

| Variable | Label | Record Type |
|---|---|---|
| `OWNERSHP` | Ownership of dwelling (owned/rented) | Household |
| `RENT` | Monthly contract rent | Household |
| `VALUEH` | House value | Household |
| `ROOMS` | Number of rooms | Household |
| `BEDROOMS` | Number of bedrooms | Household |
| `MORTGAGE` | Mortgage status | Household |

**Geographic identifiers:**

| Variable | Label | Record Type |
|---|---|---|
| `STATEFIP` | State (FIPS code) | Household |
| `COUNTYFIP` | County (FIPS code) | Household |
| `MET2013` | Metropolitan area (2013 delineation) | Household |
| `PUMA` | Public Use Microdata Area | Household |

**Weights (always include in extracts):**

| Variable | Label | Record Type |
|---|---|---|
| `PERWT` | Person weight | Person |
| `HHWT` | Household weight | Household |

These are the most commonly used variables for IPUMS USA. Other collections
(CPS, NHIS, MEPS, etc.) have their own variable sets. The IPUMS website is
the definitive source for collection-specific variable documentation.

---

## Sample ID Format

Each IPUMS collection uses its own sample ID convention:

| Collection | Format | Examples |
|---|---|---|
| USA | `us{year}{variant}` | `us2022a` (ACS 1yr), `us2022b` (ACS 5yr), `us1940a` (Census) |
| CPS | `cps{year}_{month}s` | `cps2023_03s` (March ASEC), `cps2023_01b` (Jan basic) |
| NHIS | Collection-specific | Use `ipums_search_samples` to discover |
| MEPS | `mp{year}` | `mp2022`, `mp2018` |

Use `ipums_search_samples` to get the full list of available sample IDs
for any collection.

---

## Latency and Performance

### Extract processing times

| Extract Type | Typical Wait | Maximum Timeout |
|---|---|---|
| Small microdata (1 sample, few vars) | 2-5 minutes | 30 minutes |
| Medium microdata (several samples) | 5-15 minutes | 30 minutes |
| Large microdata (many decades) | 15-60 minutes | 30 minutes (agent timeout) |
| Full-count census files | Hours | Not supported (exceeds timeout) |

### Polling behavior

The client uses exponential backoff when polling for extract completion:

```
Check 1:    2 seconds
Check 2:    4 seconds
Check 3:    8 seconds
Check 4:    16 seconds
Check 5:    32 seconds
Check 6:    64 seconds
Check 7:    120 seconds (2 min cap)
Check 8+:  120 seconds
```

### Tips for faster extracts

1. **Fewer samples** — Request 1-2 samples instead of 10+
2. **Fewer variables** — Only request what you need
3. **Use case selections** — Filter records to reduce output size
4. **Use CSV format** — Slightly faster than fixed-width for most uses

### Rate limits

- **100 API requests per minute** (IPUMS-enforced)
- No documented limit on concurrent extracts
- Extract files expire after 72 hours

---

## Configuration

### Required environment variable

```bash
IPUMS_API_KEY=your-ipums-api-key
```

Register at https://account.ipums.org/api_keys to obtain a key. You must
also register for each collection separately at
`https://uma.pop.umn.edu/{collection}/registration/new`. Without the API
key, metadata tools (Tier 1) still work using hardcoded fallbacks, but
extract tools (Tier 3) will fail with a clear error message.

### Existing environment variables (unchanged)

```bash
ANTHROPIC_API_KEY=your-anthropic-key    # Required for agent
CENSUS_API_KEY=your-census-key          # Optional, for Census API rate limits
ACS_CACHE_PATH=~/.cache/acs_data        # Optional, metadata cache location
```

### Download directory

IPUMS extracts are downloaded to `{output_dir}/ipums_downloads/` where
`output_dir` is the agent's configured output directory (default:
`./acs_downloads/`).

---

## Choosing the Right Data Source

| I need... | Use | Tool(s) |
|---|---|---|
| Current ACS summary table (2009+) | Census API | `search_tables` → `download_table` |
| Quick state-level stats | Census API | `get_quick_stats` |
| Compare states on key metrics | Census API | `compare_geographies` |
| Recent PUMS microdata (real-time) | Census PUMS API | `pums_search_variables` → `pums_get_records` |
| PUMS tabulations (real-time) | Census PUMS API | `pums_tabulate` |
| Historical census microdata (pre-2005) | IPUMS USA | `ipums_get_microdata` |
| Harmonized data across decades | IPUMS USA | `ipums_get_microdata` |
| CPS labor force data | IPUMS CPS | `ipums_get_microdata` |
| Health survey data (NHIS, MEPS) | IPUMS Health | `ipums_get_microdata` |

### Decision flow

```
Is the data from the current ACS (2009+)?
  ├─ YES → Is it a summary table or quick stat?
  │         ├─ YES → Census API (search_tables, download_table, get_quick_stats)
  │         └─ NO  → Need individual records?
  │                   ├─ YES → Census PUMS API (pums_get_records, pums_tabulate)
  │                   └─ NO  → Census API (download_variables)
  └─ NO  → Is it individual-level records?
            ├─ YES → IPUMS microdata (ipums_get_microdata) — 2-30 min
            └─ NO  → Not currently supported (aggregate historical data
                      would require NHGIS, which is not enabled)
```
