We will now discover how to automatically create a documentation for a python package using sphinx.

# Install and launch sphinx

Install sphinx and run `sphinx-quickstart` to setup your documentation source. Do not hesitate to refer to [Sphinx website](https://www.sphinx-doc.org/en/master/index.html) for more information on how to install and get started with it. When asked by the quickstart script, enable autodoc, coverage, doctest, mathjax, ifconfig, viewcode and githubpages extensions, and choose to create a Makefile.

You should obtain: 
* an empty `build` directory, where generated html documentation files will be placed
* a `source` directory containing:
    * an empty `_static` sub-directory where files other than code (e.g., images) should be placed
    * an empty `_templates` sub-directory
    * A Python configuration file `conf.py` 
    * Your documentation's main page source file `index.rst`
    * The `Makefile` to generate your html documentation page