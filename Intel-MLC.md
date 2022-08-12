[[_TOC_]]

## Configuration

Experiments are run with hyper-threading enabled (default configuration in IntelMLC).

## Terminology

### R/W config
- `randR`: random reads
- `randW5`: random write (1:1)
- `seqR`: sequential reads
- `seqW5`: sequential write (1:1)

### Core config
- `spread`: 0-23
- `P-spread`: 0-15 (P-cores)
- `E-spread`: 16-23 (E-cores)

## Bandwidths

> Higher is better

![bandwidths_spread](uploads/364b1eb4226c3e7c1998bb36cb228770/bandwidths_spread.png)

![bandwidths_P-spread](uploads/9b9a85514144027d5f3cb5371c00cebb/bandwidths_P-spread.png)

![bandwidths_E-spread](uploads/22f23b17f095644240a1d6f50cac0ed8/bandwidths_E-spread.png)

## Latencies

> Lower is better

![latencies_spread](uploads/44768ec69945e94c1900f3273b2f20fc/latencies_spread.png)

![latencies_P-spread](uploads/7085d42978a18032e0eb2fdeea9ed73c/latencies_P-spread.png)

![latencies_E-spread](uploads/127bf07752edbc1886db42d443738b0f/latencies_E-spread.png)