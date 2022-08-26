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

![amg_close](uploads/03e57c7a9c798f3a95d396e71757191f/amg_close.png)

![amg_E-spread](uploads/78a92989a148791b7b4b84d9d67ed318/amg_E-spread.png)

![amg_false](uploads/0434b23b3c133130f8fba50e0c259824/amg_false.png)

![amg_P-spread](uploads/0664e2523c131d725e0b4139cf6a137f/amg_P-spread.png)

![amg_spread](uploads/e1555a4aab4e44fe209cbcef6b8a3f49/amg_spread.png)

## GAP Benchmark Suite

### Connected Components
![gapbs_cc](uploads/5f361fddb349eebfb4aa57f1eda84864/gapbs_cc.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `spread` performs similar to others except for cases where `2<=nthreads<=4` it performs worse (-20%)
- `E-spread` performs poor in most of the cases
  - For `1<=nthreads<=8`, it performs **poorly** at around -60%
  - For `10<=nthreads<=16`, the performance gradually improves starting from -30% to 0%.
  - There is a sudden increase in performance going from `nthreads=8` to `nthreads=10` (range of 20 to 40%)

![gapbs_cc_close](uploads/16029163730c903297500cb4e9a7d2f8/gapbs_cc_close.png)

![gapbs_cc_E-spread](uploads/d13ad8ef5030b2a3a417729ef7faf5f6/gapbs_cc_E-spread.png)

![gapbs_cc_false](uploads/130f155f86dcc3b1192c8eeacf5102e1/gapbs_cc_false.png)

![gapbs_cc_P-spread](uploads/d3c1615b9b153cf1c531c046c5b3a726/gapbs_cc_P-spread.png)

![gapbs_cc_spread](uploads/f4dc68d2f4eda03364ee22267f6c06a6/gapbs_cc_spread.png)

### Page Rank
![gapbs_pr](uploads/0fa65b490ddb4ef8393c33e4ef0b7ff0/gapbs_pr.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `spread` performs similar to others except for cases where `2<=nthreads<=4` it performs worse (-50%)
-  `E-spread` performance
   -  *decreases* for `1<=nthreads<=8` (worst case is -250%)
   -  *increases* for `10<=nthreads<=16` (from around -100% to 0%)

![gapbs_pr_close](uploads/50964b61f092b6bd785d11e4d5109385/gapbs_pr_close.png)

![gapbs_pr_E-spread](uploads/c071d422837650412e08c72179763b9e/gapbs_pr_E-spread.png)

![gapbs_pr_false](uploads/8c0a7f6f6da1a1ac0c2965bf7937d46b/gapbs_pr_false.png)

![gapbs_pr_P-spread](uploads/9584dd69140531c1e563a7aa12d672cc/gapbs_pr_P-spread.png)

![gapbs_pr_spread](uploads/f38e2d68ecd1d8bd54206457f87b1dab/gapbs_pr_spread.png)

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

![minivite_x_close](uploads/481f59773929c57d825990505534326c/minivite_x_close.png)

![minivite_x_E-spread](uploads/0347dc1163a8faf931bfecf3692ad3d7/minivite_x_E-spread.png)

![minivite_x_false](uploads/2e5fcac80d7746e2ec0b929d3a47d108/minivite_x_false.png)

![minivite_x_P-spread](uploads/48fe405645aaabadcea3ec8bc80a52d8/minivite_x_P-spread.png)

![minivite_x_spread](uploads/1b758869898a5cf49f6f1753900ba101/minivite_x_spread.png)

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

![NPB_bt_close](uploads/cc333bf930791b8a72e95215877b33d1/NPB_bt_close.png)

![NPB_bt_E-spread](uploads/6727e2a23fbe9a7635912c8a1c1a2a4c/NPB_bt_E-spread.png)

![NPB_bt_false](uploads/bfd001034942536a8d53f0481396ca2f/NPB_bt_false.png)

![NPB_bt_P-spread](uploads/90b7b65d8da8ee9f0cbbee98ade80272/NPB_bt_P-spread.png)

![NPB_bt_spread](uploads/2c0be593468395cc255bf6692a79c998/NPB_bt_spread.png)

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

![NPB_ft_close](uploads/f2f467a74543d2e404c92fe3039c3909/NPB_ft_close.png)

![NPB_ft_E-spread](uploads/c70e6fd95cea6d28ddb76b7f2af74983/NPB_ft_E-spread.png)

![NPB_ft_false](uploads/c18ea68d3a203d01a79dae5c955bcecc/NPB_ft_false.png)

![NPB_ft_P-spread](uploads/57411b151324859586b29690e0f42b0e/NPB_ft_P-spread.png)

![NPB_ft_spread](uploads/678f11949bfa7392873eb9e564b8c24b/NPB_ft_spread.png)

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

![NPB_lu_close](uploads/d456821d7ceb74a941ccd5485a672df1/NPB_lu_close.png)

![NPB_lu_E-spread](uploads/80db977076338302e70a013d75f4f9ce/NPB_lu_E-spread.png)

![NPB_lu_false](uploads/4f02fccaeed17dc83d8eea36c18e4fd8/NPB_lu_false.png)

![NPB_lu_P-spread](uploads/b0bfa9ab3e3b89d47166d63bb0847f6e/NPB_lu_P-spread.png)

![NPB_lu_spread](uploads/619302e21dc237ef7b26d9d71179dc18/NPB_lu_spread.png)

### SP
![NPB_sp](uploads/f67268d3bb63872478b933cd76ab4ae8/NPB_sp.png)

> Y-axis represents percentage differences compared to `close`. Higher is better.

- `spread` performs
  - **worse** where `2<=nthreads<=8`
  - **same** for `nthreads=1` and `10<=nthreads<=16`
- `E-spread` performs
  - **worse** where `1<=nthreads<=10`
  - **same** for `12<=nthreads<=16`

![NPB_sp_close](uploads/51fae46346c985c2f6ec2f4d10ec3a38/NPB_sp_close.png)

![NPB_sp_E-spread](uploads/e615ea60c01adec41cf7986300e73e8c/NPB_sp_E-spread.png)

![NPB_sp_false](uploads/b382da8f3ba1e6e4142bd3efd9ea0107/NPB_sp_false.png)

![NPB_sp_P-spread](uploads/3ec55839c4b78837a0f4e3c5ea05abcf/NPB_sp_P-spread.png)

![NPB_sp_spread](uploads/c7a1c4abac76bb5f6b5a68ab5b0f7622/NPB_sp_spread.png)

## STREAM
![STREAM](uploads/f565259ae0041c8e647ccc590a387b42/STREAM.png)

> Y-axis represents percentage differences compared to `close`. Lower is better.

- `spread` performs
  - **worse** where `2<=nthreads<=8`
  - **same** for `nthreads=1` and `10<=nthreads<=16`
- `E-spread` performs
  - **worse** where `1<=nthreads<=14`
  - **same** for `nthreads=16`

![STREAM_close](uploads/94f4c06c87aed090319b8d1aed3aae72/STREAM_close.png)

![STREAM_E-spread](uploads/d7b284a05c623f05ddd01bdd23d185fc/STREAM_E-spread.png)

![STREAM_false](uploads/bca58bd2643d7fa06b4f77ce07763742/STREAM_false.png)

![STREAM_P-spread](uploads/51a5717f60bcc75d6e1b8848046d53c2/STREAM_P-spread.png)

![STREAM_spread](uploads/9e5fa2c0d82463fc688cc33fe639625d/STREAM_spread.png)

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

![sw4lite_close](uploads/8cf5d5e3719eb2c5b761aa55a5274b31/sw4lite_close.png)

![sw4lite_E-spread](uploads/1c6eec472ca20c4e0f12a6b196aaf889/sw4lite_E-spread.png)

![sw4lite_false](uploads/9040e06051871a1591fac697b56d2d60/sw4lite_false.png)

![sw4lite_P-spread](uploads/a0de50c2509eb0a40881b335bf281b02/sw4lite_P-spread.png)

![sw4lite_spread](uploads/279632ea58c0210b86462c483bfcb424/sw4lite_spread.png)