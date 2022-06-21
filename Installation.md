Prerequisites: python 3 (>3.3), and Jupyter 4 (with all dependencies).  The release version is not yet compatible with python 3.10.

The current alpha release version of the lambda notebook is 0.6.6.
* It is available on PyPI via `pip install lambda-notebook`.
* Download the source here: [https://github.com/rawlins/lambda-notebook/archive/v0.6.6.zip](https://github.com/rawlins/lambda-notebook/archive/v0.6.6.zip).

The current trunk version can be downloaded at: [https://github.com/rawlins/lambda-notebook/archive/master.zip](https://github.com/rawlins/lambda-notebook/archive/master.zip), or via `git clone https://github.com/rawlins/lambda-notebook.git`.

### Installation via anaconda+pip (all platforms, recommended)

The best way to [install Jupyter](http://jupyter.org/install) is via Anaconda. Warning, a full Anaconda download is a ~400MB download and the process can take a bit of time. You can also use [Miniconda](https://docs.conda.io/en/latest/miniconda.html) or [Miniforge](https://github.com/conda-forge/miniforge). In fact, on an M1/M2 Mac, I recommend miniforge.

  1. Install [Anaconda](https://www.continuum.io/downloads) (or Miniconda/Miniforge).  Anaconda provides all the prerequisites for the lambda notebook, including python 3 and jupyter, with the other two, you will just download them as needed.
  2. (Optional) create and activate an environment to work with the lambda notebook in. ([Details beyond this guide](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html), but it's not too bad, and I highly recommend it.)
  2. To make sure everything available via conda that you need is present in the environment you are using, run at the command line `conda install jupyter jupyterlab svgwrite`. (A base anaconda environment may already have most or all of this installed.)
  2. Finally, run at the command line `pip install lambda-notebook`, which should install just `lambda-notebook` and its dependency `svgling` (both of these are only available via pip).

**Command line**: several steps above refer to the command line. On the mac, this is Terminal (which *should* be enabled for conda automatically), on linux this is your favorite terminal emulator. On Windows, if you've installed anaconda, you should be able to use the "Anaconda Prompt" App.

Alternatively, if you just start jupyter lab or notebook via Anaconda Navigator, everything above that can be run on the command line can also be run in a jupyter notebook by prefixing with a `!`. E.g. `!pip install lambda-notebook`.

### Installation via pip (all platforms)

Alternatively, you could install everything from pip:

  1. First, install current Python 3 via [http://www.python.org/](http://www.python.org/).
  2. Run `pip install lambda-notebook`. This will force all dependencies to be installed.

### Using the repository version

To use the repository version, download the repository (e.g. via `git clone https://github.com/rawlins/lambda-notebook.git`) and install the prerequisites into your current environment as above (you'll need `jupyter`, `jupyterlab`, `svgling`). Then use the `install-lambda-kernel.py` script in the main repository directory. The installed kernel will use the repository version of the `lamb` module from wherever you have that directory. If you'd like this to co-exist with an installed version of the current lambda notebook release, you can use `--dev` as an argument to this script (you may need to change the kernel in packaged notebooks). It is highly recommended, as above, that you do this all in some form of environment.

Now, start e.g. `jupyter lab` and use the `lambda-notebook` (or `lambda-notebook-dev` if you used `--dev`) kernel as discussed below.

## Running lambda notebooks and viewing documentation

The above installation methods install a `kernel` that will let you run a lambda notebook document. To start Jupyter, run `jupyter lab` (or `jupyter notebook`) and then open or create a notebook using this kernel.

The repository contains many example and documentation notebooks which make a good starting point. You can either get these via one of the source downloads, or by running the following in a python interpreter (changing the target directory as appropriate):

```
import lamb.lnsetup
lamb.lnsetup.install_notebooks("~/Documents/")
```

This will create a subdirectory `lambda-notebook` at the provided directory name, and install the documentation and examples.
