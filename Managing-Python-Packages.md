*Bottom line: I recommend using `conda` to install packages if you can, but `pip` usually gets the job done*

`pip` is a tool that install additional Python packages from an online repository into a standard location on your system. Once you've installed a package with `pip` you can `import` it in your own code.

`conda` is in some way a more advanced version of `pip`. As well as installing packages, `conda` can create self-contained 'environments' in which you can install (Python) software separately from anything else on the system. This has some advantages when you want one version of a package for one project and another version for another project, but isn't something you need to worry about to start with. Miniconda and Anaconda are 'distributions' (collections) of a large number python packages, which rely on `conda`. The distributions (stored on a server somewhere) provide the packages, and you use the `conda` tool to manage them. `conda` is not specifically linked to Python (more on this below).

`pip` is a simpler idea than `conda`. More or less, `pip` is a tool to install *only* Python packages. `pip` knows about  one big official archive of Python packages on the web (rather than the various 'distributions' that conda has access too). Unlike `conda`, `pip` will try to to install packages in a default system location, which usually needs the root password to write to. If you are working on someone else's machine or want to keep packages out of the system python directory, you can ask `pip` to install to a specific directory under your control, or to a default location in your `/home` directory (examples below).

In the past almost everyone used `pip`. Now more people are using `conda`: one problem with `conda` is that the learning curve is slightly steeper than `pip`, because of the idea of 'environments' in `conda`. The advantage is that `conda` can install a wider range of software, and can isolate everything very cleanly from the version of Python used by the operating system. The advantage of `pip` is that it is less hassle and is more-or-less built in to Python (`conda` has to be installed separately, almost always this is done by installing Miniconda or another distribution that relies on `conda`.

*** To install packages with `conda`: ***

`conda install [name of package]`

To make a `conda` environment called `myenvironment` that initially has the packages `numpy`, `matplotlib` and `astropy` in it you can do:

`conda create myenvironment numpy matplotlib astropy`

Then you need to activate that environment when you work: `source activate myenvironment`. The shell prompt will change to show you're working in that environment. From that point on, you will be working with a Python executable and set of Python packages that is isolated to that environment and under your control, independent of any other environments and the system python. 

To list the packages available in the environment, you can do `conda list`. If you install new packages inside an environment, they will only be available inside that environment. You can have separate environments for Python 2, Python 3 and any other particular version of Python you want. You can use `pip` inside a `conda` environment too, and the effect will be to install the package in that environment, not system-wide.

When you're finished working with that environment you can call `source deactivate` to return to the normal system prompt.

This seems like a lot of hassle at first, but it does make things easier in the long run.

*** To install packages with `pip`: ***

`pip install [name of package]`

Add the `--user` option if you don't have/want to use root access to install to the system python directory.

You can also use the option `--prefix=/some/path/on/your/disk` to install a package to a specific location. Remember that this location will have to be included in your PYTHONPATH shell environment variable (or otherwise added into the list `sys.path` by your Python code) before you can `import` the package.

** Non-python dependencies **

Some python packages might depend on non-python code. For example, the packages that work with the HDF5 format will require your system to have the HDF5 libraries installed, and the `healpy` package requires the `HEALPIX` libraries. Conda is particularly helpful because it can also install any non-python libraries and software that a given python package depends on. `pip` only does this 'sometimes' for the bigger, better-supported packages (for example, installing `numpy` involves compiling some well-tested, high-performance numerical libraries written in C and Fortran, but this is handled by `pip`). Both HDF5 and HEALPIX are handled by `pip`.

If you don't use `conda` but do use linux, then these external dependencies can usually be installed easily with your package manager. For macs there are third-party package managers like [Homebrew](http://brew.sh/). 

Conda will nearly always install these third-party libraries for you automatically -- my suggestion is to use `conda` for an easy life.