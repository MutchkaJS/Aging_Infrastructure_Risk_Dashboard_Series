# Version 1: LNG Facility Incidents, 2012–2026

A descriptive Tableau dashboard of liquefied natural gas (LNG) facility incidents reported to the Pipeline and Hazardous Materials Safety Administration (PHMSA). It shows where incidents happen, what causes them, what equipment is involved, how counts changed over time and how often incidents escalate to fire or explosion.

**[Explore the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/john.mutchka/viz/Version1_FiveViews/FacilityOverview)**

This is Version 1 of the three-stage [Pipeline Risk Portfolio Series](../README.md).

| Version | Focus | Status |
|---|---|---|
| **1** | **LNG facility incidents: counts and consequences** | **Complete, published** |
| 2 | Onshore gas transmission incidents per 10,000 miles of pipe | Planned |
| 3 | Aging infrastructure ranked by incident rate, pipe age and material | Planned |

Version 1 is a **count-and-consequence baseline**. LNG facility data has no exposure measure, such as capacity or throughput, so this dashboard does **not** compare incident rates between facilities. Version 2 adds a rate by using pipeline mileage.

---

## Questions the Dashboard Answers

1. Where are LNG incidents concentrated, and do a few facilities account for most of them?
2. What causes incidents, and which equipment is involved most often?
3. Are incidents rising, and has severity changed along with the count?
4. How did PHMSA's 2021 reporting-threshold change affect the trend?
5. How often do incidents escalate to ignition or explosion, and what do those events cost?

## Key Findings

- **Incidents are spread out, but costs are not.** The 53 incidents occurred at 30 sites, and 18 sites reported only one. Yet three events account for 97% of the $404M in reported costs (inflation-adjusted; $368.2M as originally reported).
- **Equipment failure is the most common cause, while incorrect operation is the most costly.** Equipment failure caused 26 incidents (49%). Incorrect operation caused 15 (28%), but those account for about 98% of costs and all three casualties.
- **Reports roughly doubled after 2021, but severity did not rise with them.** Incidents went from about 2.6 a year (2012–2020) to about 5 a year (2021–2026). Over the same periods, the share that were significant fell from 39% to 20%.
- **Fire and explosion are rare but drive the consequences.** Only 4 of 53 incidents (8%) involved released gas or LNG that caught fire or exploded, but they account for about 88% of costs.

---

## Data

| Item | Detail |
|---|---|
| Source | [PHMSA Pipeline Incident Flagged Files](https://www.phmsa.dot.gov/data-and-statistics/pipeline/pipeline-incident-flagged-files): LNG facility incidents, January 2011 to present |
| Raw file | `lng2011toPresent.xlsx` (PHMSA Form 7100.3 incident reports) |
| Records | 53 incidents (one row per `REPORT_NUMBER`), 2012–2026; 2026 is a partial year |
| Facilities | 30 sites, of which 29 have usable map coordinates |
| Cost field | `TOTAL_COST_CURRENT` (current-year dollars) |

PHMSA updates this file regularly, so a fresh download may contain more incidents than the extract used here.

### Fields Kept for the Dashboard

`REPORT_NUMBER`, `IYEAR`, `LOCAL_DATETIME`, `FACILITY_STATE`, `NAME` (operator), `FACILITY_NAME`, `INTER_INTRA`, `ITEM_INVOLVED`, `MAP_EIGHT_CAUSE`, `MAP_EIGHT_SUBCAUSE`, `SIGNIFICANT`, `SERIOUS`, `FATAL`, `INJURE`, `TOTAL_COST_CURRENT`, `IGNITE_IND`, `EXPLODE_IND`, `UNINTENTIONAL_RELEASE`, plus `COMMODITY_RELEASED_TYPE` for the gas-specific escalation measure.

### Regulatory Context

| Change | Effective | Why It Matters |
|---|---|---|
| LNG incident reporting required (rule 75 FR 72905) | 2011 onward | Sets the start of a consistent LNG incident record |
| Property-damage reporting threshold raised from $50,000 to $122,000 | March 2021 | Changes which damage-only events must be reported, so trends reflect reporting rules as well as events |

---

## Folder Structure

```
version-1-lng-dashboard/
├── datasource/
│   ├── RAWDATA_IncidentFlaggedSafety/
│   │   └── lng2011toPresent.xlsx            # PHMSA raw file (read only)
│   ├── lookup/
│   │   ├── Facilitynameindata-Statearea-Latitude-Longitude-Co.csv   # original coordinate list
│   │   └── facility_lookup_float.csv        # cleaned lookup table
│   └── processed/
│       └── lng_version1_tableau_ready.csv   # Tableau data source
├── notebooks/
│   ├── 01_load_and_select_fields.ipynb
│   ├── 02_facility_lookup_and_coordinates.ipynb
│   └── 03_validation_and_export.ipynb
├── tableau/
│   └── Version1_FiveViews.twbx
├── images/
│   ├── facility_overview.png
│   └── facility_detail.png
├── environment.yml
└── README.md
```

---

## Preparation Workflow

Python (pandas in JupyterLab) handles loading, cleaning, standardization and validation. Tableau handles presentation. Each step explains why it's done as well as what it does.

### Step 1: Load the Raw File and Select Fields

**Notebook:** `01_load_and_select_fields.ipynb`

```python
from pathlib import Path
import pandas as pd

BASE = Path("datasource")
RAW = BASE / "RAWDATA_IncidentFlaggedSafety" / "lng2011toPresent.xlsx"
PROCESSED = BASE / "processed"
PROCESSED.mkdir(exist_ok=True)

assert RAW.exists(), f"Raw file not found: {RAW}"

# Why dtype=str: keeps report numbers and YES/NO codes as text, so nothing is
# silently converted or loses leading zeros.
raw = pd.read_excel(RAW, sheet_name=0, dtype=str)
raw.columns = raw.columns.str.strip()       # removes stray spaces in header names

KEEP_COLS = [
    "REPORT_NUMBER", "IYEAR", "LOCAL_DATETIME", "FACILITY_STATE", "NAME",
    "FACILITY_NAME", "INTER_INTRA", "ITEM_INVOLVED", "MAP_EIGHT_CAUSE",
    "MAP_EIGHT_SUBCAUSE", "SIGNIFICANT", "SERIOUS", "FATAL", "INJURE",
    "TOTAL_COST_CURRENT", "IGNITE_IND", "EXPLODE_IND",
    "UNINTENTIONAL_RELEASE", "COMMODITY_RELEASED_TYPE",
]
df = raw[KEEP_COLS].copy()

# Why: confirm one row per incident before any joins.
assert df["REPORT_NUMBER"].is_unique
print(df.shape)    # expect (53, 19)
```

### Step 2: Build the Facility Lookup Table

**Notebook:** `02_facility_lookup_and_coordinates.ipynb`

PHMSA leaves incident coordinates blank, so a separate lookup table supplies the facility name, state and latitude/longitude. The original list has 33 rows, and building it required four fixes.

**2a. Standardize column names.** The source headers ("Facility name in data", "State / area") are renamed to `FACILITY_NAME`, `STATE_AREA`, `LATITUDE` and `LONGITUDE`.

**2b. Convert coordinates to numbers.** Every longitude had a leading apostrophe (`'-95.2944`), which Excel adds to store a number as text. This made pandas read the column as text.

```python
for col in ["LATITUDE", "LONGITUDE"]:
    cleaned = lookup[col].astype(str).str.strip().str.strip("'\"")
    # Why errors="coerce": blanks become true nulls, not 0. A 0/0 coordinate
    # would plot a false mark in the Gulf of Guinea.
    lookup[col] = pd.to_numeric(cleaned, errors="coerce").astype("float64")

lookup.to_csv(BASE / "lookup" / "facility_lookup_float.csv", index=False)
```

Result: 33 rows, of which 29 can be mapped and 4 have blank coordinates. Latitudes run from 17.97 to 64.86 and longitudes from −147.72 to −66.87, which fits U.S. territory from Puerto Rico to Alaska.

**2c. Merge facility name variants.** Rows that share a coordinate pair but have different names point to one site reported under several names.

```python
lookup["COORD_KEY"] = (lookup["LATITUDE"].round(4).astype(str) + "," +
                       lookup["LONGITUDE"].round(4).astype(str))
conflicts = (lookup.dropna(subset=["LATITUDE", "LONGITUDE"])
                   .groupby("COORD_KEY")["FACILITY_NAME"]
                   .nunique()
                   .loc[lambda s: s > 1])
print(conflicts)
```

This found three Freeport LNG name variants. They were merged into one standard name, and the Corpus Christi and Interior Gas Utility Storage Site #3 (Fairbanks, AK) variants were merged the same way.

```python
CANONICAL = {
    "FREEPORT LNG DEVELOPMENT L.P.":       "Freeport LNG Liquefaction Plant",
    "Freeport LNG Liquefaction Facility":  "Freeport LNG Liquefaction Plant",
    # Corpus Christi and IGU Site #3 variants are mapped the same way
}
df["FACILITY_NAME"] = df["FACILITY_NAME"].replace(CANONICAL)
lookup["FACILITY_NAME"] = lookup["FACILITY_NAME"].replace(CANONICAL)
```

Generic names such as "LNG PLANT" and "Storage Site #3" are matched on operator and state as well as name, so another operator's facility can't pick up the wrong coordinates.

**2d. Correct misplaced and unmapped sites.** A map check showed a false cluster in the Northeast. Plymouth (WA), Newport and Gasco (OR) had been placed on the wrong coast. Several other sites had town-center coordinates rather than plant locations. Each was corrected using operator documents, PHMSA and state regulatory records, and facility mapping sources:

| Facility | State | Fix |
|---|---|---|
| Plymouth, Newport, Gasco | WA, OR | Moved from the wrong coast to the correct sites |
| Peoples Gas Manlove Field LNG | IL | Generic "LNG PLANT" name matched through the operator |
| Freeport LNG | TX | Moved about 3 km to the Quintana Island terminal |
| Calcasieu Pass LNG | LA | Moved about 2.5 km to the terminal |
| Ludlow LNG | MA | Moved about 5 km from the town center to the plant |
| IGU Storage Site #3 | AK | Two names merged; located in South Fairbanks |
| Cascade Natural Gas temporary site | WA | Located from the address in PHMSA's report |

### Step 3: Join Coordinates to Incidents

```python
# Why: a merge on a key that appears more than once multiplies rows.
# Collapsing the lookup to one row per name first keeps the incident count fixed.
lookup_unique = lookup.drop_duplicates(subset="FACILITY_NAME")

before = len(df)
df = df.merge(lookup_unique[["FACILITY_NAME", "LATITUDE", "LONGITUDE"]],
              on="FACILITY_NAME", how="left")
assert len(df) == before, "Join changed the row count"

df["COORD_SOURCE"] = df["LATITUDE"].notna().map({True: "lookup", False: "missing"})
print(df["COORD_SOURCE"].value_counts())
```

Facilities without coordinates are kept, not dropped. Tableau lists them in the map's "unknown" indicator, which shows readers the gap.

### Step 4: Handle Blank Explosion Values

There were 27 blank `EXPLODE_IND` values, all on records marked as no ignition. PHMSA's form only asks about explosion if ignition was "Yes," so these blanks follow the form's logic and aren't missing data. They are filled with a flagged value, and the original field is left unchanged so the change can be traced.

```python
df["EXPLODE_IND_FILLED"] = df["EXPLODE_IND"]
mask = df["EXPLODE_IND"].isna() & df["IGNITE_IND"].str.upper().eq("NO")
df.loc[mask, "EXPLODE_IND_FILLED"] = "NO"
df["EXPLODE_FILLED_FLAG"] = mask.astype(int)
print(mask.sum())   # expect 27
```

### Step 5: Build a Gas-Specific Escalation Measure

PHMSA's raw ignition and explosion fields flag 11 incidents, but 7 of those involved no gas or LNG fire. Examples include an electrical arc flash at Everett (2017) and a flame-detector trip at EcoElectrica (2017). An incident counts as gas/LNG escalation only if gas or LNG was released **and** an ignition or explosion flag is "Yes."

```python
commodity = df["COMMODITY_RELEASED_TYPE"].fillna("").str.upper()
df["GAS_OR_LNG_RELEASED"] = commodity.str.contains("NATURAL GAS")

ignite  = df["IGNITE_IND"].fillna("").str.strip().str.upper().eq("YES")
explode = df["EXPLODE_IND"].fillna("").str.strip().str.upper().eq("YES")

# Why: keep the operator's raw flags and add a derived field, so both can be shown.
df["GAS_IGNITION_OR_EXPLOSION"] = (df["GAS_OR_LNG_RELEASED"] & (ignite | explode)).astype(int)
```

### Step 6: Validate and Export

**Notebook:** `03_validation_and_export.ipynb`

```python
expected = {20140001, 20140002, 20220004, 20230002}   # Benson, Plymouth, Freeport, Toppenish
found = set(df.loc[df["GAS_IGNITION_OR_EXPLOSION"] == 1, "REPORT_NUMBER"].astype(int))

assert len(df) == 53, f"Row count changed: {len(df)}"
assert df["REPORT_NUMBER"].is_unique
assert found == expected, f"Mismatch: extra {found - expected}, missing {expected - found}"

OUT = PROCESSED / "lng_version1_tableau_ready.csv"
df.to_csv(OUT, index=False)
print(f"Saved {len(df)} rows to {OUT}")
```

**Checks to confirm after export:**

- [ ] 53 rows, one per `REPORT_NUMBER`
- [ ] 29 facilities have coordinates and the rest show as "missing"
- [ ] Freeport appears under one name with all 5 of its incidents
- [ ] No mapped facility appears outside U.S. territory
- [ ] `GAS_IGNITION_OR_EXPLOSION` totals 4

---

## Tableau Dashboard

### Calculated Fields

| Field | Formula | Why |
|---|---|---|
| Incidents | `COUNTD([REPORT_NUMBER])` | Counts each report once, even if a report repeats |
| Significant Incidents | `SUM(IF UPPER(TRIM([SIGNIFICANT])) = "YES" THEN 1 ELSE 0 END)` | `UPPER(TRIM())` prevents undercounts from inconsistent capitalization and spaces |
| Casualties | `SUM([INJURE]) + SUM([FATAL])` | Fatalities are rare, so a fatality-only tile would read 0 under most filters |
| Escalated Incidents | `SUM([GAS_IGNITION_OR_EXPLOSION])` | Counts gas/LNG fires and explosions only |
| Escalation Rate | `[Escalated Incidents] / [Incidents]` | Share of incidents that escalated |
| Median Cost per Incident | `MEDIAN([TOTAL_COST_CURRENT])` | Total cost is skewed by a few large events, so the median is more typical |

### Page 1: Facility Overview

- **Map:** Facilities sized by incident count and colored by escalation rate. The view is zoomed to the U.S., Alaska and Puerto Rico.
- **Trend:** Incidents by year, with a reference line labeled "Reporting threshold raised ($50K to $122K, Mar 2021)."
- **Cause:** A `Cause Detail` parameter switches between "Cause only" and "Cause + Subcause." The second row level collapses when it isn't needed.
- **Equipment:** Incidents by `ITEM_INVOLVED`.
- **Filters:** State, interstate/intrastate and year, applied across all views.
- **Map note:** A caption explains that ignition and explosion are limited to released natural gas or LNG, and names the two operator-flagged events with no gas release.

### Page 2: Facility Detail

A facility-level table with operator, incident and consequence detail. It sits on its own page because it's too dense for the overview. Both pages share the same filters and navigation.

### Design Choices

- **Reading order:** headline totals first, then where and when (map and trend), then why and what (cause and equipment), then the facility detail.
- **Color:** a navy and steel-gray base, with red and orange used only for severity. Industry viewers already read those colors as danger and warning from safety signage.
- **Numbers:** U.S. number formatting throughout, and 2026 labeled as a partial year.

### Dashboard Revisions

| Revision | Change | Why |
|---|---|---|
| 3.1 | Merged facility name variants; corrected misplaced coordinates | Removed a false Northeast map cluster and duplicate facility marks |
| 3.1 update | Corrected the trend reference-line label to $50K to $122K, March 2021 | The earlier label read $55K |
| Escalation update | Map color and escalation measure switched to the gas-specific field, with an explanatory caption | Raw flags counted electrical and detector events with no gas release |

---

## Reproducing the Analysis

1. Clone the repository.
2. Create the environment: `conda env create -f environment.yml`, then `conda activate lng-v1`.
3. Download the LNG incident file from [PHMSA's Pipeline Incident Flagged Files](https://www.phmsa.dot.gov/data-and-statistics/pipeline/pipeline-incident-flagged-files) and save it as `datasource/RAWDATA_IncidentFlaggedSafety/lng2011toPresent.xlsx`.
4. Run notebooks `01`, `02` and `03` in order.
5. Open `tableau/Version1_FiveViews.twbx` and choose **Data → Refresh**.

If PHMSA has added incidents since this extract, the row-count and escalation checks in notebook `03` will stop the export. Review the new records, then update the expected values.

---

## Limitations

- **Counts are not rates.** Without an exposure measure, more incidents at a facility doesn't mean it's riskier. Version 2 deals with this.
- **The reporting rules changed.** The 2021 threshold change affects which damage-only events get reported, so trends reflect reporting criteria as well as events.
- **Data is operator-reported.** Cause codes and flags come from operators on PHMSA Form 7100.3. Core required fields are generally complete; detailed fields are more often blank or marked "Unknown."
- **Costs are dominated by rare events.** Three incidents drive 97% of costs, so totals are very sensitive to individual events.
- **Some coordinates are approximate.** Several sites were located from operator, regulatory or mapping sources rather than PHMSA's report.
- **The item involved isn't always the trigger.** PHMSA codes what failed, which isn't always what started the event.

---

## Next: Valve and Emergency Shutdown Extension

After the dashboard was published, a cryogenic valve specialist asked how many incidents involved valves or emergency shutdown (ESD) functions. Automated flags on the same 53 incidents found:

| Measure | Incidents |
|---|---|
| A valve is the item involved | 13 |
| A valve is mentioned in the item, failure details or narrative (upper bound) | 29 |
| Emergency shutdown reported | 32 |

PHMSA records whether a shutdown happened, not whether it worked, so the 32 shutdown narratives are being coded by hand for shutdown scope, pump trip, valve closure and confirmed isolation. The results will be added as a "Valves & ESD" view.

---

## Tools

Python · pandas · JupyterLab · Excel · Tableau Public · GitHub

## Author

John Mutchka, Pittsburgh, PA · [Tableau Public profile](https://public.tableau.com/app/profile/john.mutchka)
