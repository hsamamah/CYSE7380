# VAE Anomaly Audit Report: Flagged Anomalous Digits

*Published by the VAE Auditor agent on 2026-11-30. Model: `gemini-3.5-flash-lite`. Batch: 200 images. Flagged: 23.*

## Summary

Out of 200 images audited, 23 images exceeded both the 90th percentile overall threshold (197.3) and the 90th percentile ink-matched threshold, confirming them as genuine anomalies rather than artifacts of stroke thickness. Scores for the flagged images ranged from 201.8 to 405.4, with ink-matched percentiles between 93.5 and 100.

## Flagged images (23)

| Image id | Score | Ink-matched percentile | Agent's evidence |
|---:|---:|---:|---|
| 83 | 405.4 | 99.9 | Score 405.4 (100th percentile overall, 99.9th ink-matched percentile with 163.1 ink). |
| 11 | 351.9 | 98.7 | Score 351.9 (99.9th percentile overall, 98.7th ink-matched percentile with 185.3 ink). |
| 125 | 316.2 | 100.0 | Score 316.2 (99.7th percentile overall, 100th ink-matched percentile with 104.2 ink). |
| 36 | 301.1 | 99.0 | Score 301.1 (99.6th percentile overall, 99th ink-matched percentile with 148.8 ink). |
| 56 | 290.6 | 97.0 | Score 290.6 (99.4th percentile overall, 97th ink-matched percentile with 166.7 ink). |
| 76 | 287.8 | 98.5 | Score 287.8 (99.4th percentile overall, 98.5th ink-matched percentile with 145.9 ink). |
| 71 | 285.7 | 98.9 | Score 285.7 (99.3rd percentile overall, 98.9th ink-matched percentile with 137.1 ink). |
| 3 | 268.9 | 96.5 | Score 268.9 (98.9th percentile overall, 96.5th ink-matched percentile with 153.3 ink). |
| 181 | 267.2 | 99.1 | Score 267.2 (98.9th percentile overall, 99.1st ink-matched percentile with 118.1 ink). |
| 121 | 255.7 | 99.6 | Score 255.7 (98.3rd percentile overall, 99.6th ink-matched percentile with 99.7 ink). |
| 114 | 255.5 | 98.3 | Score 255.5 (98.3rd percentile overall, 98.3rd ink-matched percentile with 118.8 ink). |
| 152 | 252.0 | 97.2 | Score 252 (98.1st percentile overall, 97.2nd ink-matched percentile with 136.4 ink). |
| 138 | 246.7 | 100.0 | Score 246.7 (97.8th percentile overall, 100th ink-matched percentile with 70.1 ink). |
| 188 | 244.9 | 98.2 | Score 244.9 (97.7th percentile overall, 98.2nd ink-matched percentile with 116.9 ink). |
| 153 | 241.3 | 98.0 | Score 241.3 (97.4th percentile overall, 98th ink-matched percentile with 119.4 ink). |
| 12 | 235.8 | 98.4 | Score 235.8 (97th percentile overall, 98.4th ink-matched percentile with 101.1 ink). |
| 63 | 235.5 | 94.8 | Score 235.5 (96.9th percentile overall, 94.8th ink-matched percentile with 129.1 ink). |
| 31 | 235.3 | 97.8 | Score 235.3 (96.9th percentile overall, 97.8th ink-matched percentile with 116 ink). |
| 189 | 235.0 | 96.1 | Score 235 (96.9th percentile overall, 96.1st ink-matched percentile with 131.8 ink). |
| 85 | 233.1 | 94.3 | Score 233.1 (96.7th percentile overall, 94.3rd ink-matched percentile with 136.3 ink). |
| 15 | 231.3 | 96.7 | Score 231.3 (96.5th percentile overall, 96.7th ink-matched percentile with 117.9 ink). |
| 130 | 220.1 | 97.3 | Score 220.1 (95th percentile overall, 97.3rd ink-matched percentile with 101.3 ink). |
| 57 | 201.8 | 93.5 | Score 201.8 (91.3rd percentile overall, 93.5th ink-matched percentile with 102.7 ink). |

## Figures

![Anomalous Digits Identified in Batch](figures/contact_sheet_1.png)

## Reference thresholds (seen-digit training scores)

- p90_of_seen_training_scores: 197.3
- p95_of_seen_training_scores: 219.9
- p99_of_seen_training_scores: 271.0

---
*Scores and percentiles in the table were filled in by code from tool results. The summary and the evidence column were written by the model.*
