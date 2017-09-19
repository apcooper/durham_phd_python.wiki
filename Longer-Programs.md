## An example program

Here is a simple but representative example of a complete Python program that has one function in it.

```python
# Import modulesp
import sys
import math

# Import specific functions from modules
from __future__ import division
from os import getcwd

# Define some 'global' variables
Y = 10.0
Z = 'The letter Z'

def complicated_function(x,y):
    """Does something complicated with x and y.

    In this case something complicated is computing the natural log of the
    following function:
        (x+y)*(Y/100)    
    Also prints the current working directory, for no good reason.
 
    Args:
        x (float): a number (to do something complicated with).
        y (float): also a number involved in the complicated calculation.

    Returns:
        float: the complicated answer.
    """
    print('The current directory is {0}'.format(getcwd()))

    # The complicated thing
    Z = 100.0
    r = math.log((x+y)*Y/Z)
    return r

def what_is_z():
    return Z
```

Run these lines in ipython, then call the functions in the following order. What do you expect the result of the second call to `what_is_z()` to be?
```
what_is_z()
complicated_function(1,2)
what_is_z()
```

Important things:
- complex programs are built by combining modules using `import` statements.
- the same names (`Z` in this example) can be assigned to different variables in different places.

##  Modules, packages and namespaces

Modules are sets of variables, classes and functions that can be included in other Python scripts with the import statement. Packages are collections of related modules. We've already seen several examples, like os, sys and math, which are part of the Python standard library.

Modules define a namespace, so you can use the name of the module followed by a `.` to distinguish functions and variables defined in the scope of the module from variables (possibly with the same name) defined in other scopes. For example:

```python
pi = 3.0

import math
print('In the local namespace, pi=%f'%(pi))
print('In the math module namespace, pi=%f'%(math.pi))
print('pi == math.pi? %s'%(pi==math.pi))
```
should output
```
In the local namespace, pi=3.000000
In the math module namespace, pi=3.141593
pi == math.pi? False
````

You can choose to import specific items from a module into the local namespace using from x import y:

```python
from math import log10
log10 == math.log10
log10(2.0)
```

This has a small speed advantage (it imports faster, especially if the module is huge, and executes very slightly faster).

You can also rename modules and things you import from modules. This is useful if the module has a long name, or you want to remember which module a particular function comes from or avoid conflicts.

```python
import math as m
m.log10(2)

sqrt = lambda x: 'S.Q.R.T.: %s'%(x)

from math import sqrt as math_sqrt

print(sqrt(2))
print(math_sqrt(2))
```

```
S.Q.R.T.: 2
1.41421356237
```

You can also do the following, **but usually you should not do this**:

```python
from math import *  # Imports _everything_ from the math module into the local namespace.
sqrt(2)
```

```
1.4142135623730951
```

Making effective use of namespaces is one reason to avoid using `from module_x import *` (unless you have a very good reason to do so). Namespaces make it much easier to see where functions are coming from, and avoid accidentally re-assigning (or unknowingly defining) local variables with whatever happens to be in the module you're importing. You should understand why the following is different to the example above:

```python
pi = 3.0

from math import *
print('In the local namespace, pi=%f'%(pi))
print('In the math module namespace, pi=%f'%(math.pi))
print('pi == math.pi? %s'%(pi==math.pi))
```

**Packages** can be used to organize related modules. For example, the `os` package has the module `path`:

```python
import os
print(os.path.join('hello','world'))

import os.path as op
print(op.join('hello','world'))
```

To make a package, you just need to put a `.py` file with some code in it (the module) in a directory with the name you want for the package, and write an empty file called `__init__.py` in that directory. Here is a set of shell commands that writes a module -- you can run these in sequence in your terminal.

```bash
mkdir mymodule
rm mymodule/*.py*
echo 'def myfunc():\n    print("This is a function in my module!")' >> mymodule/myroutines.py
touch mymodule/__init__.py
tree ./mymodule
```

Now some Python to use that module:

```python
import mymodule.myroutines as my
print(my.myfunc())
```

You can read about what the `__init__.py` file does, and more about how to make packages here.

## Finding modules: the PYTHONPATH

Python has a list of directories that it searches (in order) for modules when you import something. This list is stored as `sys.path`. See what your `sys.path` has in it:

```python
print(sys.path)
```

It's not always easy to work out where all these entries come from, but that doesn't matter. What matters is being able to tell python where to find packages that you have installed (which are usually grouped in a small number of places) and packages/scripts you have written yourself (which could be anywhere).

The environment variable `PYTHONPATH` works in the same way as the shell's `PATH`, but for python files. Like path, it's supposed to be set by the user, so by default it's empty. Any directory in `PYTHONPATH` (entries are separated by ';') will end up in `sys.path`, with higher priority than all the Python default search paths.

To make good use of this, it's a good idea to keep your own modules (i.e. code that you want to include in other projects with `import`) under a directory like `~/projects/code/python`. For example, you might have two modules, say `~/projects/code/python/plot_tools` and `~/projects/code/python/astro_routines`. If you set `PYTHONPATH` (for example, in `~/.profile`) with something like

```
export PYTHONPATH=~/projects/code/python
```

then you will be able to

```python
import plot_tools
import astro_routines
```
in any Python script (provided those directories are marked as Python modules, by including an `__init__.py` file in each of them).

Tools like `pip` and `conda` have their own way of getting the places where they install files into `sys.path`.
The current working directory is always the first place python will look, even if it's not on `sys.path`.
`sys.path` is a list that is made when your script runs, so if all else fails (or you just want a quick hack) you can modify it directly.

```python
sys.path.append('/my/custom/path')
print(sys.path)
```

### Scope

The value associated with a variable name at any specific point in the code depends on where that name was last defined -- in jargon, it depends on the **scope**. The 'main' (outer) block of each module/script defines a scope for that module, and any functions and classes define a new scope.

```python
y = 1
x = 10 # This 'x' ...
def a_function(z):
    x = 1000  # ...is in a different scope to this x 
    return z + x
print(x)
```

The most confusing cases occur within class definitions, lambdas and nested functions, otherwise it's straightforward. There is a discussion of the general rules of Python scope in this StackOverflow post. The reason to know about this is that there are some traps:

```python
# Before you run this, think about what you expect it to print
x = 100
y = 0
for x in range(0,10):
    y = y + x
print(y)
print(x)
```

Watch out for this (this is different from how other languages work). How about the following?

```python
x = 100
y = 0
z = [ y+x for x in range(0,10) ] 
print(y)
print(x)
```

The value of x will be different in Python2 and Python3. [(gory details)](http://eli.thegreenplace.net/2015/the-scope-of-index-variables-in-pythons-for-loops/).

If you use a variable name that isn't defined in the current scope, Python will look for it in a higher-level scope:

```python
x = 10
def a_function(z):
    return z+x
print(a_function(10))
print(x)
```

```python
x = list()
def a_new_function(z):
    return x.append(z)

a_new_function(10)
print(x)
a_new_function(20)
print(x)
a_new_function(30)
print(x)
```

You can explicitly force variables in a nested scope to be global like this:

```python
x = 10
print(x)
def a_function(z):
    global x
    x = 100
    return x+z
print(a_function(2000))
print(x)
```
What happens if you change the function argument from z to x in the def statement in the example above?

You don't even need to assign the variable in the higher scope first:

```python
def a_function(z):
    global x
    x = 100
    return x+z
print(a_function(2000))
print(x)

def another_function(y):
    global x
    return x*y
print(another_function(5))
print(x)
```

If this looks confusing to you, that's because it is. Its common to see module-level variables *used* in the functions within a module but it's **quite rare** (in my experience) to see them marked as `global` and modified. This is all `global` does.

Global variables are usually considered [poor design](http://wiki.c2.com/?GlobalVariablesAreB]d) and can usually be avoided. In Python the idea of a 'global' variable is much more limited anyway (think about a program made of two modules -- can each of them see variables declared as `global` in a function of the other module?). For this reason the temptation to use them is a lot less than in some other languages.

`import` statements can go anywhere in python files, but they're usually grouped together at the top. The scope of names of imported modules/functions/variable names depends on where the import statement appears.

```python
import math as m

def matrix_loop():
    for n in xrange(0,5):
        for m in xrange(0,5):
            print('%2d'%(m)),
        print('')
    print('Inside matrix_loop, m is: %s'%(type(m)))
    return

matrix_loop()
print('In the toplevel scope, m is: %s'%(type(m)))
```

### globals() and locals()

These a builtin functions that are occasionally useful. They return dictionaries, the keys of which are all the variables defined in the global (top level) and local scope, respectively.

```python
x = 5 
print(globals()['x'])
print(locals()['x'])

def a_function(x):
    print('Inside a_function: %d and %d'%(globals()['x'],locals()['x']))
    
a_function(42)
print(globals()['x'])
print(locals()['x'])
```

Sometimes I've used this as a way to call particular functions chosen at runtime -- for example, depending on some input from the user, or a command line parameter. You could do the same thing with if statements, as long as you know the name of each function when you write the program...

```python
def function_a(): print('Function A!')
def function_b(): print('Function B!')
def function_c(): print('Function C!')
    
def pick_a_function(letter):
    function = 'function_%s'%(letter.lower())
    if function in globals():
        globals()[function]() # Note the brackets here
    else:
        print('No such function: %s'%(letter))

for x in 'abcde':
    pick_a_function(x)
```

This should produce:
```
Function A!
Function B!
Function C!
No such function: d
No such function: e
```

### Nested functions


## Challenge: Simple caching