# Large-matrix performance changes for Wannier90 v4.0.3

This branch builds with the upstream CMake options. For MPI builds use
`-DWANNIER90_MPI=ON -DCMAKE_BUILD_TYPE=Release` and a threaded BLAS.

* The overlap reader uses 64-bit stream positions to skip nonlocal MMN
  blocks for VASP files matching the expected comment and byte count
  (26-byte headers, 37-byte matrix records, including LF). The owner
  checks the end position of each block. Other sizes and producers
  use sequential list-directed reads. AMN is still read by all ranks.
* The complex disentanglement path uses GEMM for projection and unitarity
  checks. The diagonal frozen-state projector zeroes rows and columns.
  HERK accumulates the Hermitian Z matrix over the non-frozen subspace.
  BLAS changes the summation order, so rounding can differ.
* Checkpoint output gathers individual neighbour matrices to rank zero.
  Each non-root rank stages one matrix instead of allocating a copy of
  the global array. The checkpoint format is unchanged.

## Running on one node

Start with at most one MPI rank per k-point. For nine k-points and 54
allocated CPU cores, an example using Intel MPI and threaded MKL is

```sh
export OMP_NUM_THREADS=6 MKL_NUM_THREADS=6
export I_MPI_PIN_DOMAIN=omp I_MPI_FABRICS=shm
mpirun -np 9 ./build/wannier90.x seed
```

The shared-memory transport is for single-node runs only. Tune the
rank/thread balance for your mesh and hardware.

## Checks

Build the main executable, postw90 and w90chk2chk before running
`ctest --test-dir build -R '^testw90_' --output-on-failure`.

For a direct comparison of both MMN readers, run the following from the
repository root after building. Both paths use the same rounded input.

```sh
root=$PWD
work=$(mktemp -d)
cp test-suite/tests/testw90_example03/silicon.{win,amn,eig} "$work/"
bzip2 -dc test-suite/tests/testw90_example03/silicon.mmn.bz2 > "$work/silicon.mmn"
cd "$work"
python3 "$root/test-suite/check_vasp_mmn.py" silicon mpirun -np 2 "$root/build/wannier90.x"
```
