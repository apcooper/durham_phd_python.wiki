## Outline
- Python in a nutshell
- The zoo of languages 
- The ecological niche of Python
- Approaches to programming
- Interpreted vs. compiled languages

## Python in a nutshell

Refer to wikipedia...

## The zoo of languages

* `C/C++` is harder for humans to read and write, harder to learn, but fast and comprehensive.
* `Fortran` is easier to read and fast, but more restricted than `C`
* `Python` is easy to read, easy to write, comprehensive and flexible, but much slower.

These are only 3 of a gazillion programming languages.

## The ecological niche of Python

Python is popular with scientists in large part because:

* They prefer solutions that minimize person-time at the cost of elegance, computing time and code length.
* They don't like reinventing the wheel.
* They're inherently conservative. 
* They work on multiple things at once, and prefer to use the minimum number of tools.
* They like to re-use code (even if they don't understand or trust it all the time).
* They like that fact that Python can inter-operate with C and Fortran in a reasonably straightforward way.

This leads to a feedback loop -- the more scientists that use a language, the richer the ecosystem of scientific packages, which encourages more scientists and raises the barrier to using a different language.

Python is rather poor at running multiple processes at once (concurrency) and hence in making use of machines more powerful than a laptop. This can be done in a practical and realistic way (we'll see how), but it's not a first-class part of the language.

There are always realistic alternatives to Python plus C/Fortran, but you will be on your own for most of the time if you want to use them, and your colleagues won't much appreciate your effort. Here are some:

* IDL -- what astronomers used before they discovered Python. Mostly awful (and closed source).
* R -- slightly nicer equivalent to IDL prioritising statistics, still alive.
* Rust -- an up-and-coming alternative to C++.
* Julia -- an aggressively trendy language designed for scientists.
* Haskell -- a powerful functional language with a brutal learning curve.

There are way too many other (potentially useful!) languages to list: https://benchmarksgame.alioth.debian.org/

Here's a couple of plots of the number of questions about the languages above on the [StackOverflow](https://insights.stackoverflow.com/trends) website as a function of time. First the major languages:

<img src="https://github.com/apcooper/python_postgrad_2017/blob/master/wiki/images/python_trends_stackoverflow.svg">

Then some minor ones (`numpy` is a python package for numerical computing):

<img src="https://github.com/apcooper/python_postgrad_2017/blob/master/wiki/images/python_trends_stackoverflow_minor.svg">

Questions on stackoverflow are an indication of how many people *use* each language, not how `good` any of them are.

## Approaches to programming



