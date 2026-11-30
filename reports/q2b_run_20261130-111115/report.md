# VAE Batch Audit Report: Flagged Anomalies

*Published by the VAE Auditor agent on 2026-11-30. Model: `gemini-3.5-flash-lite`. Batch: 200 images. Flagged: 23.*

## Summary

An audit of 200 images using a variational autoencoder anomaly detector identified 36 images above the 90th percentile threshold (197.3). By checking ink-matched percentiles to control for stroke thickness, 23 images were confirmed as genuine structural anomalies with high reconstruction error and ink-matched percentiles above 90.

## Flagged images (23)

| Image id | Score | Ink-matched percentile | Agent's evidence |
|---:|---:|---:|---|
| 83 | 405.4 | 99.9 | Anomaly score 405.4 is the highest in the batch, with an ink-matched percentile of 99.9. |
| 11 | 351.9 | 98.7 | Anomaly score 351.9 with an ink-matched percentile of 98.7. |
| 125 | 316.2 | 100.0 | Anomaly score 316.2 with an ink-matched percentile of 100. |
| 36 | 301.1 | 99.0 | Anomaly score 301.1 with an ink-matched percentile of 99. |
| 56 | 290.6 | 97.0 | Anomaly score 290.6 with an ink-matched percentile of 97. |
| 76 | 287.8 | 98.5 | Anomaly score 287.8 with an ink-matched percentile of 98.5. |
| 71 | 285.7 | 98.9 | Anomaly score 285.7 with an ink-matched percentile of 98.9. |
| 3 | 268.9 | 96.5 | Anomaly score 268.9 with an ink-matched percentile of 96.5. |
| 181 | 267.2 | 99.1 | Anomaly score 267.2 with an ink-matched percentile of 99.1. |
| 121 | 255.7 | 99.6 | Anomaly score 255.7 with an ink-matched percentile of 99.6. |
| 114 | 255.5 | 98.3 | Anomaly score 255.5 with an ink-matched percentile of 98.3. |
| 152 | 252.0 | 97.2 | Anomaly score 252.0 with an ink-matched percentile of 97.2. |
| 138 | 246.7 | 100.0 | Anomaly score 246.7 with an ink-matched percentile of 100. |
| 188 | 244.9 | 98.2 | Anomaly score 244.9 with an ink-matched percentile of 98.2. |
| 153 | 241.3 | 98.0 | Anomaly score 241.3 with an ink-matched percentile of 98.0. |
| 12 | 235.8 | 98.4 | Anomaly score 235.8 with an ink-matched percentile of 98.4. |
| 63 | 235.5 | 94.8 | Anomaly score 235.5 with an ink-matched percentile of 94.8. |
| 31 | 235.3 | 97.8 | Anomaly score 235.3 with an ink-matched percentile of 97.8. |
| 189 | 235.0 | 96.1 | Anomaly score 235.0 with an ink-matched percentile of 96.1. |
| 85 | 233.1 | 94.3 | Anomaly score 233.1 with an ink-matched percentile of 94.3. |
| 15 | 231.3 | 96.7 | Anomaly score 231.3 with an ink-matched percentile of 96.7. |
| 130 | 220.1 | 97.3 | Anomaly score 220.1 with an ink-matched percentile of 97.3. |
| 57 | 201.8 | 93.5 | Anomaly score 201.8 with an ink-matched percentile of 93.5. |

## Figures

![VAE Flagged Anomalies (High Reconstruction Error & High Ink-Matched Percentile)](figures/contact_sheet_1.png)

## Reference thresholds (seen-digit training scores)

- p90_of_seen_training_scores: 197.3
- p95_of_seen_training_scores: 219.9
- p99_of_seen_training_scores: 271.0

---
*Scores and percentiles in the table were filled in by code from tool results. The summary and the evidence column were written by the model.*
