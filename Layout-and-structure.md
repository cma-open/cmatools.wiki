This python project is structured as follows


``` bash
  .github
  bin
  cmatools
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
  tests
    unit-tests
      subpackage-a
      subpackage-b
    integration-tests.py
    end-to-end-tests.py
  .gitignore
  LICENSE
  README.md
  environment.yml
  setup.py
```

## .github
- files used within github workflow actions to generate the automated pipelines (e.g. to run automated tests, trigger documentation pages) 

## bin
- execuatable scripts / shell scripts

## package (e.g. cmatools)
- the main python package code, with subpackages and modules
- requires the __init__.py file to categorise this as a package


## data
- contains

## docs
- the user documentation, e.g to be build via sphinx
- repo holds the source files, when built locally then will also contain the build files
- resources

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




