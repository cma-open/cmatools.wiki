This page details the generic project software requirements for a python package.

Specifications are used to determine design options during development, and to help inform testing strategies.

### Software purpose summary

Brief statements to clarify purpose, functionality, expectations, e.g.

- To allow the analysis of input geospatial temperature data to calculate climatologies accross different spatial areas and temporal periods
- The system should be fully responsive to expected future updates in input datasets
- The system should be able to recognise when input data changes are incompatible and failover safely to use previously available, compatible data

### Software use and user inputs

State the situation where the system wil be used and how the user will interact with the system, e.g.

- Software to be run via command line calls, via linux
- User editable config to define input data sources and analysis options
- User editable config setting tobe submitted by file, rather than manual terminal input
- User settings to be captured via logging of each analysis run

### User level

Clarify the expected level of user experience, e.g.

- The system is designed for an advanced / expert level user of climate data
- The user will be an intermediate / advanced linux user

### Outputs

Specify the form, location, content of system outputs, e.g.

- Capture user set config and all analysis options to allow analysis to be re-run
- All output files to be in netcdf4 format to stated, numbered CF convention format

### Data sources and inputs

Clarify requirements for input data, e.g.

- Ability to select from several different, compatible, data sources
- Ability to swap and replace input data sources between analysis runs 
- Option to source input data as local downloads so the system can function without internet connectivity

### Analysis

Detail any system analysis requirements, e.g.

- Ability to set specific time periods for the analysis run

### Non-functional requirements

Outline all other known requirements, e.g.

- Analysis runtime, full pipeline (including input data access) should complete in <= 6 hrs
- Main data analysis (acting on locally available, pre-formated data) <= 1 hr
- System resources - RAM requires <= 128 GB
- Network resources <= xxxx



