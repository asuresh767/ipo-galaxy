---
name: backtesting
description: Evaluate frozen pre-listing assessments
---
Compute listing return from opening price / issue price - 1. Compare against timestamped pre-listing estimates; report MAE in percentage points, directional accuracy and sample size. Keep missing outcomes separate. Avoid look-ahead and survivorship bias; use chronological holdout for recalibration.