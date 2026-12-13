# Canary Run History

This file records the results of weekly canary benchmark runs. Each row represents one run against the fixed benchmark suite.

## Schema

| Column               | Type       | Description                                   |
| -------------------- | ---------- | --------------------------------------------- |
| date                 | YYYY-MM-DD | Date of canary run                            |
| run_id               | string     | Unique identifier (e.g., run-20260426-123456) |
| headline\_%          | number     | CI-pass-rate-on-first-PR (0-100)              |
| tokens_avg           | number     | Average tokens per feature                    |
| completion\_%        | number     | Feature completion rate (0-100)               |
| stack_breakdown_json | JSON       | Per-stack metrics as JSON object              |

## History

| date       | run_id              | headline\_% | tokens_avg | completion\_% | stack_breakdown_json                      |
| ---------- | ------------------- | ----------- | ---------- | ------------- | ----------------------------------------- |
| 2026-04-26 | run-20260426-183854 | 100         | 42516      | 100           | {"backend":100,"data":100,"frontend":100} |
2026-05-17 | run-20260517-040021 | 100 | 44648 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-05-24 | run-20260524-041045 | 100 | 41133 | 67 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-05-31 | run-20260531-042331 | 100 | 43434 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-06-07 | run-20260607-043840 | 100 | 46370 | 67 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-06-14 | run-20260614-044741 | 67 | 42457 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 0
}
2026-06-21 | run-20260621-045628 | 67 | 46779 | 100 | {
  "backend": 100,
  "data": 0,
  "frontend": 100
}
2026-06-28 | run-20260628-042154 | 100 | 46115 | 67 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-07-05 | run-20260705-040025 | 100 | 44824 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-07-12 | run-20260712-033016 | 100 | 42210 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-07-19 | run-20260719-032650 | 67 | 42266 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 0
}
2026-07-26 | run-20260726-033209 | 100 | 43500 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-08-02 | run-20260802-033004 | 100 | 42380 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-08-09 | run-20260809-020715 | 100 | 46060 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-08-16 | run-20260816-014209 | 100 | 40549 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-08-23 | run-20260823-014432 | 67 | 42721 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 0
}
2026-08-30 | run-20260830-045126 | 67 | 46318 | 67 | {
  "backend": 100,
  "data": 100,
  "frontend": 0
}
2026-09-06 | run-20260906-040014 | 67 | 43736 | 100 | {
  "backend": 0,
  "data": 100,
  "frontend": 100
}
2026-09-13 | run-20260913-041612 | 100 | 44814 | 67 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-09-20 | run-20260920-042533 | 100 | 45481 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-09-27 | run-20260927-044708 | 67 | 47069 | 33 | {
  "backend": 0,
  "data": 100,
  "frontend": 100
}
2026-10-04 | run-20261004-052022 | 100 | 42620 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-10-11 | run-20261011-051105 | 33 | 46071 | 100 | {
  "backend": 100,
  "data": 0,
  "frontend": 0
}
2026-10-18 | run-20261018-035925 | 100 | 44860 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-10-25 | run-20261025-040809 | 67 | 42390 | 67 | {
  "backend": 100,
  "data": 100,
  "frontend": 0
}
2026-11-01 | run-20261101-052843 | 67 | 44220 | 67 | {
  "backend": 100,
  "data": 100,
  "frontend": 0
}
2026-11-08 | run-20261108-053038 | 100 | 44808 | 67 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-11-15 | run-20261115-055040 | 67 | 44441 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 0
}
2026-11-22 | run-20261122-060317 | 100 | 41813 | 33 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-11-29 | run-20261129-064709 | 100 | 47313 | 67 | {
  "backend": 100,
  "data": 100,
  "frontend": 100
}
2026-12-06 | run-20261206-065301 | 67 | 48546 | 100 | {
  "backend": 100,
  "data": 100,
  "frontend": 0
}
2026-12-13 | run-20261213-124904 | 67 | 40817 | 100 | {
  "backend": 100,
  "data": 0,
  "frontend": 100
}
