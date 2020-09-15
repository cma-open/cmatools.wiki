These example repos comprise a generic cmatools repo that contains a package, cli scripts and modules that may be useful across a range of other projects, ands an example cmasciecne proejct that contaisn a package that uses the range of common code from cmatools

These two packages are linked together during setup and installation with the following method

THe setup.py file includes the following code

```bash
    install_requires=[
                      "cmatools @ git+https://github.com/cma-open/cmatools",
                     # "package2 @ git+https://github.com/user2/package2@branch1",
```

