Q1 — 84-day run manifest and daily records
Public version. Facility identifiers were replaced with the anonymized labels used in the
manuscript (B DWTP, C Reservoir, pumps PU1–PU5), and short Korean annotations in the
original records were translated into English. No numeric values were changed.
Series: V4-INSTRUMENTED-20261020. Retrospective submission assembled 2026-11-11.

Seven files only:
1. README.txt — this guide and limitations.
2. MANIFEST.json — retained code/input checksums, historical metadata, processing stages,
   and date/run/output mapping. JSONL lines are 1-based; CSV row numbers exclude header.
3. DAILY_84.csv — 84 x 66: baseline versus LLM-selected energy, historical cost,
   pumped volume, SEC, minimum/terminal levels, switches, CO2 and hourly demand multipliers.
4. CANDIDATES_543.jsonl — all retained daily candidates, including full 5x24 schedules,
   energy/cost/levels, original legacy scores and available posthoc hydraulic records.
5. BASELINES_84.jsonl — all baseline schedules, original records, Q4 replay quantities,
   and explicit computed metrics including SEC.
6. SELECTIONS_168.jsonl — LLM/rule selections, candidate links, weights and traces.
7. CHECKSUMS.csv — exact SHA-256 and byte size of the six files above (excludes itself).

Read DAILY_84.csv first. JSONL is one complete JSON record per line, not a spreadsheet.
The full code/model/raw-log archive is retained separately as Q1_84day_data_20261111.zip.
It is not duplicated in this compact submission. References to sources/ are inside that
full archive; MANIFEST.json records its checksum. This is not a standalone rerun environment.

Units and calculations:
Energy kWh/day; pumped volume m3/day; SEC kWh/m3 = ORIGINAL energy / Q4 replay pumped volume.
Q4 volume integrates positive pump flow over internal hydraulic event durations.
Cost USD/day under the ORIGINAL historical tariff, not the proposed 2019 tariff.
base_ = baseline; sel_ = LLM-selected; d_ = selected minus baseline.
Lmin/L24 are tank minimum/terminal levels in metres; SEC uses pumped volume, not demand.
Demand multiplier columns are dimensionless. Switch counts exclude midnight boundaries.
Schedules: rows PU1–PU5, columns hours 00–23. The submission uses one CO2 factor:
478.1 g = 0.4781 kg CO2-eq/kWh.
DAILY_84.csv uses base_CO2_kg, sel_CO2_kg, d_CO2_kg; the last is selected minus baseline.
Candidate/selection submission_CO2_kg and baseline computed_metrics.CO2_kg use the same factor.
Original nested records/WEC scores and the separate full audit archive remain unchanged
historical evidence, not recalculated selection scores. No new schedule selection was performed.

Coverage and limitations (must accompany the data):
- All 84 baselines AND all 84 LLM-selected schedules have pumped-volume and SEC values.
- The other 459 candidates lack Q4 volume/SEC in this bundle; nulls are not estimated.
- Original results and later Q4 fixed-schedule replays are different processing stages.
  Q4 performed 168 EPANET replays previously. Packaging performed no new simulation/API calls.
- Execution-time Git commit was not recorded. Retained code SHA-256 identifies the snapshot;
  it is not independent proof of all code actually loaded during the historical execution.
- The first 20-day checkpoint lacks independent metadata; its run ID is linked via call logs.
- These results used direct node calls, not the LangGraph runtime. The interpreter returned
  no usable structured output on 84/84 days. This data bundle does not establish out-of-time
  evaluation, repeated-run stability, or a causal LLM advantage.
- Legacy candidate feasibility flags do not certify every later operating requirement.
