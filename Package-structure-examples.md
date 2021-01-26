Some examples of python package struture within popular python software


### numpy

The tests directory is a subpackage (with init)
The tests directory is nested within the main package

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
The main package is nested within a src/lib directory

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



