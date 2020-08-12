In order to install the repo and system ready for development

Prerequisites
~~~~~~~~~~~~~

The system is being developed on Linux with Python >=3.7

Ensure git has been set up and configured on the development machine (use git config to check)


Code install (linux terminal)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Change directory to where your project repo will be located locally

e.g.

.. code-block:: bash

 mkdir github-repos
 cd github-repos

Create and move into a new project directory

e.g.

.. code-block:: bash

 mkdir cmatools-repo
 cd cmatools-repo

# Clone the repo content from remote GitHub repo

.. code-block:: bash

  git clone https://github.com/cma-open/cmatools.git

# Enter username and password at prompts

# Move into the directory

.. code-block:: bash

 cd cmatools

The repo is now available for use and development

(TODO add notes about multi branch dev and per branch environment config)


Download and install conda
~~~~~~~~~~~~~~~~~~~~~~~~~~

# Conda is used to manage the python environment and dependencies in which the package is developed and run

# This step only needs to be done once per system / machine 

# Change directory into the project bin directory

.. code-block:: bash

  cd bin
  chmod +x install-miniconda.sh
  ./install-miniconda.sh

# Follow the prompts on the installer screens.

# If conda has already been installed you will see notices, if so move on to the next step

# **Close and reopen terminal**

# To test your installation:
# in your terminal window, run the command:

.. code-block:: bash

  conda list

# prevent the conda base environment from being automatically activated in every terminal;

.. code-block:: bash

  conda config --set auto_activate_base false

# **Close and reopen terminal**

# update conda to latest version

.. code-block:: bash

  conda update -n base -c defaults conda


Setup the development environment
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# Run this script to create a local isolated conda environment

# From within the hadcrut/bin directory

.. code-block:: bash

  chmod +x create-cmatools-conda-environment-fixed.sh
 ./create-cmatools-conda-environment-fixed.sh

# Agree to the prompts in the terminal where required

# Confirm the conda environments that are currently available

.. code-block:: bash

 conda info --envs


# Confirm the installed packages within the active environment

.. code-block:: bash

  conda list


# In any situation where the conda environment needs to be removed and re-installed, use

.. code-block:: bash

 conda remove --name your_env_name --all


Activate the conda environment
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Check the currently available environments, then activate the desired environment

.. code-block:: bash

 conda info --envs
 conda activate cmatools-env


Install the package - with develop option
~~~~~~~~~~~~~~~~~~~~~~###~~~~~~~~~~~~~~~~

When the conda environment is activated then any installation will occur into this environment and be isolated

# Change directory into the main project directory, then run setup

.. code-block:: bash

  cd ..
  python setup.py develop


Run all tests
~~~~~~~~~~~~~

After installing the code and at regular points during development full unit tests can be run with the following script

.. code-block:: bash

 cd bin
 chmod +x runtests.sh
 ./runtests.sh

**TODO - update this section**


------

Various options are available to remove the package and then re-install for testing

To uninstall and remove local files (e.g. to prepare for fresh install and testing)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This script runs pip uninstall and then removes the local build and .egg-info directories

.. code-block:: bash

 cd bin
 chmod +x uninstall-cmatools.sh
 ./uninstall-cmatools.sh


To delete the current named conda environment
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To completely remove the current named environment ready to begin a fresh installation:

.. code-block:: bash

 cd bin
 chmod +x delete-conda-env.sh
 ./delete-conda-env.sh


To update python package that are present in the conda environment
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Check that the python packages you wish to use are present on conda-forge, and the correct reference package name to use 
Edit the list of packages present in the following file 

.. code-block:: bash

 cmatools/bin/environment.yml 
