### [Numpy101.ipynb](../blob/master/Numpy101.ipynb)

This notebook covers:
- why the `numpy` package and its `array` object are very important
- creating arrays filled with specific values or random numbers
- extracting subsections of arrays with indexing and slicing operations
- finding specific values in arrays using `where`
- reading and writing arrays from disk
- using a handy function from `numpy` to read CSV tables into arrays

### [Numpy102.ipynb](../blob/master/Numpy102.ipynb)

Building on Numpy101, this notebook introduces more things that, based on my experience, you will end up using all the time. There is a huge amount of stuff in `numpy` and this only scratches the surface.

- Differences between copies of arrays and references to arrays
- Sorting arrays
- Concatenating, stacking and splitting arrays
- Creating arrays with `repeat`, `reshape`
- Record arrays (recarrays)
- Logical masks and crazy floating point values (`nan` and `inf`)
- `numpy.where` with 2d arrays
- Finding unique values
- Testing if values from one array are in another array, using in1d
- Finding locations of specific values in arrays

### Background

NumPy is a package for 'numerical work':
```python
import numpy as np
```

`numpy` is by far the most important single Python package for data-intensive/scientific calculations of any kind.

The built-in Python data types (like lists) were designed to be easy to use and to free the user from having to worry about how they were organised in memory. Python lists can hold any mix of data types and you don't have to specify how much memory they contain when you create them -- they can keep growing automatically. However, both these advantages make them extremely slow and memory-inefficient. The convenience of a Python list combining strings, numbers and other python objects (including functions) 'just works' comes at a huge cost, which you will notice if you try to do anything 'intensive' with them.

`numpy` provides basic objects and functions for working with 'structured' data at reasonable speed and memory efficiency (i.e. comparable to those of C and Fortran). All other 'science' packages (`scipy`, `astropy`, `scikit-learn` etc.) build on `numpy`. Most of `numpy` itself wraps 'bullet-proof' Fortran routines (e.g. from BLAS and LAPACK).

The `numpy` package is fundamental to serious scientific computing with Python. To quote directly from the numpy website, `numpy` adds:

> a powerful N-dimensional array object
> sophisticated (broadcasting) functions
> tools for integrating C/C++ and Fortran code
> useful linear algebra, Fourier transform, and random number capabilities

As the same website says,
> Besides its obvious scientific uses, NumPy can also be used as an efficient multi-dimensional container of generic data. Arbitrary data-types can be defined. This allows NumPy to seamlessly and speedily integrate with a wide variety of databases.

`numpy` arrays allow vectorized operations on homogeneous chunks of memory of fixed size, representing many elements of data of a single uniform type (integers or floats or whatever). Many of the functions in `numpy` are written directly in C or Fortran and take advantage of industry-standard libaries like LAPACK.

Tip: 'vectorized' means that if you're using Python loops to operate on numpy arrays, you're probably doing it wrong.

There's an official `numpy` tutorial -- it would be pointless to repeat all of that here, so you should follow that (or another `numpy` tutorial) if you're unfamiliar with `numpy`. We'll look more at how to use `numpy` for specific tasks later. For now, the following basics should be understandable with some experimentation