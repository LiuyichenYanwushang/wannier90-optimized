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

## postw90 memory use

No new input flags are needed. For checkpoint-based calculations including
`gyrotropic_task = -NOA`, postw90 skips the sequential overlap record in
place. Wannier90 restarts still read it. Each MPI rank releases the
disentanglement rotation after constructing the interpolation data and
keeps the localization rotation only for a scissors correction.

With `use_ws_distance = true`, postw90 builds the Wigner-Seitz index map
from integer translations, without a second array of Cartesian translations.
Only the index map and degeneracies are needed after setup. The underlying
real-space operators are still replicated across MPI ranks.

The ordinary position-operator path now accumulates neighbour contributions
directly in the input file order. This can change floating-point rounding.
The `transl_inv_full = true` path keeps its neighbour dimension because it
needs separate phase factors.

For W Wannier functions, K input k-points, B neighbours and R original
Wigner-Seitz grid points, the principal changes with double precision
and 32-bit integers are

| Allocation | Memory change |
| --- | --- |
| Checkpoint overlaps | Avoid 16 W² K B bytes per rank |
| Cartesian WS coordinates | Avoid 192 W² R bytes per rank |
| Integer WS coordinates | Release 96 W² R bytes per rank after mapping |
| Ordinary position operator on root | Accumulate into 48 W² K bytes without the 48 W² K B byte intermediate |

These arrays have different lifetimes. Measure peak resident memory on
the same input and MPI layout before comparing builds. For a single
process on Linux, run `/usr/bin/time -v /path/to/postw90.x seed` in a
prepared case directory. The Te regression cases exercise NOA with
and without Wigner-Seitz distances.

In a single-process memory stress test, the median maximum RSS of three
runs fell from 308.0 MiB at commit c82e5f2 to 111.3 MiB. The synthetic
input used 16 independent copies of the nine-band Te subspace, with
144 Wannier functions, a 2×2×2 input grid, eight neighbours, WS distances
enabled and one interpolation point. The printed orbital NOA tables were
identical. This measures initialization and a single interpolation step.
Savings depend on the model and MPI layout.
