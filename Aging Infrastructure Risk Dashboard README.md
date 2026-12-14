# Aging Infrastructure Risk Dashboard: Pipeline Risk Portfolio Series

A three-stage Python and Tableau portfolio built on public incident data from the Pipeline and Hazardous Materials Safety Administration (PHMSA). The series starts by describing LNG facility incidents and works toward ranking aging pipeline infrastructure by risk.

**[Version 1 on Tableau Public: LNG Facility Incidents, 2012–2026](https://public.tableau.com/app/profile/john.mutchka/viz/Version1_FiveViews/FacilityOverview)**

---

## Project Purpose

The project shows the full workflow of an infrastructure-risk analysis: collecting and cleaning public regulatory data, checking each change, designing measures that can be defended, building interactive Tableau dashboards and documenting every step so others can reproduce it.

One rule runs through the series: **counts are not rates.** A facility with more incidents is not riskier unless the analysis accounts for how much exposure it has. Each version adds only the claims its data can support.

| Version | Focus | Analytical Claim | Status |
|---|---|---|---|
| [1](version-1-lng-dashboard/) | LNG facility incidents: where, why, what equipment, trends and consequences | Descriptive counts and consequences only | Complete, published |
| 2 | Onshore gas transmission incidents per 10,000 miles of pipe | Rates adjusted for exposure | Planned |
| 3 | Aging infrastructure ranked by incident rate, pipe age and higher-risk material | Infrastructure prioritization | Planned |

---

## Version 1: LNG Facility Incidents (Complete)

A descriptive Tableau dashboard of 53 LNG facility incidents at 30 sites, reported on PHMSA Form 7100.3. Full documentation is in [`version-1-lng-dashboard/README.md`](version-1-lng-dashboard/README.md).

### Questions Answered

1. Where are LNG incidents concentrated, and do a few facilities account for most of them?
2. What causes incidents, and which equipment is involved most often?
3. Are incidents rising, and has severity changed along with the count?
4. How did PHMSA's 2021 reporting-threshold change affect the trend?
5. How often do incidents escalate to ignition or explosion, and what do those events cost?

### Key Findings

- **Incidents are spread out, but costs are not.** Three events account for 97% of reported costs.
- **Equipment failure is the most common cause, while incorrect operation is the most costly.** Equipment failure caused 49% of incidents. Incorrect operation caused 28%, but those account for about 98% of costs and all three casualties.
- **Reports roughly doubled after 2021, but severity did not rise with them.** The share of incidents that were significant fell from 39% to 20%.
- **Fire and explosion are rare but drive the consequences.** Four incidents (8%) involved gas or LNG that caught fire or exploded, and they account for about 88% of costs.

---

## Steps Completed and Why

| # | Step | Why It Was Done |
|---|---|---|
| 1 | Set Version 1 as a descriptive baseline with five industry questions | LNG data has no capacity or throughput measure, so the scope had to stay at counts and consequences |
| 2 | Built a facility lookup table: converted coordinates stored as text, merged facility name variants (Freeport, Corpus Christi, IGU Site #3), and located unmapped or misplaced sites | PHMSA leaves incident coordinates blank, so the map would have been wrong without a checked lookup |
| 3 | Joined coordinates to incidents with a row-count check | Prevents a merge from duplicating incidents |
| 4 | Filled 27 blank explosion values with a flagged field, leaving the original unchanged | The blanks follow the form's logic: explosion is only asked when ignition is "Yes" |
| 5 | Designed two pages: an Overview (map, trend, cause, equipment) and a Facility Detail table | The detail table was too dense for the overview page |
| 6 | Chose a navy and steel-gray palette, with safety colors used only for severity | Matches how industry viewers already read red and orange |
| 7 | Researched federal rule changes from 2011 to 2026 and marked the March 2021 reporting-threshold change ($50K to $122K) | Part of the rise in reports after 2021 comes from reporting rules, not more events |
| 8 | Published revision 3.1 on Tableau Public | Fixed a false Northeast map cluster and duplicate facility names |
| 9 | Built a gas-specific escalation measure (gas or LNG released **and** ignition or explosion) | Raw PHMSA flags marked 11 incidents, including electrical events with no gas release; the true count is 4 |
| 10 | Published LinkedIn posts walking through each dashboard question | Explains the findings to an industry audience |
| 11 | Chose onshore gas transmission for Version 2 and listed the fields in PHMSA's flagged file | Gas transmission has the mileage needed for rates and the age and material fields Version 3 needs |
| 12 | Wrote a 10-phase Version 2 roadmap with GitHub checkpoints | Keeps the build in order and fully documented |
| 13 | Started a valve and emergency shutdown (ESD) analysis based on industry feedback | PHMSA records whether a shutdown happened, not whether it worked, so narratives need to be coded by hand |

---

## Work in Progress

### Valve and Emergency Shutdown Analysis (Version 1 Extension)

A LinkedIn reader who specializes in cryogenic valves asked how many incidents involved valves or emergency shutdown functions. Automated flags found:

| Measure | Incidents |
|---|---|
| A valve is the item involved | 13 |
| A valve is mentioned in the item, failure details or narrative (upper bound) | 29 |
| Emergency shutdown reported | 32 |

The next step is to code all 32 shutdown narratives by hand for shutdown scope, pump trip, valve closure and confirmed isolation. If a narrative doesn't say, it is coded "Not stated," never "No." The analysis keeps **isolation reliability** (whether a valve reached and held its intended position) separate from **maintenance discipline** (whether valve work followed written procedures and schedules). Incident files capture reportable failures, not successful valve operations, so they can't produce a true reliability rate.

### Version 2: Gas Transmission Incident Rates (Planned)

- **Population:** onshore gas transmission incidents from PHMSA's flagged incident file (`gtggungs2010toPresent.xlsx`)
- **Denominator:** onshore transmission miles by state and year, from PHMSA annual reports
- **Data model:** incidents are aggregated to year, state and system type before joining to mileage, so annual miles aren't repeated for every incident
- **Main question:** Which states have the highest incident rates per 10,000 miles, and do they match the states with the most incidents?
- **Caution:** the pipeline definition of `SIGNIFICANT` differs from the LNG one, so the two can't be compared directly

---

## Roadmap

- [x] Version 1 data preparation, validation and Tableau dashboard
- [x] Version 1 published on Tableau Public (revision 3.1)
- [x] Reporting-threshold label corrected on the trend chart
- [x] Gas-specific escalation measure defined
- [x] Version 2 dataset selected and field list pulled
- [ ] Confirm the published map uses the gas-specific escalation measure (4 events)
- [ ] Hand-code the 32 shutdown narratives and build a "Valves & ESD" view
- [ ] Measure missing and "Unknown" values field by field
- [ ] Version 2: scope, sources, incident and mileage notebooks, rate table, dashboard
- [ ] Version 3: combine pipe age and material with Version 2 rates to rank infrastructure

---

## Repository Structure

```
aging-infrastructure-risk-dashboard/
├── README.md                      # this file: series overview
├── version-1-lng-dashboard/       # complete: LNG facility incidents
│   ├── datasource/                # raw (read only), lookup and processed data
│   ├── notebooks/                 # 01 load, 02 lookup, 03 validation and export
│   ├── tableau/                   # Version1_FiveViews.twbx
│   ├── images/
│   └── README.md
├── version-2-gas-transmission/    # planned
└── version-3-aging-infrastructure/  # planned
```

---

## Data Sources

- [PHMSA Pipeline Incident Flagged Files](https://www.phmsa.dot.gov/data-and-statistics/pipeline/pipeline-incident-flagged-files): LNG and gas transmission incident reports
- [PHMSA incident and accident data](https://www.phmsa.dot.gov/data-and-statistics/pipeline/distribution-transmission-gathering-lng-and-liquid-accident-and-incident-data): LNG incident downloads
- [PHMSA annual report data](https://www.phmsa.dot.gov/data-and-statistics/pipeline/gas-distribution-gas-gathering-gas-transmission-hazardous-liquids): pipeline mileage for Version 2

## Limitations

- **Data is operator-reported.** Core required fields are generally complete. Detailed fields are more often blank or marked "Unknown."
- **Reporting rules changed in 2021**, so trends reflect reporting criteria as well as events.
- **Costs are dominated by rare events.** Totals are very sensitive to single large incidents.
- **Data is refreshed regularly.** PHMSA's current LNG file has 54 incident narratives, compared with 53 in the Version 1 extract, so refreshed figures may differ slightly.

## Tools

Python · pandas · JupyterLab · Excel · Tableau Public · GitHub

## Author

John Mutchka, Pittsburgh, PA · [Tableau Public profile](https://public.tableau.com/app/profile/john.mutchka)
