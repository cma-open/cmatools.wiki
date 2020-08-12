
Various options are available to remove the package and then re-install for testing

## To uninstall and remove local files (e.g. to prepare for fresh install and testing)

This script runs pip uninstall and then removes the local build and .egg-info directories

``` .. code-block:: bash

 cd bin
 chmod +x uninstall-cmatools.sh
 ./uninstall-cmatools.sh
```

## To delete the current named conda environment

To completely remove the current named environment ready to begin a fresh installation:

``` .. code-block:: bash

 cd bin
 chmod +x delete-conda-env.sh
 ./delete-conda-env.sh
```

## To update python package that are present in the conda environment

Check that the python packages you wish to use are present on conda-forge, and the correct reference package name to use 
Edit the list of packages present in the following file 

``` .. code-block:: bash

 cmatools/bin/environment.yml 
```