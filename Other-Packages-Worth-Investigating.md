In addition to the packages introduced in the Science and Astronomy notebooks, the following might prove useful: 

### Getting things from the internet
- [requests](http://docs.python-requests.org/en/master/) (basic library for communication using http; this includes sending e.g. SQL requests to database servers)
- [scrapy](https://scrapy.org/) (for 'scraping' web pages; not so useful for science)

### Speeding up Python
- [NumExpr](https://github.com/pydata/numexpr) (simple, works with Numpy, PyTables, Pandas)
- [Numba](https://numba.pydata.org/) (compile parts of your code for speed)
- [PyPy](https://pypy.org/) (an alternative Python interpreter rather than a package)
- [Cython](http://cython.org/) (a static compiler for Python)

Remember, profile your code and try simple Python solutions before trying any of these more complex ways to optimize!

Some tutorials/examples/comparisons of the above:
- https://www.ibm.com/developerworks/community/blogs/jfp/entry/How_To_Compute_Mandelbrodt_Set_Quickly?lang=en

### Mixing C and Python
- [scipy.weave](https://docs.scipy.org/doc/scipy-0.18.1/reference/tutorial/weave.html)
- [Cython](http://cython.org/) (a static compiler for Python)

### Computing with multiple tasks in parallel
- [multiprocessing](https://docs.python.org/dev/library/multiprocessing.html)
- [MPI4Py](http://mpi4py.scipy.org/docs/)
- [Dask](https://dask.pydata.org/en/latest/) (see [Dask tutorial](https://github.com/dask/dask-tutorial))

These are all much easier to learn from tutorials than by reading the documentation! Here are some links for multiprocessing (no guarantees these are up-to-date or well written, though):
- https://pymotw.com/3/multiprocessing/basics.html
- https://www.ploggingdev.com/2017/01/multiprocessing-and-multithreading-in-python-3/
- https://www.blog.pythonlibrary.org/2016/08/02/python-201-a-multiprocessing-tutorial/

### Machine Learning
- [AstroML](http://www.astroml.org/)

### Database systems that can work with less-structured data
- [ArangoDB](https://www.arangodb.com/tutorials/tutorial-python/)
- [MongoDB](http://api.mongodb.com/python/current/tutorial.html)

Databases are their own separate world and there is a lot of variety; you have to learn the database system as well as how it interfaces with Python.
