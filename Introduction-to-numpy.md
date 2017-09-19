### numpy

This is a package for 'numerical work':
```python
import numpy as np
```

`numpy` is by far the most important single package for data-intensive/scientific calculations of any kind. The built-in Python data types (like lists) were designed to be easy to use and to free the user from having to worry about how they were organised in memory -- a Python list combining strings, numbers and other python objects (including functions) 'just works'. This comes at a huge cost, which you will notice if you try to do anything 'intensive' with them, like compute the inverse of a matrix represented as a list-of-lists.

`numpy` provides basic objects and functions for working with 'structured' data at reasonable speed and memory efficiency (i.e. comparable to those of C and Fortran). All other 'science' packages (`scipy`, `astropy`, `scikit-learn` etc.) build on `numpy`. Most of `numpy` itself wraps 'bullet-proof' Fortran routines (e.g. from BLAS and LAPACK).

```
np.flatnonzero(x > 10)
```