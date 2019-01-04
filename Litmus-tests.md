**Litmus tests** are a (de facto) standard for describing 'small parallel program[s] designed to exercise the memory model of a parallel, shared-memory, computer'.  Since [[memalloy]] generates litmus tests, and both [[herd]] and [[litmus]] consume litmus tests, `act` includes support for the litmus test format.

## Structure

Litmus tests generally contain:

- a header, stating the language of the test and the name of the test;
- an initialisation block, setting the initial values of any shared variables;
- several programs in the previously named language;
- (potentially) a locations block, specifying which shared variables are in use;
- (potentially) a postcondition, specifying the condition for the test to pass.

### Programs

The format of the programs depends on the language:

- for C, we give each program as a separate C function;
- for assembly languages, we give the programs together in a table format.

## The `litmus` module

The [litmus top-level module](https://github.com/MattWindsor91/act/tree/master/litmus) contains `act`'s support for the Litmus language.

## See also

- The [herdtools7/diy7 manual](http://diy.inria.fr/doc/index.html).