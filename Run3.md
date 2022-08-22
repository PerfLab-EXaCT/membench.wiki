
[[_TOC_]]

All benchmarks are compared with `spread`, `P-spread`, and `E-spread` against `close`.

## Common

- `P-spread` and `false` seem to perform very similar when compared to `close`
  - Except for some variations in `minivite-x` and `NBP_ft` in the case of `false`
- `spread` and `E-spread` show signs of variation (mostly lower with the fewer no.of threads) in performance compared to `close` and others.
  - In most of the cases where both `spread` and `E-spread` perform worse compared to `close`, `spread` tends to perform better in comparison to  `E-spread`.

## AMG
![amg](uploads/743c220066564c27c0a5b650c1e2898a/amg.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `spread` performs similar to others except for cases where `nthreads=2,4`
  - An outlier in the case of `nthreads=6, size=256`.
- `E-spread` perfroms worse or same compared to others in most cases except for the case where `nthreads=4`
  - As the no. of threads increase the performance gets better
  - There seems to be some outliers in the case of `nthreads=16, size>=384` 

## GAP Benchmark Suite

### Connected Components
![gapbs_cc](uploads/5f361fddb349eebfb4aa57f1eda84864/gapbs_cc.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `spread` performs similar to others except for cases where `2<=nthreads<=4` it performs worse (-20%)
- `E-spread` performs poor in most of the cases
  - For `1<=nthreads<=8`, it performs **poorly** at around -60%
  - For `10<=nthreads<=16`, the performance gradually improves starting from -30% to 0%.
  - There is a sudden increase in perfromance going from `nthreads=8` to `nthreads=10` (range of 20 to 40%)


### Page Rank
![gapbs_pr](uploads/0fa65b490ddb4ef8393c33e4ef0b7ff0/gapbs_pr.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `spread` performs similar to others except for cases where `2<=nthreads<=4` it performs worse (-50%)
-  `E-spread` performance
   -  *decreases* for `1<=nthreads<=8` (worst case is -250%)
   -  *increases* for `10<=nthreads<=16` (from around -100% to 0%)

## miniVite-x
![minivite_x](uploads/92efda2f3c1e4c21d33d3ca83447c198/minivite_x.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- This is an interesting case compared to all others where `false` performs 
  - **similar** to others for `1<=nthreads<=10`
  - **better** in the case of `10<=nthreads<=16`, starting from 15% to 80% improvement with increase in no. of threads
- `spread` performs similar to `close` only in the case of `nthreads=1,10,14,16`.
  - The worst case is when `nthreads=4`, the performance drops by 40%
- In the case of `nthreads=12`, none of the cases performed similar to `close` policy, with
  - `false` performing **better**
  - `spread`, `P-spread` and `E-spread` performing **worse**

## NAS Parallel Benchmarks

### BT
![NPB_bt](uploads/bcee848a011618528c2444c38633bc87/NPB_bt.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `false` and `P-spread` performs similar to `close` in most of the cases except for 
  - small improvements in the case of `nthreads=4,6` and 
  - worse in case of `nthreads=2` for `false` policy.
- `spread` performs
  - **same** for `nthreads=1`
  - **worse** where `2<=nthreads<=8`
  - **better** where `10<=nthreads<=16`
- `E-spread` performs
  - **worse** where `1<=nthreads<=8`
  - **better** where `10<=nthreads<=16`

### FT
![NPB_ft](uploads/ac1746eff895b7964fb260ec09265f13/NPB_ft.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- Another interesting case here compared to other benchmarks where `false` performs 
  - **similar** to `close` for `1<=nthreads<=10`
  - **better** than `close` for `12<=nthreads<=16`
- `spread` performs
  - **worse** where `2<=nthreads<=8`
  - **same** for `nthreads=1` and `10<=nthreads<=16`
- `E-spread` performs
  - **worse** where `1<=nthreads<=10`
  - **same** where `12<=nthreads<=16`

### LU
![NPB_lu](uploads/4b818235a41463f5047a26a076e07c05/NPB_lu.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `spread` performs
  - **same** for `nthreads=1`
  - **worse** where `2<=nthreads<=8`
  - **same/better** where `10<=nthreads<=16`
- `E-spread` performs
  - **worse** where `1<=nthreads<=10`
  - **better** where `12<=nthreads<=16`
- In the case where `nthreads=4`, `false` is **slightly better** than `close` where as `P-spread` is **slightly worse**.

### SP
![NPB_sp](uploads/f67268d3bb63872478b933cd76ab4ae8/NPB_sp.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `spread` performs
  - **worse** where `2<=nthreads<=8`
  - **same** for `nthreads=1` and `10<=nthreads<=16`
- `E-spread` performs
  - **worse** where `1<=nthreads<=10`
  - **same** for `12<=nthreads<=16`

## STREAM
![STREAM](uploads/f565259ae0041c8e647ccc590a387b42/STREAM.png)

> Y-axis represents percentage differences compared to `close`. Lower is better.

- `spread` performs
  - **worse** where `2<=nthreads<=8`
  - **same** for `nthreads=1` and `10<=nthreads<=16`
- `E-spread` performs
  - **worse** where `1<=nthreads<=14`
  - **same** for `nthreads=16`


## sw4lite
![sw4lite](uploads/8bba7ce4f6936a4514d4e3ef9e59b7a2/sw4lite.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `false` performs
  - **slightly worse** in the case of `nthreads=10`
  - **slightly better** in the case of `nthreads=12`
- `spread` performs
  - **worse** where `2<=nthreads<=8`
  - **same** for `nthreads=1` and `10<=nthreads<=16`
- `E-spread` performs **worse** in all cases, wth
  - **worst** being `nthreads=1`
  - **best** being `nthreads=12`
- In the case of `nthreads=4`, none of the cases performed similar to `close` policy, with `false`, `spread`, `P-spread` and `E-spread` performing **worse**