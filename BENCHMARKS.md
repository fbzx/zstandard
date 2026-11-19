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
| small-alphabet | 1/22 | 1.63x | 0.88x | 5 | 0/22 | 3.23x | 2.29x | 17 |
| repeated-chunk | 1/22 | 1.84x | 0.85x | 5 | 0/22 | 5.17x | 3.13x | 17 |
| json-records | 11/22 | 0.90x | 0.78x | 5 | 22/22 | 0.77x | 0.73x | 22 |
| log-lines | 14/22 | 0.86x | 0.75x | 5 | 22/22 | 0.78x | 0.76x | 4 |
| mixed-entropy | 12/22 | 0.87x | 0.71x | 5 | 0/22 | 1.22x | 1.14x | 16 |
| wikipedia | 5/22 | 1.08x | 0.70x | 1 | 4/22 | 1.20x | 0.76x | 2 |
| tabular-csv | 14/22 | 0.86x | 0.77x | 5 | 22/22 | 0.77x | 0.70x | 18 |
| binary-structured | 8/22 | 0.94x | 0.76x | 6 | 22/22 | 0.77x | 0.73x | 17 |
| pseudorandom | 7/22 | 0.99x | 0.73x | 16 | 0/22 | 1.30x | 1.25x | 17 |
| raw-dictionary | 8/22 | 0.96x | 0.66x | 6 | 18/22 | 0.88x | 0.78x | 8 |
| trained-dictionary | 12/22 | 0.88x | 0.60x | 3 | 22/22 | 0.76x | 0.72x | 14 |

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
| 1 | ok | ok | 0.0001 | 0.0001 | 15897.61 | 12203.59 | 37924.02 | 10549.83 |
| 2 | ok | ok | 0.0001 | 0.0001 | 15754.68 | 12979.64 | 37765.18 | 10561.07 |
| 3 | ok | ok | 0.0001 | 0.0001 | 8135.50 | 5398.05 | 37662.88 | 10546.74 |
| 4 | ok | ok | 0.0001 | 0.0001 | 6988.89 | 5290.43 | 37592.79 | 10538.17 |
| 5 | ok | ok | 0.0001 | 0.0001 | 3972.03 | 4510.00 | 37589.92 | 10576.08 |
| 6 | ok | ok | 0.0001 | 0.0001 | 2682.60 | 2142.42 | 37793.94 | 11667.76 |
| 7 | ok | ok | 0.0001 | 0.0001 | 2547.41 | 2053.47 | 37807.63 | 11671.72 |
| 8 | ok | ok | 0.0001 | 0.0001 | 1631.28 | 1497.95 | 37452.28 | 11706.29 |
| 9 | ok | ok | 0.0001 | 0.0001 | 1550.37 | 1371.03 | 37793.45 | 11630.75 |
| 10 | ok | ok | 0.0001 | 0.0001 | 1420.47 | 927.40 | 37790.45 | 11700.58 |
| 11 | ok | ok | 0.0001 | 0.0001 | 1404.82 | 1081.11 | 37704.89 | 11709.29 |
| 12 | ok | ok | 0.0001 | 0.0001 | 1174.68 | 573.05 | 37852.49 | 11651.13 |
| 13 | ok | ok | 0.0001 | 0.0001 | 1321.23 | 768.27 | 37752.62 | 11702.98 |
| 14 | ok | ok | 0.0001 | 0.0001 | 1159.93 | 505.57 | 37873.93 | 11671.04 |
| 15 | ok | ok | 0.0001 | 0.0001 | 1034.33 | 306.04 | 37790.64 | 11687.21 |
| 16 | ok | ok | 0.0001 | 0.0001 | 2380.45 | 604.70 | 36451.30 | 15930.35 |
| 17 | ok | ok | 0.0001 | 0.0001 | 1959.33 | 333.81 | 36320.55 | 15893.96 |
| 18 | ok | ok | 0.0001 | 0.0001 | 1987.93 | 328.37 | 36622.48 | 15708.91 |
| 19 | ok | ok | 0.0001 | 0.0001 | 1218.08 | 328.56 | 36614.91 | 15846.99 |
| 20 | ok | ok | 0.0001 | 0.0001 | 966.11 | 272.84 | 36603.46 | 15939.60 |
| 21 | ok | ok | 0.0001 | 0.0001 | 969.42 | 269.66 | 36642.75 | 15883.08 |
| 22 | ok | ok | 0.0001 | 0.0001 | 969.62 | 269.46 | 36719.19 | 15809.42 |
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
| 1 | ok | ok | 0.0001 | 0.0001 | 16948.50 | 13232.04 | 38228.50 | 7377.67 |
| 2 | ok | ok | 0.0001 | 0.0001 | 16763.22 | 13205.93 | 38120.11 | 7383.77 |
| 3 | ok | ok | 0.0001 | 0.0001 | 8487.55 | 5406.54 | 38148.81 | 7382.28 |
| 4 | ok | ok | 0.0001 | 0.0001 | 7601.90 | 5288.45 | 38105.73 | 7381.59 |
| 5 | ok | ok | 0.0001 | 0.0001 | 3979.77 | 4687.68 | 38238.43 | 7390.48 |
| 6 | ok | ok | 0.0001 | 0.0001 | 2680.48 | 2177.63 | 38239.92 | 7399.27 |
| 7 | ok | ok | 0.0001 | 0.0001 | 2560.65 | 2086.10 | 38251.66 | 7390.67 |
| 8 | ok | ok | 0.0001 | 0.0001 | 1685.77 | 1538.69 | 38243.97 | 7358.93 |
| 9 | ok | ok | 0.0001 | 0.0001 | 1603.57 | 1386.83 | 38357.94 | 7375.13 |
| 10 | ok | ok | 0.0001 | 0.0001 | 1451.16 | 1015.31 | 38210.16 | 7384.18 |
| 11 | ok | ok | 0.0001 | 0.0001 | 1449.09 | 1103.18 | 38291.26 | 7400.10 |
| 12 | ok | ok | 0.0001 | 0.0001 | 1214.45 | 574.17 | 38227.77 | 7396.32 |
| 13 | ok | ok | 0.0001 | 0.0001 | 215.75 | 97.80 | 38239.42 | 7363.99 |
| 14 | ok | ok | 0.0001 | 0.0001 | 158.52 | 69.19 | 38277.19 | 7380.97 |
| 15 | ok | ok | 0.0001 | 0.0001 | 89.91 | 41.28 | 38129.01 | 7361.81 |
| 16 | ok | ok | 0.0001 | 0.0001 | 2429.01 | 680.16 | 36521.15 | 11650.45 |
| 17 | ok | ok | 0.0001 | 0.0001 | 1985.42 | 465.69 | 36467.91 | 11651.97 |
| 18 | ok | ok | 0.0001 | 0.0001 | 2018.00 | 458.97 | 38343.44 | 7600.50 |
| 19 | ok | ok | 0.0001 | 0.0001 | 1224.71 | 456.37 | 38358.45 | 7574.39 |
| 20 | ok | ok | 0.0001 | 0.0001 | 971.74 | 281.68 | 38349.70 | 7603.37 |
| 21 | ok | ok | 0.0001 | 0.0001 | 971.66 | 281.77 | 38315.72 | 7483.41 |
| 22 | ok | ok | 0.0001 | 0.0001 | 971.97 | 281.33 | 38325.46 | 7595.98 |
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
| 1 | ok | ok | 0.0578 | 0.0578 | 1176.50 | 1373.98 | 2949.59 | 3876.30 |
| 2 | ok | ok | 0.0900 | 0.0900 | 862.22 | 907.29 | 2152.66 | 2752.40 |
| 3 | ok | ok | 0.1082 | 0.1082 | 561.34 | 657.67 | 2077.25 | 2698.29 |
| 4 | ok | ok | 0.1073 | 0.1073 | 546.58 | 664.20 | 2062.58 | 2680.11 |
| 5 | ok | ok | 0.0906 | 0.0983 | 188.59 | 241.84 | 2099.96 | 2671.18 |
| 6 | ok | ok | 0.0709 | 0.0830 | 158.15 | 195.77 | 2476.33 | 3162.13 |
| 7 | ok | ok | 0.0704 | 0.0828 | 139.76 | 170.95 | 2493.38 | 3176.92 |
| 8 | ok | ok | 0.0696 | 0.0711 | 112.93 | 133.20 | 2419.43 | 3152.71 |
| 9 | ok | ok | 0.0707 | 0.0723 | 104.74 | 116.83 | 2428.92 | 3099.98 |
| 10 | ok | ok | 0.0563 | 0.0601 | 91.16 | 94.25 | 3051.19 | 3892.90 |
| 11 | ok | ok | 0.0562 | 0.0600 | 66.08 | 73.32 | 2991.78 | 3869.71 |
| 12 | ok | ok | 0.0562 | 0.0600 | 61.38 | 62.93 | 3034.96 | 3865.96 |
| 13 | ok | ok | 0.0556 | 0.0586 | 66.53 | 61.54 | 3087.87 | 3913.90 |
| 14 | ok | ok | 0.0536 | 0.0569 | 60.03 | 52.31 | 3181.10 | 4051.84 |
| 15 | ok | ok | 0.0529 | 0.0562 | 51.46 | 43.41 | 3194.73 | 4069.68 |
| 16 | ok | ok | 0.0532 | 0.0532 | 5.30 | 6.17 | 2726.63 | 3625.28 |
| 17 | ok | ok | 0.0532 | 0.0532 | 5.01 | 5.74 | 2750.58 | 3645.63 |
| 18 | ok | ok | 0.0565 | 0.0565 | 4.30 | 4.90 | 2776.10 | 3744.85 |
| 19 | ok | ok | 0.0480 | 0.0480 | 2.37 | 2.13 | 3350.31 | 4600.00 |
| 20 | ok | ok | 0.0480 | 0.0480 | 2.36 | 2.12 | 3349.24 | 4600.39 |
| 21 | ok | ok | 0.0480 | 0.0480 | 2.36 | 2.12 | 3355.28 | 4610.95 |
| 22 | ok | ok | 0.0480 | 0.0480 | 2.36 | 2.12 | 3352.49 | 4607.85 |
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
| 3 | 0.84 | 1 | 1 | 0.0 | 63.6 | 9.5 | 17.0 | 9.9 |
| 4 | 0.83 | 1 | 1 | 0.0 | 59.4 | 4.4 | 16.7 | 19.5 |
| 5 | 1.87 | 1 | 1 | 0.0 | 89.4 | 1.9 | 6.7 | 2.0 |
| 6 | 2.44 | 1 | 1 | 0.0 | 91.8 | 1.5 | 5.2 | 1.5 |
| 7 | 2.78 | 1 | 1 | 0.0 | 92.9 | 1.5 | 4.3 | 1.3 |

### Rust First-Block Decode Timing

- Profiles Rust decode against the same upstream-produced frame family used by the decode throughput benchmark.
- Uses prepared dictionaries for dictionary-backed cases so decode attribution stays on block decode instead of dictionary parsing.
- Read these as proportions, not costs. Timing each stage separately requires decoding sequence commands into a buffer and then executing them, where the real decoder fuses the two into one pass and runs several times faster. The MiB/s column above is the real path; this table is not.
- Sampled on levels 3-7 over 3 iterations, and only on the first block. Rows in the decode column are whole frames, so this cannot by itself explain one.

| Level | Sampled ms | Blocks | Compressed | Lit % | SeqTable % | SeqCmd % | Exec % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 1.00 | 1 | 1 | 3.1 | 2.4 | 13.4 | 80.9 | 0.3 |
| 4 | 1.01 | 1 | 1 | 3.1 | 2.3 | 13.3 | 81.1 | 0.3 |
| 5 | 0.86 | 1 | 1 | 3.6 | 2.8 | 13.1 | 80.3 | 0.3 |
| 6 | 0.85 | 1 | 1 | 3.6 | 2.8 | 13.0 | 80.2 | 0.3 |
| 7 | 0.84 | 1 | 1 | 3.8 | 2.8 | 13.0 | 80.1 | 0.3 |

| Level | LitCopy % of exec | PrefixMatch % | DictMatch % | Exec Other % |
| ---: | ---: | ---: | ---: | ---: |
| 3 | 23.9 | 24.0 | 0.0 | 52.1 |
| 4 | 24.0 | 23.9 | 0.0 | 52.1 |
| 5 | 24.4 | 23.8 | 0.0 | 51.8 |
| 6 | 24.4 | 23.7 | 0.0 | 51.9 |
| 7 | 24.4 | 23.7 | 0.0 | 51.9 |

| Level | Row % of plan | Chain % of plan | Match % | Rep % | Insert % | Parser % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 5 | 6.1 | 0.0 | 1.8 | 6.1 | 17.2 | 60.7 |
| 6 | 7.3 | 0.0 | 3.2 | 6.1 | 16.2 | 60.5 |
| 7 | 8.1 | 0.0 | 4.2 | 6.4 | 15.1 | 60.8 |

| Level | Base Rep % of parser | Base Reg % | Continue % | Store % | Rep2 % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 5 | 13.8 | 37.2 | 0.0 | 3.9 | 5.0 | 40.1 |
| 6 | 11.0 | 29.5 | 16.8 | 3.4 | 3.8 | 35.6 |
| 7 | 9.3 | 24.6 | 27.6 | 2.8 | 3.2 | 32.5 |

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
| 1 | ok | ok | 0.1715 | 0.1716 | 469.96 | 580.91 | 1226.16 | 1596.80 |
| 2 | ok | ok | 0.1671 | 0.1671 | 470.18 | 476.50 | 1171.46 | 1499.86 |
| 3 | ok | ok | 0.1917 | 0.1917 | 298.03 | 345.91 | 1033.31 | 1345.46 |
| 4 | ok | ok | 0.2016 | 0.2016 | 278.07 | 330.64 | 971.41 | 1272.19 |
| 5 | ok | ok | 0.1675 | 0.1679 | 133.35 | 176.71 | 1248.84 | 1609.02 |
| 6 | ok | ok | 0.1665 | 0.1669 | 106.74 | 139.49 | 1284.95 | 1643.08 |
| 7 | ok | ok | 0.1604 | 0.1609 | 95.29 | 116.65 | 1436.22 | 1833.93 |
| 8 | ok | ok | 0.1490 | 0.1506 | 78.54 | 96.91 | 1608.38 | 2043.32 |
| 9 | ok | ok | 0.1493 | 0.1505 | 72.16 | 87.93 | 1614.75 | 2055.26 |
| 10 | ok | ok | 0.1291 | 0.1342 | 55.85 | 65.62 | 1770.24 | 2211.07 |
| 11 | ok | ok | 0.1235 | 0.1298 | 44.35 | 52.23 | 1866.73 | 2337.20 |
| 12 | ok | ok | 0.1233 | 0.1297 | 38.42 | 45.44 | 1866.86 | 2341.16 |
| 13 | ok | ok | 0.1237 | 0.1300 | 32.03 | 31.20 | 1864.84 | 2323.73 |
| 14 | ok | ok | 0.1232 | 0.1295 | 23.89 | 22.89 | 1853.88 | 2330.69 |
| 15 | ok | ok | 0.1197 | 0.1270 | 20.06 | 19.19 | 1913.78 | 2402.63 |
| 16 | ok | ok | 0.1058 | 0.1058 | 4.35 | 5.05 | 2106.73 | 2710.02 |
| 17 | ok | ok | 0.1035 | 0.1035 | 3.87 | 4.42 | 2161.74 | 2782.63 |
| 18 | ok | ok | 0.1050 | 0.1050 | 2.93 | 3.26 | 2147.27 | 2763.57 |
| 19 | ok | ok | 0.1010 | 0.1010 | 2.05 | 2.05 | 1915.02 | 2493.58 |
| 20 | ok | ok | 0.1010 | 0.1010 | 2.05 | 2.03 | 1911.75 | 2490.56 |
| 21 | ok | ok | 0.1010 | 0.1010 | 2.05 | 2.03 | 1910.60 | 2488.98 |
| 22 | ok | ok | 0.1010 | 0.1010 | 2.05 | 2.03 | 1911.61 | 2487.57 |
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
| 3 | 1.38 | 1 | 1 | 0.0 | 71.5 | 5.0 | 18.5 | 5.0 |
| 4 | 1.55 | 1 | 1 | 0.0 | 70.5 | 3.6 | 18.0 | 8.0 |
| 5 | 2.88 | 1 | 1 | 0.0 | 89.2 | 1.8 | 7.6 | 1.3 |
| 6 | 3.78 | 1 | 1 | 0.0 | 92.0 | 1.4 | 5.5 | 1.0 |
| 7 | 4.40 | 1 | 1 | 0.0 | 93.2 | 1.4 | 4.5 | 0.9 |

### Rust First-Block Decode Timing

- Profiles Rust decode against the same upstream-produced frame family used by the decode throughput benchmark.
- Uses prepared dictionaries for dictionary-backed cases so decode attribution stays on block decode instead of dictionary parsing.
- Read these as proportions, not costs. Timing each stage separately requires decoding sequence commands into a buffer and then executing them, where the real decoder fuses the two into one pass and runs several times faster. The MiB/s column above is the real path; this table is not.
- Sampled on levels 3-7 over 3 iterations, and only on the first block. Rows in the decode column are whole frames, so this cannot by itself explain one.

| Level | Sampled ms | Blocks | Compressed | Lit % | SeqTable % | SeqCmd % | Exec % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 2.12 | 1 | 1 | 2.3 | 1.1 | 13.1 | 83.3 | 0.1 |
| 4 | 2.08 | 1 | 1 | 2.4 | 1.1 | 13.4 | 83.0 | 0.1 |
| 5 | 1.42 | 1 | 1 | 3.4 | 1.7 | 13.3 | 81.3 | 0.2 |
| 6 | 1.44 | 1 | 1 | 3.4 | 1.7 | 12.7 | 82.1 | 0.2 |
| 7 | 1.15 | 1 | 1 | 4.3 | 2.1 | 13.0 | 80.3 | 0.3 |

| Level | LitCopy % of exec | PrefixMatch % | DictMatch % | Exec Other % |
| ---: | ---: | ---: | ---: | ---: |
| 3 | 24.0 | 24.1 | 0.0 | 51.9 |
| 4 | 23.5 | 24.6 | 0.0 | 51.9 |
| 5 | 23.9 | 24.3 | 0.0 | 51.8 |
| 6 | 23.5 | 24.9 | 0.0 | 51.6 |
| 7 | 24.8 | 24.2 | 0.0 | 51.0 |

| Level | Row % of plan | Chain % of plan | Match % | Rep % | Insert % | Parser % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 5 | 6.4 | 0.0 | 2.2 | 5.9 | 13.5 | 63.5 |
| 6 | 7.9 | 0.0 | 3.7 | 5.7 | 13.1 | 62.9 |
| 7 | 8.3 | 0.0 | 4.2 | 6.0 | 13.1 | 62.4 |

| Level | Base Rep % of parser | Base Reg % | Continue % | Store % | Rep2 % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 5 | 13.9 | 38.3 | 0.0 | 3.7 | 4.8 | 39.2 |
| 6 | 11.3 | 30.9 | 15.6 | 3.1 | 3.7 | 35.4 |
| 7 | 9.7 | 26.6 | 25.4 | 2.7 | 3.1 | 32.6 |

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
| 1 | ok | ok | 0.3336 | 0.3336 | 5340.14 | 3332.27 | 29387.15 | 17331.26 |
| 2 | ok | ok | 0.3335 | 0.3335 | 4965.47 | 2871.79 | 28956.77 | 17968.88 |
| 3 | ok | ok | 0.3327 | 0.3327 | 1735.09 | 1600.24 | 26353.75 | 21345.64 |
| 4 | ok | ok | 0.3327 | 0.3327 | 1676.80 | 1602.80 | 26552.53 | 21880.37 |
| 5 | ok | ok | 0.3327 | 0.3327 | 605.85 | 849.35 | 26714.89 | 21691.66 |
| 6 | ok | ok | 0.3327 | 0.3327 | 568.80 | 731.50 | 26667.09 | 21817.08 |
| 7 | ok | ok | 0.3327 | 0.3327 | 545.84 | 695.04 | 26740.66 | 21598.41 |
| 8 | ok | ok | 0.3327 | 0.3327 | 482.97 | 606.14 | 26873.40 | 21915.81 |
| 9 | ok | ok | 0.3327 | 0.3327 | 416.21 | 500.02 | 26907.19 | 21877.60 |
| 10 | ok | ok | 0.3327 | 0.3327 | 297.25 | 307.31 | 26408.89 | 21888.91 |
| 11 | ok | ok | 0.3327 | 0.3327 | 300.91 | 289.10 | 26808.22 | 22004.99 |
| 12 | ok | ok | 0.3327 | 0.3327 | 206.13 | 188.44 | 26786.78 | 21600.94 |
| 13 | ok | ok | 0.3326 | 0.3326 | 137.44 | 106.24 | 26639.06 | 21097.10 |
| 14 | ok | ok | 0.3326 | 0.3326 | 120.11 | 85.82 | 26655.61 | 21318.65 |
| 15 | ok | ok | 0.3326 | 0.3326 | 116.86 | 75.92 | 26761.26 | 21340.96 |
| 16 | ok | ok | 0.3324 | 0.3328 | 33.12 | 46.03 | 28607.81 | 25028.39 |
| 17 | ok | ok | 0.3326 | 0.3328 | 33.15 | 42.00 | 28527.25 | 24792.72 |
| 18 | ok | ok | 0.3328 | 0.3327 | 26.06 | 31.51 | 27813.80 | 23257.31 |
| 19 | ok | ok | 0.3328 | 0.3327 | 25.28 | 31.04 | 27908.70 | 23499.26 |
| 20 | ok | ok | 0.3328 | 0.3327 | 23.55 | 27.13 | 27953.90 | 23468.51 |
| 21 | ok | ok | 0.3328 | 0.3327 | 23.49 | 27.15 | 27942.28 | 23032.08 |
| 22 | ok | ok | 0.3328 | 0.3327 | 23.51 | 27.17 | 27910.31 | 23286.23 |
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
| 1 | ok | ok | 0.0700 | 0.0700 | 880.18 | 1257.12 | 1986.87 | 2527.64 |
| 2 | ok | ok | 0.0716 | 0.0716 | 919.99 | 1229.38 | 2066.74 | 2723.16 |
| 3 | ok | ok | 0.0129 | 0.0131 | 2207.97 | 2487.98 | 7132.68 | 8386.63 |
| 4 | ok | ok | 0.0129 | 0.0131 | 2100.52 | 2410.99 | 7126.31 | 8316.01 |
| 5 | ok | ok | 0.0050 | 0.0050 | 1293.42 | 1547.11 | 16898.38 | 14825.95 |
| 6 | ok | ok | 0.0039 | 0.0039 | 1196.14 | 1278.14 | 19637.86 | 16463.95 |
| 7 | ok | ok | 0.0027 | 0.0028 | 1386.15 | 1459.81 | 21218.43 | 17933.06 |
| 8 | ok | ok | 0.0027 | 0.0028 | 1076.88 | 1165.33 | 21181.92 | 17509.19 |
| 9 | ok | ok | 0.0027 | 0.0028 | 1003.96 | 1049.00 | 21285.10 | 17566.20 |
| 10 | ok | ok | 0.0026 | 0.0027 | 838.65 | 759.60 | 21666.97 | 17783.96 |
| 11 | ok | ok | 0.0026 | 0.0027 | 735.90 | 698.30 | 21677.58 | 17544.94 |
| 12 | ok | ok | 0.0026 | 0.0027 | 652.34 | 450.54 | 21671.98 | 18098.18 |
| 13 | ok | ok | 0.0026 | 0.0027 | 419.06 | 365.10 | 21808.92 | 17856.53 |
| 14 | ok | ok | 0.0026 | 0.0026 | 383.58 | 253.26 | 21646.12 | 17823.98 |
| 15 | ok | ok | 0.0025 | 0.0026 | 355.42 | 133.40 | 21991.53 | 17967.41 |
| 16 | ok | ok | 0.0025 | 0.0025 | 58.48 | 55.09 | 21253.11 | 18067.51 |
| 17 | ok | ok | 0.0024 | 0.0024 | 56.47 | 50.44 | 21538.63 | 18193.54 |
| 18 | ok | ok | 0.0026 | 0.0026 | 53.13 | 47.51 | 21259.10 | 17944.27 |
| 19 | ok | ok | 0.0026 | 0.0026 | 26.06 | 21.37 | 22290.61 | 18071.94 |
| 20 | ok | ok | 0.0026 | 0.0026 | 26.22 | 20.83 | 22263.31 | 18277.43 |
| 21 | ok | ok | 0.0023 | 0.0023 | 17.41 | 12.23 | 22205.38 | 18342.02 |
| 22 | ok | ok | 0.0022 | 0.0022 | 5.87 | 3.42 | 21969.28 | 18012.58 |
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
| 1 | ok | ok | 0.2001 | 0.2001 | 398.27 | 494.03 | 1162.47 | 1553.73 |
| 2 | ok | ok | 0.1380 | 0.1380 | 406.06 | 491.69 | 1004.66 | 1343.43 |
| 3 | ok | ok | 0.1518 | 0.1518 | 311.92 | 383.31 | 1042.48 | 1347.05 |
| 4 | ok | ok | 0.1514 | 0.1514 | 318.82 | 399.47 | 1087.74 | 1423.13 |
| 5 | ok | ok | 0.1476 | 0.1499 | 143.65 | 186.92 | 956.62 | 1247.60 |
| 6 | ok | ok | 0.1349 | 0.1384 | 89.56 | 111.69 | 1159.59 | 1527.38 |
| 7 | ok | ok | 0.1391 | 0.1421 | 78.28 | 94.90 | 1137.05 | 1466.32 |
| 8 | ok | ok | 0.1269 | 0.1295 | 58.73 | 71.99 | 1115.53 | 1459.61 |
| 9 | ok | ok | 0.1272 | 0.1297 | 54.68 | 66.52 | 1125.80 | 1461.28 |
| 10 | ok | ok | 0.1276 | 0.1310 | 39.52 | 45.04 | 1112.87 | 1436.70 |
| 11 | ok | ok | 0.1349 | 0.1400 | 30.38 | 36.12 | 1230.19 | 1575.88 |
| 12 | ok | ok | 0.1341 | 0.1396 | 28.09 | 32.60 | 1254.06 | 1625.09 |
| 13 | ok | ok | 0.1448 | 0.1524 | 23.49 | 23.79 | 1360.15 | 1771.70 |
| 14 | ok | ok | 0.1456 | 0.1539 | 20.02 | 19.97 | 1399.98 | 1830.73 |
| 15 | ok | ok | 0.1367 | 0.1474 | 16.52 | 16.48 | 1486.41 | 1955.28 |
| 16 | ok | ok | 0.1172 | 0.1172 | 4.19 | 4.90 | 903.46 | 1165.42 |
| 17 | ok | ok | 0.1111 | 0.1111 | 3.79 | 4.32 | 915.28 | 1195.01 |
| 18 | ok | ok | 0.0896 | 0.0897 | 2.31 | 2.52 | 595.11 | 854.36 |
| 19 | ok | ok | 0.1099 | 0.1099 | 1.76 | 1.92 | 908.41 | 1182.78 |
| 20 | ok | ok | 0.1099 | 0.1099 | 1.76 | 1.92 | 902.88 | 1172.56 |
| 21 | ok | ok | 0.1099 | 0.1099 | 1.76 | 1.92 | 903.93 | 1182.42 |
| 22 | ok | ok | 0.1094 | 0.1094 | 0.90 | 0.99 | 903.34 | 1173.02 |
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
| 1 | ok | ok | 0.1379 | 0.1379 | 866.10 | 1030.27 | 2474.54 | 3208.03 |
| 2 | ok | ok | 0.1379 | 0.1379 | 847.21 | 792.85 | 2475.68 | 3208.69 |
| 3 | ok | ok | 0.1337 | 0.1337 | 616.48 | 664.28 | 2940.13 | 3694.98 |
| 4 | ok | ok | 0.1337 | 0.1337 | 611.91 | 653.81 | 2953.97 | 3647.21 |
| 5 | ok | ok | 0.1337 | 0.1337 | 191.02 | 248.48 | 2941.16 | 3684.86 |
| 6 | ok | ok | 0.1333 | 0.1333 | 147.10 | 194.81 | 3078.59 | 3883.40 |
| 7 | ok | ok | 0.1333 | 0.1333 | 141.80 | 177.23 | 3086.11 | 3883.92 |
| 8 | ok | ok | 0.1361 | 0.1361 | 105.66 | 130.75 | 2529.68 | 3272.99 |
| 9 | ok | ok | 0.1361 | 0.1361 | 97.41 | 110.54 | 2532.43 | 3268.83 |
| 10 | ok | ok | 0.1361 | 0.1361 | 70.26 | 75.38 | 2538.26 | 3272.57 |
| 11 | ok | ok | 0.1361 | 0.1361 | 58.43 | 61.35 | 2540.46 | 3276.80 |
| 12 | ok | ok | 0.1361 | 0.1361 | 53.91 | 52.28 | 2536.13 | 3281.79 |
| 13 | ok | ok | 0.1358 | 0.1358 | 51.91 | 49.25 | 2533.39 | 3273.04 |
| 14 | ok | ok | 0.1358 | 0.1358 | 45.89 | 41.24 | 2535.65 | 3267.33 |
| 15 | ok | ok | 0.1358 | 0.1358 | 43.81 | 38.05 | 2572.40 | 3273.76 |
| 16 | ok | ok | 0.1245 | 0.1245 | 5.15 | 5.77 | 1926.73 | 2643.61 |
| 17 | ok | ok | 0.1245 | 0.1245 | 4.96 | 5.57 | 1923.61 | 2644.30 |
| 18 | ok | ok | 0.1242 | 0.1242 | 3.81 | 3.67 | 1894.84 | 2590.19 |
| 19 | ok | ok | 0.1242 | 0.1242 | 3.69 | 3.59 | 1899.27 | 2577.15 |
| 20 | ok | ok | 0.1242 | 0.1242 | 3.62 | 3.56 | 1893.66 | 2588.79 |
| 21 | ok | ok | 0.1242 | 0.1242 | 3.69 | 3.56 | 1895.41 | 2592.71 |
| 22 | ok | ok | 0.1242 | 0.1242 | 3.70 | 3.57 | 1895.23 | 2551.93 |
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
| 3 | 0.81 | 1 | 1 | 0.0 | 67.4 | 4.8 | 19.4 | 8.3 |
| 4 | 0.78 | 1 | 1 | 0.0 | 64.4 | 2.4 | 17.3 | 15.8 |
| 5 | 1.95 | 1 | 1 | 0.0 | 87.6 | 3.6 | 7.0 | 1.9 |
| 6 | 2.48 | 1 | 1 | 0.0 | 92.7 | 0.8 | 5.0 | 1.5 |
| 7 | 2.90 | 1 | 1 | 0.0 | 93.8 | 0.7 | 4.3 | 1.2 |

### Rust First-Block Decode Timing

- Profiles Rust decode against the same upstream-produced frame family used by the decode throughput benchmark.
- Uses prepared dictionaries for dictionary-backed cases so decode attribution stays on block decode instead of dictionary parsing.
- Read these as proportions, not costs. Timing each stage separately requires decoding sequence commands into a buffer and then executing them, where the real decoder fuses the two into one pass and runs several times faster. The MiB/s column above is the real path; this table is not.
- Sampled on levels 3-7 over 3 iterations, and only on the first block. Rows in the decode column are whole frames, so this cannot by itself explain one.

| Level | Sampled ms | Blocks | Compressed | Lit % | SeqTable % | SeqCmd % | Exec % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.99 | 1 | 1 | 0.1 | 2.3 | 14.1 | 83.3 | 0.2 |
| 4 | 0.99 | 1 | 1 | 0.0 | 2.3 | 14.1 | 83.4 | 0.2 |
| 5 | 1.00 | 1 | 1 | 0.0 | 2.3 | 14.3 | 83.2 | 0.2 |
| 6 | 0.86 | 1 | 1 | 0.0 | 2.6 | 14.1 | 82.9 | 0.3 |
| 7 | 0.86 | 1 | 1 | 0.0 | 2.6 | 14.0 | 82.9 | 0.3 |

| Level | LitCopy % of exec | PrefixMatch % | DictMatch % | Exec Other % |
| ---: | ---: | ---: | ---: | ---: |
| 3 | 24.2 | 23.6 | 0.0 | 52.2 |
| 4 | 24.2 | 23.7 | 0.0 | 52.1 |
| 5 | 24.3 | 23.6 | 0.0 | 52.1 |
| 6 | 23.4 | 22.6 | 0.0 | 53.9 |
| 7 | 24.2 | 23.7 | 0.0 | 52.1 |

| Level | Row % of plan | Chain % of plan | Match % | Rep % | Insert % | Parser % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 5 | 5.9 | 0.0 | 0.8 | 6.5 | 14.8 | 63.0 |
| 6 | 6.8 | 0.0 | 2.2 | 6.3 | 14.3 | 62.5 |
| 7 | 7.3 | 0.0 | 3.3 | 6.3 | 13.9 | 62.1 |

| Level | Base Rep % of parser | Base Reg % | Continue % | Store % | Rep2 % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 5 | 15.0 | 38.0 | 0.0 | 2.6 | 3.6 | 40.8 |
| 6 | 13.4 | 32.6 | 11.3 | 2.0 | 2.8 | 37.9 |
| 7 | 11.5 | 29.0 | 20.3 | 1.8 | 2.3 | 34.9 |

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
| 1 | ok | ok | 1.0000 | 1.0000 | 8015.04 | 4800.84 | 29633.65 | 22948.78 |
| 2 | ok | ok | 1.0000 | 1.0000 | 7546.64 | 4882.83 | 29646.71 | 22895.85 |
| 3 | ok | ok | 1.0000 | 1.0000 | 5183.63 | 4178.20 | 29659.90 | 22751.68 |
| 4 | ok | ok | 1.0000 | 1.0000 | 4499.82 | 3818.96 | 29673.00 | 22797.43 |
| 5 | ok | ok | 1.0000 | 1.0000 | 2178.43 | 2377.16 | 29657.60 | 22863.82 |
| 6 | ok | ok | 1.0000 | 1.0000 | 2170.95 | 2376.72 | 29664.20 | 22642.65 |
| 7 | ok | ok | 1.0000 | 1.0000 | 1919.62 | 1981.58 | 29618.88 | 22824.03 |
| 8 | ok | ok | 1.0000 | 1.0000 | 1915.10 | 1953.22 | 29646.67 | 22842.23 |
| 9 | ok | ok | 1.0000 | 1.0000 | 1465.87 | 1454.30 | 29753.15 | 22756.65 |
| 10 | ok | ok | 1.0000 | 1.0000 | 1095.19 | 794.49 | 29667.62 | 22757.19 |
| 11 | ok | ok | 1.0000 | 1.0000 | 1049.05 | 764.71 | 29567.38 | 22766.54 |
| 12 | ok | ok | 1.0000 | 1.0000 | 632.93 | 424.12 | 29173.52 | 22948.02 |
| 13 | ok | ok | 1.0000 | 1.0000 | 75.04 | 72.54 | 28931.13 | 21832.62 |
| 14 | ok | ok | 1.0000 | 1.0000 | 62.15 | 58.56 | 29630.69 | 22848.61 |
| 15 | ok | ok | 1.0000 | 1.0000 | 60.90 | 53.87 | 29252.71 | 22281.52 |
| 16 | ok | ok | 1.0000 | 1.0000 | 9.89 | 13.46 | 29188.19 | 22457.94 |
| 17 | ok | ok | 1.0000 | 1.0000 | 9.44 | 12.59 | 29113.60 | 23218.51 |
| 18 | ok | ok | 1.0000 | 1.0000 | 8.00 | 10.41 | 29264.81 | 22819.10 |
| 19 | ok | ok | 1.0000 | 1.0000 | 7.82 | 10.25 | 29726.81 | 22737.39 |
| 20 | ok | ok | 1.0000 | 1.0000 | 8.15 | 10.20 | 29689.10 | 23097.54 |
| 21 | ok | ok | 1.0000 | 1.0000 | 8.20 | 10.18 | 29798.19 | 22638.33 |
| 22 | ok | ok | 1.0000 | 1.0000 | 8.18 | 10.19 | 29327.36 | 21925.58 |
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
| 1 | ok | ok | 0.0148 | 0.0148 | 2900.97 | 2964.75 | 6221.42 | 7353.53 |
| 2 | ok | ok | 0.0148 | 0.0148 | 2815.10 | 2929.69 | 6232.13 | 7345.78 |
| 3 | ok | ok | 0.0138 | 0.0187 | 1628.15 | 2110.16 | 5296.79 | 6435.49 |
| 4 | ok | ok | 0.0334 | 0.0334 | 417.30 | 586.78 | 3315.53 | 4191.37 |
| 5 | ok | ok | 0.0315 | 0.0315 | 327.32 | 485.41 | 4322.52 | 5441.97 |
| 6 | ok | ok | 0.0289 | 0.0289 | 246.41 | 374.17 | 4822.70 | 6124.33 |
| 7 | ok | ok | 0.0289 | 0.0289 | 241.57 | 361.34 | 4825.35 | 6136.14 |
| 8 | ok | ok | 0.0289 | 0.0289 | 241.72 | 360.82 | 4819.10 | 6142.13 |
| 9 | ok | ok | 0.0139 | 0.0139 | 173.80 | 260.81 | 6886.83 | 7978.54 |
| 10 | ok | ok | 0.0139 | 0.0139 | 173.45 | 261.27 | 6895.91 | 7972.18 |
| 11 | ok | ok | 0.0124 | 0.0124 | 17.58 | 17.66 | 9117.69 | 10001.85 |
| 12 | ok | ok | 0.0125 | 0.0125 | 16.71 | 17.34 | 8923.81 | 9776.82 |
| 13 | ok | ok | 0.0125 | 0.0125 | 16.61 | 17.28 | 8821.56 | 9718.73 |
| 14 | ok | ok | 0.0124 | 0.0124 | 16.61 | 17.27 | 9045.48 | 9965.37 |
| 15 | ok | ok | 0.0127 | 0.0127 | 3.66 | 3.03 | 8314.25 | 9304.43 |
| 16 | ok | ok | 0.0125 | 0.0125 | 16.57 | 17.12 | 8530.42 | 9534.56 |
| 17 | ok | ok | 0.0126 | 0.0126 | 16.46 | 16.98 | 8412.36 | 9428.44 |
| 18 | ok | ok | 0.0127 | 0.0127 | 3.68 | 3.03 | 8257.09 | 9349.24 |
| 19 | ok | ok | 0.0127 | 0.0127 | 3.68 | 3.05 | 8260.78 | 9443.49 |
| 20 | ok | ok | 0.0127 | 0.0127 | 3.68 | 3.05 | 8252.14 | 9330.51 |
| 21 | ok | ok | 0.0127 | 0.0127 | 3.69 | 3.05 | 8349.04 | 9458.01 |
| 22 | ok | ok | 0.0127 | 0.0127 | 3.68 | 3.05 | 8248.10 | 9335.76 |

## trained-dictionary

Structured multi-endpoint records aligned with the trained dictionary fixture.

- Input bytes: 4194304
- Dictionary mode: trained
- Dictionary bytes: 512 (1 per 8192 bytes of input)
- Timing trial budget: 60 ms

| Level | Rust encode | Rust decode upstream | Rust ratio | zstd ratio | Rust enc MiB/s | zstd enc MiB/s | Rust dec MiB/s | zstd dec MiB/s |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | ok | ok | 0.0456 | 0.0456 | 1002.89 | 1427.85 | 2278.47 | 2971.90 |
| 2 | ok | ok | 0.0528 | 0.0528 | 884.41 | 1245.04 | 2089.14 | 2736.87 |
| 3 | ok | ok | 0.0582 | 0.0587 | 538.59 | 900.74 | 1699.02 | 2252.84 |
| 4 | ok | ok | 0.0643 | 0.0643 | 291.02 | 449.86 | 1530.72 | 1982.71 |
| 5 | ok | ok | 0.0614 | 0.0614 | 209.93 | 317.55 | 1616.73 | 2082.66 |
| 6 | ok | ok | 0.0532 | 0.0532 | 143.86 | 218.29 | 1855.36 | 2431.40 |
| 7 | ok | ok | 0.0532 | 0.0532 | 143.74 | 218.69 | 1830.18 | 2423.11 |
| 8 | ok | ok | 0.0532 | 0.0532 | 143.68 | 219.01 | 1838.69 | 2466.13 |
| 9 | ok | ok | 0.0528 | 0.0528 | 76.36 | 115.89 | 1845.84 | 2439.33 |
| 10 | ok | ok | 0.0528 | 0.0528 | 76.74 | 115.61 | 1847.57 | 2439.97 |
| 11 | ok | ok | 0.0458 | 0.0467 | 23.01 | 25.82 | 2366.29 | 3042.44 |
| 12 | ok | ok | 0.0431 | 0.0439 | 19.92 | 22.91 | 2474.97 | 3161.80 |
| 13 | ok | ok | 0.0436 | 0.0442 | 13.69 | 15.02 | 2377.51 | 3073.29 |
| 14 | ok | ok | 0.0384 | 0.0385 | 6.76 | 6.60 | 1593.78 | 2219.42 |
| 15 | ok | ok | 0.0393 | 0.0442 | 5.45 | 5.11 | 2186.57 | 2856.20 |
| 16 | ok | ok | 0.0432 | 0.0432 | 10.09 | 10.27 | 2153.77 | 2815.45 |
| 17 | ok | ok | 0.0393 | 0.0441 | 5.45 | 5.07 | 2075.82 | 2738.19 |
| 18 | ok | ok | 0.0393 | 0.0441 | 5.45 | 5.09 | 2086.85 | 2739.33 |
| 19 | ok | ok | 0.0393 | 0.0441 | 5.46 | 5.08 | 2084.49 | 2742.13 |
| 20 | ok | ok | 0.0393 | 0.0441 | 5.48 | 5.09 | 2087.41 | 2780.96 |
| 21 | ok | ok | 0.0393 | 0.0441 | 5.48 | 5.08 | 2085.36 | 2740.80 |
| 22 | ok | ok | 0.0393 | 0.0441 | 5.44 | 5.10 | 2078.09 | 2726.84 |
### Rust First-Block Stage Timing

- Samples the first raw `block_size` chunk only, so the timing breakdown stays aligned with the real block-local hot path.
- Uses prepared dictionaries for dictionary-backed cases so the sample reflects encoder hot paths instead of repeated dictionary parsing.
- The stage table above is sampled with the planner's phase timers off, so its milliseconds and its shares are both the real encoder's. The two sub-breakdown tables below need those timers and are sampled separately, because a timer taken per lazy parser step costs far more than the step: with them on, this case's first block reads up to 18x its real time and 99% of the frame lands in `Plan`. Read the sub-breakdowns as shares of their own row and never against the table above.
- The planning sub-breakdown covers row and chain/extdict lazy paths; other planner families may still report zeros. The lazy parser phase sub-breakdown is instrumented for no-dict row and trained-dictionary chain/extdict cases, and likewise reports zeros elsewhere.
- Sampled on levels 3-7 over 3 iterations.

| Level | Sampled ms | Blocks | Compressed | Split % | Plan % | Lit % | Seq % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.81 | 1 | 1 | 0.0 | 74.4 | 3.4 | 20.0 | 2.2 |
| 4 | 1.23 | 1 | 1 | 0.0 | 84.1 | 2.1 | 13.3 | 0.6 |
| 5 | 1.92 | 1 | 1 | 0.0 | 90.0 | 1.4 | 8.2 | 0.4 |
| 6 | 2.49 | 1 | 1 | 0.0 | 93.0 | 1.4 | 5.4 | 0.3 |
| 7 | 2.51 | 1 | 1 | 0.0 | 93.1 | 1.4 | 5.2 | 0.3 |

### Rust First-Block Decode Timing

- Profiles Rust decode against the same upstream-produced frame family used by the decode throughput benchmark.
- Uses prepared dictionaries for dictionary-backed cases so decode attribution stays on block decode instead of dictionary parsing.
- Read these as proportions, not costs. Timing each stage separately requires decoding sequence commands into a buffer and then executing them, where the real decoder fuses the two into one pass and runs several times faster. The MiB/s column above is the real path; this table is not.
- Sampled on levels 3-7 over 3 iterations, and only on the first block. Rows in the decode column are whole frames, so this cannot by itself explain one.

| Level | Sampled ms | Blocks | Compressed | Lit % | SeqTable % | SeqCmd % | Exec % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 1.24 | 1 | 1 | 1.7 | 1.9 | 13.4 | 82.5 | 0.5 |
| 4 | 1.23 | 1 | 1 | 1.6 | 1.9 | 13.4 | 82.6 | 0.5 |
| 5 | 1.16 | 1 | 1 | 1.9 | 2.0 | 13.3 | 82.1 | 0.7 |
| 6 | 1.00 | 1 | 1 | 2.8 | 2.4 | 13.1 | 81.0 | 0.7 |
| 7 | 1.00 | 1 | 1 | 2.8 | 2.4 | 13.0 | 81.1 | 0.7 |

| Level | LitCopy % of exec | PrefixMatch % | DictMatch % | Exec Other % |
| ---: | ---: | ---: | ---: | ---: |
| 3 | 23.1 | 24.4 | 0.2 | 52.2 |
| 4 | 23.0 | 24.3 | 0.2 | 52.5 |
| 5 | 23.2 | 24.4 | 0.2 | 52.2 |
| 6 | 24.2 | 26.5 | 0.2 | 49.1 |
| 7 | 24.8 | 23.4 | 0.3 | 51.5 |

| Level | Row % of plan | Chain % of plan | Match % | Rep % | Insert % | Parser % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 0.0 | 9.0 | 1.1 | 12.0 | 9.6 | 58.4 |
| 5 | 0.0 | 18.2 | 4.0 | 10.5 | 10.3 | 50.3 |
| 6 | 0.0 | 23.9 | 6.3 | 9.6 | 9.5 | 44.9 |
| 7 | 0.0 | 23.9 | 6.1 | 9.7 | 9.5 | 45.0 |

| Level | Base Rep % of parser | Base Reg % | Continue % | Store % | Rep2 % | Other % |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 3 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| 4 | 16.1 | 15.0 | 0.0 | 6.7 | 12.0 | 50.2 |
| 5 | 12.2 | 15.0 | 14.0 | 4.9 | 8.4 | 45.4 |
| 6 | 10.3 | 12.2 | 24.5 | 3.7 | 6.0 | 43.3 |
| 7 | 10.3 | 12.2 | 24.5 | 3.7 | 6.0 | 43.3 |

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


