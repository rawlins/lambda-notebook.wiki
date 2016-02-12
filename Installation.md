Prerequisites: python 3 (>3.3), and Jupyter 4 (with all dependencies).  

The current version of the lambda notebook is 0.6.1, download the source here: [https://github.com/rawlins/lambda-notebook/archive/v0.6.1.zip](https://github.com/rawlins/lambda-notebook/archive/v0.6.1.zip)

After you install, I highly recommend installing a full version of MathJax and switching renderers.  Instructions here: [MathJax installation](https://github.com/rawlins/lambda-notebook/wiki/MathJax-installation).

### Installation via anaconda+download (all platforms, recommended for the current version if you don't want to mess with the command line)

Warning, this is a ~400MB download and the install process can take quite a while.

  1. Install [Anaconda](https://www.continuum.io/downloads).
  2. Install the lambda notebook from github, e.g. by downloading from the link above or the master at [https://github.com/rawlins/lambda-notebook/archive/master.zip](https://github.com/rawlins/lambda-notebook/archive/master.zip), or by cloning the repository locally.
  4. At the command line in the lambda_notebook directory, run `python3 lambda_notebook.py`, which will install the kernel and launch a notebook pointed at a directory with the pre-installed notebooks.

### Installation via pip+download (all platforms, recommended for the current version)

  1. First, install current Python 3 via [http://www.python.org/](http://www.python.org/).  See [http://ipython.org/install.html](http://ipython.org/install.html) for more on installing IPython.
  2. From the command line, use pip to install IPython/Jupyter.  It is best to do this by calling `pip3` to make it explicitly python3.  More on installing Jupyter: [http://jupyter.readthedocs.org/en/latest/install.html](http://jupyter.readthedocs.org/en/latest/install.html)
    * Basically, run: `pip3 install jupyter`
    * Note that to successfully finish installing, this method may require a compiler.  If you get an error message partway through the process, Jupyter notebook probably won't work.
    * On OS X, this probably means you need to install the command line tools via XCode (a free install from the app store).  Or try [anaconda](https://www.continuum.io/downloads).
  3. Install the lambda notebook from github, e.g. by downloading from the link above or the master at [https://github.com/rawlins/lambda-notebook/archive/master.zip](https://github.com/rawlins/lambda-notebook/archive/master.zip), or by cloning the repository locally.
  4. At the command line in the lambda_notebook directory, run `python3 lambda_notebook.py`, which will install the kernel and launch a notebook pointed at a directory with the pre-installed notebooks.

### Installation via a self-contained download (mac only, easy, but outdated)

On 10.8 or later, download lambda notebook alpha version 0.5, from [https://github.com/rawlins/lambda-notebook/releases/download/v0.5/Lambda.Notebook-0.5.dmg](https://github.com/rawlins/lambda-notebook/releases/download/v0.5/Lambda.Notebook-0.5.dmg).  Open the dmg and drag the app to your Applications folder (or wherever you'd like it).  You may need to enable it in gatekeeper.  (See the README.txt for more details.)

On 10.6 or 10.7, you can get a (very untested) dmg [here](https://github.com/rawlins/lambda-notebook/releases/download/v0.5/Lambda.Notebook-0.5.for.10.6.dmg).


### Installation via macports (mac only, not recently tested)

The easiest way to install is probably via [macports](http://www.macports.org/).  If you are using Macports, the following installation steps in terminal should get it running from scratch: (thanks to Robert Adesam for these)

  1. `sudo port install python34 py34-ipython py34-zmq py34-jinja2 py34-tornado`
  2. `sudo ln -s /opt/local/bin/python3.4 /opt/local/bin/python3`
  3. `curl -O https://codeload.github.com/rawlins/lambda-notebook/zip/master`
  4. `unzip master`
  5. `cd lambda-notebook-master`
  6. `./lambda_notebook.py`


### Installation in a virtualenv (advanced)

The lambda notebook can be installed in a virtualenv, if you'd rather not install IPython globally.  See `build_support/build_venv.sh` for a shell script to bootstrap a self-contained virtualenv in a unix environment.