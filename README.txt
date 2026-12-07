84-Day Evaluation Dataset
Bounded Large Language Model Supervision for Transmission-Pump Scheduling:
Balancing Supply Reliability, Energy Cost, and Carbon Emissions
(Sustainability, 2026; DOI to be added upon publication)

Overview
This dataset contains the daily records of the 84-day evaluation reported in the
manuscript. Facility identifiers were replaced with the anonymized labels used in the
manuscript (B DWTP, C Reservoir, pumps PU1–PU5), and short Korean annotations in the
original records were translated into English. No numeric values were changed.
Evaluation run ID: V4-INSTRUMENTED-20261020. Dataset assembled on 11 November 2026.

Files
1. README.txt — this guide, including data limitations.
2. MANIFEST.json — checksums of the retained code and inputs, run metadata, processing
   stages, and the mapping between dates, runs, and outputs. JSONL line numbers are
   1-based; CSV row numbers exclude the header.
3. DAILY_84.csv — 84 rows x 66 columns: baseline versus LLM-selected energy, cost,
   pumped volume, SEC, minimum/terminal reservoir levels, pump switches, CO2 emissions,
   and hourly demand multipliers.
4. CANDIDATES_543.jsonl — all 543 retained daily candidates, including full 5 x 24
   schedules, energy, cost, levels, original selection scores, and available
   post hoc hydraulic records.
5. BASELINES_84.jsonl — all 84 baseline schedules, original records, fixed-schedule
   replay quantities, and computed metrics including SEC.
6. SELECTIONS_168.jsonl — LLM-based and rule-based selections (84 days x 2), linked
   candidates, weights, and decision traces.
7. CHECKSUMS.csv — SHA-256 hashes and byte sizes of files 2–6 (excludes README.txt
   and itself).

Start with DAILY_84.csv. Each JSONL file contains one complete JSON record per line.
The full code, model, and raw-log archive is retained by the authors and is not part of
this public dataset; its checksum is recorded in MANIFEST.json. References to sources/
point to that archive. This dataset is not a standalone rerun environment.

Units and definitions
- Energy: kWh/day. Pumped volume: m3/day.
- SEC (kWh/m3) = original simulated energy / replay pumped volume.
- Replay pumped volume integrates positive pump flow over the internal hydraulic event
  durations of a fixed-schedule EPANET replay.
- Cost: USD/day under the historical tariff recorded with the original results.
- Prefixes: base_ = baseline; sel_ = LLM-selected; d_ = selected minus baseline.
- Lmin / L24: minimum and terminal reservoir levels (m).
- SEC is based on pumped volume, not demand.
- Demand multipliers are dimensionless.
- Switch counts exclude midnight boundaries.
- Schedules: rows PU1–PU5, columns hours 00–23.
- CO2 emission factor: 478.1 g CO2-eq/kWh (0.4781 kg CO2-eq/kWh), applied uniformly.
  DAILY_84.csv reports base_CO2_kg, sel_CO2_kg, and d_CO2_kg (selected minus baseline).
  submission_CO2_kg in the candidate and selection files and computed_metrics.CO2_kg
  in the baseline file use the same factor.
- Original nested records and WEC scores are kept as historical outputs and were not
  recalculated. No new schedule selection was performed for this dataset.

Coverage and limitations
- All 84 baseline and all 84 LLM-selected schedules include replay pumped volume and SEC.
- The remaining 459 candidates do not include replay pumped volume or SEC; these fields
  are null and were not estimated.
- The original evaluation results and the later fixed-schedule replays are separate
  processing stages. A total of 168 EPANET replays (84 baseline + 84 selected) were
  performed after the original run. No new simulations or LLM API calls were made
  when this dataset was assembled.
- The Git commit used at execution time was not recorded. The SHA-256 of the retained
  code identifies the code snapshot but does not independently prove which code was
  loaded during the original execution.
- The first 20-day checkpoint has no separate metadata; its run ID is linked through
  the call logs.
- The LLM nodes were called directly rather than through the LangGraph runtime. The
  interpreter node returned no usable structured output on 84 of 84 days.
- This dataset does not establish out-of-sample evaluation, repeated-run stability, or
  a causal advantage of LLM supervision.
- Feasibility flags in the original candidate records do not certify compliance with
  every later operating requirement.

Citation
If you use this dataset, please cite the article above.
