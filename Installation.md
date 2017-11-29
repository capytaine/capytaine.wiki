# Installing the binaries
## On Linux
The easiest way to install the package is through [Conda](https://conda.io).
Download and install the [Anaconda distribution](https://www.anaconda.com/download/) or its lightweight counterpart [Miniconda](https://conda.io/miniconda.html).

Once Conda has been installed, run the following command in a terminal to install dependencies:
```bash
conda install -c conda-forge matplotlib vtk
```
(They are used for the display of the mesh and the results of the computation. They should become optional in the future.)

Then the code itself can be installed by the following command:
```bash
conda install -c mancellin meshmagick capytaine
```

## On Windows
The same procedure as for Linux should be available soon.

## On Mac
If you are Mac-savvy and would like to help me building Mac binaries, please let me know!
