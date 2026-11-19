# Benchmark Report

This report compares the local `zstandard` checkout against the official `zstd` implementation at the revision pinned in `upstream-zstd.ref`. Numbers measured against any other revision are not comparable: upstream changes its level mapping, parser heuristics, and block splitter between releases.

Notes:
- Rust encode is benchmarked for the currently supported public compression levels `1..=22`.
- Upstream encode is benchmarked for levels `1..=22`.
- Rust decode and upstream decode are benchmarked on the same upstream-produced frame for each row.
- Dictionary cases use the deterministic raw and trained dictionary fixtures emitted by the upstream helper.
- Throughput is machine-local and depends on the current host; use this file for relative comparison, not cross-machine claims.
- Each throughput number is the fastest of 3 timing trials, since background load can only make a trial slower. Ratios are exact byte counts and reproduce exactly; throughput does not. The two sides of each comparison are timed seconds apart inside a ten-minute sweep, so a case's throughput carries drift from wherever it sits in the run: across three sweeps of identical code one case's slow-level count read 4, 4 and 8, and another's decode count 0, 2 and 16. Read the throughput columns as indicative, not as a gate, and do not act on a change of one or two.
- Each trial runs as many iterations as fit its time budget, sized per row from a single probe iteration, so a fast row is measured over a longer loop rather than a slower one being measured more times. Reports generated before this replaced a fixed byte target read low levels over windows of a few milliseconds; their fast-level throughput is measured over too short an interval to compare against numbers here.

| Setting | Value |
| --- | --- |
| Output file | `BENCHMARKS.md` |
| Corpus cases | 11 |
| Input bytes per case | 4194304 |
| Benchmarked levels | `1-22` |
| Case filters | all |
| Block size | 131072 |
| Streaming piece size | 32 KiB |
| Streaming sensitivity pieces | 16 KiB, 128 KiB, 1 MiB |
| zstandard revision | `v0.1.9-dirty` |
| Upstream zstd reference | `v1.5.7` |
| Timing trial budget | 60 ms |
| Iterations per trial | 1-128, sized per row |
| Stage profiling target bytes | 33554432 |
| Timing trials per row (fastest reported) | 3 |

## Coverage Summary

| Metric | Value |
| --- | --- |
| Corpus cases | 11 |
| Total case/level rows | 242 |
| Rust encode rows supported | 242/242 |
| Rust encode rows completed | 242 |
| Rust decode rows completed | 242 |
| Rust encoder level range | -131072..=22 |
| Benchmarked levels | 1-22 |


## Target Gaps

| Metric | Value |
| --- | --- |
| Encode rows below 50% | 0 |
| Decode rows below 50% | 0 |
| Ratio regressions | 26 |
| Ratio regressions above 1% | 0 |
| Cases behind upstream on a third of encode levels | 7 |
| Cases behind upstream on a third of decode levels | 6 |
| Streaming rows above upstream | 18 |
| Streaming rows above upstream by 1% | 0 |
| Streaming rows below upstream by 1% | 65 |

### Throughput by Case

This crate's throughput as a fraction of upstream's, summarized over the benchmarked levels. Above 1.00x is this crate being faster.

The `slow` column counts the case's levels below 90% of upstream, and it is the one to read. A single row's throughput moves a tenth between sweeps of identical code, so no one row means anything here; the median is worth less than it looks too, because a case split into a slow band and a fast one has its median on the boundary between them and crosses it on noise. The worst column says which level to open first once `slow` has flagged the case.

| Case | Encode slow | Encode median | Encode worst | Level | Decode slow | Decode median | Decode worst | Level |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| small-alphabet | 0/22 | 1.54x | 1.00x | 8 | 0/22 | 3.23x | 2.29x | 17 |
| repeated-chunk | 0/22 | 1.71x | 0.96x | 8 | 0/22 | 5.17x | 3.12x | 16 |
| json-records | 11/22 | 0.90x | 0.78x | 5 | 22/22 | 0.82x | 0.75x | 22 |
| log-lines | 14/22 | 0.87x | 0.77x | 5 | 22/22 | 0.83x | 0.80x | 20 |
| mixed-entropy | 12/22 | 0.89x | 0.72x | 5 | 0/22 | 1.24x | 1.16x | 16 |
| wikipedia | 7/22 | 1.05x | 0.70x | 1 | 4/22 | 1.21x | 0.78x | 2 |
| tabular-csv | 13/22 | 0.86x | 0.79x | 5 | 22/22 | 0.84x | 0.74x | 18 |
| binary-structured | 8/22 | 0.94x | 0.79x | 6 | 22/22 | 0.83x | 0.75x | 17 |
| pseudorandom | 7/22 | 0.99x | 0.73x | 16 | 0/22 | 1.28x | 1.25x | 9 |
| raw-dictionary | 8/22 | 0.96x | 0.64x | 6 | 18/22 | 0.88x | 0.81x | 8 |
| trained-dictionary | 11/22 | 0.89x | 0.60x | 3 | 22/22 | 0.81x | 0.75x | 14 |

### Ratio Regressions

Rows where this crate emitted more bytes than upstream, largest relative excess first. The comparison is on exact byte counts: most of these rows differ by a handful of bytes on a multi-megabyte case and are listed for completeness, not as defects.

- raw-dictionary L18 +0.08% (53410 vs 53368 bytes, +42)
- raw-dictionary L19 +0.08% (53410 vs 53368 bytes, +42)
- raw-dictionary L20 +0.08% (53410 vs 53368 bytes, +42)
- raw-dictionary L21 +0.08% (53410 vs 53368 bytes, +42)
- raw-dictionary L22 +0.08% (53410 vs 53368 bytes, +42)
- raw-dictionary L9 +0.05% (58377 vs 58345 bytes, +32)
- raw-dictionary L10 +0.05% (58377 vs 58345 bytes, +32)
- raw-dictionary L14 +0.02% (52211 vs 52200 bytes, +11)
- wikipedia L21 +0.01% (9719 vs 9718 bytes, +1)
- tabular-csv L22 +0.01% (459064 vs 459021 bytes, +43)
- binary-structured L16 +0.01% (522221 vs 522182 bytes, +39)
- binary-structured L17 +0.01% (522226 vs 522187 bytes, +39)
- tabular-csv L20 +0.01% (460817 vs 460784 bytes, +33)
- tabular-csv L21 +0.01% (460817 vs 460784 bytes, +33)
- tabular-csv L19 +0.01% (460820 vs 460787 bytes, +33)
- mixed-entropy L18 +0.01% (1395682 vs 1395604 bytes, +78)
- mixed-entropy L19 +0.01% (1395682 vs 1395605 bytes, +77)
- mixed-entropy L20 +0.01% (1395682 vs 1395605 bytes, +77)
- mixed-entropy L21 +0.01% (1395682 vs 1395605 bytes, +77)
- mixed-entropy L22 +0.01% (1395682 vs 1395605 bytes, +77)
- raw-dictionary L16 +0.00% (52525 vs 52524 bytes, +1)
- binary-structured L19 +0.00% (520950 vs 520945 bytes, +5)
- binary-structured L20 +0.00% (520950 vs 520945 bytes, +5)
- binary-structured L21 +0.00% (520950 vs 520945 bytes, +5)
- binary-structured L22 +0.00% (520950 vs 520945 bytes, +5)
- binary-structured L18 +0.00% (520963 vs 520958 bytes, +5)

### Streaming Size Deltas Above 1%

Signed against upstream's streaming encoder at the same piece size, largest excess first. Negative rows are this crate emitting fewer bytes; they are listed because a streaming size difference in either direction is a block-layout difference, and the direction alone does not say which implementation made the better choice.

- log-lines L8 piece 32 KiB -1.04% (624891 vs 631474 bytes)
- tabular-csv L4 piece 32 KiB -1.21% (635004 vs 642754 bytes)
- wikipedia L3 piece 16 KiB -1.41% (53978 vs 54752 bytes)
- wikipedia L3 piece 32 KiB -1.41% (53978 vs 54752 bytes)
- wikipedia L3 piece 128 KiB -1.41% (53978 vs 54752 bytes)
- wikipedia L3 piece 1 MiB -1.41% (53978 vs 54752 bytes)
- wikipedia L4 piece 32 KiB -1.41% (53978 vs 54752 bytes)
- tabular-csv L5 piece 32 KiB -1.50% (619153 vs 628604 bytes)
- tabular-csv L9 piece 16 KiB -1.94% (533529 vs 544092 bytes)
- tabular-csv L9 piece 32 KiB -1.94% (533529 vs 544092 bytes)
- tabular-csv L9 piece 128 KiB -1.94% (533529 vs 544092 bytes)
- tabular-csv L9 piece 1 MiB -1.94% (533529 vs 544092 bytes)
- tabular-csv L8 piece 32 KiB -1.97% (532403 vs 543126 bytes)
- json-records L8 piece 32 KiB -2.10% (292013 vs 298284 bytes)
- tabular-csv L7 piece 32 KiB -2.12% (583489 vs 596146 bytes)
- json-records L9 piece 16 KiB -2.31% (296381 vs 303380 bytes)
- json-records L9 piece 32 KiB -2.31% (296381 vs 303380 bytes)
- json-records L9 piece 128 KiB -2.31% (296381 vs 303380 bytes)
- json-records L9 piece 1 MiB -2.31% (296381 vs 303380 bytes)
- tabular-csv L6 piece 32 KiB -2.50% (565980 vs 580506 bytes)
- wikipedia L8 piece 32 KiB -2.53% (11319 vs 11613 bytes)
- wikipedia L9 piece 16 KiB -2.53% (11352 vs 11647 bytes)
- wikipedia L9 piece 32 KiB -2.53% (11352 vs 11647 bytes)
- wikipedia L9 piece 128 KiB -2.53% (11352 vs 11647 bytes)
- wikipedia L9 piece 1 MiB -2.53% (11352 vs 11647 bytes)
- wikipedia L7 piece 32 KiB -2.56% (11327 vs 11625 bytes)
- tabular-csv L10 piece 32 KiB -2.60% (535301 vs 549584 bytes)
- wikipedia L10 piece 32 KiB -2.83% (11047 vs 11369 bytes)
- wikipedia L11 piece 32 KiB -2.86% (11017 vs 11341 bytes)
- wikipedia L12 piece 32 KiB -2.86% (11017 vs 11341 bytes)
- wikipedia L14 piece 32 KiB -3.25% (10746 vs 11107 bytes)
- wikipedia L13 piece 32 KiB -3.26% (10807 vs 11171 bytes)
- wikipedia L15 piece 16 KiB -3.27% (10663 vs 11024 bytes)
- wikipedia L15 piece 32 KiB -3.27% (10663 vs 11024 bytes)
- wikipedia L15 piece 128 KiB -3.27% (10663 vs 11024 bytes)
- wikipedia L15 piece 1 MiB -3.27% (10663 vs 11024 bytes)
- tabular-csv L11 piece 32 KiB -3.62% (565881 vs 587115 bytes)
- log-lines L10 piece 32 KiB -3.78% (541522 vs 562802 bytes)
- tabular-csv L12 piece 32 KiB -3.95% (562277 vs 585381 bytes)
- log-lines L13 piece 32 KiB -4.79% (518945 vs 545060 bytes)
- log-lines L14 piece 32 KiB -4.85% (516870 vs 543191 bytes)
- log-lines L11 piece 32 KiB -4.89% (517889 vs 544533 bytes)
- log-lines L12 piece 32 KiB -4.92% (517298 vs 544045 bytes)
- tabular-csv L13 piece 32 KiB -4.94% (607440 vs 639024 bytes)
- json-records L13 piece 32 KiB -5.09% (233318 vs 245824 bytes)
- tabular-csv L14 piece 32 KiB -5.40% (610769 vs 645651 bytes)
- log-lines L15 piece 16 KiB -5.72% (502035 vs 532496 bytes)
- log-lines L15 piece 32 KiB -5.72% (502035 vs 532496 bytes)
- log-lines L15 piece 128 KiB -5.72% (502035 vs 532496 bytes)
- log-lines L15 piece 1 MiB -5.72% (502035 vs 532496 bytes)
- json-records L14 piece 32 KiB -5.73% (224779 vs 238447 bytes)
- json-records L15 piece 16 KiB -5.92% (221786 vs 235753 bytes)
- json-records L15 piece 32 KiB -5.92% (221786 vs 235753 bytes)
- json-records L15 piece 128 KiB -5.92% (221786 vs 235753 bytes)
- json-records L15 piece 1 MiB -5.92% (221786 vs 235753 bytes)
- json-records L11 piece 32 KiB -6.30% (235770 vs 251618 bytes)
- json-records L12 piece 32 KiB -6.32% (235787 vs 251682 bytes)
- json-records L10 piece 32 KiB -6.34% (236264 vs 252246 bytes)
- tabular-csv L15 piece 16 KiB -7.28% (573388 vs 618401 bytes)
- tabular-csv L15 piece 32 KiB -7.28% (573388 vs 618401 bytes)
- tabular-csv L15 piece 128 KiB -7.28% (573388 vs 618401 bytes)
- tabular-csv L15 piece 1 MiB -7.28% (573388 vs 618401 bytes)
- json-records L5 piece 32 KiB -7.81% (380127 vs 412350 bytes)
- json-records L6 piece 32 KiB -14.63% (297251 vs 348192 bytes)
- json-records L7 piece 32 KiB -14.97% (295302 vs 347284 bytes)



## small-alphabet

Four-symbol high-redundancy synthetic text.

- Input bytes: 4194304
- Dictionary mode: none
- Timing trial budget: 60 ms

| Level | Rust encode | Rust decode upstream | Rust ratio | zstd ratio | Rust enc MiB/s | zstd enc MiB/s | Rust dec MiB/s | zstd dec MiB/s |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | ok | ok | 0.0001 | 0.0001 | 15113.44 | 11984.81 | 37821.11 | 10417.33 |
| 2 | ok | ok | 0.0001 | 0.0001 | 15852.12 | 13011.60 | 37863.13 | 10534.07 |
| 3 | ok | ok | 0.0001 | 0.0001 | 8049.53 | 5410.84 | 37387.74 | 10535.45 |
| 4 | ok | ok | 0.0001 | 0.0001 | 7025.67 | 5302.42 | 37843.80 | 10531.11 |
| 5 | ok | ok | 0.0001 | 0.0001 | 4492.85 | 4510.86 | 37837.35 | 10515.91 |
| 6 | ok | ok | 0.0001 | 0.0001 | 2918.23 | 2135.32 | 37776.56 | 11667.18 |
| 7 | ok | ok | 0.0001 | 0.0001 | 2745.74 | 2041.39 | 38093.36 | 11868.44 |
| 8 | ok | ok | 0.0001 | 0.0001 | 1489.73 | 1495.91 | 37814.35 | 11706.82 |
| 9 | ok | ok | 0.0001 | 0.0001 | 1406.35 | 1368.18 | 37880.59 | 11653.57 |
| 10 | ok | ok | 0.0001 | 0.0001 | 1292.95 | 928.35 | 37755.09 | 11699.29 |
| 11 | ok | ok | 0.0001 | 0.0001 | 1286.51 | 1078.05 | 38384.77 | 11773.58 |
| 12 | ok | ok | 0.0001 | 0.0001 | 1085.08 | 564.04 | 37577.99 | 11651.73 |
| 13 | ok | ok | 0.0001 | 0.0001 | 1210.94 | 760.76 | 37660.55 | 11665.66 |
| 14 | ok | ok | 0.0001 | 0.0001 | 1069.51 | 502.32 | 37843.77 | 11627.52 |
| 15 | ok | ok | 0.0001 | 0.0001 | 966.80 | 300.64 | 37887.36 | 11676.96 |
| 16 | ok | ok | 0.0001 | 0.0001 | 2514.51 | 540.53 | 36562.01 | 15765.78 |
| 17 | ok | ok | 0.0001 | 0.0001 | 1986.44 | 332.79 | 35852.82 | 15633.28 |
| 18 | ok | ok | 0.0001 | 0.0001 | 2019.20 | 327.23 | 36682.22 | 15871.73 |
| 19 | ok | ok | 0.0001 | 0.0001 | 1226.89 | 327.48 | 36694.65 | 15901.71 |
| 20 | ok | ok | 0.0001 | 0.0001 | 975.96 | 271.80 | 36718.83 | 15913.74 |
| 21 | ok | ok | 0.0001 | 0.0001 | 974.47 | 268.25 | 36701.74 | 15901.28 |
| 22 | ok | ok | 0.0001 | 0.0001 | 972.57 | 268.59 | 36656.51 | 15877.99 |
### Streaming vs Upstream Streaming

- Both sides are fed 32 KiB at a time with no pledged source size, so both frames declare a window rather than a content size.
- `delta` is signed: positive means this crate emitted more than upstream. `vs one-shot` is this crate's streaming output against its own one-shot output at the same level.
- Every frame behind this table is decoded back to the original input before its size is recorded, in both directions.

| Level | Rust stream | zstd stream | delta | vs one-shot |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 406 | 406 | +0.00% | -0.25% |
| 2 | 406 | 406 | +0.00% | -0.25% |
| 3 | 406 | 406 | +0.00% | -0.25% |
| 4 | 406 | 406 | +0.00% | -0.25% |
| 5 | 406 | 407 | -0.25% | -0.25% |
| 6 | 371 | 373 | -0.54% | -0.27% |
| 7 | 371 | 373 | -0.54% | -0.27% |
| 8 | 371 | 373 | -0.54% | -0.27% |
| 9 | 371 | 371 | +0.00% | +0.00% |
| 10 | 371 | 371 | +0.00% | +0.00% |
| 11 | 371 | 371 | +0.00% | +0.00% |
| 12 | 371 | 371 | +0.00% | +0.00% |
| 13 | 371 | 372 | -0.27% | +0.00% |
| 14 | 371 | 372 | -0.27% | +0.00% |
| 15 | 371 | 372 | -0.27% | +0.00% |
| 16 | 379 | 379 | +0.00% | +0.00% |
| 17 | 379 | 379 | +0.00% | +0.00% |
| 18 | 379 | 379 | +0.00% | +0.00% |
| 19 | 379 | 379 | +0.00% | +0.00% |
| 20 | 379 | 379 | +0.00% | +0.00% |
| 21 | 379 | 379 | +0.00% | +0.00% |
| 22 | 379 | 379 | +0.00% | +0.00% |

### Streaming Piece-Size Sensitivity

- Block layout is a function of how much input arrives per call, so the table above is one sample of a curve. Sampled on levels 1,3,9,15,19, one per parser strategy.
- 128 KiB is the block max: upstream's buffered path hands its frame-chunk loop one of those per call, so it is the alignment where a chunk yields at most two blocks.

| Piece | Most over upstream | Level | Most under upstream | Level |
| ---: | ---: | ---: | ---: | ---: |
| 16 KiB | +0.00% | 19 | -0.27% | 15 |
| 128 KiB | +0.00% | 19 | -0.27% | 15 |
| 1 MiB | +0.00% | 19 | -0.27% | 15 |


## repeated-chunk

Single repeated chunk that stresses match finding and repcodes.

- Input bytes: 4194304
- Dictionary mode: none
- Timing trial budget: 60 ms

| Level | Rust encode | Rust decode upstream | Rust ratio | zstd ratio | Rust enc MiB/s | zstd enc MiB/s | Rust dec MiB/s | zstd dec MiB/s |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | ok | ok | 0.0001 | 0.0001 | 16924.18 | 13285.00 | 38239.95 | 7399.32 |
| 2 | ok | ok | 0.0001 | 0.0001 | 16734.04 | 13276.51 | 37990.96 | 7303.35 |
| 3 | ok | ok | 0.0001 | 0.0001 | 8264.05 | 5417.83 | 38348.98 | 7383.65 |
| 4 | ok | ok | 0.0001 | 0.0001 | 7072.11 | 5289.61 | 38209.99 | 7393.79 |
| 5 | ok | ok | 0.0001 | 0.0001 | 4783.48 | 4698.78 | 38300.92 | 7378.70 |
| 6 | ok | ok | 0.0001 | 0.0001 | 3021.91 | 2210.23 | 38092.34 | 7405.64 |
| 7 | ok | ok | 0.0001 | 0.0001 | 2829.56 | 2087.29 | 38314.32 | 7403.14 |
| 8 | ok | ok | 0.0001 | 0.0001 | 1473.34 | 1538.41 | 38204.94 | 7382.24 |
| 9 | ok | ok | 0.0001 | 0.0001 | 1379.00 | 1424.36 | 38322.24 | 7378.83 |
| 10 | ok | ok | 0.0001 | 0.0001 | 1287.88 | 949.60 | 38285.61 | 7395.58 |
| 11 | ok | ok | 0.0001 | 0.0001 | 1281.20 | 1098.24 | 38316.23 | 7390.41 |
| 12 | ok | ok | 0.0001 | 0.0001 | 1093.08 | 578.64 | 38301.54 | 7361.45 |
| 13 | ok | ok | 0.0001 | 0.0001 | 211.63 | 98.37 | 38190.13 | 7380.36 |
| 14 | ok | ok | 0.0001 | 0.0001 | 155.61 | 69.15 | 38087.44 | 7253.99 |
| 15 | ok | ok | 0.0001 | 0.0001 | 90.44 | 41.28 | 38348.70 | 7378.40 |
| 16 | ok | ok | 0.0001 | 0.0001 | 2557.02 | 678.36 | 36812.13 | 11787.66 |
| 17 | ok | ok | 0.0001 | 0.0001 | 2021.78 | 465.78 | 36621.35 | 11618.58 |
| 18 | ok | ok | 0.0001 | 0.0001 | 2063.55 | 455.73 | 38396.39 | 7599.14 |
| 19 | ok | ok | 0.0001 | 0.0001 | 1239.85 | 454.60 | 38215.36 | 7599.00 |
| 20 | ok | ok | 0.0001 | 0.0001 | 979.00 | 280.36 | 38470.18 | 7596.66 |
| 21 | ok | ok | 0.0001 | 0.0001 | 889.71 | 281.08 | 38483.23 | 7619.61 |
| 22 | ok | ok | 0.0001 | 0.0001 | 981.72 | 279.99 | 38420.20 | 7613.42 |
### Streaming vs Upstream Streaming

- Both sides are fed 32 KiB at a time with no pledged source size, so both frames declare a window rather than a content size.
- `delta` is signed: positive means this crate emitted more than upstream. `vs one-shot` is this crate's streaming output against its own one-shot output at the same level.
- Every frame behind this table is decoded back to the original input before its size is recorded, in both directions.

| Level | Rust stream | zstd stream | delta | vs one-shot |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 441 | 441 | +0.00% | -0.23% |
| 2 | 441 | 441 | +0.00% | -0.23% |
| 3 | 441 | 441 | +0.00% | -0.23% |
| 4 | 441 | 441 | +0.00% | -0.23% |
| 5 | 441 | 442 | -0.23% | -0.23% |
| 6 | 441 | 442 | -0.23% | -0.23% |
| 7 | 441 | 442 | -0.23% | -0.23% |
| 8 | 441 | 442 | -0.23% | -0.23% |
| 9 | 441 | 441 | +0.00% | +0.00% |
| 10 | 441 | 441 | +0.00% | +0.00% |
| 11 | 441 | 441 | +0.00% | +0.00% |
| 12 | 441 | 441 | +0.00% | +0.00% |
| 13 | 441 | 441 | +0.00% | +0.00% |
| 14 | 441 | 441 | +0.00% | +0.00% |
| 15 | 441 | 441 | +0.00% | +0.00% |
| 16 | 412 | 412 | +0.00% | +0.00% |
| 17 | 412 | 412 | +0.00% | +0.00% |
| 18 | 410 | 410 | +0.00% | +0.00% |
| 19 | 410 | 410 | +0.00% | +0.00% |
| 20 | 410 | 410 | +0.00% | +0.00% |
| 21 | 410 | 410 | +0.00% | +0.00% |
| 22 | 410 | 410 | +0.00% | +0.00% |

### Streaming Piece-Size Sensitivity

- Block layout is a function of how much input arrives per call, so the table above is one sample of a curve. Sampled on levels 1,3,9,15,19, one per parser strategy.
- 128 KiB is the block max: upstream's buffered path hands its frame-chunk loop one of those per call, so it is the alignment where a chunk yields at most two blocks.

| Piece | Most over upstream | Level | Most under upstream | Level |
| ---: | ---: | ---: | ---: | ---: |
| 16 KiB | +0.00% | 19 | +0.00% | 1 |
| 128 KiB | +0.00% | 19 | +0.00% | 1 |
| 1 MiB | +0.00% | 19 | +0.00% | 1 |


## json-records

Structured JSON-like service records with repeated keys and modest value churn.

- Input bytes: 4194304
- Dictionary mode: none
- Timing trial budget: 60 ms

| Level | Rust encode | Rust decode upstream | Rust ratio | zstd ratio | Rust enc MiB/s | zstd enc MiB/s | Rust dec MiB/s | zstd dec MiB/s |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | ok | ok | 0.0578 | 0.0578 | 1179.35 | 1372.70 | 3141.02 | 3880.34 |
| 2 | ok | ok | 0.0900 | 0.0900 | 877.76 | 911.07 | 2307.50 | 2753.11 |
| 3 | ok | ok | 0.1082 | 0.1082 | 553.66 | 662.55 | 2195.18 | 2727.14 |
| 4 | ok | ok | 0.1073 | 0.1073 | 543.09 | 664.93 | 2178.30 | 2667.92 |
| 5 | ok | ok | 0.0906 | 0.0983 | 190.29 | 245.31 | 2243.82 | 2671.82 |
| 6 | ok | ok | 0.0709 | 0.0830 | 157.02 | 198.54 | 2634.12 | 3207.90 |
| 7 | ok | ok | 0.0704 | 0.0828 | 142.89 | 170.76 | 2638.04 | 3183.61 |
| 8 | ok | ok | 0.0696 | 0.0711 | 112.93 | 132.85 | 2629.37 | 3149.97 |
| 9 | ok | ok | 0.0707 | 0.0723 | 104.90 | 116.91 | 2595.85 | 3098.42 |
| 10 | ok | ok | 0.0563 | 0.0601 | 92.42 | 94.12 | 3182.69 | 3886.18 |
| 11 | ok | ok | 0.0562 | 0.0600 | 66.72 | 73.32 | 3165.17 | 3865.71 |
| 12 | ok | ok | 0.0562 | 0.0600 | 62.49 | 63.63 | 3165.55 | 3878.25 |
| 13 | ok | ok | 0.0556 | 0.0586 | 66.84 | 62.14 | 3236.45 | 3917.08 |
| 14 | ok | ok | 0.0536 | 0.0569 | 60.24 | 52.54 | 3311.16 | 4043.45 |
| 15 | ok | ok | 0.0529 | 0.0562 | 51.22 | 44.25 | 3335.28 | 4126.34 |
| 16 | ok | ok | 0.0532 | 0.0532 | 5.31 | 6.19 | 2899.12 | 3637.70 |
| 17 | ok | ok | 0.0532 | 0.0532 | 5.03 | 5.78 | 2911.50 | 3702.34 |
| 18 | ok | ok | 0.0565 | 0.0565 | 4.27 | 4.92 | 2937.75 | 3754.98 |
| 19 | ok | ok | 0.0480 | 0.0480 | 2.55 | 2.13 | 3568.01 | 4604.92 |
| 20 | ok | ok | 0.0480 | 0.0480 | 2.55 | 2.12 | 3529.43 | 4597.89 |
| 21 | ok | ok | 0.0480 | 0.0480 | 2.55 | 2.12 | 3526.76 | 4589.07 |
| 22 | ok | ok | 0.0480 | 0.0480 | 2.54 | 2.12 | 3497.04 | 4656.95 |
### Streaming vs Upstream Streaming

- Both sides are fed 32 KiB at a time with no pledged source size, so both frames declare a window rather than a content size.
- `delta` is signed: positive means this crate emitted more than upstream. `vs one-shot` is this crate's streaming output against its own one-shot output at the same level.
- Every frame behind this table is decoded back to the original input before its size is recorded, in both directions.

| Level | Rust stream | zstd stream | delta | vs one-shot |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 242385 | 242385 | +0.00% | -0.00% |
| 2 | 377551 | 377551 | +0.00% | -0.00% |
| 3 | 453910 | 456240 | -0.51% | -0.00% |
| 4 | 450201 | 452855 | -0.59% | -0.00% |
| 5 | 380127 | 412350 | -7.81% | -0.00% |
| 6 | 297251 | 348192 | -14.63% | -0.00% |
| 7 | 295302 | 347284 | -14.97% | -0.00% |
| 8 | 292013 | 298284 | -2.10% | -0.00% |
| 9 | 296381 | 303380 | -2.31% | +0.00% |
| 10 | 236264 | 252246 | -6.34% | +0.00% |
| 11 | 235770 | 251618 | -6.30% | +0.00% |
| 12 | 235787 | 251682 | -6.32% | +0.00% |
| 13 | 233318 | 245824 | -5.09% | +0.00% |
| 14 | 224779 | 238447 | -5.73% | +0.00% |
| 15 | 221786 | 235753 | -5.92% | +0.00% |
| 16 | 223302 | 223302 | +0.00% | +0.00% |
| 17 | 222962 | 222962 | +0.00% | +0.00% |
| 18 | 237130 | 237130 | +0.00% | +0.00% |
| 19 | 201232 | 201232 | +0.00% | +0.00% |
| 20 | 201232 | 201232 | +0.00% | +0.00% |
| 21 | 201232 | 201232 | +0.00% | +0.00% |
| 22 | 201232 | 201232 | +0.00% | +0.00% |

### Streaming Piece-Size Sensitivity

- Block layout is a function of how much input arrives per call, so the table above is one sample of a curve. Sampled on levels 1,3,9,15,19, one per parser strategy.
- 128 KiB is the block max: upstream's buffered path hands its frame-chunk loop one of those per call, so it is the alignment where a chunk yields at most two blocks.

| Piece | Most over upstream | Level | Most under upstream | Level |
| ---: | ---: | ---: | ---: | ---: |
| 16 KiB | +0.00% | 19 | -5.92% | 15 |
| 128 KiB | +0.00% | 19 | -5.92% | 15 |
| 1 MiB | +0.00% | 19 | -5.92% | 15 |

### Rust First-Block Stage Timing

- Samples the first raw `block_size` chunk only, so the timing breakdown stays aligned with the real block-local hot path.
- Uses prepared dictionaries for dictionary-backed cases so the sample reflects encoder hot paths instead of repeated dictionary parsing.
- The stage table above is sampled with the planner's phase timers off, so its milliseconds and its shares are both the real encoder's. The two sub-breakdown tables below need those timers and are sampled separately, because a timer taken per lazy parser step costs far more than the step: with them on, this case's first block reads up to 18x its real time and 99% of the frame lands in `Plan`. Read the sub-breakdowns as shares of their own row and never against the table above.
- The planning sub-breakdown covers row and chain/extdict lazy paths; other planner families may still report zeros. The lazy parser phase sub-breakdown is instrumented for no-dict row and trained-dictionary chain/extdict cases, and likewise reports zeros elsewhere.
- Sampled on levels 3-7 over 3 iterations.

| Level | Sampled ms | Blocks | Compressed | Split % | Plan % | Lit % | Seq % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.79 | 1 | 1 | 0.1 | 66.5 | 7.1 | 17.7 | 8.6 |
| 4 | 0.83 | 1 | 1 | 0.0 | 61.8 | 4.6 | 16.4 | 17.2 |
| 5 | 1.90 | 1 | 1 | 0.0 | 89.7 | 2.0 | 6.5 | 1.8 |
| 6 | 2.44 | 1 | 1 | 0.0 | 92.0 | 1.6 | 5.0 | 1.4 |
| 7 | 2.82 | 1 | 1 | 0.0 | 93.0 | 1.5 | 4.2 | 1.2 |

### Rust First-Block Decode Timing

- Profiles Rust decode against the same upstream-produced frame family used by the decode throughput benchmark.
- Uses prepared dictionaries for dictionary-backed cases so decode attribution stays on block decode instead of dictionary parsing.
- Read these as proportions, not costs. Timing each stage separately requires decoding sequence commands into a buffer and then executing them, where the real decoder fuses the two into one pass and runs several times faster. The MiB/s column above is the real path; this table is not.
- Sampled on levels 3-7 over 3 iterations, and only on the first block. Rows in the decode column are whole frames, so this cannot by itself explain one.

| Level | Sampled ms | Blocks | Compressed | Lit % | SeqTable % | SeqCmd % | Exec % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 1.00 | 1 | 1 | 3.1 | 2.3 | 12.9 | 81.4 | 0.3 |
| 4 | 1.00 | 1 | 1 | 3.1 | 2.3 | 12.9 | 81.4 | 0.3 |
| 5 | 0.85 | 1 | 1 | 3.5 | 2.6 | 12.8 | 80.8 | 0.3 |
| 6 | 0.85 | 1 | 1 | 3.6 | 2.7 | 12.6 | 80.7 | 0.4 |
| 7 | 0.88 | 1 | 1 | 3.6 | 2.6 | 12.0 | 81.4 | 0.4 |

| Level | LitCopy % of exec | PrefixMatch % | DictMatch % | Exec Other % |
| ---: | ---: | ---: | ---: | ---: |
| 3 | 24.3 | 23.7 | 0.0 | 52.0 |
| 4 | 24.2 | 23.7 | 0.0 | 52.1 |
| 5 | 24.4 | 23.7 | 0.0 | 51.9 |
| 6 | 24.8 | 23.5 | 0.0 | 51.7 |
| 7 | 24.5 | 23.8 | 0.0 | 51.6 |

| Level | Row % of plan | Chain % of plan | Match % | Rep % | Insert % | Parser % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 5 | 6.3 | 0.0 | 1.8 | 5.8 | 16.5 | 61.3 |
| 6 | 7.3 | 0.0 | 3.2 | 6.3 | 15.7 | 60.8 |
| 7 | 8.0 | 0.0 | 4.1 | 6.4 | 15.2 | 60.7 |

| Level | Base Rep % of parser | Base Reg % | Continue % | Store % | Rep2 % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 5 | 13.5 | 37.4 | 0.0 | 3.9 | 4.7 | 40.5 |
| 6 | 11.1 | 29.3 | 16.8 | 3.1 | 3.8 | 35.9 |
| 7 | 9.5 | 24.8 | 27.2 | 2.6 | 3.2 | 32.8 |

### Rust First-Block Parser Stats

- One-shot trace of the first block at each level. Sequence counts, byte breakdowns, and repcode usage come from the parser trace, not from timing.
- Sampled on levels 3-7.

| Level | Sequences | C Seqs | Lit bytes | Match bytes | Rep1 | Rep2 | Rep3 | Rep1-1 | Explicit | Avg ML | Avg offset |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 3688 | 3688 | 9038 | 122034 | 1295 | 23 | 0 | 0 | 2370 | 33.1 | 24310 |
| 4 | 3688 | 3688 | 9040 | 122032 | 1294 | 21 | 0 | 0 | 2373 | 33.1 | 24390 |
| 5 | 3104 | 3104 | 8669 | 122403 | 1278 | 757 | 143 | 1 | 925 | 39.4 | 30928 |
| 6 | 3038 | 3038 | 8916 | 122156 | 1391 | 618 | 79 | 1 | 949 | 40.2 | 26890 |
| 7 | 3017 | 3017 | 8939 | 122133 | 1403 | 620 | 76 | 1 | 917 | 40.5 | 28127 |


## log-lines

Timestamped log-style lines with stable fields and changing numeric values.

- Input bytes: 4194304
- Dictionary mode: none
- Timing trial budget: 60 ms

| Level | Rust encode | Rust decode upstream | Rust ratio | zstd ratio | Rust enc MiB/s | zstd enc MiB/s | Rust dec MiB/s | zstd dec MiB/s |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | ok | ok | 0.1715 | 0.1716 | 475.01 | 580.98 | 1335.33 | 1619.11 |
| 2 | ok | ok | 0.1671 | 0.1671 | 470.74 | 472.89 | 1279.30 | 1497.45 |
| 3 | ok | ok | 0.1917 | 0.1917 | 298.75 | 345.43 | 1106.73 | 1343.86 |
| 4 | ok | ok | 0.2016 | 0.2016 | 278.08 | 330.67 | 1055.36 | 1272.74 |
| 5 | ok | ok | 0.1675 | 0.1679 | 135.10 | 175.99 | 1339.60 | 1605.17 |
| 6 | ok | ok | 0.1665 | 0.1669 | 108.21 | 138.57 | 1373.68 | 1642.98 |
| 7 | ok | ok | 0.1604 | 0.1609 | 97.15 | 117.31 | 1536.64 | 1835.01 |
| 8 | ok | ok | 0.1490 | 0.1506 | 78.76 | 98.02 | 1711.06 | 2041.93 |
| 9 | ok | ok | 0.1493 | 0.1505 | 72.76 | 87.90 | 1716.58 | 2060.41 |
| 10 | ok | ok | 0.1291 | 0.1342 | 56.02 | 65.63 | 1888.64 | 2227.16 |
| 11 | ok | ok | 0.1235 | 0.1298 | 44.22 | 52.19 | 1968.90 | 2333.79 |
| 12 | ok | ok | 0.1233 | 0.1297 | 38.97 | 45.39 | 1967.05 | 2336.55 |
| 13 | ok | ok | 0.1237 | 0.1300 | 32.03 | 31.21 | 1959.34 | 2333.01 |
| 14 | ok | ok | 0.1232 | 0.1295 | 24.02 | 22.91 | 1984.58 | 2325.84 |
| 15 | ok | ok | 0.1197 | 0.1270 | 20.12 | 19.37 | 2018.09 | 2406.44 |
| 16 | ok | ok | 0.1058 | 0.1058 | 4.36 | 5.04 | 2204.35 | 2713.03 |
| 17 | ok | ok | 0.1035 | 0.1035 | 3.91 | 4.42 | 2273.94 | 2788.24 |
| 18 | ok | ok | 0.1050 | 0.1050 | 2.93 | 3.26 | 2272.96 | 2757.69 |
| 19 | ok | ok | 0.1010 | 0.1010 | 2.13 | 2.05 | 2009.79 | 2492.50 |
| 20 | ok | ok | 0.1010 | 0.1010 | 2.12 | 2.03 | 2003.64 | 2490.82 |
| 21 | ok | ok | 0.1010 | 0.1010 | 2.13 | 2.03 | 2009.55 | 2490.78 |
| 22 | ok | ok | 0.1010 | 0.1010 | 2.13 | 2.05 | 2009.80 | 2493.50 |
### Streaming vs Upstream Streaming

- Both sides are fed 32 KiB at a time with no pledged source size, so both frames declare a window rather than a content size.
- `delta` is signed: positive means this crate emitted more than upstream. `vs one-shot` is this crate's streaming output against its own one-shot output at the same level.
- Every frame behind this table is decoded back to the original input before its size is recorded, in both directions.

| Level | Rust stream | zstd stream | delta | vs one-shot |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 719428 | 719665 | -0.03% | -0.00% |
| 2 | 701002 | 701002 | +0.00% | -0.00% |
| 3 | 803842 | 805666 | -0.23% | -0.00% |
| 4 | 845587 | 847357 | -0.21% | -0.00% |
| 5 | 702601 | 704287 | -0.24% | -0.00% |
| 6 | 698181 | 699889 | -0.24% | -0.00% |
| 7 | 672599 | 674797 | -0.33% | -0.00% |
| 8 | 624891 | 631474 | -1.04% | -0.00% |
| 9 | 626405 | 631314 | -0.78% | +0.00% |
| 10 | 541522 | 562802 | -3.78% | +0.00% |
| 11 | 517889 | 544533 | -4.89% | +0.00% |
| 12 | 517298 | 544045 | -4.92% | +0.00% |
| 13 | 518945 | 545060 | -4.79% | +0.00% |
| 14 | 516870 | 543191 | -4.85% | +0.00% |
| 15 | 502035 | 532496 | -5.72% | +0.00% |
| 16 | 443842 | 443842 | +0.00% | +0.00% |
| 17 | 433911 | 433911 | +0.00% | +0.00% |
| 18 | 440258 | 440258 | +0.00% | +0.00% |
| 19 | 423592 | 423592 | +0.00% | +0.00% |
| 20 | 423592 | 423592 | +0.00% | +0.00% |
| 21 | 423592 | 423592 | +0.00% | +0.00% |
| 22 | 423592 | 423640 | -0.01% | +0.00% |

### Streaming Piece-Size Sensitivity

- Block layout is a function of how much input arrives per call, so the table above is one sample of a curve. Sampled on levels 1,3,9,15,19, one per parser strategy.
- 128 KiB is the block max: upstream's buffered path hands its frame-chunk loop one of those per call, so it is the alignment where a chunk yields at most two blocks.

| Piece | Most over upstream | Level | Most under upstream | Level |
| ---: | ---: | ---: | ---: | ---: |
| 16 KiB | +0.00% | 19 | -5.72% | 15 |
| 128 KiB | +0.00% | 19 | -5.72% | 15 |
| 1 MiB | +0.00% | 19 | -5.72% | 15 |

### Rust First-Block Stage Timing

- Samples the first raw `block_size` chunk only, so the timing breakdown stays aligned with the real block-local hot path.
- Uses prepared dictionaries for dictionary-backed cases so the sample reflects encoder hot paths instead of repeated dictionary parsing.
- The stage table above is sampled with the planner's phase timers off, so its milliseconds and its shares are both the real encoder's. The two sub-breakdown tables below need those timers and are sampled separately, because a timer taken per lazy parser step costs far more than the step: with them on, this case's first block reads up to 18x its real time and 99% of the frame lands in `Plan`. Read the sub-breakdowns as shares of their own row and never against the table above.
- The planning sub-breakdown covers row and chain/extdict lazy paths; other planner families may still report zeros. The lazy parser phase sub-breakdown is instrumented for no-dict row and trained-dictionary chain/extdict cases, and likewise reports zeros elsewhere.
- Sampled on levels 3-7 over 3 iterations.

| Level | Sampled ms | Blocks | Compressed | Split % | Plan % | Lit % | Seq % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 1.38 | 1 | 1 | 0.0 | 71.2 | 5.3 | 18.6 | 4.9 |
| 4 | 1.56 | 1 | 1 | 0.0 | 69.6 | 3.7 | 17.9 | 8.8 |
| 5 | 2.91 | 1 | 1 | 0.0 | 89.5 | 1.9 | 7.4 | 1.2 |
| 6 | 3.76 | 1 | 1 | 0.0 | 91.0 | 1.5 | 5.5 | 1.9 |
| 7 | 4.49 | 1 | 1 | 0.0 | 92.7 | 1.4 | 5.1 | 0.8 |

### Rust First-Block Decode Timing

- Profiles Rust decode against the same upstream-produced frame family used by the decode throughput benchmark.
- Uses prepared dictionaries for dictionary-backed cases so decode attribution stays on block decode instead of dictionary parsing.
- Read these as proportions, not costs. Timing each stage separately requires decoding sequence commands into a buffer and then executing them, where the real decoder fuses the two into one pass and runs several times faster. The MiB/s column above is the real path; this table is not.
- Sampled on levels 3-7 over 3 iterations, and only on the first block. Rows in the decode column are whole frames, so this cannot by itself explain one.

| Level | Sampled ms | Blocks | Compressed | Lit % | SeqTable % | SeqCmd % | Exec % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 2.12 | 1 | 1 | 2.2 | 1.1 | 12.6 | 83.9 | 0.1 |
| 4 | 2.08 | 1 | 1 | 2.3 | 1.1 | 12.9 | 83.6 | 0.1 |
| 5 | 1.42 | 1 | 1 | 3.2 | 1.6 | 12.9 | 82.1 | 0.2 |
| 6 | 1.38 | 1 | 1 | 3.4 | 1.7 | 12.8 | 81.9 | 0.2 |
| 7 | 1.14 | 1 | 1 | 4.2 | 2.0 | 12.6 | 80.9 | 0.3 |

| Level | LitCopy % of exec | PrefixMatch % | DictMatch % | Exec Other % |
| ---: | ---: | ---: | ---: | ---: |
| 3 | 24.4 | 25.2 | 0.0 | 50.4 |
| 4 | 23.9 | 24.8 | 0.0 | 51.3 |
| 5 | 24.2 | 24.2 | 0.0 | 51.6 |
| 6 | 24.7 | 24.0 | 0.0 | 51.3 |
| 7 | 25.3 | 23.9 | 0.0 | 50.8 |

| Level | Row % of plan | Chain % of plan | Match % | Rep % | Insert % | Parser % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 5 | 6.3 | 0.0 | 2.3 | 5.8 | 13.4 | 63.8 |
| 6 | 7.4 | 0.0 | 3.6 | 5.7 | 13.0 | 63.4 |
| 7 | 8.2 | 0.0 | 4.2 | 5.9 | 12.9 | 62.9 |

| Level | Base Rep % of parser | Base Reg % | Continue % | Store % | Rep2 % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 5 | 13.5 | 38.2 | 0.0 | 3.8 | 4.8 | 39.7 |
| 6 | 11.1 | 30.9 | 15.6 | 3.0 | 3.7 | 35.8 |
| 7 | 9.7 | 26.7 | 24.8 | 2.7 | 3.1 | 32.9 |

### Rust First-Block Parser Stats

- One-shot trace of the first block at each level. Sequence counts, byte breakdowns, and repcode usage come from the parser trace, not from timing.
- Sampled on levels 3-7.

| Level | Sequences | C Seqs | Lit bytes | Match bytes | Rep1 | Rep2 | Rep3 | Rep1-1 | Explicit | Avg ML | Avg offset |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 7594 | 7594 | 17813 | 113259 | 1010 | 625 | 0 | 0 | 5959 | 14.9 | 15575 |
| 4 | 7614 | 7614 | 17747 | 113325 | 1010 | 629 | 0 | 0 | 5975 | 14.9 | 15846 |
| 5 | 5151 | 5151 | 16871 | 114201 | 855 | 351 | 143 | 0 | 3802 | 22.2 | 24078 |
| 6 | 4978 | 4978 | 16985 | 114087 | 840 | 230 | 137 | 0 | 3771 | 22.9 | 23446 |
| 7 | 4053 | 4053 | 17678 | 113394 | 625 | 93 | 232 | 0 | 3103 | 28.0 | 23761 |


## mixed-entropy

Alternating compressible and incompressible 8 KiB regions.

- Input bytes: 4194304
- Dictionary mode: none
- Timing trial budget: 60 ms

| Level | Rust encode | Rust decode upstream | Rust ratio | zstd ratio | Rust enc MiB/s | zstd enc MiB/s | Rust dec MiB/s | zstd dec MiB/s |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | ok | ok | 0.3336 | 0.3336 | 5364.56 | 3324.20 | 29371.05 | 17619.47 |
| 2 | ok | ok | 0.3335 | 0.3335 | 4949.00 | 2873.29 | 29539.29 | 17872.44 |
| 3 | ok | ok | 0.3327 | 0.3327 | 1713.87 | 1636.82 | 26818.82 | 21783.65 |
| 4 | ok | ok | 0.3327 | 0.3327 | 1621.32 | 1620.70 | 26853.46 | 21345.28 |
| 5 | ok | ok | 0.3327 | 0.3327 | 614.17 | 850.66 | 27100.56 | 21658.46 |
| 6 | ok | ok | 0.3327 | 0.3327 | 576.19 | 733.03 | 27167.41 | 21948.61 |
| 7 | ok | ok | 0.3327 | 0.3327 | 549.28 | 696.50 | 26828.19 | 21387.62 |
| 8 | ok | ok | 0.3327 | 0.3327 | 458.48 | 603.13 | 26780.72 | 21793.83 |
| 9 | ok | ok | 0.3327 | 0.3327 | 396.95 | 495.77 | 26860.44 | 21602.03 |
| 10 | ok | ok | 0.3327 | 0.3327 | 289.81 | 307.56 | 26784.72 | 21629.47 |
| 11 | ok | ok | 0.3327 | 0.3327 | 290.07 | 287.86 | 26839.48 | 21654.62 |
| 12 | ok | ok | 0.3327 | 0.3327 | 203.90 | 187.86 | 26858.85 | 21678.93 |
| 13 | ok | ok | 0.3326 | 0.3326 | 133.78 | 105.96 | 26480.87 | 21063.66 |
| 14 | ok | ok | 0.3326 | 0.3326 | 119.00 | 85.35 | 26339.73 | 21087.92 |
| 15 | ok | ok | 0.3326 | 0.3326 | 113.52 | 75.54 | 26723.85 | 21371.11 |
| 16 | ok | ok | 0.3324 | 0.3328 | 33.88 | 46.49 | 28831.95 | 24811.23 |
| 17 | ok | ok | 0.3326 | 0.3328 | 33.94 | 42.54 | 28556.27 | 24464.13 |
| 18 | ok | ok | 0.3328 | 0.3327 | 26.87 | 31.45 | 27908.05 | 23297.29 |
| 19 | ok | ok | 0.3328 | 0.3327 | 26.08 | 31.04 | 28016.09 | 23058.42 |
| 20 | ok | ok | 0.3328 | 0.3327 | 24.13 | 27.21 | 28461.79 | 23515.22 |
| 21 | ok | ok | 0.3328 | 0.3327 | 24.18 | 27.23 | 28056.82 | 23116.95 |
| 22 | ok | ok | 0.3328 | 0.3327 | 24.18 | 27.17 | 27869.64 | 23423.95 |
### Streaming vs Upstream Streaming

- Both sides are fed 32 KiB at a time with no pledged source size, so both frames declare a window rather than a content size.
- `delta` is signed: positive means this crate emitted more than upstream. `vs one-shot` is this crate's streaming output against its own one-shot output at the same level.
- Every frame behind this table is decoded back to the original input before its size is recorded, in both directions.

| Level | Rust stream | zstd stream | delta | vs one-shot |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 1399332 | 1399332 | +0.00% | -0.00% |
| 2 | 1398635 | 1398635 | +0.00% | -0.00% |
| 3 | 1398235 | 1398235 | +0.00% | +0.21% |
| 4 | 1398235 | 1398235 | +0.00% | +0.21% |
| 5 | 1398209 | 1398211 | -0.00% | +0.21% |
| 6 | 1398211 | 1398211 | +0.00% | +0.21% |
| 7 | 1398211 | 1398211 | +0.00% | +0.21% |
| 8 | 1398211 | 1398211 | +0.00% | +0.21% |
| 9 | 1398211 | 1398211 | +0.00% | +0.21% |
| 10 | 1398211 | 1398211 | +0.00% | +0.21% |
| 11 | 1398211 | 1398211 | +0.00% | +0.21% |
| 12 | 1398211 | 1398211 | +0.00% | +0.21% |
| 13 | 1397971 | 1397990 | -0.00% | +0.20% |
| 14 | 1397974 | 1397993 | -0.00% | +0.20% |
| 15 | 1397973 | 1397997 | -0.00% | +0.20% |
| 16 | 1394019 | 1394165 | -0.01% | +0.00% |
| 17 | 1395021 | 1395370 | -0.03% | +0.00% |
| 18 | 1395682 | 1395910 | -0.02% | +0.00% |
| 19 | 1395682 | 1395911 | -0.02% | +0.00% |
| 20 | 1395682 | 1395911 | -0.02% | +0.00% |
| 21 | 1395682 | 1395911 | -0.02% | +0.00% |
| 22 | 1395682 | 1395649 | +0.00% | +0.00% |

### Streaming Piece-Size Sensitivity

- Block layout is a function of how much input arrives per call, so the table above is one sample of a curve. Sampled on levels 1,3,9,15,19, one per parser strategy.
- 128 KiB is the block max: upstream's buffered path hands its frame-chunk loop one of those per call, so it is the alignment where a chunk yields at most two blocks.

| Piece | Most over upstream | Level | Most under upstream | Level |
| ---: | ---: | ---: | ---: | ---: |
| 16 KiB | +0.00% | 9 | -0.02% | 19 |
| 128 KiB | +0.00% | 9 | -0.02% | 19 |
| 1 MiB | +0.00% | 9 | -0.02% | 19 |


## wikipedia

Encyclopaedic prose with structural repetition and moderate vocabulary.

- Input bytes: 4194304
- Dictionary mode: none
- Timing trial budget: 60 ms

| Level | Rust encode | Rust decode upstream | Rust ratio | zstd ratio | Rust enc MiB/s | zstd enc MiB/s | Rust dec MiB/s | zstd dec MiB/s |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | ok | ok | 0.0700 | 0.0700 | 872.29 | 1248.31 | 2077.59 | 2499.17 |
| 2 | ok | ok | 0.0716 | 0.0716 | 938.04 | 1247.53 | 2088.72 | 2687.50 |
| 3 | ok | ok | 0.0129 | 0.0131 | 2177.10 | 2455.20 | 7399.63 | 8266.17 |
| 4 | ok | ok | 0.0129 | 0.0131 | 2091.82 | 2405.42 | 7392.44 | 8300.02 |
| 5 | ok | ok | 0.0050 | 0.0050 | 1364.32 | 1541.14 | 17234.44 | 14704.73 |
| 6 | ok | ok | 0.0039 | 0.0039 | 1244.11 | 1272.25 | 20035.01 | 16555.74 |
| 7 | ok | ok | 0.0027 | 0.0028 | 1446.63 | 1445.22 | 21424.33 | 17517.90 |
| 8 | ok | ok | 0.0027 | 0.0028 | 978.30 | 1158.74 | 21637.93 | 17482.63 |
| 9 | ok | ok | 0.0027 | 0.0028 | 918.94 | 1051.75 | 21649.90 | 17584.64 |
| 10 | ok | ok | 0.0026 | 0.0027 | 785.65 | 758.06 | 22087.58 | 17802.29 |
| 11 | ok | ok | 0.0026 | 0.0027 | 694.77 | 696.00 | 22079.21 | 17730.59 |
| 12 | ok | ok | 0.0026 | 0.0027 | 617.06 | 444.64 | 22133.35 | 17791.26 |
| 13 | ok | ok | 0.0026 | 0.0027 | 414.01 | 364.88 | 22223.45 | 17853.05 |
| 14 | ok | ok | 0.0026 | 0.0026 | 376.53 | 251.36 | 22218.48 | 17879.52 |
| 15 | ok | ok | 0.0025 | 0.0026 | 348.19 | 132.93 | 22401.48 | 18006.46 |
| 16 | ok | ok | 0.0025 | 0.0025 | 58.68 | 55.16 | 21740.88 | 18372.83 |
| 17 | ok | ok | 0.0024 | 0.0024 | 57.37 | 49.74 | 21795.83 | 18035.29 |
| 18 | ok | ok | 0.0026 | 0.0026 | 53.11 | 48.06 | 21470.08 | 18039.20 |
| 19 | ok | ok | 0.0026 | 0.0026 | 28.51 | 21.42 | 22392.21 | 18391.00 |
| 20 | ok | ok | 0.0026 | 0.0026 | 28.21 | 20.92 | 22322.10 | 18580.52 |
| 21 | ok | ok | 0.0023 | 0.0023 | 19.58 | 12.25 | 22436.65 | 18473.32 |
| 22 | ok | ok | 0.0022 | 0.0022 | 6.78 | 3.44 | 22029.34 | 18605.07 |
### Streaming vs Upstream Streaming

- Both sides are fed 32 KiB at a time with no pledged source size, so both frames declare a window rather than a content size.
- `delta` is signed: positive means this crate emitted more than upstream. `vs one-shot` is this crate's streaming output against its own one-shot output at the same level.
- Every frame behind this table is decoded back to the original input before its size is recorded, in both directions.

| Level | Rust stream | zstd stream | delta | vs one-shot |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 293507 | 293507 | +0.00% | -0.00% |
| 2 | 300467 | 300467 | +0.00% | -0.00% |
| 3 | 53978 | 54752 | -1.41% | -0.00% |
| 4 | 53978 | 54752 | -1.41% | -0.00% |
| 5 | 21077 | 21081 | -0.02% | -0.00% |
| 6 | 16374 | 16399 | -0.15% | -0.01% |
| 7 | 11327 | 11625 | -2.56% | -0.01% |
| 8 | 11319 | 11613 | -2.53% | -0.01% |
| 9 | 11352 | 11647 | -2.53% | +0.00% |
| 10 | 11047 | 11369 | -2.83% | +0.00% |
| 11 | 11017 | 11341 | -2.86% | +0.00% |
| 12 | 11017 | 11341 | -2.86% | +0.00% |
| 13 | 10807 | 11171 | -3.26% | +0.00% |
| 14 | 10746 | 11107 | -3.25% | +0.00% |
| 15 | 10663 | 11024 | -3.27% | +0.00% |
| 16 | 10310 | 10310 | +0.00% | +0.00% |
| 17 | 10114 | 10114 | +0.00% | +0.00% |
| 18 | 11101 | 11101 | +0.00% | +0.00% |
| 19 | 10787 | 10787 | +0.00% | +0.00% |
| 20 | 10787 | 10787 | +0.00% | +0.00% |
| 21 | 9719 | 9718 | +0.01% | +0.00% |
| 22 | 9245 | 9248 | -0.03% | +0.00% |

### Streaming Piece-Size Sensitivity

- Block layout is a function of how much input arrives per call, so the table above is one sample of a curve. Sampled on levels 1,3,9,15,19, one per parser strategy.
- 128 KiB is the block max: upstream's buffered path hands its frame-chunk loop one of those per call, so it is the alignment where a chunk yields at most two blocks.

| Piece | Most over upstream | Level | Most under upstream | Level |
| ---: | ---: | ---: | ---: | ---: |
| 16 KiB | +0.00% | 19 | -3.27% | 15 |
| 128 KiB | +0.00% | 19 | -3.27% | 15 |
| 1 MiB | +0.00% | 19 | -3.27% | 15 |


## tabular-csv

CSV rows with column repetition and numeric variation.

- Input bytes: 4194304
- Dictionary mode: none
- Timing trial budget: 60 ms

| Level | Rust encode | Rust decode upstream | Rust ratio | zstd ratio | Rust enc MiB/s | zstd enc MiB/s | Rust dec MiB/s | zstd dec MiB/s |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | ok | ok | 0.2001 | 0.2001 | 398.74 | 493.11 | 1255.32 | 1553.55 |
| 2 | ok | ok | 0.1380 | 0.1380 | 411.30 | 494.42 | 1104.83 | 1347.32 |
| 3 | ok | ok | 0.1518 | 0.1518 | 310.13 | 388.48 | 1129.77 | 1344.08 |
| 4 | ok | ok | 0.1514 | 0.1514 | 319.42 | 399.99 | 1189.13 | 1424.64 |
| 5 | ok | ok | 0.1476 | 0.1499 | 148.93 | 187.40 | 1039.45 | 1249.85 |
| 6 | ok | ok | 0.1349 | 0.1384 | 90.60 | 113.21 | 1273.41 | 1553.35 |
| 7 | ok | ok | 0.1391 | 0.1421 | 78.95 | 94.92 | 1219.32 | 1468.72 |
| 8 | ok | ok | 0.1269 | 0.1295 | 59.69 | 72.04 | 1226.91 | 1450.96 |
| 9 | ok | ok | 0.1272 | 0.1297 | 55.12 | 67.51 | 1229.21 | 1465.53 |
| 10 | ok | ok | 0.1276 | 0.1310 | 40.11 | 45.92 | 1230.00 | 1438.23 |
| 11 | ok | ok | 0.1349 | 0.1400 | 30.60 | 36.18 | 1333.15 | 1575.97 |
| 12 | ok | ok | 0.1341 | 0.1396 | 28.15 | 32.78 | 1357.99 | 1625.10 |
| 13 | ok | ok | 0.1448 | 0.1524 | 23.51 | 23.77 | 1463.89 | 1777.19 |
| 14 | ok | ok | 0.1456 | 0.1539 | 20.02 | 20.13 | 1501.57 | 1842.27 |
| 15 | ok | ok | 0.1367 | 0.1474 | 16.58 | 16.43 | 1585.52 | 1953.21 |
| 16 | ok | ok | 0.1172 | 0.1172 | 4.26 | 4.92 | 980.00 | 1165.25 |
| 17 | ok | ok | 0.1111 | 0.1111 | 3.91 | 4.34 | 989.62 | 1180.72 |
| 18 | ok | ok | 0.0896 | 0.0897 | 2.37 | 2.54 | 636.28 | 854.85 |
| 19 | ok | ok | 0.1099 | 0.1099 | 1.79 | 1.94 | 992.73 | 1178.77 |
| 20 | ok | ok | 0.1099 | 0.1099 | 1.79 | 1.92 | 981.03 | 1178.13 |
| 21 | ok | ok | 0.1099 | 0.1099 | 1.79 | 1.92 | 980.74 | 1159.64 |
| 22 | ok | ok | 0.1094 | 0.1094 | 0.91 | 0.99 | 979.26 | 1170.42 |
### Streaming vs Upstream Streaming

- Both sides are fed 32 KiB at a time with no pledged source size, so both frames declare a window rather than a content size.
- `delta` is signed: positive means this crate emitted more than upstream. `vs one-shot` is this crate's streaming output against its own one-shot output at the same level.
- Every frame behind this table is decoded back to the original input before its size is recorded, in both directions.

| Level | Rust stream | zstd stream | delta | vs one-shot |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 839143 | 839172 | -0.00% | -0.00% |
| 2 | 578789 | 578807 | -0.00% | -0.00% |
| 3 | 636656 | 641501 | -0.76% | -0.00% |
| 4 | 635004 | 642754 | -1.21% | -0.00% |
| 5 | 619153 | 628604 | -1.50% | -0.00% |
| 6 | 565980 | 580506 | -2.50% | -0.00% |
| 7 | 583489 | 596146 | -2.12% | -0.00% |
| 8 | 532403 | 543126 | -1.97% | -0.00% |
| 9 | 533529 | 544092 | -1.94% | +0.00% |
| 10 | 535301 | 549584 | -2.60% | +0.00% |
| 11 | 565881 | 587115 | -3.62% | +0.00% |
| 12 | 562277 | 585381 | -3.95% | +0.00% |
| 13 | 607440 | 639024 | -4.94% | +0.00% |
| 14 | 610769 | 645651 | -5.40% | +0.00% |
| 15 | 573388 | 618401 | -7.28% | +0.00% |
| 16 | 491471 | 491471 | +0.00% | +0.00% |
| 17 | 466151 | 466160 | -0.00% | +0.00% |
| 18 | 375877 | 376433 | -0.15% | +0.00% |
| 19 | 460820 | 460787 | +0.01% | +0.00% |
| 20 | 460817 | 460784 | +0.01% | +0.00% |
| 21 | 460817 | 460784 | +0.01% | +0.00% |
| 22 | 459064 | 460725 | -0.36% | +0.00% |

### Streaming Piece-Size Sensitivity

- Block layout is a function of how much input arrives per call, so the table above is one sample of a curve. Sampled on levels 1,3,9,15,19, one per parser strategy.
- 128 KiB is the block max: upstream's buffered path hands its frame-chunk loop one of those per call, so it is the alignment where a chunk yields at most two blocks.

| Piece | Most over upstream | Level | Most under upstream | Level |
| ---: | ---: | ---: | ---: | ---: |
| 16 KiB | +0.01% | 19 | -7.28% | 15 |
| 128 KiB | +0.01% | 19 | -7.28% | 15 |
| 1 MiB | +0.01% | 19 | -7.28% | 15 |


## binary-structured

Repeating binary records with fixed headers and variable payloads.

- Input bytes: 4194304
- Dictionary mode: none
- Timing trial budget: 60 ms

| Level | Rust encode | Rust decode upstream | Rust ratio | zstd ratio | Rust enc MiB/s | zstd enc MiB/s | Rust dec MiB/s | zstd dec MiB/s |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | ok | ok | 0.1379 | 0.1379 | 853.61 | 1005.31 | 2697.35 | 3196.88 |
| 2 | ok | ok | 0.1379 | 0.1379 | 837.90 | 790.24 | 2699.91 | 3201.57 |
| 3 | ok | ok | 0.1337 | 0.1337 | 608.92 | 659.43 | 3210.89 | 3678.25 |
| 4 | ok | ok | 0.1337 | 0.1337 | 592.63 | 659.15 | 3202.51 | 3685.34 |
| 5 | ok | ok | 0.1337 | 0.1337 | 197.63 | 246.89 | 3221.49 | 3691.00 |
| 6 | ok | ok | 0.1333 | 0.1333 | 153.05 | 193.72 | 3366.02 | 3875.78 |
| 7 | ok | ok | 0.1333 | 0.1333 | 143.02 | 177.42 | 3375.16 | 3875.14 |
| 8 | ok | ok | 0.1361 | 0.1361 | 104.46 | 130.57 | 2699.08 | 3269.60 |
| 9 | ok | ok | 0.1361 | 0.1361 | 97.53 | 110.07 | 2695.21 | 3275.15 |
| 10 | ok | ok | 0.1361 | 0.1361 | 69.70 | 75.16 | 2697.04 | 3262.38 |
| 11 | ok | ok | 0.1361 | 0.1361 | 57.20 | 60.65 | 2701.58 | 3273.36 |
| 12 | ok | ok | 0.1361 | 0.1361 | 53.14 | 52.39 | 2696.85 | 3278.27 |
| 13 | ok | ok | 0.1358 | 0.1358 | 51.91 | 48.89 | 2694.55 | 3262.13 |
| 14 | ok | ok | 0.1358 | 0.1358 | 45.67 | 41.09 | 2699.14 | 3272.64 |
| 15 | ok | ok | 0.1358 | 0.1358 | 43.80 | 37.76 | 2677.33 | 3264.23 |
| 16 | ok | ok | 0.1245 | 0.1245 | 5.20 | 5.76 | 1988.75 | 2638.69 |
| 17 | ok | ok | 0.1245 | 0.1245 | 5.03 | 5.61 | 2002.59 | 2672.98 |
| 18 | ok | ok | 0.1242 | 0.1242 | 3.89 | 3.70 | 1992.53 | 2630.63 |
| 19 | ok | ok | 0.1242 | 0.1242 | 3.77 | 3.58 | 1957.00 | 2585.33 |
| 20 | ok | ok | 0.1242 | 0.1242 | 3.81 | 3.56 | 1982.59 | 2595.25 |
| 21 | ok | ok | 0.1242 | 0.1242 | 3.79 | 3.56 | 1961.20 | 2585.10 |
| 22 | ok | ok | 0.1242 | 0.1242 | 3.80 | 3.58 | 1962.23 | 2581.68 |
### Streaming vs Upstream Streaming

- Both sides are fed 32 KiB at a time with no pledged source size, so both frames declare a window rather than a content size.
- `delta` is signed: positive means this crate emitted more than upstream. `vs one-shot` is this crate's streaming output against its own one-shot output at the same level.
- Every frame behind this table is decoded back to the original input before its size is recorded, in both directions.

| Level | Rust stream | zstd stream | delta | vs one-shot |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 578438 | 578542 | -0.02% | -0.00% |
| 2 | 578438 | 578438 | +0.00% | -0.00% |
| 3 | 560605 | 560605 | +0.00% | -0.00% |
| 4 | 560605 | 560605 | +0.00% | -0.00% |
| 5 | 560663 | 560664 | -0.00% | -0.00% |
| 6 | 559045 | 559052 | -0.00% | -0.00% |
| 7 | 559045 | 559052 | -0.00% | -0.00% |
| 8 | 557845 | 557855 | -0.00% | -2.26% |
| 9 | 557845 | 557845 | +0.00% | -2.26% |
| 10 | 557845 | 557845 | +0.00% | -2.26% |
| 11 | 557845 | 557845 | +0.00% | -2.26% |
| 12 | 557845 | 557845 | +0.00% | -2.26% |
| 13 | 557774 | 557774 | +0.00% | -2.10% |
| 14 | 557774 | 557774 | +0.00% | -2.10% |
| 15 | 557774 | 557774 | +0.00% | -2.10% |
| 16 | 522221 | 522182 | +0.01% | +0.00% |
| 17 | 522226 | 522187 | +0.01% | +0.00% |
| 18 | 520963 | 520958 | +0.00% | +0.00% |
| 19 | 520950 | 520945 | +0.00% | +0.00% |
| 20 | 520950 | 520945 | +0.00% | +0.00% |
| 21 | 520950 | 520945 | +0.00% | +0.00% |
| 22 | 520950 | 520945 | +0.00% | +0.00% |

### Streaming Piece-Size Sensitivity

- Block layout is a function of how much input arrives per call, so the table above is one sample of a curve. Sampled on levels 1,3,9,15,19, one per parser strategy.
- 128 KiB is the block max: upstream's buffered path hands its frame-chunk loop one of those per call, so it is the alignment where a chunk yields at most two blocks.

| Piece | Most over upstream | Level | Most under upstream | Level |
| ---: | ---: | ---: | ---: | ---: |
| 16 KiB | +0.00% | 19 | -0.02% | 1 |
| 128 KiB | +0.00% | 19 | -0.02% | 1 |
| 1 MiB | +0.00% | 19 | -0.02% | 1 |

### Rust First-Block Stage Timing

- Samples the first raw `block_size` chunk only, so the timing breakdown stays aligned with the real block-local hot path.
- Uses prepared dictionaries for dictionary-backed cases so the sample reflects encoder hot paths instead of repeated dictionary parsing.
- The stage table above is sampled with the planner's phase timers off, so its milliseconds and its shares are both the real encoder's. The two sub-breakdown tables below need those timers and are sampled separately, because a timer taken per lazy parser step costs far more than the step: with them on, this case's first block reads up to 18x its real time and 99% of the frame lands in `Plan`. Read the sub-breakdowns as shares of their own row and never against the table above.
- The planning sub-breakdown covers row and chain/extdict lazy paths; other planner families may still report zeros. The lazy parser phase sub-breakdown is instrumented for no-dict row and trained-dictionary chain/extdict cases, and likewise reports zeros elsewhere.
- Sampled on levels 3-7 over 3 iterations.

| Level | Sampled ms | Blocks | Compressed | Split % | Plan % | Lit % | Seq % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.73 | 1 | 1 | 0.1 | 68.2 | 3.3 | 19.1 | 9.4 |
| 4 | 0.84 | 1 | 1 | 0.0 | 64.5 | 2.6 | 15.8 | 17.0 |
| 5 | 2.08 | 1 | 1 | 0.0 | 88.3 | 3.6 | 6.4 | 1.8 |
| 6 | 2.53 | 1 | 1 | 0.0 | 92.8 | 0.9 | 4.8 | 1.4 |
| 7 | 2.94 | 1 | 1 | 0.0 | 93.9 | 0.8 | 4.1 | 1.2 |

### Rust First-Block Decode Timing

- Profiles Rust decode against the same upstream-produced frame family used by the decode throughput benchmark.
- Uses prepared dictionaries for dictionary-backed cases so decode attribution stays on block decode instead of dictionary parsing.
- Read these as proportions, not costs. Timing each stage separately requires decoding sequence commands into a buffer and then executing them, where the real decoder fuses the two into one pass and runs several times faster. The MiB/s column above is the real path; this table is not.
- Sampled on levels 3-7 over 3 iterations, and only on the first block. Rows in the decode column are whole frames, so this cannot by itself explain one.

| Level | Sampled ms | Blocks | Compressed | Lit % | SeqTable % | SeqCmd % | Exec % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.99 | 1 | 1 | 0.0 | 2.2 | 13.6 | 84.0 | 0.3 |
| 4 | 0.99 | 1 | 1 | 0.0 | 2.2 | 13.5 | 84.0 | 0.3 |
| 5 | 0.99 | 1 | 1 | 0.0 | 2.1 | 13.6 | 84.0 | 0.3 |
| 6 | 0.86 | 1 | 1 | 0.0 | 2.5 | 13.4 | 83.7 | 0.3 |
| 7 | 0.87 | 1 | 1 | 0.0 | 2.5 | 13.4 | 83.7 | 0.3 |

| Level | LitCopy % of exec | PrefixMatch % | DictMatch % | Exec Other % |
| ---: | ---: | ---: | ---: | ---: |
| 3 | 24.3 | 23.5 | 0.0 | 52.2 |
| 4 | 24.4 | 23.3 | 0.0 | 52.3 |
| 5 | 23.8 | 24.7 | 0.0 | 51.4 |
| 6 | 24.5 | 23.5 | 0.0 | 52.0 |
| 7 | 24.5 | 23.5 | 0.0 | 52.0 |

| Level | Row % of plan | Chain % of plan | Match % | Rep % | Insert % | Parser % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 5 | 5.9 | 0.0 | 0.8 | 6.4 | 14.4 | 63.6 |
| 6 | 6.7 | 0.0 | 2.1 | 6.2 | 14.1 | 62.7 |
| 7 | 7.4 | 0.0 | 3.3 | 6.3 | 13.6 | 62.3 |

| Level | Base Rep % of parser | Base Reg % | Continue % | Store % | Rep2 % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 5 | 15.0 | 38.0 | 0.0 | 2.6 | 3.4 | 41.0 |
| 6 | 13.0 | 33.0 | 11.4 | 2.2 | 2.8 | 37.5 |
| 7 | 11.5 | 29.0 | 19.9 | 1.8 | 2.4 | 35.4 |

### Rust First-Block Parser Stats

- One-shot trace of the first block at each level. Sequence counts, byte breakdowns, and repcode usage come from the parser trace, not from timing.
- Sampled on levels 3-7.

| Level | Sequences | C Seqs | Lit bytes | Match bytes | Rep1 | Rep2 | Rep3 | Rep1-1 | Explicit | Avg ML | Avg offset |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 3835 | 3835 | 17030 | 114042 | 3795 | 17 | 0 | 0 | 23 | 29.7 | 57 |
| 4 | 3835 | 3835 | 17030 | 114042 | 3795 | 17 | 0 | 0 | 23 | 29.7 | 57 |
| 5 | 3835 | 3835 | 17030 | 114042 | 3795 | 17 | 0 | 0 | 23 | 29.7 | 57 |
| 6 | 3298 | 3298 | 16493 | 114579 | 3257 | 18 | 0 | 0 | 23 | 34.7 | 57 |
| 7 | 3298 | 3298 | 16493 | 114579 | 3257 | 18 | 0 | 0 | 23 | 34.7 | 57 |


## pseudorandom

Deterministic incompressible-looking bytes.

- Input bytes: 4194304
- Dictionary mode: none
- Timing trial budget: 60 ms

| Level | Rust encode | Rust decode upstream | Rust ratio | zstd ratio | Rust enc MiB/s | zstd enc MiB/s | Rust dec MiB/s | zstd dec MiB/s |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | ok | ok | 1.0000 | 1.0000 | 7952.16 | 4770.57 | 29268.58 | 22866.93 |
| 2 | ok | ok | 1.0000 | 1.0000 | 7490.95 | 4852.68 | 29235.47 | 22763.61 |
| 3 | ok | ok | 1.0000 | 1.0000 | 5285.07 | 4165.15 | 29227.68 | 22215.13 |
| 4 | ok | ok | 1.0000 | 1.0000 | 4639.04 | 3782.95 | 28736.66 | 22817.32 |
| 5 | ok | ok | 1.0000 | 1.0000 | 2245.36 | 2344.07 | 29293.91 | 22533.31 |
| 6 | ok | ok | 1.0000 | 1.0000 | 2240.00 | 2384.72 | 29258.50 | 22520.56 |
| 7 | ok | ok | 1.0000 | 1.0000 | 1922.78 | 1971.98 | 29235.90 | 22741.53 |
| 8 | ok | ok | 1.0000 | 1.0000 | 1910.08 | 1946.68 | 29144.81 | 22653.48 |
| 9 | ok | ok | 1.0000 | 1.0000 | 1469.90 | 1462.28 | 28574.88 | 22772.78 |
| 10 | ok | ok | 1.0000 | 1.0000 | 1078.38 | 799.07 | 29215.88 | 22692.02 |
| 11 | ok | ok | 1.0000 | 1.0000 | 1050.47 | 765.86 | 29312.10 | 22789.62 |
| 12 | ok | ok | 1.0000 | 1.0000 | 631.36 | 423.94 | 29099.26 | 22945.32 |
| 13 | ok | ok | 1.0000 | 1.0000 | 73.98 | 73.49 | 29244.10 | 22393.07 |
| 14 | ok | ok | 1.0000 | 1.0000 | 61.68 | 58.57 | 29042.31 | 22910.48 |
| 15 | ok | ok | 1.0000 | 1.0000 | 61.27 | 53.93 | 28738.03 | 22756.36 |
| 16 | ok | ok | 1.0000 | 1.0000 | 9.82 | 13.42 | 29271.99 | 23092.98 |
| 17 | ok | ok | 1.0000 | 1.0000 | 9.37 | 12.60 | 28908.34 | 22732.10 |
| 18 | ok | ok | 1.0000 | 1.0000 | 8.00 | 10.37 | 28807.47 | 22634.52 |
| 19 | ok | ok | 1.0000 | 1.0000 | 7.83 | 10.23 | 29099.72 | 22123.16 |
| 20 | ok | ok | 1.0000 | 1.0000 | 8.17 | 10.15 | 29126.92 | 22860.20 |
| 21 | ok | ok | 1.0000 | 1.0000 | 8.21 | 10.15 | 29004.16 | 22367.27 |
| 22 | ok | ok | 1.0000 | 1.0000 | 8.23 | 10.15 | 28996.50 | 22783.60 |
### Streaming vs Upstream Streaming

- Both sides are fed 32 KiB at a time with no pledged source size, so both frames declare a window rather than a content size.
- `delta` is signed: positive means this crate emitted more than upstream. `vs one-shot` is this crate's streaming output against its own one-shot output at the same level.
- Every frame behind this table is decoded back to the original input before its size is recorded, in both directions.

| Level | Rust stream | zstd stream | delta | vs one-shot |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 4194409 | 4194409 | +0.00% | -0.00% |
| 2 | 4194409 | 4194409 | +0.00% | -0.00% |
| 3 | 4194409 | 4194409 | +0.00% | -0.00% |
| 4 | 4194409 | 4194409 | +0.00% | -0.00% |
| 5 | 4194409 | 4194409 | +0.00% | -0.00% |
| 6 | 4194409 | 4194409 | +0.00% | -0.00% |
| 7 | 4194409 | 4194409 | +0.00% | -0.00% |
| 8 | 4194409 | 4194409 | +0.00% | -0.00% |
| 9 | 4194409 | 4194409 | +0.00% | +0.00% |
| 10 | 4194409 | 4194409 | +0.00% | +0.00% |
| 11 | 4194409 | 4194409 | +0.00% | +0.00% |
| 12 | 4194409 | 4194409 | +0.00% | +0.00% |
| 13 | 4194409 | 4194409 | +0.00% | +0.00% |
| 14 | 4194409 | 4194409 | +0.00% | +0.00% |
| 15 | 4194409 | 4194409 | +0.00% | +0.00% |
| 16 | 4194409 | 4194409 | +0.00% | +0.00% |
| 17 | 4194409 | 4194409 | +0.00% | +0.00% |
| 18 | 4194409 | 4194409 | +0.00% | +0.00% |
| 19 | 4194409 | 4194409 | +0.00% | +0.00% |
| 20 | 4194409 | 4194409 | +0.00% | +0.00% |
| 21 | 4194409 | 4194409 | +0.00% | +0.00% |
| 22 | 4194409 | 4194409 | +0.00% | +0.00% |

### Streaming Piece-Size Sensitivity

- Block layout is a function of how much input arrives per call, so the table above is one sample of a curve. Sampled on levels 1,3,9,15,19, one per parser strategy.
- 128 KiB is the block max: upstream's buffered path hands its frame-chunk loop one of those per call, so it is the alignment where a chunk yields at most two blocks.

| Piece | Most over upstream | Level | Most under upstream | Level |
| ---: | ---: | ---: | ---: | ---: |
| 16 KiB | +0.00% | 19 | +0.00% | 1 |
| 128 KiB | +0.00% | 19 | +0.00% | 1 |
| 1 MiB | +0.00% | 19 | +0.00% | 1 |


## raw-dictionary

HTTP-like records aligned with the raw-content dictionary fixture.

- Input bytes: 4194304
- Dictionary mode: raw-content
- Dictionary bytes: 156 (1 per 26886 bytes of input)
- Timing trial budget: 60 ms

| Level | Rust encode | Rust decode upstream | Rust ratio | zstd ratio | Rust enc MiB/s | zstd enc MiB/s | Rust dec MiB/s | zstd dec MiB/s |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | ok | ok | 0.0148 | 0.0148 | 2936.02 | 2965.67 | 6361.98 | 7360.96 |
| 2 | ok | ok | 0.0148 | 0.0148 | 2788.04 | 2907.58 | 6363.35 | 7246.85 |
| 3 | ok | ok | 0.0138 | 0.0187 | 1615.23 | 2102.51 | 5446.61 | 6334.79 |
| 4 | ok | ok | 0.0334 | 0.0334 | 424.15 | 585.00 | 3462.93 | 4151.22 |
| 5 | ok | ok | 0.0315 | 0.0315 | 330.36 | 486.47 | 4509.02 | 5462.56 |
| 6 | ok | ok | 0.0289 | 0.0289 | 241.66 | 375.18 | 4996.96 | 6127.13 |
| 7 | ok | ok | 0.0289 | 0.0289 | 236.01 | 360.72 | 5006.84 | 6145.43 |
| 8 | ok | ok | 0.0289 | 0.0289 | 235.46 | 361.25 | 4998.01 | 6150.27 |
| 9 | ok | ok | 0.0139 | 0.0139 | 171.93 | 260.96 | 7031.49 | 7975.34 |
| 10 | ok | ok | 0.0139 | 0.0139 | 171.99 | 261.02 | 7047.34 | 7980.07 |
| 11 | ok | ok | 0.0124 | 0.0124 | 17.47 | 17.69 | 9227.93 | 10039.11 |
| 12 | ok | ok | 0.0125 | 0.0125 | 16.64 | 17.32 | 8977.20 | 9841.94 |
| 13 | ok | ok | 0.0125 | 0.0125 | 16.55 | 17.29 | 8883.62 | 9770.83 |
| 14 | ok | ok | 0.0124 | 0.0124 | 16.52 | 17.28 | 9174.11 | 10017.46 |
| 15 | ok | ok | 0.0127 | 0.0127 | 4.47 | 3.04 | 8359.80 | 9326.11 |
| 16 | ok | ok | 0.0125 | 0.0125 | 16.52 | 17.18 | 8589.99 | 9593.56 |
| 17 | ok | ok | 0.0126 | 0.0126 | 16.65 | 17.00 | 8407.05 | 9472.34 |
| 18 | ok | ok | 0.0127 | 0.0127 | 4.49 | 3.03 | 8270.65 | 9293.55 |
| 19 | ok | ok | 0.0127 | 0.0127 | 4.53 | 3.05 | 8274.32 | 9332.84 |
| 20 | ok | ok | 0.0127 | 0.0127 | 4.50 | 3.04 | 8267.68 | 9282.35 |
| 21 | ok | ok | 0.0127 | 0.0127 | 4.47 | 3.05 | 8348.92 | 9503.01 |
| 22 | ok | ok | 0.0127 | 0.0127 | 4.51 | 3.04 | 8275.51 | 9374.91 |

## trained-dictionary

Structured multi-endpoint records aligned with the trained dictionary fixture.

- Input bytes: 4194304
- Dictionary mode: trained
- Dictionary bytes: 512 (1 per 8192 bytes of input)
- Timing trial budget: 60 ms

| Level | Rust encode | Rust decode upstream | Rust ratio | zstd ratio | Rust enc MiB/s | zstd enc MiB/s | Rust dec MiB/s | zstd dec MiB/s |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | ok | ok | 0.0456 | 0.0456 | 1034.22 | 1427.65 | 2440.96 | 2981.02 |
| 2 | ok | ok | 0.0528 | 0.0528 | 881.37 | 1262.08 | 2236.12 | 2691.82 |
| 3 | ok | ok | 0.0582 | 0.0587 | 538.69 | 900.13 | 1803.97 | 2244.96 |
| 4 | ok | ok | 0.0643 | 0.0643 | 294.13 | 449.27 | 1624.76 | 1980.12 |
| 5 | ok | ok | 0.0614 | 0.0614 | 210.53 | 316.44 | 1708.58 | 2083.07 |
| 6 | ok | ok | 0.0532 | 0.0532 | 142.26 | 218.27 | 1926.81 | 2413.63 |
| 7 | ok | ok | 0.0532 | 0.0532 | 142.27 | 217.47 | 1919.97 | 2403.61 |
| 8 | ok | ok | 0.0532 | 0.0532 | 141.80 | 217.74 | 1924.62 | 2416.18 |
| 9 | ok | ok | 0.0528 | 0.0528 | 75.25 | 115.87 | 1967.50 | 2428.88 |
| 10 | ok | ok | 0.0528 | 0.0528 | 76.08 | 117.76 | 1938.50 | 2446.37 |
| 11 | ok | ok | 0.0458 | 0.0467 | 23.32 | 25.68 | 2540.64 | 3007.16 |
| 12 | ok | ok | 0.0431 | 0.0439 | 19.98 | 22.92 | 2664.32 | 3151.82 |
| 13 | ok | ok | 0.0436 | 0.0442 | 14.44 | 15.13 | 2588.58 | 3113.16 |
| 14 | ok | ok | 0.0384 | 0.0385 | 7.62 | 6.60 | 1696.13 | 2262.64 |
| 15 | ok | ok | 0.0393 | 0.0442 | 6.30 | 5.15 | 2352.37 | 2895.43 |
| 16 | ok | ok | 0.0432 | 0.0432 | 11.03 | 10.35 | 2279.42 | 2840.75 |
| 17 | ok | ok | 0.0393 | 0.0441 | 6.30 | 5.12 | 2219.82 | 2781.95 |
| 18 | ok | ok | 0.0393 | 0.0441 | 6.29 | 5.09 | 2222.96 | 2745.38 |
| 19 | ok | ok | 0.0393 | 0.0441 | 6.30 | 5.09 | 2218.42 | 2734.57 |
| 20 | ok | ok | 0.0393 | 0.0441 | 6.28 | 5.11 | 2253.03 | 2780.59 |
| 21 | ok | ok | 0.0393 | 0.0441 | 6.28 | 5.11 | 2236.86 | 2778.37 |
| 22 | ok | ok | 0.0393 | 0.0441 | 6.31 | 5.09 | 2223.19 | 2738.69 |
### Rust First-Block Stage Timing

- Samples the first raw `block_size` chunk only, so the timing breakdown stays aligned with the real block-local hot path.
- Uses prepared dictionaries for dictionary-backed cases so the sample reflects encoder hot paths instead of repeated dictionary parsing.
- The stage table above is sampled with the planner's phase timers off, so its milliseconds and its shares are both the real encoder's. The two sub-breakdown tables below need those timers and are sampled separately, because a timer taken per lazy parser step costs far more than the step: with them on, this case's first block reads up to 18x its real time and 99% of the frame lands in `Plan`. Read the sub-breakdowns as shares of their own row and never against the table above.
- The planning sub-breakdown covers row and chain/extdict lazy paths; other planner families may still report zeros. The lazy parser phase sub-breakdown is instrumented for no-dict row and trained-dictionary chain/extdict cases, and likewise reports zeros elsewhere.
- Sampled on levels 3-7 over 3 iterations.

| Level | Sampled ms | Blocks | Compressed | Split % | Plan % | Lit % | Seq % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.85 | 1 | 1 | 0.0 | 71.4 | 3.4 | 23.0 | 2.2 |
| 4 | 1.22 | 1 | 1 | 0.0 | 84.4 | 2.2 | 12.8 | 0.6 |
| 5 | 1.87 | 1 | 1 | 0.0 | 89.9 | 1.5 | 8.1 | 0.4 |
| 6 | 2.68 | 1 | 1 | 0.0 | 91.9 | 1.9 | 6.0 | 0.3 |
| 7 | 2.53 | 1 | 1 | 0.0 | 93.2 | 1.4 | 5.1 | 0.3 |

### Rust First-Block Decode Timing

- Profiles Rust decode against the same upstream-produced frame family used by the decode throughput benchmark.
- Uses prepared dictionaries for dictionary-backed cases so decode attribution stays on block decode instead of dictionary parsing.
- Read these as proportions, not costs. Timing each stage separately requires decoding sequence commands into a buffer and then executing them, where the real decoder fuses the two into one pass and runs several times faster. The MiB/s column above is the real path; this table is not.
- Sampled on levels 3-7 over 3 iterations, and only on the first block. Rows in the decode column are whole frames, so this cannot by itself explain one.

| Level | Sampled ms | Blocks | Compressed | Lit % | SeqTable % | SeqCmd % | Exec % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 1.23 | 1 | 1 | 1.7 | 1.8 | 13.0 | 82.9 | 0.6 |
| 4 | 1.26 | 1 | 1 | 1.6 | 1.8 | 12.6 | 83.5 | 0.5 |
| 5 | 1.15 | 1 | 1 | 2.0 | 2.0 | 12.9 | 82.6 | 0.6 |
| 6 | 0.96 | 1 | 1 | 2.8 | 2.3 | 12.7 | 81.5 | 0.7 |
| 7 | 0.96 | 1 | 1 | 2.7 | 2.3 | 12.8 | 81.5 | 0.7 |

| Level | LitCopy % of exec | PrefixMatch % | DictMatch % | Exec Other % |
| ---: | ---: | ---: | ---: | ---: |
| 3 | 23.4 | 24.2 | 0.3 | 52.2 |
| 4 | 22.5 | 25.2 | 0.2 | 52.1 |
| 5 | 23.5 | 24.1 | 0.2 | 52.2 |
| 6 | 23.8 | 23.3 | 0.2 | 52.7 |
| 7 | 25.5 | 23.4 | 0.2 | 50.9 |

| Level | Row % of plan | Chain % of plan | Match % | Rep % | Insert % | Parser % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 0.0 | 9.0 | 1.1 | 12.6 | 9.5 | 58.1 |
| 5 | 0.0 | 18.3 | 3.9 | 10.4 | 10.8 | 50.2 |
| 6 | 0.0 | 23.8 | 6.2 | 9.8 | 9.3 | 45.3 |
| 7 | 0.0 | 23.6 | 6.5 | 9.8 | 9.6 | 45.0 |

| Level | Base Rep % of parser | Base Reg % | Continue % | Store % | Rep2 % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 16.6 | 14.5 | 0.0 | 6.7 | 12.2 | 50.1 |
| 5 | 12.1 | 14.6 | 14.1 | 5.3 | 8.4 | 45.4 |
| 6 | 10.2 | 12.1 | 24.3 | 3.7 | 6.2 | 43.5 |
| 7 | 10.2 | 12.2 | 24.1 | 3.7 | 6.1 | 43.7 |

### Rust First-Block Parser Stats

- One-shot trace of the first block at each level. Sequence counts, byte breakdowns, and repcode usage come from the parser trace, not from timing.
- Sampled on levels 3-7.

| Level | Sequences | C Seqs | Lit bytes | Match bytes | Rep1 | Rep2 | Rep3 | Rep1-1 | Explicit | Avg ML | Avg offset |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 4565 | 4566 | 4579 | 126493 | 2057 | 1123 | 0 | 0 | 1385 | 27.7 | 10495 |
| 4 | 4542 | 4542 | 4455 | 126617 | 2190 | 1137 | 0 | 0 | 1215 | 27.9 | 13381 |
| 5 | 4232 | 4232 | 5285 | 125787 | 2405 | 875 | 0 | 0 | 952 | 29.7 | 14604 |
| 6 | 3489 | 3489 | 7736 | 123336 | 3181 | 139 | 0 | 0 | 169 | 35.3 | 12193 |
| 7 | 3489 | 3489 | 7736 | 123336 | 3181 | 139 | 0 | 0 | 169 | 35.3 | 12193 |


