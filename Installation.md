Prerequisites: python 3 (>3.3), and Jupyter 4 (with all dependencies).  

The current alpha release version of the lambda notebook is 0.6.6.
* It is available on PyPI via `pip install lambda-notebook`.
* Download the source here: [https://github.com/rawlins/lambda-notebook/archive/v0.6.6.zip](https://github.com/rawlins/lambda-notebook/archive/v0.6.6.zip).

The current master version can be downloaded at: [https://github.com/rawlins/lambda-notebook/archive/master.zip](https://github.com/rawlins/lambda-notebook/archive/master.zip), or via `git clone https://github.com/rawlins/lambda-notebook.git`.

### Installation via anaconda+pip (all platforms, recommended)

The best way to [install Jupyter](http://jupyter.org/install) is via Anaconda. Warning, a full Anaconda download is a ~400MB download and the process can take a bit of time, so I don't recommend doing it in class (or the like).

  1. Install [Anaconda](https://www.continuum.io/downloads).  This provides all the prerequisites for the lambda notebook, including python 3 and jupyter
  2. Run `pip install lambda-notebook`.

You can also use [Miniconda](https://docs.conda.io/en/latest/miniconda.html) or [Miniforge](https://github.com/conda-forge/miniforge), and then do `conda install jupyterlab svgwrite` to get all the main prerequisites that are available in anaconda. Of course if you are using `conda` beyond this app, I highly recommend doing absolutely everything in a task-specific env, but that goes a bit [beyond this guide](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html).

### Installation via pip (all platforms, recommended)

Alternatively, for a simpler approach you could install everything from pip:

  1. First, install current Python 3 via [http://www.python.org/](http://www.python.org/).
  2. Run `pip install lambda-notebook`. This will force all dependencies to be installed.

### Using the repository version

To use the repository version, download the repository somehow (e.g. `git clone https://github.com/rawlins/lambda-notebook.git`) and install the prerequisites (mainly `jupyter` and `jupyterlab`, `svgling`). Then use the `install-lambda-kernel.py` script in the main repository directory. The installed kernel will use the repository version of the `lamb` module. If you'd like this to co-exist with an installed version of the current lambda notebook release, you can use `--dev` as an argument to this script (you may need to change the kernel in packaged notebooks). Now, start e.g. `jupyter lab` and use the `lambda-notebook` (or `lambda-notebook-dev` if you used `--dev`) kernel as discussed below.

## Running lambda notebooks and viewing documentation

The above installation methods install a `kernel` that will let you run a lambda notebook document. To start Jupyter, run `jupyter lab` (or `jupyter notebook`) and then open or create a notebook using this kernel.

The repository contains many example and documentation notebooks which make a good starting point. You can either get these via one of the source downloads, or by running the following in a python interpreter (changing the target directory as appropriate):

```
import lamb.lnsetup
lamb.lnsetup.install_notebooks("~/Documents/")
```

This will create a subdirectory `lambda-notebook` at the provided directory name, and install the documentation and examples.
