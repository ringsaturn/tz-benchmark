# Benchmark Snapshot 2026-12-12-62f27e8f4814fc456c33f28da2342573d119c718

This file summarizes the raw benchmark outputs in this directory as Markdown tables.

Raw sources:

- `benchmark_result_go.txt`
- `benchmark_result_python.txt`
- `benchmark_result_rust.txt`
- `accuracy_result_go.txt`
- `accuracy_result_python.txt`
- `accuracy_result_rust.txt`
- `memory_result_go.txt`
- `memory_result_python.txt`
- `memory_result_rust.txt`
- `startup_result_go.txt`
- `startup_result_python.txt`
- `startup_result_rust.txt`
- `concurrency_result_go.txt`
- `concurrency_result_python.txt`
- `concurrency_result_rust.txt`

## Performance

### Go

- `goos: darwin`
- `goarch: arm64`
- `pkg: github.com/ringsaturn/tz-benchmark/go`
- `cpu: Apple M3 Max`

| Benchmark | Iterations | ns/op | p50 | p99 | B/op | allocs/op |
| --- | --- | --- | --- | --- | --- | --- |
| TimezoneMapper_Random_WorldCities | 11983521 | 97.23 | 42.00 | 167.0 | 0 | 0 |
| TimezoneMapper_Random_EdgeCities | 14418123 | 81.31 | 42.00 | 84.00 | 0 | 0 |
| Latlong_Random_WorldCities | 10892899 | 107.0 | 83.00 | 208.0 | 0 | 0 |
| Latlong_Random_EdgeCities | 10798459 | 111.9 | 83.00 | 166.0 | 0 | 0 |
| TZF_Default_Random_WorldCities | 6103180 | 189.2 | 84.00 | 1000 | 0 | 0 |
| TZF_Default_Random_EdgeCities | 3710114 | 308.1 | 250.0 | 791.0 | 0 | 0 |
| TZF_Embedded_Random_WorldCities | 2286158 | 519.3 | 292.0 | 2375 | 0 | 0 |
| TZF_Embedded_Random_EdgeCities | 1000000 | 1161 | 1000 | 2625 | 0 | 0 |
| TZF_Full_Random_WorldCities | 6050458 | 200.8 | 83.00 | 1125 | 0 | 0 |
| TZF_Full_Random_EdgeCities | 3377433 | 347.3 | 250.0 | 1083 | 0 | 0 |
| Localtimezone_Random_WorldCities | 1653681 | 731.6 | 667.0 | 1125 | 40 | 3 |
| Localtimezone_Random_EdgeCities | 2253651 | 528.7 | 459.0 | 833.0 | 40 | 3 |
| GoTZ_Random_WorldCities | 20000 | 53992 | 32250 | 278084 | 16 | 1 |
| GoTZ_Random_EdgeCities | 30001 | 40967 | 32166 | 233541 | 16 | 1 |


### Python

| Benchmark | Min ns | Max ns | Mean ns | StdDev ns | Median ns | IQR ns | Outliers | OPS Kops/s | Rounds | Iterations |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| test_tzfpy_random_edge_cities | 290.8055 | 12,791.9484 | 708.1439 | 304.9381 | 625.1503 | 251.2243 | 14426;6839 | 1,412.1423 | 128354 | 1 |
| test_tzfpy_random_cities | 291.0383 | 16,042.0313 | 586.1998 | 477.3660 | 499.8874 | 166.9396 | 4409;8395 | 1,705.9029 | 81360 | 1 |
| test_timezonefinder_random_city | 790.9257 | 57,500.0886 | 1,505.9423 | 999.2270 | 1,166.0159 | 209.0819 | 2262;2736 | 664.0361 | 15356 | 1 |
| test_timezonefinder_random_edge_city | 791.1585 | 24,375.0401 | 2,496.4059 | 989.8979 | 2,667.0750 | 1,250.0677 | 21899;795 | 400.5759 | 65575 | 1 |
| test_tzfpy_full_random_cities | 332.9478 | 8,958.1590 | 797.1688 | 405.2772 | 667.0598 | 250.9914 | 6300;5403 | 1,254.4395 | 47808 | 1 |
| test_tzfpy_full_random_edge_cities | 542.0297 | 12,042.0009 | 1,151.6971 | 332.1591 | 1,082.8953 | 375.0902 | 25027;4407 | 868.2838 | 110083 | 1 |


### Rust

| Benchmark | ns/iter | stddev ns |
| --- | --- | --- |
| rtz_get_timezone_ned_random_city | 375.09 | 32.60 |
| rtz_get_timezone_ned_random_edge_city | 746.82 | 24.77 |
| rtz_get_timezone_osm_random_city | 1,505.89 | 92.46 |
| rtz_get_timezone_osm_random_edge_city | 3,020.44 | 123.39 |
| spatialtime_ned | 125,873.57 | 11,487.03 |
| spatialtime_ned_random_edge_city | 124,885.42 | 8,717.56 |
| spatialtime_osm | 4,148,162.50 | 2,315,173.92 |
| spatialtime_osm_random_edge_city | 4,161,725.00 | 1,956,048.74 |
| tz_search_lookup_random_city | 97.09 | 3.22 |
| tz_search_lookup_random_edge_city | 114.11 | 3.23 |
| tzf_default_finder_random_city | 124.60 | 8.72 |
| tzf_default_finder_random_edge_city | 345.08 | 32.00 |
| tzf_embedded_finder_random_city | 280.10 | 12.29 |
| tzf_embedded_finder_random_edge_city | 665.09 | 8.70 |
| zone_detect_random_city | 429,355.73 | 121,293.68 |
| zone_detect_random_edge_city | 495,065.28 | 140,636.53 |


## Accuracy

### Go

| Dataset | N | Candidate | Wrong | Wrong % | Ambiguous | Ambiguous % | Offset-eq | Offset-eq % | Empty | Empty % |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cities | 170540 | DefaultFinder (lite .tzm) | 2 | 0.0012 | 0 | 0.0000 | 1 | 0.0006 | 0 | 0.0000 |
| cities | 170540 | EmbeddedFinder (lite .tzb) | 2 | 0.0012 | 0 | 0.0000 | 1 | 0.0006 | 0 | 0.0000 |
| cities | 170540 | FullFinder (full .tzb) | 0 | 0.0000 | 0 | 0.0000 | 0 | 0.0000 | 0 | 0.0000 |
| cities | 170540 | DefaultFinder polygon-exact (GetTimezoneNames) | 2 | 0.0012 | 0 | 0.0000 | 1 | 0.0006 | 0 | 0.0000 |
| cities | 170540 | bradfitz/latlong | 461 | 0.2703 | 243 | 0.1425 | 1364 | 0.7998 | 204 | 0.1196 |
| cities | 170540 | zsefvlol/timezonemapper | 831 | 0.4873 | 409 | 0.2398 | 1222 | 0.7165 | 0 | 0.0000 |
| cities | 170540 | albertyw/localtimezone | 67 | 0.0393 | 190 | 0.1114 | 200 | 0.1173 | 0 | 0.0000 |
| cities | 170540 | ugjka/go-tz | 2 | 0.0012 | 0 | 0.0000 | 2 | 0.0012 | 0 | 0.0000 |
| edges | 23408 | DefaultFinder (lite .tzm) | 1 | 0.0043 | 0 | 0.0000 | 1 | 0.0043 | 0 | 0.0000 |
| edges | 23408 | EmbeddedFinder (lite .tzb) | 1 | 0.0043 | 0 | 0.0000 | 1 | 0.0043 | 0 | 0.0000 |
| edges | 23408 | FullFinder (full .tzb) | 0 | 0.0000 | 0 | 0.0000 | 0 | 0.0000 | 0 | 0.0000 |
| edges | 23408 | DefaultFinder polygon-exact (GetTimezoneNames) | 1 | 0.0043 | 0 | 0.0000 | 1 | 0.0043 | 0 | 0.0000 |
| edges | 23408 | bradfitz/latlong | 208 | 0.8886 | 9 | 0.0384 | 772 | 3.2980 | 150 | 0.6408 |
| edges | 23408 | zsefvlol/timezonemapper | 88 | 0.3759 | 258 | 1.1022 | 690 | 2.9477 | 0 | 0.0000 |
| edges | 23408 | albertyw/localtimezone | 51 | 0.2179 | 145 | 0.6194 | 179 | 0.7647 | 0 | 0.0000 |
| edges | 23408 | ugjka/go-tz | 0 | 0.0000 | 0 | 0.0000 | 1 | 0.0043 | 0 | 0.0000 |
| uniform | 1000000 | DefaultFinder (lite .tzm) | 21 | 0.0021 | 10 | 0.0010 | 14 | 0.0014 | 0 | 0.0000 |
| uniform | 1000000 | EmbeddedFinder (lite .tzb) | 21 | 0.0021 | 10 | 0.0010 | 14 | 0.0014 | 0 | 0.0000 |
| uniform | 1000000 | FullFinder (full .tzb) | 0 | 0.0000 | 10 | 0.0010 | 0 | 0.0000 | 0 | 0.0000 |
| uniform | 1000000 | DefaultFinder polygon-exact (GetTimezoneNames) | 21 | 0.0021 | 0 | 0.0000 | 14 | 0.0014 | 0 | 0.0000 |


### Python

| Dataset | N | Candidate | Wrong | Wrong % | Ambiguous | Ambiguous % | Offset-eq | Offset-eq % | Empty | Empty % |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cities | 170540 | timezonefinder               N=170540 | 0 | 0.0000 | 510 | 0.2991 | 0 | 0.0000 | 0 | 0.0000 |
| cities | 170540 | tzfpy (DefaultFinder)        N=170540 | 2 | 0.0012 | 0 | 0.0000 | 1 | 0.0006 | 0 | 0.0000 |
| edges | 23408 | timezonefinder               N=23408 | 0 | 0.0000 | 272 | 1.1620 | 0 | 0.0000 | 0 | 0.0000 |
| edges | 23408 | tzfpy (DefaultFinder)        N=23408 | 1 | 0.0043 | 0 | 0.0000 | 1 | 0.0043 | 0 | 0.0000 |
| cities | 170540 | tzfpy+full (EmbeddedFinder)  N=170540 | 0 | 0.0000 | 0 | 0.0000 | 0 | 0.0000 | 0 | 0.0000 |
| edges | 23408 | tzfpy+full (EmbeddedFinder)  N=23408 | 0 | 0.0000 | 0 | 0.0000 | 0 | 0.0000 | 0 | 0.0000 |


### Rust

| Dataset | N | Candidate | Wrong | Wrong % | Ambiguous | Ambiguous % | Offset-eq | Offset-eq % | Empty | Empty % |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cities | 170540 | tzf-rs DefaultFinder | 2 | 0.0012 | 0 | 0.0000 | 1 | 0.0006 | 0 | 0.0000 |
| cities | 170540 | tzf-rs EmbeddedFinder | 2 | 0.0012 | 0 | 0.0000 | 1 | 0.0006 | 0 | 0.0000 |
| cities | 170540 | tzf-rs DefaultFinder polygon-exact (get_tz_names) | 2 | 0.0012 | 0 | 0.0000 | 1 | 0.0006 | 0 | 0.0000 |
| cities | 170540 | tz-search | 911 | 0.5342 | 243 | 0.1425 | 1535 | 0.9001 | 7 | 0.0041 |
| cities | 170540 | rtz OSM | 59 | 0.0346 | 3 | 0.0018 | 57 | 0.0334 | 21 | 0.0123 |
| cities | 170540 | rtz NED | 30445 | 17.8521 | 45 | 0.0264 | 82335 | 48.2790 | 29 | 0.0170 |
| edges | 23408 | tzf-rs DefaultFinder | 1 | 0.0043 | 0 | 0.0000 | 1 | 0.0043 | 0 | 0.0000 |
| edges | 23408 | tzf-rs EmbeddedFinder | 1 | 0.0043 | 0 | 0.0000 | 1 | 0.0043 | 0 | 0.0000 |
| edges | 23408 | tzf-rs DefaultFinder polygon-exact (get_tz_names) | 1 | 0.0043 | 0 | 0.0000 | 1 | 0.0043 | 0 | 0.0000 |
| edges | 23408 | tz-search | 412 | 1.7601 | 9 | 0.0384 | 788 | 3.3664 | 5 | 0.0214 |
| edges | 23408 | rtz OSM | 15 | 0.0641 | 3 | 0.0128 | 28 | 0.1196 | 19 | 0.0812 |
| edges | 23408 | rtz NED | 4446 | 18.9935 | 6 | 0.0256 | 14797 | 63.2134 | 9 | 0.0384 |



## Memory

Initialization cost and runtime cost are not the same number. Building a finder
allocates far more than the finder ends up holding: the dataset is decoded into
an intermediate representation, the query structures are built from it, and the
intermediate is then garbage. So `live <= rss_load <= init_peak`.

| Column | Meaning |
| --- | --- |
| Baseline MiB | RSS before the candidate is constructed. Libraries that load data at import/init time hide that cost here, so prefer `Live` or `RSS after load` over `Delta`. |
| Init peak MiB | High-water mark (`ru_maxrss`) reached while loading. What a container memory limit has to accommodate, or the process is killed at startup even though its steady state would have fit. |
| Live MiB | Data the candidate actually retains once ready to serve queries, from language-native accounting (Go `HeapAlloc` after a forced GC; Rust a counting global allocator). Absolute, not a delta. `n/a` for Python, whose candidates keep their data outside the Python heap. |
| RSS after load MiB | What the OS reports for a process ready to serve queries. Usually much closer to `Init peak` than to `Live`, because freeing memory does not shrink RSS -- the allocator keeps the pages mapped for reuse rather than returning them to the kernel. |
| RSS after loop MiB | RSS after a warm query loop. Above `RSS after load` only when querying itself allocates. |
| Peak MiB | `ru_maxrss` at the end of the run. Above `Init peak` only when the warm loop allocated more than loading did. |
| Delta MiB | `RSS after load - Baseline`. |

Reading only RSS makes a library look several times heavier than it is; reading
only live bytes hides a startup spike that can OOM a container.

Snapshots taken before these columns were introduced show `n/a` for `Init peak`
and `Live`; their `RSS after load` / `RSS after loop` are the old `post_load` /
`post_loop`, measured identically.

### Go

| Candidate | Baseline MiB | Init peak MiB | Live MiB | RSS after load MiB | RSS after loop MiB | Peak MiB | Delta MiB |
| --- | --- | --- | --- | --- | --- | --- | --- |
| (go runtime floor) | 5.5 | 5.5 | 0.3 | 5.8 | 6.0 | 6.0 | 0.3 |
| DefaultFinder (lite .tzm) | 6.0 | 41.5 | 11.2 | 41.5 | 41.5 | 41.5 | 35.5 |
| EmbeddedFinder (lite .tzb in place) | 5.8 | 9.2 | 0.3 | 9.6 | 10.0 | 10.0 | 3.8 |
| FullFinder (full .tzb) | 6.2 | 254.4 | 147.8 | 254.4 | 254.5 | 254.5 | 248.2 |
| bradfitz/latlong | 5.7 | 7.9 | 1.2 | 8.3 | 8.5 | 8.5 | 2.6 |
| zsefvlol/timezonemapper | 8.3 | 8.3 | 1.2 | 8.8 | 9.0 | 9.0 | 0.5 |
| albertyw/localtimezone | 9.1 | 30.3 | 8.9 | 30.5 | 31.1 | 31.1 | 21.3 |
| ugjka/go-tz | 5.8 | 112.9 | 33.9 | 113.0 | 113.4 | 113.4 | 107.2 |


### Python

| Candidate | Baseline MiB | Init peak MiB | Live MiB | RSS after load MiB | RSS after loop MiB | Peak MiB | Delta MiB |
| --- | --- | --- | --- | --- | --- | --- | --- |
| (python interpreter floor) | 22.4 | 22.4 | n/a | 22.4 | 22.4 | 22.4 | 0.0 |
| timezonefinder | 22.5 | 75.1 | n/a | 75.1 | 75.1 | 75.1 | 52.7 |
| tzfpy (DefaultFinder) | 22.3 | 56.2 | n/a | 56.2 | 56.2 | 56.2 | 33.9 |
| tzfpy+full (EmbeddedFinder) | 22.3 | 37.3 | n/a | 37.3 | 37.4 | 37.4 | 15.0 |


### Rust

| Candidate | Baseline MiB | Init peak MiB | Live MiB | RSS after load MiB | RSS after loop MiB | Peak MiB | Delta MiB |
| --- | --- | --- | --- | --- | --- | --- | --- |
| (rust runtime floor) | 5.8 | 5.8 | 0.0 | 5.8 | 5.8 | 5.8 | 0.1 |
| tzf-rs DefaultFinder | 5.8 | 40.1 | 17.3 | 40.1 | 40.1 | 40.1 | 34.4 |
| tzf-rs EmbeddedFinder | 5.8 | 9.5 | 0.1 | 9.6 | 9.6 | 9.6 | 3.8 |
| tz-search | 5.8 | 8.9 | 2.2 | 8.9 | 8.9 | 8.9 | 3.2 |
| rtz OSM | 5.8 | 14.6 | 4.2 | 14.7 | 14.9 | 14.9 | 8.9 |
| rtz NED | 5.8 | 11.6 | 4.1 | 11.6 | 11.7 | 11.7 | 5.9 |
| zone-detect | 5.8 | 9.9 | 4.1 | 9.9 | 10.0 | 10.0 | 4.2 |
| spatialtime OSM | 5.8 | 157.6 | 64.0 | 157.7 | 167.8 | 167.8 | 151.9 |
| spatialtime NED | 5.8 | 14.0 | 4.0 | 14.1 | 14.3 | 14.3 | 8.3 |



## Startup

Time for a fresh process to construct a finder and answer its first query.
Go reports best/median over repeated builds with all cores and with
`GOMAXPROCS=1`, plus the bytes and allocations of one build; Rust reports
best/median over repeated builds; Python reports import, construction, and
first-call time of a fresh interpreter (best sample, with medians in
parentheses). See the header comment of each harness for details.

### `startup_result_go.txt`

```
startup cost per finder (best/median of 7 builds, ms; 16 cores vs 1 core)
DefaultFinder (lite .tzm, aliased)     open_best=    9.41  open_median=    9.85  one_core_best=   26.78  one_core_median=   27.19  alloc_mib=   33.9  allocs=   14955  (ms)
expanded (lite .tzb)                   open_best=   13.81  open_median=   14.00  one_core_best=   32.32  one_core_median=   32.40  alloc_mib=   51.4  allocs=   84137  (ms)
EmbeddedFinder (lite .tzb, in place)   open_best=    1.22  open_median=    1.25  one_core_best=    1.24  one_core_median=    1.25  alloc_mib=    0.0  allocs=     516  (ms)
FullFinder (full .tzb, expanded)       open_best=   59.92  open_median=   60.59  one_core_best=  194.56  one_core_median=  197.61  alloc_mib=  374.8  allocs=   86149  (ms)
```

### `startup_result_python.txt`

```
startup cost per candidate (fresh interpreter per sample, best/median of 7, ms)
tzfpy (DefaultFinder)            import=    0.8  construct=    0.0  first_call=   11.3  total_best=   12.1  total_median=   12.4  (median import=0.8 construct=0.0 first_call=11.6)  (ms)
timezonefinder                   import=   42.4  construct=   11.6  first_call=    0.0  total_best=   54.0  total_median=   54.7  (median import=42.8 construct=11.8 first_call=0.0)  (ms)
startup cost per candidate (fresh interpreter per sample, best/median of 7, ms)
tzfpy+full (EmbeddedFinder)      import=    0.7  construct=    0.0  first_call=    8.6  total_best=    9.4  total_median=    9.4  (median import=0.7 construct=0.0 first_call=8.6)  (ms)
```

### `startup_result_rust.txt`

```
startup cost per finder (best/median of 7 builds, construct + first query, ms)
DefaultFinder (lite .tzb, expanded)    open_best=   10.23  open_median=   12.99  (ms)
EmbeddedFinder (lite .tzb, in place)   open_best=    1.93  open_median=    2.02  (ms)
```


## Concurrency

Wall-clock time per query when one shared finder is queried from N threads at
once (fixed budget per row; each thread draws random world cities from its own
PRNG). A candidate that scales perfectly halves `ns_per_op` every time the
thread count doubles; `scaling` is the throughput ratio relative to one thread.
A flat `ns_per_op` means queries serialize on shared state (a mutex, a shared
scratch buffer, or the Python interpreter lock).

### `concurrency_result_go.txt`

```
throughput scaling per candidate (shared instance, random world cities, 1s budget per row, wall ns per query; NumCPU=16)
tzf DefaultFinder    threads= 1  ns_per_op=     167.4  ops_per_s=     5973569  scaling=  1.00x
tzf DefaultFinder    threads= 2  ns_per_op=      81.8  ops_per_s=    12231161  scaling=  2.05x
tzf DefaultFinder    threads= 4  ns_per_op=      42.0  ops_per_s=    23788456  scaling=  3.98x
tzf DefaultFinder    threads= 8  ns_per_op=      22.4  ops_per_s=    44654472  scaling=  7.48x
tzf DefaultFinder    threads=12  ns_per_op=      16.0  ops_per_s=    62547647  scaling= 10.47x
tzf DefaultFinder    threads=16  ns_per_op=      14.0  ops_per_s=    71425017  scaling= 11.96x
tzf EmbeddedFinder   threads= 1  ns_per_op=     536.2  ops_per_s=     1864966  scaling=  1.00x
tzf EmbeddedFinder   threads= 2  ns_per_op=     260.9  ops_per_s=     3833421  scaling=  2.06x
tzf EmbeddedFinder   threads= 4  ns_per_op=     131.1  ops_per_s=     7629474  scaling=  4.09x
tzf EmbeddedFinder   threads= 8  ns_per_op=      65.4  ops_per_s=    15295351  scaling=  8.20x
tzf EmbeddedFinder   threads=12  ns_per_op=      43.6  ops_per_s=    22937358  scaling= 12.30x
tzf EmbeddedFinder   threads=16  ns_per_op=      37.8  ops_per_s=    26432371  scaling= 14.17x
tzf FullFinder       threads= 1  ns_per_op=     186.8  ops_per_s=     5352929  scaling=  1.00x
tzf FullFinder       threads= 2  ns_per_op=      94.4  ops_per_s=    10597173  scaling=  1.98x
tzf FullFinder       threads= 4  ns_per_op=      47.8  ops_per_s=    20919432  scaling=  3.91x
tzf FullFinder       threads= 8  ns_per_op=      26.3  ops_per_s=    38012652  scaling=  7.10x
tzf FullFinder       threads=12  ns_per_op=      17.9  ops_per_s=    55915656  scaling= 10.45x
tzf FullFinder       threads=16  ns_per_op=      15.1  ops_per_s=    66145709  scaling= 12.36x
latlong              threads= 1  ns_per_op=     102.1  ops_per_s=     9794168  scaling=  1.00x
latlong              threads= 2  ns_per_op=      51.8  ops_per_s=    19302952  scaling=  1.97x
latlong              threads= 4  ns_per_op=      26.4  ops_per_s=    37851522  scaling=  3.86x
latlong              threads= 8  ns_per_op=      13.1  ops_per_s=    76458814  scaling=  7.81x
latlong              threads=12  ns_per_op=       8.7  ops_per_s=   114807855  scaling= 11.72x
latlong              threads=16  ns_per_op=       7.8  ops_per_s=   127537248  scaling= 13.02x
timezonemapper       threads= 1  ns_per_op=      87.1  ops_per_s=    11478835  scaling=  1.00x
timezonemapper       threads= 2  ns_per_op=      44.8  ops_per_s=    22307604  scaling=  1.94x
timezonemapper       threads= 4  ns_per_op=      21.9  ops_per_s=    45571416  scaling=  3.97x
timezonemapper       threads= 8  ns_per_op=      11.0  ops_per_s=    90667928  scaling=  7.90x
timezonemapper       threads=12  ns_per_op=       7.3  ops_per_s=   137915914  scaling= 12.01x
timezonemapper       threads=16  ns_per_op=       6.4  ops_per_s=   155559812  scaling= 13.55x
localtimezone        threads= 1  ns_per_op=     760.6  ops_per_s=     1314838  scaling=  1.00x
localtimezone        threads= 2  ns_per_op=     370.5  ops_per_s=     2698980  scaling=  2.05x
localtimezone        threads= 4  ns_per_op=     188.8  ops_per_s=     5296152  scaling=  4.03x
localtimezone        threads= 8  ns_per_op=      94.7  ops_per_s=    10556183  scaling=  8.03x
localtimezone        threads=12  ns_per_op=      63.7  ops_per_s=    15692380  scaling= 11.93x
localtimezone        threads=16  ns_per_op=      55.5  ops_per_s=    18011725  scaling= 13.70x
go-tz                threads= 1  ns_per_op=   54269.7  ops_per_s=       18426  scaling=  1.00x
go-tz                threads= 2  ns_per_op=   27539.9  ops_per_s=       36311  scaling=  1.97x
go-tz                threads= 4  ns_per_op=   14156.9  ops_per_s=       70637  scaling=  3.83x
go-tz                threads= 8  ns_per_op=    7009.4  ops_per_s=      142665  scaling=  7.74x
go-tz                threads=12  ns_per_op=    4958.7  ops_per_s=      201667  scaling= 10.94x
go-tz                threads=16  ns_per_op=    4282.4  ops_per_s=      233515  scaling= 12.67x
```

### `concurrency_result_python.txt`

```
throughput scaling per candidate (shared instance, random world cities, 1 s budget per row, wall us per query; GIL enabled, cpu_count=16)
tzfpy (DefaultFinder)        threads= 1  us_per_op=    0.372  ops_per_s=     2689204  scaling=  1.00x
tzfpy (DefaultFinder)        threads= 2  us_per_op=    0.378  ops_per_s=     2644817  scaling=  0.98x
tzfpy (DefaultFinder)        threads= 4  us_per_op=    0.370  ops_per_s=     2703962  scaling=  1.01x
tzfpy (DefaultFinder)        threads= 8  us_per_op=    0.395  ops_per_s=     2529494  scaling=  0.94x
timezonefinder               threads= 1  us_per_op=    1.208  ops_per_s=      827973  scaling=  1.00x
timezonefinder               threads= 2  us_per_op=    1.653  ops_per_s=      604954  scaling=  0.73x
timezonefinder               threads= 4  us_per_op=    1.736  ops_per_s=      576153  scaling=  0.70x
timezonefinder               threads= 8  us_per_op=    1.765  ops_per_s=      566665  scaling=  0.68x
throughput scaling per candidate (shared instance, random world cities, 1 s budget per row, wall us per query; GIL enabled, cpu_count=16)
tzfpy+full (EmbeddedFinder)  threads= 1  us_per_op=    0.559  ops_per_s=     1790314  scaling=  1.00x
tzfpy+full (EmbeddedFinder)  threads= 2  us_per_op=    0.551  ops_per_s=     1814930  scaling=  1.01x
tzfpy+full (EmbeddedFinder)  threads= 4  us_per_op=    0.552  ops_per_s=     1811298  scaling=  1.01x
tzfpy+full (EmbeddedFinder)  threads= 8  us_per_op=    0.566  ops_per_s=     1767654  scaling=  0.99x
```

### `concurrency_result_rust.txt`

```
throughput scaling per candidate (shared instance, random world cities, 1s budget per row, wall ns per query; available_parallelism=16)
tzf-rs DefaultFinder threads= 1  ns_per_op=     113.4  ops_per_s=     8822116  scaling=  1.00x
tzf-rs DefaultFinder threads= 2  ns_per_op=      58.0  ops_per_s=    17250245  scaling=  1.96x
tzf-rs DefaultFinder threads= 4  ns_per_op=      29.4  ops_per_s=    33960593  scaling=  3.85x
tzf-rs DefaultFinder threads= 8  ns_per_op=      14.6  ops_per_s=    68341027  scaling=  7.75x
tzf-rs DefaultFinder threads=12  ns_per_op=       9.8  ops_per_s=   101535769  scaling= 11.51x
tzf-rs DefaultFinder threads=16  ns_per_op=       8.5  ops_per_s=   118205886  scaling= 13.40x
tzf-rs EmbeddedFinder threads= 1  ns_per_op=     308.9  ops_per_s=     3236850  scaling=  1.00x
tzf-rs EmbeddedFinder threads= 2  ns_per_op=     156.7  ops_per_s=     6383602  scaling=  1.97x
tzf-rs EmbeddedFinder threads= 4  ns_per_op=      80.0  ops_per_s=    12498829  scaling=  3.86x
tzf-rs EmbeddedFinder threads= 8  ns_per_op=      40.0  ops_per_s=    24975124  scaling=  7.72x
tzf-rs EmbeddedFinder threads=12  ns_per_op=      26.9  ops_per_s=    37184955  scaling= 11.49x
tzf-rs EmbeddedFinder threads=16  ns_per_op=      23.4  ops_per_s=    42773831  scaling= 13.21x
tz-search            threads= 1  ns_per_op=      90.1  ops_per_s=    11096305  scaling=  1.00x
tz-search            threads= 2  ns_per_op=      45.9  ops_per_s=    21797869  scaling=  1.96x
tz-search            threads= 4  ns_per_op=      23.3  ops_per_s=    42976570  scaling=  3.87x
tz-search            threads= 8  ns_per_op=      11.6  ops_per_s=    86523111  scaling=  7.80x
tz-search            threads=12  ns_per_op=       7.8  ops_per_s=   128766842  scaling= 11.60x
tz-search            threads=16  ns_per_op=       6.7  ops_per_s=   149387795  scaling= 13.46x
rtz (OSM)            threads= 1  ns_per_op=    1470.8  ops_per_s=      679890  scaling=  1.00x
rtz (OSM)            threads= 2  ns_per_op=     739.2  ops_per_s=     1352746  scaling=  1.99x
rtz (OSM)            threads= 4  ns_per_op=     377.6  ops_per_s=     2648502  scaling=  3.90x
rtz (OSM)            threads= 8  ns_per_op=     187.5  ops_per_s=     5334204  scaling=  7.85x
rtz (OSM)            threads=12  ns_per_op=     125.8  ops_per_s=     7950878  scaling= 11.69x
rtz (OSM)            threads=16  ns_per_op=     110.6  ops_per_s=     9040342  scaling= 13.30x
rtz (NED)            threads= 1  ns_per_op=     361.5  ops_per_s=     2766191  scaling=  1.00x
rtz (NED)            threads= 2  ns_per_op=     183.1  ops_per_s=     5460803  scaling=  1.97x
rtz (NED)            threads= 4  ns_per_op=      93.6  ops_per_s=    10687850  scaling=  3.86x
rtz (NED)            threads= 8  ns_per_op=      46.9  ops_per_s=    21330471  scaling=  7.71x
rtz (NED)            threads=12  ns_per_op=      31.7  ops_per_s=    31524653  scaling= 11.40x
rtz (NED)            threads=16  ns_per_op=      28.3  ops_per_s=    35331244  scaling= 12.77x
```
