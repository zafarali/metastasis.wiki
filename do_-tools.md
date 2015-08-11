# `do_` tools

To simplify deploying simulations, analysis and both to the cluster, there are `do_` scripts, they should ideally be used in tandem with [`Qmsub`](https://github.com/sgravel/scripts/tree/master/Quick_msub_abacus) available on the gravel servers:

1. `do_both` - does a simulation followed by its analysis
2. `do_simulation` - does only a simulation
3. `do_analysis` - does only an analysis

Here is how to use each of them:

## `do_both`

`Qmsub <OPTIONS> do_both /absolute/path/to/cc3dfile.cc3d`

