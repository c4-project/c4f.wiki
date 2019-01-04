The **litmusify** command takes a C or assembly file and converts it to a [[litmus test|litmus tests]], suitable for consumption by [[herd]] or [[litmus]].  It allows one-shot investigation of single files, in contrast to [[test]], which performs a full test cycle.

## Synopsis

```
$ act litmusify [FLAGS] (-compiler COMPILER_ID | -arch ARCH_NAME) FILE
```

## Details

If the input file is C, `act` runs the compiler associated with the compiler ID, then processes the resulting assembly as if it were passed to `litmusify` directly.  This requires `-compiler`; `-arch` won't work.

### Flags

`litmusify` takes the [[standard flags]], as well as the following:

#### Mandatory

- One of `-compiler COMPILER_ID` or `-arch ARCH_ID`, where `COMPILER_ID` is any [[compiler]] ID in the [[configuration]] file, and `ARCH_ID` is any of the [[supported architectures]].  Note that `act` can only explain a C file if given a `-compiler`.

#### Optional

- `-sanitiser-passes PREDICATE`: modifies the set of [[sanitiser]] passes `act` runs before outputting the litmus test (see the sanitiser page for details).
- `-c` or `-asm`: overrides `act`'s default file type behaviour, which is to consider the input as C if its name ends in `.c`, or assembly otherwise.
- `-herd` or `-litmus`: pipes the litmus test to the configured [[herd]] or [[litmus]] tool, and substitutes its output for the litmus test.
- `-cvars GLOBALS`: tells `act` that the given names (given as a comma-delimited string) are C variables, so that it can handle them appropriately in the assembly.