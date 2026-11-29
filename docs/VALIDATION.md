# Definitions, validation and limits

This page answers the questions a skeptical reviewer should ask: what each headline number means, how it was tested, and what it does **not** prove.

## Source snapshot

| | |
|---|---|
| Dataset | NYCHA Electric Consumption And Cost, NYC Open Data `jr24-e7cr` (dataset last updated Feb 9, 2026) |
| Filter | `service_end_date >= '2023-12-01' AND service_start_date < '2025-02-01'` |
| Rows | 51,854 |
| SHA-256 of the CSV used | `db1f468f41f1b518851eb189576690474a4356a1febaf82ef46c57c4e81fadb1` |
| Tie-out | 1,374,104,258.56 kWh · $226,136,812.49 |

The portal is refreshed periodically. A later pull can differ; compare its row count and checksum before comparing results. `scripts/nycha_profile.py` reprints the headline numbers from the CSV.

## Grain and keys

- **Bill line** = one row = one `umis_bill_id` × one `meter_number`. That pair never repeats (Group By, max count 1).
- **Bill** = one distinct `umis_bill_id` (a statement). 15,873 bills; one bill covers up to 68 meters.
- **Meter** = one distinct `meter_number`.

## What "reconciled to the dollar" means

It is a **computational tie-out of the source export under the documented transformations**:

1. Raw export (all 51,854 rows) → raw 2024 by day-weighted proration of valid billing periods → clean 2024 after the logged treatments.
2. Every step is a formula; the check cells (expected vs calendarized, raw proration vs month split, clean activity vs kept + filled rows) all read 0.

It does **not** verify the export against original utility invoices or meter data. Nothing in this project checks whether the utility billed correctly.

## Observed vs imputed kWh

| | kWh (2024) | Share |
|---|---:|---:|
| Observed (metered or utility-estimated, as reported) | 1,114,708,127 | 99.61% |
| Imputed by me for bills with energy charges but no kWh | 4,350,151 | 0.39% |
| **Clean total** | **1,119,058,278** | 100% |

- **Rule:** imputed kWh = the bill line's energy charges ÷ the median energy $/kWh of its rate class (classes with 30+ priced rows), falling back to the utility's median when the rate class is missing or thin. 49 of 220 lines used a rate-class median; 171 used the utility fallback (118 Con Edison, 81 PSEG Long Island, 21 NYPA).
- **Sensitivity:** using the 25th or 75th percentile rate instead of the median gives 4,061,308 to 4,574,026 kWh (0.36% to 0.41% of the total).
- Every imputed line carries `kwh_filled_flag = Y`. Imputed kWh is a placeholder pending source bills; it should not be used for emissions reporting without a defensible rate.

## Bills with energy charges but no kWh: 223 vs 220

| Count | Rows (bill lines) | Distinct bills | Meters |
|---|---:|---:|---:|
| Flagged: kWh = 0 or blank and energy charges > 0 | 223 | 223 | 61 |
| less: invalid billing period (excluded, 0 kWh) | 3 | 3 | |
| **Filled** | **220** | **220** | **60** |
| of which touch 2024 | 163 | 163 | 46 |

Each flagged row is on a different bill, so rows and bills are equal here.

## Same meter and period billed twice

- **Rule:** two rows with the same `meter_number`, `service_start_date` and `service_end_date`.
- **Found:** 108 pairs (216 rows). Every pair has two different bill IDs, and all are in revenue months 2025-01 and 2025-02. The pairs come from whole statements issued twice for the same meters and period (for example bills 15554563 and 15672549 share 36 meters), which looks like a reissued batch.
- **Treatment:** 36 pairs are both empty and 41 have one empty row; the empty row is dropped. For the 31 conflicting pairs, the later bill ID is kept as the rebill. **This is an assumption, not a verified fact:** the later bill has the higher kWh in only 9 of 31 conflicts, so there is no evidence either way. The customer is asked to confirm.
- **Effect of the choice (2024 kWh):**

| Treatment of the 31 conflicts | Change vs keeping both |
|---|---:|
| Keep later bill (used) | −112,557 (−0.010%) |
| Keep earlier bill | −159,936 (−0.014%) |
| Keep both | 0 (risks double counting) |

Only 53 of the 108 pairs have any days in 2024.

## "149 meters estimated on every 2024 bill"

- **Test:** the meter has at least one valid bill line touching 2024, **every** such line has `estimated = Y`, and the meter carries 2024 kWh > 0.
- **Coverage:** 101 of the 149 meters have bills covering all 366 days of 2024; 119 cover at least 300 days; the shortest covers 12 days. So the precise statement is "every observed 2024 bill for these meters was marked estimated", not "estimated all year" for all 149.
- The data cannot say *why* reads stayed estimated or whether actual reads exist. The recommendation is to ask the customer.

## Monthly allocation: May +17.7%, year +0.34%

- **Calendarized:** raw valid bill lines (before cleaning), kWh split across calendar months by days, billing period treated as [start, end). Bills crossing Jan 1 or Dec 31 contribute only their 2024 days.
- **Revenue month:** the same raw pull, summed by the utility's `revenue_month` (2024-01 … 2024-12), no proration.
- **Results:** year 1,114,820,684 vs 1,111,002,633 kWh (+0.34%); May 87,974,928 vs 74,748,921 (+17.7%); largest monthly gap 13.2M kWh.
- **Assumption:** day-weighting assumes usage is even across each billing period. The monthly figures are an **allocation estimate**, not measured monthly usage. Interval data would be needed to measure it.

## What this project does not show

- That the utility's bills are correct.
- That imputed kWh equals real usage.
- That each duplicate pair is a rebill rather than a split or adjustment.
- Why reads stayed estimated, or that actual reads can be obtained.
