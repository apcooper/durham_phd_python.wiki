## Outline
- Python in a nutshell
- An example Python program
- The zoo of languages 
- The ecological niche of Python

## Python in a nutshell

Wikipedia says:

> Python is a high-level programming language used for general-purpose programming and originally created by Guido van Rossum in 1991. Python has a design philosophy which **emphasizes code readability**, and a syntax which allows programmers to **express concepts in fewer lines of code** than possible in languages such as C++ or Java. The language provides constructs intended to enable writing **clear programs on both a small and large scale**.

> Python features a **dynamic type system** and **automatic memory management** and supports multiple programming paradigms, including object-oriented, imperative, functional programming, and procedural styles. It has a **large and comprehensive standard library**.

## Python code looks like this

```python
#!/usr/bin/env python3

import sys

def convert_f2c(S):
    """(str): float

    Converts a Fahrenheit temperature represented as a string
    to a Celsius temperature.
    """
    fahrenheit = float(S)
    celsius = (fahrenheit - 32) * 5 / 9
    return celsius

def main():
    # If no arguments were given, print a helpful message
    if len(sys.argv) == 1:
        print('Usage: {} temp1 temp2 ...'.format(sys.argv[0]))
        sys.exit(0)

    # Loop over the arguments
    for arg in sys.argv[1:]:
        try:
            celsius = convert_f2c(arg)
        except ValueError:
            print("{!r} is not a numeric value".format(arg),
                  file=sys.stderr)
        else:
            print('{}\N{DEGREE SIGN}F = {:g}\N{DEGREE SIGN}C'.format(
                    arg, round(celsius, 0)))

if __name__ == '__main__':
    main()
```
(from http://fiftyexamples.readthedocs.io)

The distinctive thing about Python code is that statements are grouped into blocks (functions, classes, loops, conditional expressions etc.) using **indentation** (conventionally by 4 spaces) rather than brackets (e.g. C uses `{}`). People used to complain like mad about this, before Python became ubiquitous; no-one notices now.

## The zoo of languages

Compared to Python:
* `C/C++` is harder for humans to read and write, harder to learn, but fast and comprehensive.
* `Fortran` is easier to read and fast, but more restricted than `C`
* `Python` is easy to read, easy to write, comprehensive and flexible, but much slower.

These are only 3 of a gazillion programming languages.

### Facts of life

There are always realistic alternatives, but:

- If you want a job in astronomy, you *should* learn Python. The more you know the better for your career, but you will get by with basic knowledge. 
- If you want a job in industrial Data Science you almost certainly *must* learn Python, and *should* be proactive about constantly improving your skills. You also need a sound working knowledge of other major languages.

## The ecological niche of Python

Python is popular with scientists in large part because:

* They prefer solutions that minimize person-time at the cost of elegance, computing time and code length.
* They don't like reinventing the wheel.
* They're inherently conservative. 
* They work on multiple things at once, and prefer to use the minimum number of tools.
* They like to re-use code (even if they don't understand or trust it all the time).
* They like that fact that Python can inter-operate with C and Fortran in a reasonably straightforward way.

This leads to a feedback loop -- the more scientists that use a language, the richer the ecosystem of scientific packages, which encourages more scientists and raises the barrier to using a different language.

Python is rather poor at running multiple processes at once (concurrency) and hence in making use of machines more powerful than your laptop. This *can* be done in a practical and realistic way (we'll see how to get started), but it's not a first-class part of the language.

There are realistic alternatives to Python plus C/Fortran, but you will be on your own for most of the time if you want to use them, and (in astronomy) your colleagues might not much appreciate your effort. Here are some:

* IDL -- what astronomers used before they discovered Python. Mostly awful (and closed source).
* R -- slightly nicer equivalent to IDL prioritising statistics, strangely *still* slowly growing in popularity.
* Rust -- an up-and-coming alternative to C++. Explore for trendiness points.
* Julia -- an aggressively trendy language designed for scientists. Some would say *too* trendy.
* Haskell -- a powerful functional language with a brutal learning curve.

There are way too many other (potentially useful!) languages to list: https://benchmarksgame.alioth.debian.org/

Some of the reason for this diversity is in the 'style' of the languages, not what they are capable of doing or how fast they can do it.

Here's a couple of [plots](https://insights.stackoverflow.com/trends) showing the fraction of questions on the [StackOverflow](http://stackoverflow.com) website each month that are about the languages mentioned above. First the major ones:

<img src="https://github.com/apcooper/python_postgrad_2017/blob/master/wiki/images/python_trends_stackoverflow.svg">

Then some minor ones (`numpy` is a python package for numerical computing):

<img src="https://github.com/apcooper/python_postgrad_2017/blob/master/wiki/images/python_trends_stackoverflow_minor.svg">

Questions on StackOverflow are an indication of how many people (in a restricted section of society) *use* each language, not how 'good' any of them are. Python overtook java in 2017, now the only more commonly-asked-about language is javascript.