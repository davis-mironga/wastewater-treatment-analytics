# Cleaning Log

Every change to the data is recorded here: what, why, and row counts.
Raw files in `data/raw/` are never modified.

| # | Date | Finding / Action | Rows before | Rows after | Raw file changed? |
|---|------|------------------|-------------|------------|-------------------|
| 1 | 2026-11-25 | `water-treatment.data` has 596 lines: 527 data rows plus 69 blank lines. Each data row has 39 fields (date + 38 attributes). No duplicate dates. Blank lines are ignored at load time. | 596 lines | 527 rows | No |
| 2 | 2026-11-25 | Parsed `date` (format `D-d/m/yy`) into new column `date_parsed` in memory. 527 rows, no duplicates, range 1990-01-01 to 1991-10-30. | 527 | 527 | No |
| 3 | 2026-11-25 | Missing-value counts match the `.names` documentation for all 38 variables. | 527 | 527 | No |
| 4 | 2026-11-25 | No variable exceeds 12% missing (highest: RD-DBO-P 11.8%). No values imputed or removed. | 527 | 527 | No |
| 5 | 2026-11-25 | Documentation names the last variable `RD-SED-G` in one place and `RD-SSED-G` in another. We use `RD-SED-G`. | 527 | 527 | No |
| 6 | 2026-11-26 | Raw file is not in date order: 12 backward jumps, all at month starts (13 ascending runs). A sorted copy has 527 rows and no duplicate dates. Original position kept in `file_row`. | 527 | 527 | No |
| 7 | 2026-11-26 | September 1991 has no records (gap 1991-08-30 to 1991-10-01). Limits time-based analysis. | 527 | 527 | No |
| 8 | 2026-11-26 | Created `data/processed/water_treatment_clean.csv` with `src/cleaning.py`: named columns, `?` read as missing, dates parsed, rows sorted by date, original position kept in `file_row`. No values imputed or removed. | 527 | 527 | No |
| 9 | 2026-12-09 | Computed whole-plant removal (E to S) for BOD, COD, SS on paired days (n=496/506/522). Validated against RD-DBO-G, RD-DQO-G, RD-SS-G: max difference 0.28 points, 0 days over the 1-point rule. Two negative-removal days (BOD, COD) kept and flagged. | 527 | 527 | No |
| 10 | 2026-12-09 | Bootstrap 95% CIs for median removal (10,000 resamples, seed 42): BOD 89.8-90.6, COD 78.3-79.8, SS 90.4-91.1. Assumes independent days (limitation). | 527 | 527 | No |
| 11 | 2026-12-09 | Flagged unusual effluent days (robust z-score >3.5 and IQR rule, both required): BOD 14, COD 10, SS 23; 26 days on at least one pollutant, 7 on all three. Flags are statistical anomalies only. No rows removed. | 527 | 527 | No |
