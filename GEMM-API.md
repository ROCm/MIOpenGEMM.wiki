(TODO : link to updated [documentation](https://rocmsoftwareplatform.github.io/MIOpenGEMM/doc/html/))

The GEMM API is in file `gemm.hpp` and the function is 

```c++

template <typename T>
GemmStatus xgemm(...)
```

The parameters are all described in `gemm.hpp`. There are 4 parameters which we discuss further here as they are non-standard in GEMM APIs. 3 pertain to workspace, 1 to kernel caching. 

### Workspace

The first three are `cl_mem w`, `size_t w_offset` and `size_t w_size`, which describe the *w*orkspace memory. If `w_size` = 0 GEMM is performed inplace. `xgemm` does not ever allocate GPU memory. If `w_size` > 0, then xgemm *might* use memory buffer `w`. `w` must be of size at least `(w_offset + w_size)*sizeof(T)` bytes. xgemm will not use the first `w_offset*sizeof(T)` bytes. Currently only a few problems are faster when workspace is provided, and never by more than 10%. These are generally cases where the leading dimension of A or B is a large multiple of 2. 

If no workspace memory is provided, pass `w = nullptr`, `w_offset = 0` and `w_size = 0`.

### ID

The fourth new GEMM API parameter is `size_t ID`. Consider the GEMM problem `lda = ldb = ldc = m = n = k = 1000`, `isColMajor = tA = tB = false`.  The first time xgemm is called on this (or any) particular GEMM problem, `ID` must be negative (`ID = -1` for example). This indicates to xgemm that it must,
 
1) determine good kernel parameters by searching for the nearest neighbor (nearest GEMM problem) in its private problem cache.
2) generate OpenCL kernel string(s) from the kernel parameters and GEMM problem dimensions. 
3) build/compile the OpenCL kernel string(s) to a binary. 
4) run the binary (GEMM is run on the device)

(1), (2) and especially (3) all take time, so performance on the first call to xgemm (with ID < 0) will be bad. 

xgemm returns a `GemmStatus` object which has a field `ID`. This `ID` identifies where the binary for this GEMM problem is cached. Subsequent calls to xgemm for the now cached GEMM problem should pass this returned ID, and so (1), (2) and (3) will be skipped.

Note: There are cases where, even if xgemm has run a particular GEMM problem before, -1 must still be passed for. These are if,

1) a different device is used to the one used previously 
2) another thread is running xgemm on this particular GEMM problem with the cached `ID`. Using a cached `ID` on separate strings can lead to a race condition while setting kernel parameters (`cl_mem`s, `alpha`, `beta`).   

Having the user manage `ID` like this results in a reduced host-side overhead for GEMM calls, and as a result small GEMM problems are faster. An example of xgemm being is used is in [examples/apiexample1.cpp](https://github.com/ROCmSoftwarePlatform/MIOpenGEMM/blob/master/examples/apiexample1.cpp). Another is apibench/gemmbench.cpp. 



