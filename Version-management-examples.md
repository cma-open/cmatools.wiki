Python packages, libraries and frameworks use various processes to manage the version setting and increments of the software

Version management may differ for software likely to be distributed via packaged installations from PyPi / pip, conda, or from source installs from source archives (GitLab/ GitHub) 

The main repos checked to inform version settings were:

- pip, pytest, black, flask
- datashader, setuptools, xarray, scikit-learn, numpy, pandas
- iris, cartopy, matplotlib
- dash, dvc, poetry

---

Packages reviewed and checked last: Jan 2023

***

# Summary 

- setuptools-scm will be used to give automatic version numbering from git tags
- versioneer was a similar package, but it no longer maintained
- setuptools-scm is used by: pip, black, xarray, cartopy, 


***

### Pip
- https://github.com/pypa/pip
- uses setuptools-scm to manage version
- custom "get_version" function in setup.py
    - reads version from __init__ file "src/pip/__init__.py" 
    - https://pypi.org/project/setuptools-scm/


- https://github.com/pytest-dev/pytest/blob/master/src/_pytest/__init__.py


### Black
- uses setuptools-scm to manage version
- uses scm version flag in setup.py
- use_scm_version={"write_to": "src/_black_version.py",........
- set to ignore locally in repo, and added to init 
- https://github.com/psf/black/blob/master/.gitignore

### Flask
- set in init file as __version__ 
- https://github.com/pallets/flask/blob/master/src/flask/__init__.py
- read in during setup from setup.cfg 
- version = attr: flask.__version__
- https://setuptools.readthedocs.io/en/latest/userguide/declarative_config.html
- this method is minimal and easily maintained

***

### Datashader
- https://github.com/holoviz/datashader
- uses the "param" package to extract version during setup
- version=param.version.get_setup_version(__file__,"datashader",archive_commit="$Format:%h$"),
- https://param.holoviz.org/Reference_Manual/param.html

### Setuptools
- hard coded into the setup.cfg file, version = 54.0.0
- version.py within the package dir then takes the version from the installed package version metadata
``` python
import pkg_resources
try:
    __version__ = pkg_resources.get_distribution('setuptools').version
 except Exception:
    __version__ = 'unknown'
```

### Xarray
- uses setuptools-scm to manage version
- uses scm version flag in setup.py
- setup(use_scm_version={"fallback_version": "999"})

### Scikit-learn
- A minmum version of the package is imported during setup
- Version is used from this local import and used to set the version in setup.py

### Numpy
- uses versioneer.py for version management
- versionner.py at root
- [versioneer] section in setup.cfg

### Pandas
- uses versioneer.py for version management
- versionner.py at root
- [versioneer] section in setup.cfg

***

### Iris
- version is set within the __init__file at /lib/iris/__init__
```python
# Iris revision.
__version__ = "3.1.dev0
```
- Custom function is used to extract version for use in setup.py
``` python
def extract_version():
    version = None
    fname = os.path.join(PACKAGE_DIR, "lib", "iris", "__init__.py")
    with open(fname) as fi:
        for line in fi:
            if line.startswith("__version__"):
                _, version = line.split("=")
                version = version.strip()[1:-1]  # Remove quotations
                break
    return version
```

### Cartopy
- uses setuptools-scm to manage version and set within setup.py
``` python
   use_scm_version={
        'write_to': 'lib/cartopy/_version.py',
    },
```
- the version is read in by the main package init file
``` python
from ._version import version as __version__  # noqa: F401
```

### Matplotlib
- uses versioneer for version management, set within setup.py
- 
``` python
# Get the version from versioneer
import versioneer
__version__ = versioneer.get_version()
...
version=__version__,
```

***

### Dash "Dash is a productive Python framework for building web analytic applications"  
 - https://github.com/plotly/dash
 - version.py file holds the version number, e.g. `__version__ = "1.19.0"`
 - This is read in by setup.py at installation

### DVC "An open-source tool for data science and machine learning projects"  
  - https://github.com/iterative/dvc
  - version.py holds version number 
  - include access and use of git branch info
  - https://github.com/iterative/dvc/blob/master/dvc/version.py
  - setup also creates a pinned build version 
  - https://github.com/iterative/dvc/blob/master/setup.py

### poetry  "poetry is a tool to handle dependency installation as well as building and packaging of Python packages. It only needs one file to do all of that: the new, standardized pyproject.toml. In other words, poetry uses pyproject.toml to replace setup.py, requirements.txt, setup.cfg, MANIFEST.in and the newly added Pipfile."
  - https://github.com/python-poetry/poetry
  - version file at poetry/poetry/`__version__ = "1.2.0a0"`
  - version set within pyproject.toml  (replaces setup.py)





