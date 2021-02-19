# << This page is WIP >>

This python project is structured as follows

The following package structure was selected based on the system requirements for this type of python package, shareable library, and command line tool system. 

The key decisions were:

- scripts directory for executables (rather than bin)
  - easy to interpret and aids visual search

- tests directory at root and configured as a package
  - facilitates use of tests
  - configured in setup to exclude the tests at installation. Developers can run tests via source code,  users do not require access to tests after installation
  - subdirectories within tests to encourage clear categorisation of test development and ease of visual checks of test coverage during development 

- main package nested within a "lib" directory
  - This structure is common and noted e.g in the disutils (https://docs.python.org/3/distutils/setupscript.html?highlight=libraries) and setuptools documentation (https://setuptools.readthedocs.io/en/latest/userguide/declarative_config.html?highlight=src#using-a-src-layout), although setuptools uses "src" rather than "lib".
  - The main benefits is that the package is not locally importable from the test directory and therefore testing will always focus on installed code, not local source code

For further details on impacts of package structure see https://github.com/cma-open/cmatools/wiki/Package-structure-and-testing


***

``` bash
.github
bin
lib
  /cmatools
  __init__.py
  subpackage-a
    __init__.py_
    module.py
  subpackage-b
    __init.__py
    anothermodule.py
data
docs
resources
scripts
tests
  __init__.py
  unit-tests
  integration-tests
  end-to-end-tests
  user-interface-tests
LICENSE
README.md
environment.yml
setup.py
version.py
```

***

The above project structure will be repeated below, with further comments on structure content and purpose


``` bash
.github  # Dir holding girhub workflow actions. Automation of testing, documentation and releases
scripts # All execuatable scripts e.g. shell scripts used for conda builds or to run tests
lib #  This “root package” holds any modules not in a package, and any packages within the system
package # 
  modules # 
  package # e.g. "cmatools" The main project package being installed
    __init__.py
    subpackage-a
      __init__.py_
      module.py
    subpackage-b
      __init.__py
      anothermodule.py
data
docs
resources
scripts
tests # All tests, stored as a package and subpackages. Organised by test type
  __init__.py
  unit-tests
  integration-tests
  end-to-end-tests
  user-interface-tests
.gitignore  # File to list 
LICENSE
README.md
environment.yml
setup.py
version.py
```

***

delete when moved above >>>>>>

## .github
- files used within github workflow actions to generate the automated pipelines (e.g. to run automated tests, trigger documentation pages) 

## package (e.g. cmatools)
- the main python package code, with subpackages and modules
- requires the __init__.py file to categorise this as a package

## data
- contains

## docs
- the user documentation, e.g to be build via sphinx
- repo holds the source files, when built locally then will also contain the build files
- resources

## scripts
- execuatable scripts / shell scripts

- _template
  - A generic shell script template with an outline structure and prompts for script descrition, comments and examples of naming conventions

- codestyle
  - Script to reformat code style

- conda
  - Several scripts relating to the creation or remvoal of the conda development environment

- docs
  - Sphinx pages creation scripts

- tests
  - helper scripts to call all tests or seperately by test category

- uninstall
  - Uninstallation script

## tests
- all tests, categorised into unit test, integration test, end to end tests
- listing by test type aids with a visual assessment of test coverage (by test type)
- there are conflicting opinions about including the test directory within or outside the python package
- TODO, clarify advantages here 

## .gitignore
- used to set any files to be ignored by the github repo, so e.g. locally built documentatino files, or test outputs, logs etc are not added back to the repo 
## LICENSE
## README.md
## environment.yml
- any general project config should be at root level
## setup.py
- the setup file, at root, for installing the package




