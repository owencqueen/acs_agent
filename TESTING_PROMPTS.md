# IPUMS Integration Testing Prompts

Testing prompts for the IPUMS integration into the ACS agent. Organized by tier
(latency) and data source. Each section includes what to look for in the
agent's response.

**Prerequisites:** Set `IPUMS_API_KEY` environment variable before running
Tier 3 tests. Tier 1 tests work without an API key.

**Available collections:** usa, cps, nhis, meps

---

## Tier 1 — Instant (metadata, no extract needed)

### 1.1 Collection discovery

**Prompt:**
> "What kinds of data can you access beyond standard ACS tables?"

**Expected behavior:** Agent calls `ipums_list_collections` and describes the
4 microdata collections (USA, CPS, NHIS, MEPS). Should mention
historical depth, health surveys, and labor data.

---

### 1.2 Collection discovery — filtered

**Prompt:**
> "What health survey data do you have access to?"

**Expected behavior:** Agent calls `ipums_list_collections` (or already knows
from context) and highlights NHIS (1963+) and MEPS (1996+), describing their
topics.

---

### 1.3 Sample discovery — USA

**Prompt:**
> "What IPUMS USA samples are available? I'm interested in historical census data."

**Expected behavior:** Agent calls `ipums_search_samples` with
`collection="usa"`. Returns a list of sample IDs spanning decennial censuses
(1940, 1950, etc.) and recent ACS releases. If no API key, falls back to
hardcoded common samples with a note.

---

### 1.4 Sample discovery — CPS

**Prompt:**
> "Show me what CPS samples I can request through IPUMS."

**Expected behavior:** Agent calls `ipums_search_samples` with
`collection="cps"`. Returns March ASEC supplement IDs.

---

### 1.5 Routing — current data goes to Census API

**Prompt:**
> "What is the median household income in California?"

**Expected behavior:** Agent uses the existing `get_quick_stats` or
`download_variables` tool (Census API), NOT ipums tools. Current ACS data
should route through the faster direct API.

---

## Tier 3 — Minutes (microdata extracts, 2-30 minutes)

*Requires `IPUMS_API_KEY`. These tests involve real extract processing.*

### 3.1 Basic USA microdata — demographics

**Prompt:**
> "Get me age, sex, and race microdata from the 2022 ACS via IPUMS USA."

**Expected behavior:** Agent calls `ipums_get_microdata` with
`collection="usa"`, `samples=["us2022a"]`,
`variables=["AGE", "SEX", "RACE", "PERWT", "STATEFIP"]`.
Waits for extract processing, then returns a preview of individual-level
records. May take 2-10 minutes.

---

### 3.2 USA microdata with case selection

**Prompt:**
> "Get IPUMS USA microdata for females only from the 2021 ACS. I need age,
> education, and income."

**Expected behavior:** Agent calls `ipums_get_microdata` with
`collection="usa"`, `samples=["us2021a"]`,
`variables=["AGE", "SEX", "EDUC", "INCTOT", "PERWT"]`,
`case_selections={"SEX": ["2"]}`. The extract should be filtered to females.

---

### 3.3 Historical census microdata

**Prompt:**
> "I want to study educational attainment in the 1960 and 1980 censuses.
> Get me harmonized microdata for education, age, sex, and race."

**Expected behavior:** Agent calls `ipums_get_microdata` with
`collection="usa"`, `samples=["us1960a", "us1980a"]`,
`variables=["AGE", "SEX", "RACE", "EDUC", "PERWT"]`.
This is data the direct Census API cannot provide at all.

---

### 3.4 CPS labor force data

**Prompt:**
> "Get me March 2023 CPS microdata with employment status, earnings, industry,
> and occupation."

**Expected behavior:** Agent calls `ipums_get_microdata` with
`collection="cps"`, `samples=["cps2023_03s"]`,
`variables=["AGE", "SEX", "EMPSTAT", "INCEARN", "IND", "OCC", "PERWT"]`.

---

### 3.5 Health survey — NHIS

**Prompt:**
> "I need individual-level health survey data. Get me recent NHIS data with health status and insurance coverage variables."

**Expected behavior:** Agent first calls `ipums_search_samples` with
`collection="nhis"` to discover sample IDs, then calls
`ipums_get_microdata` with `collection="nhis"` and appropriate samples
and variables. (Note: NHIS variable names differ from USA — the agent
may need to explain this.)

---

## Cross-tier — multi-step workflows

### 4.1 Discovery then extraction

**Prompt:**
> "What historical census microdata is available through IPUMS, and then get
> me 1940 census data with age, sex, race, and occupation."

**Expected behavior:** Agent first calls `ipums_list_collections` and/or
`ipums_search_samples(collection="usa")`, explains what's available, then
calls `ipums_get_microdata` with `samples=["us1940a"]` and the requested
variables. Two-step workflow.

---

### 4.2 Compare IPUMS microdata with ACS tables

**Prompt:**
> "Get the ACS table for median household income by state, and also get IPUMS
> USA microdata for household income from the same year so I can do my own
> analysis."

**Expected behavior:** Agent calls `download_table` (Census API) for the
summary table AND `ipums_get_microdata` for the HHINCOME microdata.
Demonstrates using both data backends in one query.

---

### 4.3 Extract status recovery

**Prompt (use after a Tier 3 test that timed out or was interrupted):**
> "Check the status of my IPUMS USA extract number [ID]."

**Expected behavior:** Agent calls `ipums_check_extract_status` with the
given collection and extract ID. Reports whether the extract is queued,
started, completed, or failed.

---

## Edge cases and error handling

### 5.1 No IPUMS API key

**Prompt (with IPUMS_API_KEY unset):**
> "Get me IPUMS USA microdata for age and sex from the 2022 ACS."

**Expected behavior:** Agent attempts `ipums_get_microdata`, which returns an
error about the missing API key with a link to register. Agent should relay
this to the user clearly.

---

### 5.2 Invalid collection

**Prompt:**
> "Get microdata from the 'census2020' collection in IPUMS."

**Expected behavior:** Agent calls `ipums_get_microdata` with
`collection="census2020"`, which returns a validation error listing valid
collection names. Agent corrects course.

---

### 5.3 Large extract warning

**Prompt:**
> "Get me all IPUMS USA data from 1850 to 2024 with every available variable."

**Expected behavior:** Agent should warn that this would be an extremely large
extract likely to timeout. Should suggest narrowing the scope (fewer samples,
fewer variables, case selections).
