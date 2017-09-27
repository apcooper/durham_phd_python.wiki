## Outline
- The Python environment
- Python versions
- Writing and running simple Python scripts
- Running Python with IPython and Jupyter
- How to use the interactive help system
- Where else to get helpad

Extra topics (we won't cover these in class):
- Installing packages with pip
- Managing Python environments with Conda
- Tools for editing Python code

## Quick start

* Open a terminal.
* Run the command `python`.
* At the `>` prompt, type `print("Hello World!")` and press return.
* Feel satisfied.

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

The fact that Python is run through an interpreter makes it natural to work with interactively (i.e. by writing one line at a time, pressing return to evaluate that line, and looking at the result that gets printed). The built-in interactive interpreter (sometimes called the Python shell) that you get by running `python` with no file argument is the most basic version of this so-called 'REPL' (read-evaluate-print-loop) way of working with Python. It passes every line you type as a command to the Python interpreter, and then prints whatever the Python interpreter sends back as the 'result' of the command.

## Practical Exercises

* What happens if you type the following at the interactive python prompt?
  * `Hello World!`
  * `1+1`
  * `print(1+1)`
  * `x=1`
  * `print(x)`
* Figure out how to exit the interactive interpreter session you started above.
* Check the version of Python that's running.
* Create a file `hello.py` that contains a Python program that prints `Hello World!` (or the text of your choice). Run it from the command line (i.e. without starting the interactive interpreter). 
* Create a file `oneplusone.py` that prints the result of 1+1 when run from the command line.

## Running Python with IPython and Jupyter

Of course, for any serious program you need to write all the commands in one or more files and run them from the command line with `python` -- you don't want to be typing 100s of lines of code at the interactive prompt. However, the REPL way of working with Python is **extremely** useful for two things:

1. Developing more sophisticated codes by experimenting with different ways of doing things, one step at a time.
1. Using python to explore data, by doing calculations and making plots interactively.

The built-in Python shell is very basic and pretty much useless for either task.

**IPython** (interactive Python) is a more advanced interactive prompt. It is the most common way of working interactively with Python.  It has many useful features, like colourful syntax highlighting, a command history, interactive help, interactive plotting, a way to inspect the state of variables in programs after they cause errors to find out what happened (debugging), and plenty of other stuff, some of which which will be covered later. There are other more fancy 'development environments' that are mostly GUI applications built on top of IPython -- see extra topics.

**Juptyer notebooks** are a way of working with IPython in a 'less linear' way. There are pros and cons of using Jupyter for everyday work but it's great for interactive tutorials. Juptyer is a system that runs an IPython session hidden from the user and shows the output of that session as a non-linear set of `cells` in a web browser page. The main advantage of this over basic IPython is that it makes it easy to organize and document your interactive work so you can share it with others.

## Practical Exercises

* In a terminal, start `ipython` and 
* Open the 'Getting started with Jupyter' notebook.

## Where to get help on Python

Python has a built-in help system that can give you some minimum information about a module, function or variable, if you already know its name. For example, anywhere you can execute Python code, you can use the help() function:

```python
help(str.upper)
```

In IPython (and hence in Juptyer notebooks), you can also type a `?` before or after the method name and press `RETURN`. This does much the same thing (i.e. prints the docstring of the method -- we'll explain more about that later in the tutorial) but more 'interactively' (try this in a Jupyter notebook and in a terminal IPython session).

```
> ?str.upper
```

In Jupyter notebooks and possibly in IPython (depending on the version an how it's set up) you can also put the cursor at the end of the method name and press `SHIFT+TAB` (or just `TAB` for IPython). This pops up a floating window with help in it. You can click the buttons in the top right of that widow to read more.

These are the quickest ways to remind yourself how to use a method you already know about. There is also a command-line tool call pydoc that is installed with Python:

``` bash
pydoc str.upper
```

You can also use the online version of the documentation (which is mostly very good for the [standard library modules](https://docs.python.org/3/library/index.html).

To get more general help on how to solve a particular problem ('how do I do XYZ in Python?' or 'why does Python do X?') the [StackOverflow](http://stackoverflow.com/questions/tagged/python?sort=votes&pageSize=15) (SO) website is often very useful. SO exists specifically to share questions and answers on programming problems. Answers (and questions) can be voted on by other users, the idea being that the 'best' answer will eventually get the most votes, so you don't have to read all the 'less good' answers. Because SO is very popular with serious programmers, this usually works -- however, there are a lot of wrong answers on SO with lots of votes, so it's often necessary (and generally very informative) to read some of the comments and discussion.

Some books can be worth getting out of the library, particularly for beginners in Python -- when I was learning Python I found the examples in the O'Reilly [Python Cookbook](http://shop.oreilly.com/product/0636920027072.do) quite useful, but I probably wouldn't buy a new copy. More than one astronomer has written books about Python -- [this one is aimed at data mining and machine learning](http://www.astroml.org/#textbook) and is quite good (there are copies in the library, but one is on my desk). [This one](http://shop.oreilly.com/product/0636920033424.do) (which is not by astronomers) also looks interesting.

Once you have some experience, reading other people's code (e.g. on [github](https://github.com/astropy/astropy)) can be a good way to learn new things. For general recommendations on how to write good Python code, see the [official Python style guide](https://www.python.org/dev/peps/pep-0008/).

# Extra Topics

[Tools and tips for editing Python code](WritingPython)
