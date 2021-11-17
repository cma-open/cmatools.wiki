Next stages of development (overview and reminder)

- Create new issues to deliver these, as required
- Ensure each element of work selected as an issue can be achieved in less than a day


## Current focus

- work will focus initially on cmatools such that the repo will contain command lines tools as well as library functions
- a range of tests will be developed
- only once cmatools repository has reached a well developed state will work move to restart work on the cmascience repo
- several of the command line tools will then be moved from cmatools to cmascience repository 


## cmatools repo

- [ ] Current branches in development are jpw-17 and dev-45 , these are part historic, aim to quickly update and merge these back in then move on further via future numbered issues
    - [ ] Finish and close jpw-17
    - [ ] Finish and close dev-45
- [ ] Complete work for Aim 1 (helloworld CLI) command line tool
- [ ] Complete work for Aim 2 (data creation, processing) basic functional command line tool
- [ ] Ensure there are working examples of each type of test in the tests dir
- [ ] Ensure test coverage and code quality metrics meet sufficient standards and levels
- [ ] Remove any earlier placeholder code, directories or redundant code
- [ ] Check code has docstrings
- [ ] Check content and structure of the Sphinx documentation from a user perspective
- [ ] Clarify the elements of the Sphinx documentation that are acting as examples of Sphinx features
- [ ] Include manual version updates and release schedule

At this stage the working code within the cmatools repo should have enough content that a range of test examples can be used and a range of content will appear in the Sphinx documentation.
The next stage then is to work on the cmascience repo.


## cmascience repo

- [ ] Complete work for Aim 1 (A command line tool to list the current range of datasets available via hadobs)
- [ ] Complete work for Aim 2 (A command line tool to create simple climate dataset)
- [ ] Ensure there are working examples of each type of test in the tests dir
- [ ] Ensure test coverage and code quality metrics meet sufficient standards and levels
- [ ] Remove any earlier placeholder code, directories or redundant code
- [ ] Check code has docstrings
- [ ] Check content and structure of the Sphinx documentation from a user perspective
- [ ] Clarify the elements of the Sphinx documentation that are acting as examples of Sphinx features
- [ ] Include manual version updates and release schedule


## All repos / whole project

At this stage there will be working, tested, documented code in both repos. 
The next stage is to link the two repos more closely and begin moving any common functions to the cmatools repo, for use by cmascience.

- [ ] Review what functionality in cmascience can move to cmatools
- [ ] Move to automated package versioning (and potential release schedules)
- [ ] Illustrate the testing strategy and process for testing both repos together


## cmadata repo (WIP: not public yet)

- [x] Create new repo to host synthetic data creation python package (emphasis on testing)
- [ ] Link to source and use cmatools package 
- [ ] Add placeholder dirs to cover key data types
- [ ] Deliver initial examples for netcdf


