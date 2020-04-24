If you are having problems with Kraken 2, please refer to the following FAQ and potential troubleshooting options. If your question is not addressed below, please submit a new [github issue](https://github.com/DerrickWood/kraken2/issues). 

When submitting a github issue, specify 
1) the command line used (`kraken2-build` or `kraken2`) 
2) the database being used
3) the `kraken2` version. 

**Note:** Use of any older `kraken2` versions may contain bugs that were addressed in the newest version. If you are working with an older version, first download the newest code to test. 

_Updated: 04/24/2020 (page still in progress)_
***


# Downloading Databases
* **"rsync: failed to connect" error: **
Please add the `--use-ftp` argument to your `kraken2-build` command. 
* **Why is the masking step slow? : **
Currently, masking is single-threaded, using NCBI's `dustmasker` (or for protein dbs `segmasker`). While other steps of the build process are multi-threaded, we currently do not provide multi-threading masking. 

# Building Databases
* **"build_db: OMP only wants you to use 4 threads" error: **
The `kraken2-build` script detects how many threads your system can use. If you try to specify more threads than available, this error will print and the build will stop. Rerun your `kraken2-build` command using the number of threads OMP detected. 

# Classification 
