In this first part of the hands-on, we'll take some python project we want to deploy, and document it through docstrings.

# Your package

Start by selecting the python project you will deploy during this hands-on. It can be any python code, as long as it has at least a few functions, ideally even several modules. This is the package we will work with from now on. If not done already, initialize a github repository to start tracking your package. It is generally good practice to avoid putting your python modules directly at your repository's root. Thus, do not hesitate to place it inside `src` directory and/or a sub-directory named as you want your package to be named.

Select a license at https://choosealicense.com/licenses/, and add it to your repository. Additionally, create a markdown README file to describe your project, its goals, uses, authors and contact information... If you are not familiar with markdown already, search for the formatting possibilities it offers, and use them to enrich your README and structure it clearly.

# Docstrings

Search some guides and examples for the three main docstring styles for Python: ReStrctured Text, Google and Numpy. Choose one of them and write docstrings for each module and function (and eventual class) of your package. Try to explore the formatting possibilities: add hyperlinks, math equations... In a python console, import modules and functions from your package and type `help(yourFunctionOrModuleName)`.

# Doctest

Add unity tests to your docstrings and check your code passes them using doctest in verbose mode (you should find all information you need [here](https://docs.python.org/3/library/doctest.html)).

You can then follow [[Part II: Sphinx]].