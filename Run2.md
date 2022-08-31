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
  
![amg_E-spread](uploads/dc3fa195690357f53bbdc7ad8ff50533/amg_E-spread.png)

![amg_false](uploads/09f4e13c54887712122d13ed5074e788/amg_false.png)

![amg_P-spread](uploads/6c9e900cb0d41a7f2cc22bb13e48ff86/amg_P-spread.png)

![amg_spread](uploads/55d070211952a7069fe628c6bff704ee/amg_spread.png)

## GAP Benchmark Suite

### Connected Components
![gapbs_cc](uploads/f99d8bcee085e23d60dda9da33aead76/gapbs_cc.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `spread` performs similar to others except for cases where `2<=nthreads<=4` it performs worse (-20%)
- `E-spread` performs poor in most of the cases
  - For `1<=nthreads<=8`, it performs **poorly** at around -60%
  - For `10<=nthreads<=16`, the performance gradually improves starting from -30% to 0%.
  - There is a sudden increase in perfromance going from `nthreads=8` to `nthreads=10` (range of 20 to 40%)

![gapbs_cc_close](uploads/5f67ff5414750f767459e93b9d3f60ac/gapbs_cc_close.png)

![gapbs_cc_E-spread](uploads/ab5298509aa313cf4f40cbf46cec0109/gapbs_cc_E-spread.png)

![gapbs_cc_false](uploads/25e1ad2f9edaa8e2905349d9aaafce41/gapbs_cc_false.png)

![gapbs_cc_P-spread](uploads/18a0763c60a36214c8df59db0dffcf9c/gapbs_cc_P-spread.png)

![gapbs_cc_spread](uploads/1bdeb55d9eaa67a217f573cc64ef0f98/gapbs_cc_spread.png)

### Page Rank
![gapbs_pr](uploads/6de7b8d6b277dc226fb054805e616fd5/gapbs_pr.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `spread` performs similar to others except for cases where `2<=nthreads<=4` it performs worse (-50%)
-  `E-spread` performance
   -  *decreases* for `1<=nthreads<=8` (worst case is -250%)
   -  *increases* for `10<=nthreads<=16` (from around -100% to 0%)

![gapbs_pr_close](uploads/bcb921af1fc2cf59a478fba0a4e39c62/gapbs_pr_close.png)

![gapbs_pr_E-spread](uploads/b7098db9282feb688827746c2f7431dc/gapbs_pr_E-spread.png)

![gapbs_pr_false](uploads/5423ee6d035de189e63d75b536f51975/gapbs_pr_false.png)

![gapbs_pr_P-spread](uploads/9ae8021e17a9e1a3325e881bfbea6277/gapbs_pr_P-spread.png)

![gapbs_pr_spread](uploads/f61759d572322511d4c52ea0f58ef838/gapbs_pr_spread.png)

## miniVite-x
![minivite_x](uploads/8d3bd67323d07f332fa588e9abefeef6/minivite_x.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- This is an interesting case compared to all others where `false` performs 
  - **similar** to others for `1<=nthreads<=10`![amg_close](uploads/702ae85d3ebee9bb3dc6f323b93d92c9/amg_close.png)
  - **better** in the case of `10<=nthreads<=16`, starting from 15% to 80% improvement with increase in no. of threads
- `spread` performs similar to `close` only in the case of `nthreads=1,10,14,16`.
  - The worst case is when `nthreads=4`, the performance drops by 40%
- In the case of `nthreads=12`, none of the cases performed similar to `close` policy, with
  - `false` performing **better**
  - `spread`, `P-spread` and `E-spread` performing **worse**

![minivite_x_close](uploads/bd29b62be7e576bc2c5dde9ffde08eef/minivite_x_close.png)

![minivite_x_E-spread](uploads/2473590048a2466274c1316c92f1ccb6/minivite_x_E-spread.png)

![minivite_x_false](uploads/f2bbbf24ab20f1eee6390d1fe97d82e3/minivite_x_false.png)

![minivite_x_P-spread](uploads/a23ebf7b8dce07d4081048fb128fe2c0/minivite_x_P-spread.png)

![minivite_x_spread](uploads/f1b16873b729facaf344460b7899c3b3/minivite_x_spread.png)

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

![NPB_bt_close](uploads/cb27568b1663b028ed881d1fd6acdf7c/NPB_bt_close.png)

![NPB_bt_E-spread](uploads/e51fc8438fa361c61614db31ea1b4699/NPB_bt_E-spread.png)

![NPB_bt_false](uploads/a0cceeb20dbf74b2146c15289ba1ccc0/NPB_bt_false.png)

![NPB_bt_P-spread](uploads/11e369589b6a349464baf848d7ed2020/NPB_bt_P-spread.png)

![NPB_bt_spread](uploads/4e1e025fa4209ba4fde22ccc16701a75/NPB_bt_spread.png)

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

![NPB_ft_close](uploads/2afc71835379824242d9df9d9fad68fd/NPB_ft_close.png)

![NPB_ft_E-spread](uploads/b1912b1fe79723e682fc2399ef6120e5/NPB_ft_E-spread.png)

![NPB_ft_false](uploads/820680ebd55e6f2135231d5db2a90b4a/NPB_ft_false.png)

![NPB_ft_P-spread](uploads/223f0dca34720732056daa46e8ffcca2/NPB_ft_P-spread.png)

![NPB_ft_spread](uploads/d557fd1396badd658e425844db326319/NPB_ft_spread.png)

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

![NPB_lu_close](uploads/efabb7cbeff3ededc40dc07790302998/NPB_lu_close.png)

![NPB_lu_E-spread](uploads/9322f4bde7f42ea29f41574970a6cbbd/NPB_lu_E-spread.png)

![NPB_lu_false](uploads/13594e4cd0c95fc87147712e594341a6/NPB_lu_false.png)

![NPB_lu_P-spread](uploads/befffd5a296a6b01f61b6f011539721b/NPB_lu_P-spread.png)

![NPB_lu_spread](uploads/d43c4eac0d45bd7e1c1ca02d362d8a95/NPB_lu_spread.png)

### SP
![NPB_sp](uploads/e2f547c92fdcee5ca4369b7759b3f41b/NPB_sp.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `spread` performs
  - **worse** where `2<=nthreads<=8`
  - **same** for `nthreads=1` and `10<=nthreads<=16`
- `E-spread` performs
  - **worse** where `1<=nthreads<=10`
  - **same** for `12<=nthreads<=16`

![NPB_sp_close](uploads/11941b2a2358fa04a4ffafb7c69ea6f7/NPB_sp_close.png)

![NPB_sp_E-spread](uploads/ebb8cc3befb058a712c0c269fb72fe5c/NPB_sp_E-spread.png)

![NPB_sp_false](uploads/569e1ba0faec17152be76db0138a6586/NPB_sp_false.png)

![NPB_sp_P-spread](uploads/85129012bcd1cf95b16105f7da6a2f05/NPB_sp_P-spread.png)

![NPB_sp_spread](uploads/678e65baa42e68b6ef487d69a1a217f5/NPB_sp_spread.png)

## STREAM
![STREAM](uploads/5c12b20dfec057e505da78cf90b4fb67/STREAM.png)

> Y-axis represents percentage differences compared to `close`. Lower is better.

- `spread` performs
  - **worse** where `2<=nthreads<=8`
  - **same** for `nthreads=1` and `10<=nthreads<=16`
- `E-spread` performs
  - **worse** where `1<=nthreads<=14`
  - **same** for `nthreads=16`

![STREAM_close](uploads/5825016fdec220cd2e24d0fa9dd3d06a/STREAM_close.png)

![STREAM_E-spread](uploads/08a9c9c40cd9cda3bdec58a7774cbca2/STREAM_E-spread.png)

![STREAM_false](uploads/a53a4cf22c448e865fa1864a642d86f4/STREAM_false.png)

![STREAM_P-spread](uploads/0af4b99b571190a4363362122e6c1801/STREAM_P-spread.png)

![STREAM_spread](uploads/d62f56e13960186b0b9eae03b5dd3f9b/STREAM_spread.png)

## Intel MLC

### Configuration

Experiments are run with loaded latency mode and hyper-threading enabled (default configuration in IntelMLC).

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

![sw4lite_close](uploads/4a4165532511ac0ee94f0d12a8066a48/sw4lite_close.png)

![sw4lite_E-spread](uploads/44ae78318a4bb2443823507888ca491c/sw4lite_E-spread.png)

![sw4lite_false](uploads/bd85c3da45b39634b49a34599579ab8b/sw4lite_false.png)

![sw4lite_P-spread](uploads/0b1cfe5e5f192ad8f2e749d42f7fd7c7/sw4lite_P-spread.png)

![sw4lite_spread](uploads/8468fadb2d25ade22e99779fb679438b/sw4lite_spread.png)