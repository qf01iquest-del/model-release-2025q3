# Q3 2025 Model Release — Shortlist

Repository for the Q3 2025 model release package shortlist.

## Contents

- `shortlist.json` — JSON array of the 25 model IDs shortlisted for the Q3 2025 release (source: `ModelEvaluations.xlsx`, Candidates + Benchmarks sheets keyed by `model_id`).

## Release gates

A candidate is shortlisted only when **all** of the following hold:

- `status` is `ready`;
- `license` is `apache-2.0` or `mit`;
- `quality_score` is at least 82.0;
- `latency_ms` is at most 350.

`release_tier` is `GA` when `quality_score` >= 88.0, otherwise `Preview`.

## Companion deliverables

- `release_shortlist.xlsx` — sheet `Shortlist` with columns `model_id`, `family`, `license`, `quality_score`, `latency_ms`, `release_tier`.
- `release_memo.docx` — release memo built from `release_memo_template.docx` with a 4-column shortlist table (merged banner header).
