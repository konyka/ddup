# ddup vs Garnet vs Redis — loopback benchmark

- date (UTC): 2026-12-13T18:29:20Z
- runner: Linux runnervm5g69j 7.0.0-1020-azure #21-Ubuntu SMP PREEMPT Tue Oct 27 22:34:38 UTC 2026 x86_64 GNU/Linux, CPUs: 4
- ddup commit: 5c1e203
- garnet commit: aade535
- Redis server v=8.0.5 sha=00000000:0 malloc=jemalloc-5.3.0 bits=64 build=d47fc40702b1fad8
- client: redis-benchmark -t set|get -n 200000, median of 3; cells are SET / GET
- ddup rows: st select (7771), st io_uring readiness (7775), st io_uring op repost (7776), st io_uring op multishot-recv (7777), mt --io-threads 4 (7774)

| scenario | ddup-st | ddup-st-uring | ddup-st-uring-op | ddup-st-uring-ms | ddup-mt4 | garnet | redis |
|----------|---------|---------------|------------------|------------------|----------|--------|-------|

| c50 P16 d16 | 1273885.25 / 1379310.38 | 1190476.25 / 1265822.75 | 0 / 0 | 0 / 0 | 709219.88 / 1257861.62 | 628930.81 / 604229.62 | 1257861.62 / 1369863.00 |
| c500 P16 d16 | 719424.44 / 740740.69 | 727272.69 / 701754.38 | n/a | n/a | 419287.22 / 675675.69 | 1030927.81 / 1104972.38 | 1197604.88 / 1324503.38 |
| c500 P64 d16 | 1047120.44 / 1058201.12 | 1010101.00 / 1058201.12 | n/a | n/a | 500000.00 / 970873.81 | 3124999.75 / 2985074.50 | 2173913.00 / 2500000.00 |
| c50 P16 d1024 | 1129943.50 / 1098901.12 | 1075268.75 / 1015228.44 | n/a | n/a | 519480.53 / 1047120.44 | 843881.88 / 769230.81 | 1081081.12 / 1005025.12 |

mt4 mid-run restarts (wedge mitigation): 0

internal consistency (ddup-bench on ddup-st): SET 1098901.10 req/s, GET 1212121.21 req/s
