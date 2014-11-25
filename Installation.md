Prerequisites: python 3.3.x, and IPython 2.0+ (with all dependencies).  

### Installation via a self-contained download (mac only, easy)

On 10.8 or later, download the current release, alpha version 0.5, from [https://github.com/rawlins/lambda-notebook/releases/download/v0.5/Lambda.Notebook-0.5.dmg](https://github.com/rawlins/lambda-notebook/releases/download/v0.5/Lambda.Notebook-0.5.dmg).  Open the dmg and drag the app to your Applications folder (or wherever you'd like it).  You may need to enable it in gatekeeper.  (See the README.txt for more details.)

On 10.6 or 10.7, you can get a (very untested) dmg [here](https://github.com/rawlins/lambda-notebook/releases/download/v0.5/Lambda.Notebook-0.5.for.10.6.dmg).

### Installation via macports (mac only)

The easiest way to install is probably via [macports](http://www.macports.org/).  If you are using Macports, the following installation steps in terminal should get it running from scratch: (thanks to Robert Adesam for these)

  1. `sudo port install python34 py34-ipython py34-zmq py34-jinja2 py34-tornado`
  2. `sudo ln -s /opt/local/bin/python3.4 /opt/local/bin/python3`
  3. `curl -O https://codeload.github.com/rawlins/lambda-notebook/zip/master`
  4. `unzip master`
  5. `cd lambda-notebook-master`
  6. `./lambda_notebook.py`

### Installation via easy_install / pip (all platforms)

Manual installation is possible if you are familiar with python package management.  See [http://ipython.org/install.html](http://ipython.org/install.html) for more on installing IPython.

  * For python 3, get an installer via [http://www.python.org/](http://www.python.org/).
  * If easy_install does not come bundled with your installation of python 3, you may need to install setuptools.  See [https://pypi.python.org/pypi/setuptools](https://pypi.python.org/pypi/setuptools).
  * Once easy_install is installed, use _the version of easy_install from python 3_ to install pip.
    `easy_install-3.4 install pip` (for python 3.4, the latest version)
  * Once pip is installed, use it to install IPython.  Again, make sure you are using the version of pip you just installed.
    `pip3 install ipython[all]` or `pip-3.4 install ipython[all]`
  * Install the lambda notebook from github, e.g. by downloading from [https://github.com/rawlins/lambda-notebook/archive/master.zip](https://github.com/rawlins/lambda-notebook/archive/master.zip) or by cloning the repository locally.  (Steps 3-5 above will do this.)
  * From the lambda_notebook directory, `./lambda_notebook.py`

Things should also work fine with anaconda or enthought, but I haven't tested these (and using python 3 in these is not necessarily straightforward).

### Installation in a virtualenv (advanced)

The lambda notebook can be installed in a virtualenv, if you'd rather not install IPython globally.  See `build_support/build_venv.sh` for a shell script to bootstrap a self-contained virtualenv in a unix environment.