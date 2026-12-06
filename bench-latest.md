# ddup vs Garnet vs Redis — loopback benchmark

- date (UTC): 2026-12-06T12:44:07Z
- runner: Linux runnervm5g69j 7.0.0-1020-azure #21-Ubuntu SMP PREEMPT Tue Oct 27 22:34:38 UTC 2026 x86_64 GNU/Linux, CPUs: 4
- ddup commit: 5c1e203
- garnet commit: 457dca0
- Redis server v=8.0.5 sha=00000000:0 malloc=jemalloc-5.3.0 bits=64 build=d47fc40702b1fad8
- client: redis-benchmark -t set|get -n 200000, median of 3; cells are SET / GET
- ddup rows: st select (7771), st io_uring readiness (7775), st io_uring op repost (7776), st io_uring op multishot-recv (7777), mt --io-threads 4 (7774)

| scenario | ddup-st | ddup-st-uring | ddup-st-uring-op | ddup-st-uring-ms | ddup-mt4 | garnet | redis |
|----------|---------|---------------|------------------|------------------|----------|--------|-------|

| c50 P16 d16 | 606060.56 / 754717.00 | 668896.31 / 772200.75 | 680272.12 / 0 | 0 / 0 | 337837.84 / 677966.12 | 293255.12 / 483091.78 | 716845.81 / 803212.88 |
| c500 P16 d16 | 352112.66 / 389105.06 | 365630.72 / 380228.12 | n/a | n/a | 223463.69 / 356506.25 | 625000.00 / 660066.00 | 701754.38 / 809716.62 |
| c500 P64 d16 | 520833.34 / 547945.19 | 501253.16 / 530504.00 | n/a | n/a | 271002.72 / 501253.16 | 1626016.25 / 1769911.50 | 1075268.75 / 1298701.25 |
| c50 P16 d1024 | 680272.12 / 638977.62 | 598802.44 / 586510.25 | n/a | n/a | 288600.28 / 630914.81 | 542005.44 / 591716.00 | 625000.00 / 606060.56 |

mt4 mid-run restarts (wedge mitigation): 0

internal consistency (ddup-bench on ddup-st): SET 586510.26 req/s, GET 735294.12 req/s
