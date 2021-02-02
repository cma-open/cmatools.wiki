Python packages, libraries and frameworks use various processes to manage the version setting and increments of the software

Version management may differs for software likely to be distributed via packaged installations from PyPi / pip, conda, or from source install from source archives (GitLab/ GitHub) 


### Dash "Dash is a productive Python framework for building web analytic applications"  
 - https://github.com/plotly/dash
 - version.py file holds the version number, e.g. __version__ = "1.19.0"
 - This is read in by setup.py at installation

### DVC "An open-source tool for data science and machine learning projects"  
  - https://github.com/iterative/dvc
  - version.py holds version number 
  - include access and use of git branch info
  - https://github.com/iterative/dvc/blob/master/dvc/version.py
  - setup also creates a pinned build version 
  - https://github.com/iterative/dvc/blob/master/setup.py

