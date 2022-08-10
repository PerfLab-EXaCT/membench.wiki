[[_TOC_]]

All benchmarks are compared with `spread`, `P-spread`, and `E-spread` against `close`.

## Common

- `P-spread` and `false` seem to perform very similar when compared to `close`
  - Except for some variations in `minivite-x` and `NBP_ft` in the case of `false`
- `spread` and `E-spread` show signs of variation (mostly lower with the fewer no.of threads) in performance compared to `close` and others.
  - In most of the cases where both `spread` and `E-spread` perform worse compared to `close`, `spread` tends to perform better in comparison to  `E-spread`.

## AMG
![amg](uploads/ec1b6feb72affae85512e2d4d07ce65e/amg.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `spread` performs similar to others except for cases where `nthreads=2,4`
  - An outlier in the case of `nthreads=6, size=256`.
- `E-spread` perfroms worse or same compared to others in most cases except for the case where `nthreads=4`
  - As the no. of threads increase the performance gets better
  - There seems to be some outliers in the case of `nthreads=16, size>=384` 

## GAP Benchmark Suite

### Connected Components
![gapbs_cc](uploads/f99d8bcee085e23d60dda9da33aead76/gapbs_cc.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `spread` performs similar to others except for cases where `2<=nthreads<=4` it performs worse (-20%)
- `E-spread` performs poor in most of the cases
  - For `1<=nthreads<=8`, it performs **poorly** at around -60%
  - For `10<=nthreads<=16`, the performance gradually improves starting from -30% to 0%.
  - There is a sudden increase in perfromance going from `nthreads=8` to `nthreads=10` (range of 20 to 40%)


### Page Rank
![gapbs_pr](uploads/6de7b8d6b277dc226fb054805e616fd5/gapbs_pr.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `spread` performs similar to others except for cases where `2<=nthreads<=4` it performs worse (-50%)
-  `E-spread` performance
   -  *decreases* for `1<=nthreads<=8` (worst case is -250%)
   -  *increases* for `10<=nthreads<=16` (from around -100% to 0%)

## miniVite-x
![minivite_x](uploads/8d3bd67323d07f332fa588e9abefeef6/minivite_x.png)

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
![NPB_bt](uploads/13b31c9825ed5c578432df77dba50c77/NPB_bt.png)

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
![NPB_ft](uploads/f455cf5bf0e6b517c5eccf2d211fb141/NPB_ft.png)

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
![NPB_lu](uploads/5e9319b6934f6e1fd4f9b7a28eb899e0/NPB_lu.png)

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
![NPB_sp](uploads/e2f547c92fdcee5ca4369b7759b3f41b/NPB_sp.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `spread` performs
  - **worse** where `2<=nthreads<=8`
  - **same** for `nthreads=1` and `10<=nthreads<=16`
- `E-spread` performs
  - **worse** where `1<=nthreads<=10`
  - **same** for `12<=nthreads<=16`

## STREAM
![STREAM](uploads/5c12b20dfec057e505da78cf90b4fb67/STREAM.png)

> Y-axis represents percentage differences compared to `close`. Lower is better.

- `spread` performs
  - **worse** where `2<=nthreads<=8`
  - **same** for `nthreads=1` and `10<=nthreads<=16`
- `E-spread` performs
  - **worse** where `1<=nthreads<=14`
  - **same** for `nthreads=16`

## Intel MLC

### Configuration

Experiments are run with hyper-threading enabled (default configuration in IntelMLC).

### Terminology
- `randR`: random reads
- `randW5`: random write (1:1)
- `seqR`: sequential reads
- `seqW5`: sequential write (1:1)

### Bandwidths

![bandwidths](uploads/42bc2cc7a970efd1e0c6cf0c4889ef6f/bandwidths.png)

> Higher is better

### Latencies

![latencies](uploads/388aabff979929e140601c3347f43e22/latencies.png)

> Lower is better

## sw4lite
![sw4lite](uploads/228656edc447c45cec9d66235a75e1d5/sw4lite.png)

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