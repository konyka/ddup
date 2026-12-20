# ddup vs Garnet vs Redis — loopback benchmark

- date (UTC): 2026-12-20T09:58:17Z
- runner: Linux ip-10-0-142-180 7.0.0-1021-aws #22-Ubuntu SMP PREEMPT Wed Dec  2 13:39:49 UTC 2026 x86_64 GNU/Linux, CPUs: 4
- ddup commit: 5c1e203
- garnet commit: 178f0aa
- Redis server v=8.0.5 sha=00000000:0 malloc=jemalloc-5.3.0 bits=64 build=d47fc40702b1fad8
- client: redis-benchmark -t set|get -n 200000, median of 3; cells are SET / GET
- ddup rows: st select (7771), st io_uring readiness (7775), st io_uring op repost (7776), st io_uring op multishot-recv (7777), mt --io-threads 4 (7774)

| scenario | ddup-st | ddup-st-uring | ddup-st-uring-op | ddup-st-uring-ms | ddup-mt4 | garnet | redis |
|----------|---------|---------------|------------------|------------------|----------|--------|-------|

| c50 P16 d16 | 1550387.62 / 1666666.75 | 1639344.25 / 1652892.62 | 0 / 0 | 1481481.38 / 1869158.88 | 574712.69 / 1574803.12 | 843881.88 / 1058201.12 | 1754386.00 / 1923076.88 |
| c500 P16 d16 | 917431.19 / 966183.56 | 638977.62 / 913242.00 | n/a | 0 / 0 | 344827.59 / 522193.22 | 1398601.38 / 1136363.62 | 1204819.38 / 1379310.38 |
| c500 P64 d16 | 662251.69 / 684931.50 | 647249.25 / 671140.94 | n/a | n/a | 346020.75 / 746268.62 | 2816901.25 / 3389830.50 | 1724138.00 / 2469135.75 |
| c50 P16 d1024 | 1058201.12 / 1117318.38 | 1111111.12 / 1162790.62 | n/a | n/a | 371747.22 / 1149425.38 | 1212121.12 / 952381.00 | 1030927.81 / 1098901.12 |

mt4 mid-run restarts (wedge mitigation): 0

internal consistency (ddup-bench on ddup-st): SET 980392.16 req/s, GET 1104972.38 req/s
