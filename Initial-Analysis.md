# Setup

## Test Environment

- CPU: 12th Gen Intel(R) Core(TM) i9-12900KF
- 16 cores
  - 8 P-cores (2 hyper threads per core)
  - 8 E-cores (1 hyper thread per core)
  - Total = 24 logical cores.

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

## GAP Benchmark Suite

### Connected Components
![gapbs_cc](uploads/608187c5b371fdbd24f0c72029d7189c/gapbs_cc.png)

### Page Rank
![gapbs_pr](uploads/b1b7601637de1ebe88ff4482c63e6475/gapbs_pr.png)

## miniVite-x
![minivite_x](uploads/7b648aac696f16c496e903e7c5411bfd/minivite_x.png)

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