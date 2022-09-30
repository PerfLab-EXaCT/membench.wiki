[[_TOC_]]

# Setup
- Program: `miniVite-x-v3`
- Input Graph: `arabic-2005.bin`
- OMP_PLACES: `{0},{2},{4},{6},{8},{10},{12},{14},{16},{17},{18},{19},{20},{21},{22},{23}`
- OMP_NUM_THREADS: `16`
- MemGaze Instrumentation Mode: `pt-load-store`
- Each graph title: `<policy>, <proc_bind>, <function_name>`

# Common Analysis
- In all cases, `PROC_BIND=false` seems to have **larger** footprint and size compared to `PROC_BIND=true`.

# PROC_BIND=true

![distBuildLocalMapCounter_dyninst-CPUFP](uploads/a9fbfcd65cb3ac29e122cd21f2541f11/distBuildLocalMapCounter_dyninst-CPUFP.png)

![distBuildLocalMapCounter_dyninst-FPSize](uploads/24fb705e8ee4739819abcb6574ec210c/distBuildLocalMapCounter_dyninst-FPSize.png)

![distLouvainMethod._omp_fn.0_dyninst-CPUFP](uploads/15117ed32e33f3bfd1b2a722a24cc7bd/distLouvainMethod._omp_fn.0_dyninst-CPUFP.png)

![distLouvainMethod._omp_fn.0_dyninst-FPSize](uploads/40fda975caa3232802808c9f2e9ab791/distLouvainMethod._omp_fn.0_dyninst-FPSize.png)

![distLouvainMethod._omp_fn.1_dyninst-CPUFP](uploads/6398269df32582407c318ddf7c40953e/distLouvainMethod._omp_fn.1_dyninst-CPUFP.png)

![distLouvainMethod._omp_fn.1_dyninst-FPSize](uploads/74595f52bb982d6648251636e3fcfffc/distLouvainMethod._omp_fn.1_dyninst-FPSize.png)

![distLouvainMethod._omp_fn.2_dyninst-CPUFP](uploads/e98320e4ad11a9ca696e19a6eed97eb0/distLouvainMethod._omp_fn.2_dyninst-CPUFP.png)

![distLouvainMethod._omp_fn.2_dyninst-FPSize](uploads/cf3ffb74603fdc0c5b9bd624581c8c6b/distLouvainMethod._omp_fn.2_dyninst-FPSize.png)

# PROC_BIND=false

![distBuildLocalMapCounter_dyninst-CPUFP](uploads/45de986434fb661d3a6eb3634835a0d6/distBuildLocalMapCounter_dyninst-CPUFP.png)

![distBuildLocalMapCounter_dyninst-FPSize](uploads/8748195217c6d617195fb883fdd2810f/distBuildLocalMapCounter_dyninst-FPSize.png)

![distLouvainMethod._omp_fn.0_dyninst-CPUFP](uploads/a904eda6d567429ef439b0d5fcb2d4b8/distLouvainMethod._omp_fn.0_dyninst-CPUFP.png)

![distLouvainMethod._omp_fn.0_dyninst-FPSize](uploads/1eb721f552ea08af30fef915f3512644/distLouvainMethod._omp_fn.0_dyninst-FPSize.png)

![distLouvainMethod._omp_fn.1_dyninst-CPUFP](uploads/ebf9f17d0e7e26758032e3e0db045f5c/distLouvainMethod._omp_fn.1_dyninst-CPUFP.png)

![distLouvainMethod._omp_fn.1_dyninst-FPSize](uploads/e893a35a7b3b7957df35233a9c4cc71a/distLouvainMethod._omp_fn.1_dyninst-FPSize.png)

![distLouvainMethod._omp_fn.2_dyninst-CPUFP](uploads/50e5b5b0e2e6ee47e2446ea740f6e875/distLouvainMethod._omp_fn.2_dyninst-CPUFP.png)

![distLouvainMethod._omp_fn.2_dyninst-FPSize](uploads/451db16c6ae1295a70846fe45749c74f/distLouvainMethod._omp_fn.2_dyninst-FPSize.png)