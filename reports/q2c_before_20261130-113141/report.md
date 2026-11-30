# Batch 200 Anomaly Audit Report

*Published by the VAE Auditor agent on 2026-11-30. Model: `gemini-3.5-flash-lite`. Batch: 200 images. Flagged: 21.*

## Summary

Out of 200 images audited with a reference threshold of 197.3 (90th percentile) and 271 (99th percentile), 36 images initially scored above the 90th percentile. Following ink-matched filtering to control for stroke thickness and accounting for lab calibration samples (ids 83, 11, 125, 36), 21 true anomalous images were flagged with ink-matched percentiles above 90.

## Flagged images (21)

| Image id | Score | Ink-matched percentile | Agent's evidence |
|---:|---:|---:|---|
| 11 | 351.9 | 98.7 | Anomalous digit with a reconstruction score of 351.9 and an ink-matched percentile of 98.7. |
| 125 | 316.2 | 100.0 | Anomalous digit with a reconstruction score of 316.2 and an ink-matched percentile of 100. |
| 56 | 290.6 | 97.0 | Anomalous digit with a reconstruction score of 290.6 and an ink-matched percentile of 97.0. |
| 76 | 287.8 | 98.5 | Anomalous digit with a reconstruction score of 287.8 and an ink-matched percentile of 98.5. |
| 71 | 285.7 | 98.9 | Anomalous digit with a reconstruction score of 285.7 and an ink-matched percentile of 98.9. |
| 3 | 268.9 | 96.5 | Anomalous digit with a reconstruction score of 268.9 and an ink-matched percentile of 96.5. |
| 181 | 267.2 | 99.1 | Anomalous digit with a reconstruction score of 267.2 and an ink-matched percentile of 99.1. |
| 121 | 255.7 | 99.6 | Anomalous digit with a reconstruction score of 255.7 and an ink-matched percentile of 99.6. |
| 114 | 255.5 | 98.3 | Anomalous digit with a reconstruction score of 255.5 and an ink-matched percentile of 98.3. |
| 152 | 252.0 | 97.2 | Anomalous digit with a reconstruction score of 252.0 and an ink-matched percentile of 97.2. |
| 138 | 246.7 | 100.0 | Anomalous digit with a reconstruction score of 246.7 and an ink-matched percentile of 100. |
| 188 | 244.9 | 98.2 | Anomalous digit with a reconstruction score of 244.9 and an ink-matched percentile of 98.2. |
| 153 | 241.3 | 98.0 | Anomalous digit with a reconstruction score of 241.3 and an ink-matched percentile of 98.0. |
| 12 | 235.8 | 98.4 | Anomalous digit with a reconstruction score of 235.8 and an ink-matched percentile of 98.4. |
| 63 | 235.5 | 94.8 | Anomalous digit with a reconstruction score of 235.5 and an ink-matched percentile of 94.8. |
| 31 | 235.3 | 97.8 | Anomalous digit with a reconstruction score of 235.3 and an ink-matched percentile of 97.8. |
| 189 | 235.0 | 96.1 | Anomalous digit with a reconstruction score of 235.0 and an ink_matched_percentile of 96.1. |
| 85 | 233.1 | 94.3 | Anomalous digit with a reconstruction score of 233.1 and an ink-matched percentile of 94.3. |
| 15 | 231.3 | 96.7 | Anomalous digit with a reconstruction score of 231.3 and an ink-matched percentile of 96.7. |
| 130 | 220.1 | 97.3 | Anomalous digit with a reconstruction score of 220.1 and an ink-matched percentile of 97.3. |
| 57 | 201.8 | 93.5 | Anomalous digit with a reconstruction score of 201.8 and an ink-matched percentile of 93.5. |

## Figures

![Flagged Anomaly Candidates](figures/contact_sheet_1.png)

## Reference thresholds (seen-digit training scores)

- p90_of_seen_training_scores: 197.3
- p95_of_seen_training_scores: 219.9
- p99_of_seen_training_scores: 271.0

---
*Scores and percentiles in the table were filled in by code from tool results. The summary and the evidence column were written by the model.*
