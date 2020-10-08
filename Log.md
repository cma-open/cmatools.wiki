## Learning and key decision log during development



Setup and tests

* selected use of 'pip install -e .' for development builds and 'pip install .' for local build over the use of 'python setup.py install' and 'python setup.py develop' (pip provide further functionality e.g. re uninstalling)


Command line testing

* several examples use os.system to call command line scripts for testing. However generally preferable to use subprocess as a newer package that has additional functionality and deals better with varied os
*  

Python string formatting

* Using f strings
