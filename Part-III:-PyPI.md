Now that we have a documented and version-tracked python package, we will see how to deploy it and make it accessible for installation to other users.

# Setup script
In your python package root folder, create a `setup.py` setup script for your package distribution and installation. You can notably refer to [Python's official documentation](https://docs.python.org/2/distutils/setupscript.html) and [Python's packagin tutorials](https://packaging.python.org/tutorials/packaging-projects/). You can take a look at the documentation for `setup.cfg` [setup configuration file](https://docs.python.org/2/distutils/configfile.html) if you wish to use one instead of, or in addition to, your `setup.py`.

# Create your distribution
Still refering to [Python's doc](https://docs.python.org/2/distutils/sourcedist.html), create a source distribution of your package. Extract created archive wherever you want, to see if you find all files you intend to deploy. You should notably make sure your license file is present (you can indicate it to setuptools using the `license_files`argument). Then, try creating a [built distribution](https://docs.python.org/2/distutils/builtdist.html) *for wheel* (.whl format, the command is `bdist_wheel`). 

# Distribute on PyPI
To make your package available, upload it to the test instance of PyPI, [following Python's packaging tutorial](https://packaging.python.org/tutorials/packaging-projects/). Then, install it from there and try importing it from a Python shell whose working directory is not your package directory.

Congratulations, you have deployed your Python package. You can register an account to the "real" instance of PypI and deploy your project for good, if you whish to do so. It's time for [Part IV: Docker](Part IV: Docker), where we'll see how to provide an environment satisfying all dependencies for the execution of this package. 