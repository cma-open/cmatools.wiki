At any time system test can be run from the helper shell scripts. These use pytest to call tests within a specified directory. 

All tests can be called with:

``` .. code-block:: bash
 cd scripts
 cd tests
 chmod +x test.sh
 ./tests.sh
``` 

Alternatively tests can be called by type:

``` .. code-block:: bash
 cd scripts
 cd tests
 chmod +x test-integration.sh
 ./tests.sh
``` 