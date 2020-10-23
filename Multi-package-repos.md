**Should a repo contain only one python package or can it hold multiple packages?**

Typicaly a repo will be used to hold a single python package (optionally subdivided into related subpackages). However it is possible to store several packages in a single repo, each with their own setup.py, version number and associated tests. There are pos and cons to using a single repo to host several different packages, vs keeping each in its own repo.

### One package per repo

Pros
- All code and functionality is grouped together for maintenance and access
- Setup of the package is clear and easy
- Version numbering can be easily linked to repo tags and release numbers
- This is the default, so users will be familiar and will expect this 

Cons
- Need to carefully link any other repos that are dependencies 
- Requires regular re-builds during development to ensure all linked repos are re-built and up to date
- Switching between repos for multi package development may introduce time and cost overheads

### Multiple packages per repo

Pros
- 






