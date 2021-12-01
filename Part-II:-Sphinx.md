We will now discover how to automatically create a documentation for a python package using sphinx.

# Install and launch sphinx

Install sphinx and run `sphinx-quickstart` to setup your documentation source. It is generally good practice to avoid running this quickstart at your repository's root, you should rather create a `docs` folder first. Do not hesitate to refer to [Sphinx website](https://www.sphinx-doc.org/en/master/index.html) for more information on how to install and get started with it. If asked by the quickstart script, enable autodoc, coverage, doctest, mathjax, ifconfig, viewcode and githubpages extensions, and choose to create a Makefile.

You should obtain: 
* an empty `build` directory, where generated html documentation files will be placed
* a `source` directory containing:
    * an empty `_static` sub-directory where files other than code (e.g., images) should be placed
    * an empty `_templates` sub-directory
    * a Python configuration file `conf.py` 
    * your documentation's main page source file `index.rst`
* the `Makefile` to generate your html documentation page

# Build your documentation
Run `make html` in a terminal. This should build your html documentation, which you can pen in a web browser. The next time you want to build your documentation, make sure to precede `make html` by an execution of `make clean` to clean the `build` folder.

# Customize your documentation
Searching for the ReStructured Text syntax and browsing sphinx website for more information, make sure you understand `index.rst`. Then, create a new `.rst` source file containing your documentation introduction, and add it to `index.rst` table of content. Build your html documentation to make sure your intro appears in it. Then, try adding an image (which you'll place in `_static`) to your introduction, and try to customize your doc's theme. Re-build the html documentation to make sure everything works as intended.

# Autodoc
To parse your docstrings, Sphinx will need a few extensions. Open `conf.py` and add 'sphinx.ext.napoleon' and 'recommonmark' to enabled extensions. You might need to install these extensions with `pip install recommonmark sphinxcontrib-napoleon` before being able to use them.

Browsing sphinx tutorials and information about `sphinx-apidoc` script, add automatic documentation of your package to your documentation (and rebuild the html doc to check it worked properly).

## Step-by-step
<details><summary>Expand</summary>

* Install required extensions:
     ```sh
     pip install recommonmark sphinxcontrib-napoleon
     ```
* Enable them in Sphinx `conf.py` by adding `'sphinx.ext.napoleon', 'recommonmark'` in the brackets of the line 
     ```python
     extensions = [ ]
     ```
* Make sure autodoc will be able to find your Python code and import it, by uncommenting following lines in `conf.py`
    ```python
    import os
    import path
    sys.path.insert(0, os.path.abspath('.'))
    ```
* Your Python path is the list of directories that Python searches when it is asked to import a module. The last line above adds '.' to your Python path, which is the directory where your `conf.py` is placed (probably something like `docs/source`). But this is not where your python modules are, so you need to correct this path to indicate your modules (keep using relative paths, so that it will still work on another PC). For instance, all my python modules are directly in my `src` directory, so this would correspond to changing this last line to
    ```python
    sys.path.insert(0, os.path.abspath('../../src'))
    ```

* Run `sphinx-apidoc`, which will generate `.rst` source files for each of your module as well as for a table of contents listing all your modules:
    ```bash
    sphinx-apidoc -o source/  ../src
    ```
    Obviously, you should replace `source/` with the relative path to your sphinx source folder (here I ran the command from `docs` directory), and `../src` with the path to the directory containing your python modules. Subsequent runs of `sphinx-apidoc` should use `-f` option, to force the overwriting of the files created by previous run (else they will not be modified).

* Add `modules` to your `index.rst` toctree, so that newly created source files are added to your table of contents.

* Rebuild your html documentation:
    ```bash
    make clean; make html
    ```
* Check that everything is as you expected.
</details>

# Github pages
Publish your html documentation to github pages, and add a link to it in your README. You can explore github documentation to find more information about how to do so, or try to follow your intuition in the `Pages` tab of your repository's `Settings` page.

## Step-by-step
<details><summary>Expand</summary>

* Github pages allows you to host your html documentation so that everyone can see it without the need to download your repository first. First, you will need to start tracking your html documentation on github. It is generally bad practice to track automatically generated files with git, but for github pages to be able to access and render your documentation, it will be a necessary evil.
```bash
git add docs/build/html
git commit -m "added documentation for github pages"
git push
```

* You can set up github pages to render an `index.html` file in a `docs` directory placed at your repository root. Unfortunately, you cannot ask it to render an index from a very customized path such as `docs/build/html/index.html`. To avoid the need to move all our built documentation, we will add an `index.html` file in our `docs` folder, and make it be a simple redirection to our true index. You can download or copy my `index.html` [here](https://github.com/draguar/HandsOn_DeployAPythonPackage/blob/main/docs/index.html), which does precisely that.

* Github pages uses Jekyll, a static site generator, which does not build folders that start with an underscore. This could cause problems, for instance if you put images in `_static`. To bypass this behavior, indicate that you don't want github pages to use Jekyll by adding an empty `.nojekyll` file in your `docs` directory:
```bash
touch docs/.nojekyll
git add docs/.nojekyll
git commit -m "bypass gh-pages jekyll"
git push
```

* The only thing left is to setup github pages for your repository. On github, go to `Settings`, find the `Pages` section, and select your documentation souce, for instance your `main` branch and `docs` folder. You should see a link to your github pages appear, you can copy it to your README or anywhere you want to share it.

</details>


If everything appears as you want on github pages, you can go on with [[Part III: PyPI]].