This page contains notes on how to convert the assembly output of compilers such as gcc and clang to litmus tests that herdtools7 can understand.  Eventually, we'll use them to build an automatic conversion as part of `act`.

## Assumptions

We assume that the assembly is the result of compiling a memalloy witness (using the latest dev branch and `-DNO_PTHREADS`, giving us the following structural information:

- the program contains _n_ functions, each labelled _P0_, _P1_, ..., _Pn_;
- the program has no external dependencies (it'll call into `stdatomic.h`, but these calls _usually_ get inlined in the assembly output);
- there is an expected postcondition, which we can extract from the corresponding litmus test if needed (or the pthreads stub in the C witness).

## General outline

The general process for litmus-ifying assembly seems to be this:

1. Find the start and end of each thread function, and split out the threads accordingly;
3. Remove metadata, spurious labels, stack manipulation, and calling-convention instructions;
4. Simplify any syntactic sugar that `herd7` doesn't understand;
5. Replace variable references with ones `herd7` can understand, removing any offset calculating code accordingly;
6. Normalise syntax (capitalise/prefix register names, remove dots in labels, etc.);
7. Insert header;
8. Tabulate threads;
9. Insert postcondition.

## Position independence

To make step 5 easier, we need to tell the compiler _not_ to generate position-independent code.  This corresponds to `-fno-pic` on GCC-likes.

When in `-fpic` mode, compilers calculate the position of heap variables by calculating offsets from some combination of offset tables, the program counter, and suchlike.  This'll make it much harder to detect heap variable uses when litmusifying the assembly.

When in `-fno-pic` mode, the compiler tends to just use fixed offsets from a specific label (and, in some architectures, even mentions the variable by name when referencing it).  This is much easier to work with.

## Specific architectures

### x86 (32-bit)

Known as `X86` in litmus tests.

- Pass `-m32` to GCC-likes to force 32-bit compilation.
- Use Intel syntax (`-masm=intel` on GCC-likes).

As of time of writing, `herd7` doesn't understand `CMPXCHG`, which makes translating read-modify-write programs impossible.

### AMD64

Most of the above will apply here, too.

### Arm

### AArch64

### PowerPC

Known as `PPC` in litmus tests.