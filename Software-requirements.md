- TODO move to science repo, when two repo contents are reorganised

This page details the project software requirements

These specifications are used to determine the design during the software development, and help inform its testing

### Software purpose summary

- To allow the analysis of .........
- The system should be fully responsive to expected future updates in input datasets
- The system should be able to recognise when input data changes are incompatible and failover safely to use previously available, compatible data

### Software use and user inputs

- Software to be run via command line calls, via linux
- User editable config to define data sources

### User level

- The system is designed for an advanced / expert level user of climate data
- The user will be expected to be intermediate / advanced linux user

### Outputs

- Capture user set config and all analysis options to allow analysis to be re-run

### Data sources and inputs

- Ability to select from several data sources
- Ability to swap and replace input data sources between analysis runs 

### Analysis

- Ability to set specific time periods for the analysis run

### Non-functional requirements

- Full pipeline analysis (including input data access) <= 6 hrs
- Main data analysis (acting on locally available, pre-formated data) <= 1 hr
- System resource <= xxxxx
- Network resources <= xxxx



