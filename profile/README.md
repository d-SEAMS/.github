# d-SEAMS

Deferred Structural Elucidation Analysis for Molecular Simulations: the
topological ice score (hexagonal and double-diamond cages on primitive
rings), CHILL and CHILL+, topology keys and key libraries, ions and
guests, for LAMMPS, GROMACS and ASE trajectories.

| component | what it is | get it |
|---|---|---|
| [seams-core](https://github.com/d-SEAMS/seams-core) | the C++ engine and the `seams` command line (with `rgsafemath` exact arithmetic) | [releases](https://github.com/d-SEAMS/seams-core/releases), [book](https://docs.dseams.info) |
| [PydSEAMSlib](https://github.com/d-SEAMS/PydSEAMSlib) | Python: `Frame` API, features for deeptime and PyEMMA, MDAnalysis and OVITO adapters | `pip install pydseamslib`, [docs](https://python.dseams.info/) |
| [yodaStruct](https://github.com/d-SEAMS/yodaStruct) | Lua and Fennel: `require("dseams")` | LuaRocks, [docs](https://lua.dseams.info/) |
| [dseams-r](https://github.com/d-SEAMS/dseams-r) | R: package `dseams` | [r-universe](https://d-seams.r-universe.dev), [docs](https://r.dseams.info/) |
| [Dseams.jl](https://github.com/d-SEAMS/Dseams.jl) | Julia: `Dseams`, over `libseams_jll` | [docs](https://julia.dseams.info/) |
| [dseams-rs](https://github.com/d-SEAMS/dseams-rs) | Rust: crates `dseams-sys` and `dseams` | crates.io, [docs](https://rust.dseams.info/) |
| [dseams-fortran](https://github.com/d-SEAMS/dseams-fortran) | Fortran: fpm package `dseams` | fpm, [docs](https://fortran.dseams.info/) |
| [dseams-plumed](https://github.com/d-SEAMS/dseams-plumed) | the `DSEAMS_CAGES` PLUMED action: cage counts, ion classes, key libraries, filled cages on the fly | [releases](https://github.com/d-SEAMS/dseams-plumed/releases), [docs](https://plumed.dseams.info/) |
| [linkcell](https://github.com/d-SEAMS/linkcell) | periodic linked-cell k-nearest neighbour search | crates.io, PyPI, [docs](https://d-seams.github.io/linkcell/) |
| [dseams2_repro](https://github.com/d-SEAMS/dseams2_repro) | the reproducibility package of the d-SEAMS 2 paper: locked revisions, workflow, reference results | Snakemake |
| [wiki](https://wiki.dseams.info) | worked examples for every front end | [wiki.dseams.info](https://wiki.dseams.info) |
| [dseams.info](https://dseams.info) | the suite map | [dseams.info](https://dseams.info) |

The current engine release is `seams-core` 2.20.4 (with `linkcell` 0.8.8 and `rgsafemath` 0.9.0, both required); each language binding releases under the `seams-core` version it builds against. `dseams-plumed` 0.5.6 and `dseams2_repro` 2.12.0 have their own version numbers.

Cite the d-SEAMS paper (Goswami, Goswami and Singh, *J. Chem. Inf. Model.* 2020, [10.1021/acs.jcim.0c00031](https://doi.org/10.1021/acs.jcim.0c00031)) and the release tag you used; `seams-core`, all language bindings, `dseams-plumed`, `linkcell`, and `dseams2_repro` carry a `CITATION.cff`.
