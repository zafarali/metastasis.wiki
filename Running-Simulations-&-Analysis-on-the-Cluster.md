How do you set up the cluster correctly to run the below commands without CC3D complaining? [Follow this tutorial](https://github.com/zafarali/metastasis/wiki/Setting-up-the-cluster-to-run-CC3D)

# Simulate and then Analyze
1. Log into Abacus
2. Make sure you have `Qmsub` in your `$PATH`
3. `cd` into the directory that has the `do_` scripts.
4. Send the following: `Qmsub -h <HOURS> -n <CORES> -q <QUEUE> [-s] do_both /absolute/path/to/cc3dfile.cc3d`

Make sure the trailing slash is included or else the script will FAIL. Hold back and relax.


# Simulation
1. Log into Abacus
2. Make sure you have `Qmsub` in your `$PATH`
3. `cd` into the directory that has the `do_` scripts.
4. Send the following: `Qmsub -h <HOURS> -n <CORES> -q <QUEUE> [-s] do_simulation ~/<PATH TO ANALYSIS FILES>/`
Make sure the trailing slash is included or else the script will FAIL. Hold back and relax.

# Analysis

1. Log into Abacus
2. Make sure you have `Qmsub` in your `$PATH`
3. `cd` into the directory that has the `do_` scripts.
4. Send the following: `Qmsub -h <HOURS> -n <CORES> -q <QUEUE> [-s] do_analysis ~/<PATH TO ANALYSIS FILES>/`
Make sure the trailing slash is included or else the script will FAIL. Hold back and relax.