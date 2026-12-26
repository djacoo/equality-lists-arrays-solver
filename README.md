# Solver for equality, lists and arrays

Java program that decides whether a set of logical formulas can be satisfied, in the union of three quantifier-free theories: equality with uninterpreted functions, non-empty lists that may be cyclic, and arrays without extensionality.

Project for the course Planning and Automated Reasoning, University of Verona, 2025-26.

## Method

The algorithms are the ones in Bradley and Manna, *The Calculus of Computation*, sections 9.3 to 9.5.

- Equality: congruence closure on a directed acyclic graph of the terms.
- Lists: the axioms of `car` and `cdr` are added for every `cons`, then the problem goes to congruence closure.
- Arrays: each `store` splits the problem in two cases, until no `store` is left.

Three optimizations from the literature: the representative of a class is the one with more parents, forbidden pairs stop the search at the first contradiction, `find` compresses the paths.

## Results

56 problems, 54 solved correctly. The solver takes 2.5 ms on average and 4.1 ms at most, without the start of the JVM.

| Theory | Problems | Correct |
|---|---|---|
| Equality | 14 | 14 |
| Lists | 13 | 13 |
| Arrays | 14 | 13 |
| Combined | 10 | 9 |
| SMT-LIB | 5 | 5 |

The two errors are `tarray_complex_unsat.txt` and `combined_te_tarray_unsat.txt`. The solver answers SAT and the right answer is UNSAT. In both, a `store` is made equal to a variable and `select` reads from the variable: the procedure looks at how the terms are written, and does not see that the variable is that array.

The results are in `experiments/results.csv`. The times are missing for the 5 SMT-LIB problems. The project has 571 unit tests.

## Run

Java 17 or later and Maven 3.6 or later.

```bash
mvn test
mvn clean package
java -jar target/equality-lists-arrays-solver-1.0-SNAPSHOT-standalone.jar tests/input/te/test_te_sat.txt
```

Without a file, the program reads from standard input. For SMT-LIB files:

```bash
java -cp target/equality-lists-arrays-solver-1.0-SNAPSHOT-standalone.jar solver.SMTLIBSolver tests/input/smtlib/simple_sat.smt2
```

To run the 56 problems again:

```bash
python3 experiments/run_experiments.py
```

## Input

One literal per line:

```
f(x) = g(y)
x != y
select(store(a, i, v), j) = w
car(cons(a, b)) = c
```

The full grammar is in [docs/INPUT_FORMAT.md](docs/INPUT_FORMAT.md). SMT-LIB 2 files in the logic QF_UF are read as well.

The predicate `atom` has three known errors:

- `atom(cons(a, b))` gives SAT. The right answer is UNSAT, which the solver gives if the list has a name: `x = cons(a, b)` and `atom(x)`.
- `atom(x)` and `!atom(x)` in the same problem stop the program.
- `atom` and `store` in the same problem stop the program.

## Structure

| Path | Content |
|---|---|
| `src/main/java/solver/` | Solver: congruence closure, graph of the terms, theories, parsers |
| `src/test/java/solver/` | Unit tests |
| `tests/input/` | The 56 problems, with sources in `tests/TEST_INDEX.md` |
| `experiments/` | Scripts and results of the evaluation |
| `docs/` | Architecture and input format |
| `report/` | Report of the project |

## References

- A. R. Bradley, Z. Manna. *The Calculus of Computation*. Springer, 2007.
- D. Kroening, O. Strichman. *Decision Procedures*. Springer, 2008.
- P. J. Downey, R. Sethi, R. E. Tarjan. Variations on the common subexpression problem. *Journal of the ACM*, 1980.
- D. Detlefs, G. Nelson, J. B. Saxe. Simplify: a theorem prover for program checking. *Journal of the ACM*, 2005.

## Licence

MIT, see [LICENSE](LICENSE).

## Author

Jacopo Parretti
