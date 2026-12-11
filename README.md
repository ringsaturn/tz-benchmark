# tz-benchmark

Benchmarks ran [`62f27e8`][commit] locally on an Apple M3 Max (macOS, darwin/arm64);
the raw files live in [`snapshot/2026-12-12-62f27e8f4814fc456c33f28da2342573d119c718`](snapshot/2026-12-12-62f27e8f4814fc456c33f28da2342573d119c718).

[Commit]: https://github.com/ringsaturn/tz-benchmark/commit/62f27e8f4814fc456c33f28da2342573d119c718

## Go

```
goos: darwin
goarch: arm64
pkg: github.com/ringsaturn/tz-benchmark/go
cpu: Apple M3 Max
BenchmarkTimezoneMapper_Random_WorldCities-16    	11983521	        97.23 ns/op	        42.00 ns/p50	       167.0 ns/p99	       0 B/op	       0 allocs/op
BenchmarkTimezoneMapper_Random_EdgeCities-16     	14418123	        81.31 ns/op	        42.00 ns/p50	        84.00 ns/p99	       0 B/op	       0 allocs/op
BenchmarkLatlong_Random_WorldCities-16           	10892899	       107.0 ns/op	        83.00 ns/p50	       208.0 ns/p99	       0 B/op	       0 allocs/op
BenchmarkLatlong_Random_EdgeCities-16            	10798459	       111.9 ns/op	        83.00 ns/p50	       166.0 ns/p99	       0 B/op	       0 allocs/op
BenchmarkTZF_Default_Random_WorldCities-16       	 6103180	       189.2 ns/op	        84.00 ns/p50	      1000 ns/p99	       0 B/op	       0 allocs/op
BenchmarkTZF_Default_Random_EdgeCities-16        	 3710114	       308.1 ns/op	       250.0 ns/p50	       791.0 ns/p99	       0 B/op	       0 allocs/op
BenchmarkTZF_Embedded_Random_WorldCities-16      	 2286158	       519.3 ns/op	       292.0 ns/p50	      2375 ns/p99	       0 B/op	       0 allocs/op
BenchmarkTZF_Embedded_Random_EdgeCities-16       	 1000000	      1161 ns/op	      1000 ns/p50	      2625 ns/p99	       0 B/op	       0 allocs/op
BenchmarkTZF_Full_Random_WorldCities-16          	 6050458	       200.8 ns/op	        83.00 ns/p50	      1125 ns/p99	       0 B/op	       0 allocs/op
BenchmarkTZF_Full_Random_EdgeCities-16           	 3377433	       347.3 ns/op	       250.0 ns/p50	      1083 ns/p99	       0 B/op	       0 allocs/op
BenchmarkLocaltimezone_Random_WorldCities-16     	 1653681	       731.6 ns/op	       667.0 ns/p50	      1125 ns/p99	      40 B/op	       3 allocs/op
BenchmarkLocaltimezone_Random_EdgeCities-16      	 2253651	       528.7 ns/op	       459.0 ns/p50	       833.0 ns/p99	      40 B/op	       3 allocs/op
BenchmarkGoTZ_Random_WorldCities-16              	   20000	     53992 ns/op	     32250 ns/p50	    278084 ns/p99	      16 B/op	       1 allocs/op
BenchmarkGoTZ_Random_EdgeCities-16               	   30001	     40967 ns/op	     32166 ns/p50	    233541 ns/p99	      16 B/op	       1 allocs/op
PASS
ok  	github.com/ringsaturn/tz-benchmark/go	23.965s
?   	github.com/ringsaturn/tz-benchmark/go/internal/cmd/accuracy	[no test files]
?   	github.com/ringsaturn/tz-benchmark/go/internal/cmd/concurrency	[no test files]
?   	github.com/ringsaturn/tz-benchmark/go/internal/cmd/memory	[no test files]
?   	github.com/ringsaturn/tz-benchmark/go/internal/cmd/memory/candidates/defaultfinder	[no test files]
?   	github.com/ringsaturn/tz-benchmark/go/internal/cmd/memory/candidates/embeddedfinder	[no test files]
?   	github.com/ringsaturn/tz-benchmark/go/internal/cmd/memory/candidates/fullfinder	[no test files]
?   	github.com/ringsaturn/tz-benchmark/go/internal/cmd/memory/candidates/gotz	[no test files]
?   	github.com/ringsaturn/tz-benchmark/go/internal/cmd/memory/candidates/latlong	[no test files]
?   	github.com/ringsaturn/tz-benchmark/go/internal/cmd/memory/candidates/localtimezone	[no test files]
?   	github.com/ringsaturn/tz-benchmark/go/internal/cmd/memory/candidates/noop	[no test files]
?   	github.com/ringsaturn/tz-benchmark/go/internal/cmd/memory/candidates/timezonemapper	[no test files]
?   	github.com/ringsaturn/tz-benchmark/go/internal/cmd/startup	[no test files]
?   	github.com/ringsaturn/tz-benchmark/go/internal/memprobe	[no test files]
```

## Rust

```

running 16 tests
test benches_tz_crates::bench_rtz_get_timezone_ned_random_city      ... bench:         375.09 ns/iter (+/- 32.60)
test benches_tz_crates::bench_rtz_get_timezone_ned_random_edge_city ... bench:         746.82 ns/iter (+/- 24.77)
test benches_tz_crates::bench_rtz_get_timezone_osm_random_city      ... bench:       1,505.89 ns/iter (+/- 92.46)
test benches_tz_crates::bench_rtz_get_timezone_osm_random_edge_city ... bench:       3,020.44 ns/iter (+/- 123.39)
test benches_tz_crates::bench_spatialtime_ned                       ... bench:     125,873.57 ns/iter (+/- 11,487.03)
test benches_tz_crates::bench_spatialtime_ned_random_edge_city      ... bench:     124,885.42 ns/iter (+/- 8,717.56)
test benches_tz_crates::bench_spatialtime_osm                       ... bench:   4,148,162.50 ns/iter (+/- 2,315,173.92)
test benches_tz_crates::bench_spatialtime_osm_random_edge_city      ... bench:   4,161,725.00 ns/iter (+/- 1,956,048.74)
test benches_tz_crates::bench_tz_search_lookup_random_city          ... bench:          97.09 ns/iter (+/- 3.22)
test benches_tz_crates::bench_tz_search_lookup_random_edge_city     ... bench:         114.11 ns/iter (+/- 3.23)
test benches_tz_crates::bench_tzf_default_finder_random_city        ... bench:         124.60 ns/iter (+/- 8.72)
test benches_tz_crates::bench_tzf_default_finder_random_edge_city   ... bench:         345.08 ns/iter (+/- 32.00)
test benches_tz_crates::bench_tzf_embedded_finder_random_city       ... bench:         280.10 ns/iter (+/- 12.29)
test benches_tz_crates::bench_tzf_embedded_finder_random_edge_city  ... bench:         665.09 ns/iter (+/- 8.70)
test benches_tz_crates::bench_zone_detect_random_city               ... bench:     429,355.73 ns/iter (+/- 121,293.68)
test benches_tz_crates::bench_zone_detect_random_edge_city          ... bench:     495,065.28 ns/iter (+/- 140,636.53)

test result: ok. 0 passed; 0 failed; 0 ignored; 16 measured; 0 filtered out; finished in 54.66s
```

## Python

```
============================= test session starts ==============================
platform darwin -- Python 3.14.0, pytest-9.1.1, pluggy-1.5.0
benchmark: 5.2.3 (defaults: timer=time.perf_counter disable_gc=False min_rounds=5 min_time=0.000005 max_time=1.0 calibration_precision=10 warmup=False warmup_iterations=100000)
rootdir: /Users/ringsaturn/Projects/tz-benchmark/python
configfile: pyproject.toml
plugins: benchmark-5.2.3, pretty-1.3.0
collected 6 items

tz_test.py ....ss                                                        [100%]


------------------------------------------------------------------------------------------------------ benchmark: 4 tests -----------------------------------------------------------------------------------------------------
Name (time in ns)                             Min                    Max                  Mean              StdDev                Median                   IQR             Outliers  OPS (Kops/s)            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_tzfpy_random_edge_cities            290.8055 (1.0)      12,791.9484 (1.0)        708.1439 (1.21)     304.9381 (1.0)        625.1503 (1.25)       251.2243 (1.50)    14426;6839    1,412.1423 (0.83)     128354           1
test_tzfpy_random_cities                 291.0383 (1.00)     16,042.0313 (1.25)       586.1998 (1.0)      477.3660 (1.57)       499.8874 (1.0)        166.9396 (1.0)      4409;8395    1,705.9029 (1.0)       81360           1
test_timezonefinder_random_city          790.9257 (2.72)     57,500.0886 (4.50)     1,505.9423 (2.57)     999.2270 (3.28)     1,166.0159 (2.33)       209.0819 (1.25)     2262;2736      664.0361 (0.39)      15356           1
test_timezonefinder_random_edge_city     791.1585 (2.72)     24,375.0401 (1.91)     2,496.4059 (4.26)     989.8979 (3.25)     2,667.0750 (5.34)     1,250.0677 (7.49)     21899;795      400.5759 (0.23)      65575           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Legend:
  Outliers: 1 Standard Deviation from Mean; 1.5 IQR (InterQuartile Range) from 1st Quartile and 3rd Quartile.
  OPS: Operations Per Second, computed as 1 / Mean
Results (1.67s):
         4 passed
         2 skipped
============================= test session starts ==============================
platform darwin -- Python 3.14.0, pytest-9.1.1, pluggy-1.5.0
benchmark: 5.2.3 (defaults: timer=time.perf_counter disable_gc=False min_rounds=5 min_time=0.000005 max_time=1.0 calibration_precision=10 warmup=False warmup_iterations=100000)
rootdir: /Users/ringsaturn/Projects/tz-benchmark/python
configfile: pyproject.toml
plugins: benchmark-5.2.3, pretty-1.3.0
collected 6 items / 4 deselected / 2 selected

tz_test.py ..                                                            [100%]


---------------------------------------------------------------------------------------------------- benchmark: 2 tests ---------------------------------------------------------------------------------------------------
Name (time in ns)                           Min                    Max                  Mean              StdDev                Median                 IQR             Outliers  OPS (Kops/s)            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_tzfpy_full_random_cities          332.9478 (1.0)       8,958.1590 (1.0)        797.1688 (1.0)      405.2772 (1.22)       667.0598 (1.0)      250.9914 (1.0)      6300;5403    1,254.4395 (1.0)       47808           1
test_tzfpy_full_random_edge_cities     542.0297 (1.63)     12,042.0009 (1.34)     1,151.6971 (1.44)     332.1591 (1.0)      1,082.8953 (1.62)     375.0902 (1.49)    25027;4407      868.2838 (0.69)     110083           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Legend:
  Outliers: 1 Standard Deviation from Mean; 1.5 IQR (InterQuartile Range) from 1st Quartile and 3rd Quartile.
  OPS: Operations Per Second, computed as 1 / Mean
Results (1.41s):
         2 passed
         4 deselected
```

