The testing of a python package can be setup, undertaken and configured in many ways. 

The selected method should:

- Be repeatable and give consistent results
- Test the code from a stated perspective or use case, e.g. installed code, vs local source code

Testing package and frameworks

This training package uses pytest - a popular python testing package allowing testing via the command line, scripts, and with a wide variety of configuration options
Testing frameworks such as Tox and Nox further extend the range of testing options and can be combined with pytest

Test runs and configuration options that affect testing

- Current location from which pytest is called
- Installation status of the system under development
- Presence / absence of isolated virtual environments / conda envronments
- Optional testing flags to return additional useful information from test runs, such a ssummary reports, terminal ouputs per test, etc 

Testing methods and configuration options include:

- Documentation to record the use of command line options. The dcos must stated the directory locations from which to run commands
- Test shell or python scripts to capture the calling of the test package, with selected options and for selected tests / directories
- Customised test configuration files to store or automate selected or project-specific test options and to ease the calling of the test package from either manaul command line calls or via scripts
- Customised warning message of prompts to report situation where tests are being called incorrectly or inapproripately 
- Structuring the python package to facilitate effective test development and use

Pytest notes:
- "pytest determines a rootdir for each test run which depends on the command line arguments (specified test files, paths) and on the existence of configuration files. The determined rootdir and configfile are printed as part of the pytest header during startup."
- "rootdir is NOT used to modify sys.path/PYTHONPATH or influence how modules are imported."
- "If no args are given, pytest collects test below the current working directory and also starts determining the rootdir from there."



Some common recommendations and configuration settings are:

- capture common config patterns in a pytest config file https://docs.pytest.org/en/stable/customize.html
- 



 

