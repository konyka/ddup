# ddup vs Garnet vs Redis — loopback benchmark

- date (UTC): 2026-12-27T10:49:46Z
- runner: Linux ip-10-0-132-84 7.0.0-1021-aws #22-Ubuntu SMP PREEMPT Wed Dec  2 13:39:49 UTC 2026 x86_64 GNU/Linux, CPUs: 4
- ddup commit: 5c1e203
- garnet commit: 178f0aa
- Redis server v=8.0.5 sha=00000000:0 malloc=jemalloc-5.3.0 bits=64 build=d47fc40702b1fad8
- client: redis-benchmark -t set|get -n 200000, median of 3; cells are SET / GET
- ddup rows: st select (7771), st io_uring readiness (7775), st io_uring op repost (7776), st io_uring op multishot-recv (7777), mt --io-threads 4 (7774)

| scenario | ddup-st | ddup-st-uring | ddup-st-uring-op | ddup-st-uring-ms | ddup-mt4 | garnet | redis |
|----------|---------|---------------|------------------|------------------|----------|--------|-------|

| c50 P16 d16 | 1526717.62 / 1680672.25 | 1612903.25 / 1626016.25 | n/a | 0 / 0 | 651465.75 / 1639344.25 | 840336.12 / 1020408.19 | 1754386.00 / 1851851.75 |
| c500 P16 d16 | 621118.00 / 829875.50 | 621118.00 / 634920.62 | 888888.94 / 851063.81 | n/a | 429184.56 / 840336.12 | 1459854.12 / 1379310.38 | 1550387.62 / 1680672.25 |
| c500 P64 d16 | 985221.69 / 1075268.75 | 1098901.12 / 1092896.12 | 1047120.44 / 1069518.62 | n/a | 451467.28 / 980392.19 | 3333333.50 / 4347826.00 | 2173913.00 / 3508772.00 |
| c50 P16 d1024 | 1092896.12 / 1307189.62 | 1257861.62 / 1162790.62 | 1226993.88 / 1242236.00 | n/a | 366972.47 / 1169590.62 | 1398601.38 / 1360544.25 | 1219512.12 / 1257861.62 |

mt4 mid-run restarts (wedge mitigation): 0

internal consistency (ddup-bench on ddup-st): SET 1298701.30 req/s, GET 1600000.00 req/s
