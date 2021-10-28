## Branch
```bash
git clone https://github.com/ROCmSoftwarePlatform/composable_kernel.git && git checkout refactor_gemm_driver
```

## Docker script
```bash
docker run                                                                   \
-it                                                                          \
--rm                                                                         \
--privileged                                                                 \
--group-add sudo                                                             \
-w /root/workspace                                                           \
-v ${PATH_TO_LOCAL_WORKSPACE}:/root/workspace                                \
rocm/tensorflow:rocm4.3.1-tf2.6-dev                                           \
/bin/bash
```

## Build
```bash
mkdir build && cd build
```

```bash
# Need to Specify target ID, example below is gfx908
cmake                                                                                                                                                                                                                                         \
-D BUILD_DEV=OFF                                                                                                                               \
-D CMAKE_BUILD_TYPE=Release                                                                                                                    \
-D CMAKE_CXX_FLAGS="-DCK_AMD_GPU_GFX908 --amdgpu-target=gfx908 -O3 -ftemplate-backtrace-limit=0 -mllvm --amdgpu-spill-vgpr-to-agpr=0 -gline-tables-only -save-temps=$PWD"   \
-D CMAKE_CXX_COMPILER=/opt/rocm/bin/hipcc                                                                                                      \
-D CMAKE_PREFIX_PATH=/opt/rocm                                                                                                                 \
-D CMAKE_VERBOSE_MAKEFILE:BOOL=ON                                                                                                              \
..
```

## Build and Run ```gemm_xdl```

```bash
 make -j gemm_xdl
```

script for running ```gemm_xdl```
```bash
# example_gemm_xdl.sh
 DRIVER="./example/gemm_xdl"

VERIFY=$1
INIT=$2
LOG=$3
REPEAT=$4

######### verify  init  log  repeat  M___ N___ K___  StrideA StrideB StrideC
 $DRIVER $VERIFY $INIT $LOG $REPEAT  3840 4096 4096     4096    4096    4096
```

```bash
./example_gemm_xdl.sh 0 0 0 1
```

Result (clocked at 1087Mhz, 133.5TF/s)
```
a_m_k: dim 2, lengths {3840, 4096}, strides {4096, 1}
b_k_n: dim 2, lengths {4096, 4096}, strides {1, 4096}
c_m_n: dim 2, lengths {3840, 4096}, strides {4096, 1}
arg.a_grid_desc_k0_m_k1_{512, 3840, 8}
arg.b_grid_desc_k0_n_k1_{512, 4096, 8}
arg.c_grid_desc_m_n_{ 3840, 4096}
launch_and_time_kernel: grid_dim {480, 1, 1}, block_dim {256, 1, 1}
Warm up
Start running 1 times...
Average time : 1.22046 ms, 105.574 TFlop/s
arg.a_grid_desc_k0_m_k1_{512, 3840, 8}
arg.b_grid_desc_k0_n_k1_{512, 4096, 8}
arg.c_grid_desc_m_n_{ 3840, 4096}
launch_and_time_kernel: grid_dim {480, 1, 1}, block_dim {256, 1, 1}
Warm up
Start running 1 times...
Average time : 1.20798 ms, 106.665 TFlop/s
arg.a_grid_desc_k0_m_k1_{512, 3840, 8}
arg.b_grid_desc_k0_n_k1_{512, 4096, 8}
arg.c_grid_desc_m_n_{ 3840, 4096}
launch_and_time_kernel: grid_dim {480, 1, 1}, block_dim {256, 1, 1}
Warm up
Start running 1 times...
Average time : 1.19406 ms, 107.908 TFlop/s
arg.a_grid_desc_k0_m_k1_{512, 3840, 8}
arg.b_grid_desc_k0_n_k1_{512, 4096, 8}
arg.c_grid_desc_m_n_{ 3840, 4096}
launch_and_time_kernel: grid_dim {480, 1, 1}, block_dim {256, 1, 1}
Warm up
Start running 1 times...
Average time : 1.2235 ms, 105.312 TFlop/s
arg.a_grid_desc_k0_m_k1_{512, 3840, 8}
arg.b_grid_desc_k0_n_k1_{512, 4096, 8}
arg.c_grid_desc_m_n_{ 3840, 4096}
launch_and_time_kernel: grid_dim {480, 1, 1}, block_dim {256, 1, 1}
Warm up
Start running 1 times...
Average time : 1.18302 ms, 108.915 TFlop/s
```