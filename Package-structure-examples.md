## Examples of python package structure

GitHub source repos viewed in Jan 2021

Python software systems differ greatly in complexity and structure. As projects increase in maturity and support, from a simple module to an advanced framework, a user would expect there to have been an increase in development effort and testing and a typical user may also expect to be more of a simple end-user e.g. without the need to access and run the tests, compared to a user of a module or library who may want to access and run tests and interogate the code more closely.

The way these python system have been structured is noted below, along with use of version.py files and highlighting the use of tests directory at root, a subpackage, and if this is installed for use by users or not. 


***

Possible categories include:

- Sample project
- Simple module
- Command-line tool / Command-line application
- Application / App
- Package
- Package with subpackages
- Libaries
- Frameworks (e.g. dash)

***

The main repos checked to inform package structure for shareable packages, libraries, command line tools and applications were:

- iris, catropy, matplotlib
- pip, pytest, 
- dash, dvc, poetry 



### Dash (framework) https://github.com/plotly/dash

```bash
dash
  subpackage
  modules
  version.py
tests
  assets
  integration
  unit
setup.py
```

- The tests directory is a package (with init)
- The tests directory is at root
- The main package is at root
- The test package is not installed by setup.py (   packages=find_packages(exclude=["tests*"]),   )
- Users cannot run the tests after installation
 

### DVC (command-line tool / application) https://github.com/iterative/dvc

```bash
dvc
  subpackages
  modules
  version.py
tests
  func
  remotes
  unit
setup.py
```

- The tests directory is a package (with init)
- The tests directory is at root
- The main package is at root
- The test package is not installed by setup.py (   packages=find_packages(exclude=["tests*"]),   )
- Users cannot run the tests after installation


### setuptools (command line tool / application)  https://github.com/pypa/setuptools

```bash
docs
setuptools
  modules
  subpackages
  tests
setup.py
```

- The tests directory is a subpackage (with init)
- The tests directory is nested within the main package
- The main package is at root


### poetry (tool / application) https://github.com/python-poetry/poetry

```bash
docs
poetry
  subpackages
  modules
  __version.py__
tests
  subdirectories
pyproject.toml
```

- The tests directory is a subpackage (with init)
- The tests directory is at root
- The main package is at root

***


### pip (application) command line tool / application) https://github.com/pypa/pip

- The tests directory is a package (with init)
- The tests directory is at root
- The main package is nested within a src directory

```bash
docs
src
   pip
     subpackages
     modules
tests
setup.py

```


### sampleproject
https://github.com/pypa/sampleproject

The tests directory is a package (with init)
The tests directory is at root
The main package is nested within a src directory

```bash
data
src
  sample
tests
setup.py
```



### datashader

The tests directory is a subpackage (with init)
The tests directory is nested within the main package
The main package is at root

``` bash
datashader
  subpackages
  tests
  modules
docs
examples
setup.py
```

### xarray

The tests directory is a subpackage (with init)
The tests directory is nested within the main package
The main package is at root

``` bash
doc
xarray
  subpackages
  modules
  tests
setup.py
```

### panderas

The tests directory is a package (with init)
The tests directory is at root
The main package is at root

``` bash
docs
pandera
  modules
scripts
tests
setup.py
```

### scikit learn

The tests directory is a subpackage (with init)
The tests directory is nested within the main package
The main package is at root

``` bash
doc
examples
sklearn
  subpackages
  modules
  tests
setup.py
```


### cartopy

The tests directory is a subpackage (with init)
The tests directory is nested within the main package
The main package is nested within a lib directory


``` bash
docs
examples
lib
  cartopy
    modules
    subpackages
    tests
      modules
      subpackages
setup.py
```



### numpy

The tests directory is a subpackage (with init)
The tests directory is nested within the main package
The main package is at root

``` bash
doc
numpy
  subpackages(multiple)
  tests
setup.py
```

### iris (scitools)

The tests directory is a subpackage (with init)
The tests directory is nested within the main package 
The main package is nested within a lib directory

``` bash
docs
  iris
lib
  iris
    subpackages(multiple)
    tests

setup.py
```

### sphinx

The tests directory is a package (with init)
The main package is at root
The tests directory is at root

``` bash
doc
sphinx
tests
setup.py
```

### rasterio

The tests directory is a package (with init)
The main package is at root
The tests directory is at root

``` bash
docs
rasterio
  modules(multiple)
  cli-tool subpackage
    modules
scripts
tests
setup.py
```

### pytest

The testing directory is not a package (no init)
The main package is nested within a src/lib directory
The testing directory is at root

``` bash
doc
  en
scripts
src
  pytest
    modules
  non public pytest
    subpackage
    modules
testing
setup.py
```


### pandas

The tests directory is a subpackage (with init)
The tests directory is nested within the main package 
The main package is at root

``` bash
doc
pandas
  subpackages
  tests
scripts
setup.py
```

### pytorch

The tests directory is not a package (no init)
The tests directory is at rootw
The main package is at root


``` bash
docs
scripts
test
  modules
  subdirectories
torch (main package)
  subpackages
  modules
setup.py
```

### matplotlib

The tests directory is a subpackage (with init)
The tests directory is nested within the main package
The main package is nested within a lib directory

``` bash
doc
lib
  matplotlib
    tests
  mpl_toolkits
    subpackages
    tests
src
setup.py

```



