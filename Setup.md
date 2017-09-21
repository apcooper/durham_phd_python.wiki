# Getting started with Python

## Outline
- The Python environment
- Python versions
- Writing and running simple Python scripts
- Using the interactive interpreter 
- Running Python with IPython and Jupyter

Extra topics (we won't cover these in class):
- Installing packages with pip
- Managing Python environments with Conda

## Quick start

* Open a terminal,
* Run the command `python`,
* At the `>` prompt, type `print("Hello World!')` and press return.

Yeah!

## The Python environment

From a practical point of view, 'Python' is:
- a program (the `python` executable) that takes some instructions you write (your Python code) and runs some computations on your machine.
- some 'modules' that contain functions that other people (or you) have written to do various specific jobs, which you can include in new code to avoid having to write everything from scratch each time.
- a bunch of 'packages' that group together modules according to some logical function.
- a means of specifying to the python executable where to find all the packages (the 'python environment')

## Python versions

Somewhat confusingly, there are two versions of Python in common, everyday use: Python2 and Python3. In future, Python3 will be the only version. The differences are meaningful, but not huge. It's pretty easy to 'upgrade' code from Python2 to Python3. Most major packages relevant to (data) science now fully support Python3, but this has only become the case over the last few years.

If you don't use a package that absolutely only works with Python2, it's a good idea to use Python3 for your own work. We'll use Python3 for the rest of the tutorial.

You can check what version of Python you're using in a terminal:
```bash
python --version
```

### Writing and running simple Python scripts

Our first task is to be able to run Python programs. For the rest of the tutorial we'll be using Jupyter notebooks (explained below), but we'll first cover the more fundamental way to run Python.

Python is an interpreted language -- you pass commands to the Python interpreter (using the `python` command) rather than using a compiler to make self-contained executable binary files. This makes Python programs very short. For example, the following is a complete and valid Python program:

```python
print('Hello World')
```
We can write this in a file `hello.py` and run it with Python: 

```
> python hello.py
Hello World!
```

Compare with C:

```c
#include<stdio.h> // Need this for output

main() // Need a 'main' function
{
    printf("Hello World"); // Need a ; to end lines.
} // code in the main function is marked with {}
```

We would need to compile this and *then* run the executable. Python programs are *not* compiled.

## Practical Exercises:

* Open a terminal, check the version of Python that's running, start the basic python interactive interpreter, print 'Hello World', then exit the interpreter (figure out how by trial and error).

* Create a file `hello.py` that contains a Python program that prints `Hello World!` (or the text of your choice). Run it from the command line (i.e. without starting the interpreter). 