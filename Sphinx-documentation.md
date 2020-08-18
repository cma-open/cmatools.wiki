Using Sphinx the package documentation can be automatically generated

Key files include:

- index.rst
- conf.py


Options / Notes

- Members (Functions, classes etc) with no docstrings will NOT be documented unless undoc flag is used, undoc-members
- Private (non public) members are not documented by default , private-members
- Placing a label directly before a section title, allows reference  :ref:`label-name`. 

Example sites with sphinx
- https://jupyter-notebook.readthedocs.io/en/stable/
- https://requests.readthedocs.io/en/master/
- https://documen.tician.de/pycuda/index.html


Refs

https://www.sphinx-doc.org/en/master/usage/extensions/autodoc.html
https://www.sphinx-doc.org/en/1.7/markup/inline.html#cross-referencing-arbitrary-locations
https://www.sphinx-doc.org/en/1.7/markup/code.html#includes
https://www.sphinx-doc.org/en/master/man/sphinx-apidoc.html