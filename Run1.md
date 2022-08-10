> :warning: **This analysis is SCRAPPED due to faulty data collection in benchmarks!** See the [commit](https://gitlab.pnnl.gov/perf-lab/membench/-/commit/b27c4c3f1cf5d632209a2ad5abfc66e664739aa6) for fix.

[[_TOC_]]

All benchmarks are compared with `spread`, `P-spread`, and `E-spread` against `close`.

## AMG
![amg](uploads/4bcd6b1e13a9e5078850f40ed6529681/amg.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- For `nthreads=1`, the triad performs very differently across sizes/policies, even though it's only one thread (seems to be common in a lot of these benchmarks)
  - For `sizes=384,448`, `E-spread` performs better, why? (due to difference in clock freq?)
- In all spread policies and work sizes, `nthreads=2` the `triad` performs better compared to `close` (about 15% better)
- At `nthreads=4`, `spread` performs worse compared to others in `triad`
- Overall, the performance improves till 8 threads and falls down after that

## GAP Benchmark Suite

### Connected Components
![gapbs_cc](uploads/608187c5b371fdbd24f0c72029d7189c/gapbs_cc.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- In all spread policies and work sizes, `nthreads=2` the `triad` performs better compared to `close` (about 20% better)
- For `nthreads=4-10`, spread performs worse compared to others in triad.
- The overall trend of performance goes down as we go through `nthreads=2-16`.
- For `nthread=16`, `close` performs better (5-7%) compared to `triad`.

### Page Rank
![gapbs_pr](uploads/b1b7601637de1ebe88ff4482c63e6475/gapbs_pr.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- For `nthreads=1`, the triad performs very differently across `sizes=20-22`, even though it's only one thread
- In all spread policies and work sizes, `nthreads=2` the `triad` performs better compared to `close` (about 40%<=p<=60% better)
- The overall trend of performance goes down as we go through `nthreads=2-16`.
- For `nthread=14,16` and `size=25`, `close` performs better (9-10%) compared to `triad`.

## miniVite-x
![minivite_x](uploads/7b648aac696f16c496e903e7c5411bfd/minivite_x.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- For `nthreads=1`, the triad performs very differently across sizes/policies, even though it's only one thread
- For `nthreads>=4`, `spread` tends to perform worse compared to others in `triad`
- For `nthreads>=12`, the `P-spread`, `E-spread` performs significantly higher (60-80%) compared to `close`.
## NAS Parallel Benchmarks

### BT
![NPB_bt](uploads/c48d2513d9497b4a085ff1006d69c0a5/NPB_bt.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- For `nthreads>=2`
  - `E-spread` performance trends down (from >30%) till `nthreads=14` (ends at -20%)
  - `P-spread` trends down (from >30% ) till `nthreads=10` after which it plateaus at 0% (meaning same as `close`)
  - `spread` trends down (from >30% ) till `nthreads=10` (ends at -18%) after which it goes up to 9% and trends down again there after (ending at 1%)

### FT
![NPB_ft](uploads/ae99d35cc922f62accc647f05f4498fd/NPB_ft.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- For `nthreads>=2`, `P/E-spread` here generally trends down starting from around 40% and ending at around -20%
- `spread` policy stands out here, perforrming poorly compared to others in `triad`, especially in the case of `nthreads=14,16` with performance as low as -60%.

### LU
![NPB_lu](uploads/a4f30bf70f1beb99e9cfb16826282ce6/NPB_lu.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- For `nthreads>=2`, `triad` here generally trends down starting from ~40% and ending at around -10%
- `spread` policy stands out here, 
  - perforrming **poorly** compared to others in `triad` for `4<=nthreads<=8`
  - perforrming **exactly same** compared to others in `triad` for `nthreads=10`
  - perforrming **better** compared to others in `triad` for `12<=nthreads<=16`

### SP
![NPB_sp](uploads/5ad2e591305abbd1e97fda4101b75b10/NPB_sp.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- For `nthreads>=2`, `triad` here generally trends down starting from around 25% and ending at around 0%
- `spread` policy stands out here, 
  - perforrming **poorly** compared to others in `triad` for `4<=nthreads<=8`
  - perforrming **similar** compared to others in `triad` for `nthreads=10`
  - perforrming **better** compared to others in `triad` for `12<=nthreads<=16`

## STREAM
![STREAM](uploads/583e077d17024e56a8641cc76f0c80c3/STREAM.png)

> Y-axis represents percentage differences compared to `close`. Lower is better.

- There is a general trend for all functions here: performance increases from `nthreads=1` till `nthreads=6/8` ({add,triad}/{copy,scale}) and trending down after that. (remember lower is better here)
- `spread` policy stands out here, 
  - perforrming **poorly** compared to others in `triad` for `4<=nthreads<=10`
  - perforrming **similar** compared to others in `triad` for `nthreads=2,14,16`
  - perforrming **better** compared to others in `triad` for `nthreads=12`

## sw4lite
![sw4lite](uploads/9c8cbf929264c1bfcea8a8521da8d4f6/sw4lite.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `nthreads=1` stands out here (more significantly compared to other benchmarks) with `spread` and `E-spread` performing as low as -10% compared to `close`
- For `nthreads>=2`, `triad` here generally trends down starting from around 50% and ending at around 0%
- `spread` policy also stands out here, 
  - perforrming **poorly** compared to others in `triad` for `4<=nthreads<=6`
  - perforrming **better** compared to others in `triad` for `10<=nthreads<=16`