# Setup

## Test Environment

- CPU: 12th Gen Intel(R) Core(TM) i9-12900KF
- 16 cores
  - 8 P-cores (2 hyper threads per core)
  - 8 E-cores (1 hyper thread per core)
  - Total = 24 logical cores.

### CPU configuration

| CPU | NODE | SOCKET | CORE | L1d:L1i:L2:L3 | ONLINE |    MAXMHZ |   MINMHZ |      MHZ |
| --- | ---- | ------ | ---- | ------------- | ------ | --------- | -------- | -------- |
|   0 |    0 |      0 |    0 | 0:0:0:0       |    yes | 6500.0000 | 800.0000 | 3200.000 |
|   1 |    0 |      0 |    0 | 0:0:0:0       |    yes | 6500.0000 | 800.0000 | 3200.000 |
|   2 |    0 |      0 |    1 | 4:4:1:0       |    yes | 6500.0000 | 800.0000 | 3200.000 |
|   3 |    0 |      0 |    1 | 4:4:1:0       |    yes | 6500.0000 | 800.0000 | 3200.000 |
|   4 |    0 |      0 |    2 | 8:8:2:0       |    yes | 6500.0000 | 800.0000 |  **961.308** |
|   5 |    0 |      0 |    2 | 8:8:2:0       |    yes | 6500.0000 | 800.0000 | 3200.000 |
|   6 |    0 |      0 |    3 | 12:12:3:0     |    yes | 6500.0000 | 800.0000 | 3200.000 |
|   7 |    0 |      0 |    3 | 12:12:3:0     |    yes | 6500.0000 | 800.0000 | 3200.000 |
|   8 |    0 |      0 |    4 | 16:16:4:0     |    yes | **6700.0000** | 800.0000 | 3200.000 |
|   9 |    0 |      0 |    4 | 16:16:4:0     |    yes | **6700.0000** | 800.0000 | 3200.000 |
|  10 |    0 |      0 |    5 | 20:20:5:0     |    yes | 6500.0000 | 800.0000 | 3200.000 |
|  11 |    0 |      0 |    5 | 20:20:5:0     |    yes | 6500.0000 | 800.0000 | 3200.000 |
|  12 |    0 |      0 |    6 | 24:24:6:0     |    yes | **6700.0000** | 800.0000 | 3200.000 |
|  13 |    0 |      0 |    6 | 24:24:6:0     |    yes | **6700.0000** | 800.0000 | 3200.000 |
|  14 |    0 |      0 |    7 | 28:28:7:0     |    yes | 6500.0000 | 800.0000 | 3200.000 |
|  15 |    0 |      0 |    7 | 28:28:7:0     |    yes | 6500.0000 | 800.0000 | 3200.000 |
|  16 |    0 |      0 |    8 | 32:32:8:0     |    yes | **3900.0000** | 800.0000 | **3895.383** |
|  17 |    0 |      0 |    9 | 33:33:8:0     |    yes | **3900.0000** | 800.0000 | 3200.000 |
|  18 |    0 |      0 |   10 | 34:34:8:0     |    yes | **3900.0000** | 800.0000 | 3200.000 |
|  19 |    0 |      0 |   11 | 35:35:8:0     |    yes | **3900.0000** | 800.0000 | 3200.000 |
|  20 |    0 |      0 |   12 | 36:36:9:0     |    yes | 3700.0000 | 800.0000 | **3699.950** |
|  21 |    0 |      0 |   13 | 37:37:9:0     |    yes | 3700.0000 | 800.0000 | 3200.000 |
|  22 |    0 |      0 |   14 | 38:38:9:0     |    yes | 3700.0000 | 800.0000 | 3200.000 |
|  23 |    0 |      0 |   15 | 39:39:9:0     |    yes | 3700.0000 | 800.0000 | 3200.000 |

## OMP Policy Classification

The goal here is to restrict one hardware thread per core per socket (in this case only one socket) and try different spread/close policies. This is done because the default `OMP_PROC_BIND=spread` spreads across all (24) logical cores.

### Policy: spread

| OMP_NUM_THREADS | OMP_PLACES (spread)                                                               |
| --------------- | --------------------------------------------------------------------------------- |
|  1              |  {0}                                                                              |
|  2              |  {0},{16}                                                                         |
|  4              |  {0},{8},{16},{20}                                                                |
|  6              |  {0},{4},{8},{12},{16},{18}                                                       |
|  8              |  {0},{4},{8},{12},{16},{18},{20},{22}                                             |
|  10             |  {0},{2},{4},{6},{8},{10},{12},{14},{16},{17}                                     |
|  12             |  {0},{2},{4},{6},{8},{10},{12},{14},{16},{17},{18},{19}                           |
|  14             |  {0},{2},{4},{6},{8},{10},{12},{14},{16},{17},{18},{19},{20},{21}                 |
|  16             |  {0},{2},{4},{6},{8},{10},{12},{14},{16},{17},{18},{19},{20},{21},{22},{23}       |

### Policy: close

| OMP_NUM_THREADS | OMP_PLACES (close)                                                                |
| --------------- | --------------------------------------------------------------------------------- |
|  1              |  {0}                                                                              |
|  2              |  {0},{2}                                                                          |
|  4              |  {0},{2},{4},{6}                                                                  |
|  6              |  {0},{2},{4},{6},{8},{10}                                                         |
|  8              |  {0},{2},{4},{6},{8},{10},{12},{14}                                               |
|  10             |  {0},{2},{4},{6},{8},{10},{12},{14},{16},{17}                                     |
|  12             |  {0},{2},{4},{6},{8},{10},{12},{14},{16},{17},{18},{19}                           |
|  14             |  {0},{2},{4},{6},{8},{10},{12},{14},{16},{17},{18},{19},{20},{21}                 |
|  16             |  {0},{2},{4},{6},{8},{10},{12},{14},{16},{17},{18},{19},{20},{21},{22},{23}       |

### Policy: P-spread

| OMP_NUM_THREADS | OMP_PLACES (P-spread)                                                             |
| --------------- | --------------------------------------------------------------------------------- |
|  1              |  {0}                                                                              |
|  2              |  {0},{8}                                                                          |
|  4              |  {0},{4},{8},{12}                                                                 |
|  6              |  {0},{2},{4},{6},{8},{10}                                                         |
|  8              |  {0},{2},{4},{6},{8},{10},{12},{14}                                               |
|  10             |  {0},{2},{4},{6},{8},{10},{12},{14},{16},{17}                                     |
|  12             |  {0},{2},{4},{6},{8},{10},{12},{14},{16},{17},{18},{19}                           |
|  14             |  {0},{2},{4},{6},{8},{10},{12},{14},{16},{17},{18},{19},{20},{21}                 |
|  16             |  {0},{2},{4},{6},{8},{10},{12},{14},{16},{17},{18},{19},{20},{21},{22},{23}       |

### Policy: E-spread

| OMP_NUM_THREADS | OMP_PLACES (E-spread)                                                             |
| --------------- | --------------------------------------------------------------------------------- |
|  1              |  {16}                                                                             |
|  2              |  {16},{20}                                                                        |
|  4              |  {16},{18},{20},{22}                                                              |
|  6              |  {16},{17},{18},{19},{20},{21}                                                    |
|  8              |  {16},{17},{18},{19},{20},{21},{22},{23}                                          |
|  10             |  {0},{2},{16},{17},{18},{19},{20},{21},{22},{23}                                  |
|  12             |  {0},{2},{4},{6},{16},{17},{18},{19},{20},{21},{22},{23}                          |
|  14             |  {0},{2},{4},{6},{8},{10},{16},{17},{18},{19},{20},{21},{22},{23}                 |
|  16             |  {0},{2},{4},{6},{8},{10},{12},{14},{16},{17},{18},{19},{20},{21},{22},{23}       |


# Benchmarks

All benchmarks are compared with `spread`, `P-spread`, and `E-spread` against `close`.

## AMG
![amg](uploads/4bcd6b1e13a9e5078850f40ed6529681/amg.png)

- For `nthreads=1`, the triad performs very differently across sizes/policies, even though it's only one thread
  - For `sizes=384,448`, `E-spread` performs better, why? (due to difference in clock freq?)
- In all spread policies and work sizes, `nthreads=2` the `triad` performs better compared to `close` (about 15% better)
- At `nthreads=4`, `spread` performs worse compared to others in `triad`
- Overall, the performance improves till 8 threads and falls down after that

## GAP Benchmark Suite

### Connected Components
![gapbs_cc](uploads/608187c5b371fdbd24f0c72029d7189c/gapbs_cc.png)

- In all spread policies and work sizes, `nthreads=2` the `triad` performs better compared to `close` (about 20% better)
- For `nthreads=4-10`, spread performs worse compared to others in triad.
- The overall trend of performance goes down as we go through `nthreads=2-16`.
- For `nthread=16`, `close` performs better (5-7%) compared to `triad`.

### Page Rank
![gapbs_pr](uploads/b1b7601637de1ebe88ff4482c63e6475/gapbs_pr.png)

- For `nthreads=1`, the triad performs very differently across `sizes=20-22`, even though it's only one thread
- In all spread policies and work sizes, `nthreads=2` the `triad` performs better compared to `close` (about 40%<=p<=60% better)
- The overall trend of performance goes down as we go through `nthreads=2-16`.
- For `nthread=14,16` and `size=25`, `close` performs better (9-10%) compared to `triad`.

## miniVite-x
![minivite_x](uploads/7b648aac696f16c496e903e7c5411bfd/minivite_x.png)

- For `nthreads=1`, the triad performs very differently across sizes/policies, even though it's only one thread
- For `nthreads>=4`, `spread` tends to perform worse compared to others in `triad`
- For `nthreads>=12`, the `P-spread`, `E-spread` performs significantly higher
## NAS Parallel Benchmarks

### BT
![NPB_bt](uploads/c48d2513d9497b4a085ff1006d69c0a5/NPB_bt.png)

### FT
![NPB_ft](uploads/ae99d35cc922f62accc647f05f4498fd/NPB_ft.png)

### LU
![NPB_lu](uploads/a4f30bf70f1beb99e9cfb16826282ce6/NPB_lu.png)

### SP
![NPB_sp](uploads/5ad2e591305abbd1e97fda4101b75b10/NPB_sp.png)

## STREAM
![STREAM](uploads/583e077d17024e56a8641cc76f0c80c3/STREAM.png)

## sw4lite
![sw4lite](uploads/9c8cbf929264c1bfcea8a8521da8d4f6/sw4lite.png)