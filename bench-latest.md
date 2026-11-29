# ddup vs Garnet vs Redis — loopback benchmark

- date (UTC): 2026-11-29T12:42:16Z
- runner: Linux runnervm3lb7s 7.0.0-1020-azure #21-Ubuntu SMP PREEMPT Tue Oct 27 22:34:38 UTC 2026 x86_64 GNU/Linux, CPUs: 4
- ddup commit: 5c1e203
- garnet commit: ff769f8
- Redis server v=8.0.5 sha=00000000:0 malloc=jemalloc-5.3.0 bits=64 build=d47fc40702b1fad8
- client: redis-benchmark -t set|get -n 200000, median of 3; cells are SET / GET
- ddup rows: st select (7771), st io_uring readiness (7775), st io_uring op repost (7776), st io_uring op multishot-recv (7777), mt --io-threads 4 (7774)

| scenario | ddup-st | ddup-st-uring | ddup-st-uring-op | ddup-st-uring-ms | ddup-mt4 | garnet | redis |
|----------|---------|---------------|------------------|------------------|----------|--------|-------|

| c50 P16 d16 | 1250000.00 / 1226993.88 | 1156069.38 / 1129943.50 | 0 / 0 | 0 / 0 | 664451.81 / 1149425.38 | 591716.00 / 524934.38 | 1075268.75 / 1234567.88 |
| c500 P16 d16 | 583090.38 / 617283.94 | 537634.38 / 588235.31 | n/a | n/a | 395256.94 / 573065.88 | 862069.00 / 900900.88 | 1104972.38 / 1190476.25 |
| c500 P64 d16 | 925925.88 / 925925.88 | 881057.25 / 904977.38 | n/a | n/a | 442477.88 / 826446.31 | 2531645.50 / 2409638.75 | 1680672.25 / 2061855.62 |
| c50 P16 d1024 | 1036269.44 / 913242.00 | 952381.00 / 896860.94 | n/a | n/a | 519480.53 / 1010101.00 | 900900.88 / 909090.94 | 1015228.44 / 947867.31 |

mt4 mid-run restarts (wedge mitigation): 0

internal consistency (ddup-bench on ddup-st): SET 1092896.17 req/s, GET 1298701.30 req/s
