## Python style conventions

Sticking to certain conventions for how to format code makes it easier to share with others and can also have some productivity benefits (helping you to avoid errors and confusion).

The best practice guidelines for Python are called PEP8:
https://www.python.org/dev/peps/pep-0008/

Once you know what these conventions are, using them becomes increasingly automatic (because you see that everyone else uses them) and eventually makes sense.

## Code editors suitable for Python

You can write python programs with the most basic of text editors, but syntax highlighting and the ability to replace tabs with spaces are more-or-less a minimum requirement. The most popular Unix editors are `emacs` and `vim` (both of which work in a terminal as well as being 'normal' windowed applications). 

There are other possibilities if you want 'bells and whistles':
- [Discussion of Python editors](https://www.fullstackpython.com/development-environments.html)
- [Atom](https://atom.io/)
- [SublimeText](http://www.sublimetext.com/)
- [PyCharm](https://www.jetbrains.com/pycharm/)
- [Spyder](https://pythonhosted.org/spyder/)
- [One of many discussions of using Vim for Python](https://www.fullstackpython.com/vim.html)

### Background

Last year we asked the incoming astro PhD students what tools they used to write code. We got 7 responses, listing  9 votes for 5 editors:

```
gedit    xxx
Xcode    xx
pycharm  x
spyder   xx
emacs    x
```

Xcode, pycharm and spyder are IDEs: they provide a more comfortable environment, interactive help/documentation and tools to manage projects, alongside an editor linked to a built in interpreter session. These can be helpful, but they aren't essential for writing Python.

The 'essential' features of a good Python editor are:
- syntax highlighting with colours
- consistent indentation with spaces rather than tabs

After that it's up to you! Use what you're comfortable with, and take time to learn how your editor can make writing code quicker and easier. If you feel it's not working after a few weeks, try something else. Now is the time to experiment!

Going back to the list above, if I asked 10 'experienced' astronomers, I would expect the answer to be:

```
emacs   xxxxxx
vim     xxx
```

Why?

* These tools have been around forever and are available on most systems, in most places.
* A lot of work is done in the terminal only (no graphics), often over ssh to many different machines you don't own.
* Astronomers tend to work on small projects and Heath-Robinson solutions to problems rather than large, well-structured programs with lots of documentation.
* Learning vim is difficult but rewarding if you spend a lot of time coding.
