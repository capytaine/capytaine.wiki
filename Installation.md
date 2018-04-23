# For users (installing the binaries)

## On Windows or Linux
The easiest way to install the package is through [Conda](https://conda.io).  
Download and install the [Anaconda distribution](https://www.anaconda.com/download/) or its lightweight counterpart [Miniconda](https://conda.io/miniconda.html).  
Capytaine requires **Python 3.6**.

Once Conda has been installed, run the following command in a terminal to install a dependency:
```
conda install -c mancellin meshmagick
```
This is a fork of [Meshmagick](https://github.com/LHEEA/meshmagick) updated for Python 3 and Capytaine.

Then the code itself can be installed by the following command:
```
conda install -c mancellin capytaine
```

All the required dependencies should be automatically installed with the previous command.
In case you get an error message because of a missing module, you can try running
```
conda install attrs numpy scipy pandas xarray matplotlib vtk
```
to install them all manually.

All the necessary code from Nemoh is already included into Capytaine.
Try to download and run for example [this script](https://raw.githubusercontent.com/mancellin/capytaine/master/examples/cylinder.py).

## On Mac
If you are Mac-savvy and would like to help me building and testing Mac binaries, please let me know!

# For developers

* It is recommended to use a [conda environment](https://conda.io/docs/user-guide/tasks/manage-environments.html).
Capytaine requires **Python 3.6**.

* Install the dependencies of Capytaine.
```
conda install numpy
conda install -c mancellin meshmagick
```

* Download the source code from Github interface or using `git` with
```
git clone https://github.com/mancellin/capytaine
```

* In the main directory of Capytaine (where `setup.py` is located), run the following command to compile the Fortran code.
```
python setup.py build_ext --inplace
```
Re-run this command to recompile the code if you change one of the Fortran files.

* Add the current directory to the Python path with the following command.
```
pip install -e .
```
(This last two commands are included into the `Makefile` of the main directory. They can be run by `make develop`. The command `make clean` delete the binaries.)
