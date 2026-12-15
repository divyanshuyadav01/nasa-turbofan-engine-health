# Turbofan Engine Health Monitoring (NASA C-MAPSS FD001)

Early-warning analysis and Power BI dashboard built on NASA's turbofan engine degradation data.

## Problem
Engines in this dataset fail after very different lifespans (from 128 to 362 cycles), so fixed-schedule maintenance is either wasteful or late. Question: which sensors signal degradation early, and can a simple alert rule warn before failure?

## Dataset
NASA C-MAPSS, FD001 subset (from Kaggle): 100 engines, 20631 sensor records, 21 sensors and 3 operating settings per cycle.

## Tools
Python (pandas, NumPy, Matplotlib, Seaborn), Google Colab, Power BI

## Approach
1. Calculated Remaining Useful Life (RUL) for every engine.
2. Removed 7 constant sensors (s1, s5, s6, s10, s16, s18, s19)
3. Compared sensor averages in the first 50 cycles against the last 30 cycles before failure, and checked correlation with RUL.
4. Smoothed s4, s11 and s15 with a 10-cycle rolling mean.
5. Built an alert rule: threshold = healthy-phase mean + 2 standard deviations; alert when at least 2 of the 3 sensors exceed their threshold for 3 consecutive cycles (counted after cycle 50).
6. Built a Power BI dashboard with KPIs, sensor trends, a lead-time histogram and an engine table.

## Key findings
- Sensors s4, s11, s15, s17 and s3 rise before failure, while s20, s21, s7 and s12 fall.
- The alert rule flagged all 100 engines, a median of 44.5 cycles before failure (range 14 to 141 cycles).
- False alerts in the healthy phase: 0.1%.

## Dashboard
<img width="1920" height="1020" alt="dashboard" src="https://github.com/user-attachments/assets/79ef7770-1568-4166-b969-8ea575c07783" />


## Limitations
- The alert threshold and the false alarm rate were both measured on the same training data (first 50 cycles as the healthy baseline), so the false alarm rate is likely optimistic. Next step: test the rule on test_FD001.
- Averages beyond ~300 cycles come from very few engines, so those trend lines are noisy.
- This is a rule-based alert, not a trained prediction model.

## Files
- `notebooks/` - analysis notebook
- `dashboard/` - Power BI file and screenshot
- `data/` - engine-level summary

Dataset: NASA C-MAPSS (Kaggle, "NASA Turbofan Jet Engine Data Set").
