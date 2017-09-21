To get started with Python for everyday scientific computing, you need to have some understanding of:
- how to use the command line on a UNIX-like system ('the shell').
- how to install stuff you find on the web and configure your system to run it.

## As a minimum, you should:

- Understand at least one common shell, like bash, csh or tcsh, and appreciate the differences between them.
- Know commands like ls, cd, cat, echo, mkdir, rm etc.
- Know about command line tools like less, grep, tar, gz etc.
- Know how to use man to get help on commands.
- Be able to use at least one common text editor that works in a terminal, like emacs or vim.
- Understand the role of environment variables, particularly $PATH, and how to show/set/modify them.
- Understand the *basics* of configuration files like .bashrc and .profile
- Understand the basics of shell instructions to redirect output ('redirects' and 'pipes')
- Understand how to use a common program like `top` to check the resources you're using and how to send `STOP` and `KILL` signals to rogue processes.

Except for the basics this knowledge isn't necessary for the Python crash course, but you should figure these things out as soon as possible if you're not already comfortable with them.

This is a basic, old-fashioned shell 'tutorial' (really a list of things you can do and very short examples of how to do them, with no explanations): https://csg.sph.umich.edu/docs/hints/learnUNIXin10minutes.html 

Some incomplete supplementary notes of mine follow below.

## A UNIX-like system?

At least for astronomers, there is no prospect of using Windows for work. The most viable alternatives are Linux and OSX. We'll call these ['UNIX-like'](https://en.wikipedia.org/wiki/Unix-like) operating systems. Either is fine, almost everyone uses one or both of these for their day-to-day work. Familiarity with any UNIX-like system should enable you to use any of the others easily enough.

## The shell

A text-only interface called a 'shell' is the main way of interacting with UNIX-like systems. You interact with the shell through a 'terminal' program -- you type stuff into the terminal, the shell runs some commands, and prints the output back to the terminal. There is more than one 'model' of shell; the most common is called `bash`, others include `csh`, `tcsh` and `zsh`. They all share some common commands and work in more-or-less the same way for simple things. Most of what you do with the shell involves running some programs on your system, but you can do some very complicated things with the commands built into the shell itself, including writing small programs. 


## Choice of shell

Over time, shells have become more sophisticated, but the older shells are still much more common.

If in doubt, `bash` is the best shell (more modern shells are often work in a similar way to `bash` but with some extra features). You will often be stuck with `tcsh` when using other people's machines (e.g. supercomputers) and it pays to understand the basic differences -- these are usually learned through bitter experience. All the following assumes `bash` but 99% is common to all shells you're likely to see.

When you open a terminal, it will start an instance of one of these shells: you can find out which one by typing `echo $SHELL`. (If the answer is not `bash`, you can switch to `bash` by typing `bash` and then try again).

`echo` is a standard shell command that prints whatever comes after it (try `echo hello`). 

## Environment variables

In the example above, `SHELL` is an _environment variable_; the command `env` prints all the environment variables your shell knows about.

If you type `echo SHELL` you will just print `SHELL`. To substitute the value of the `SHELL` variable into the text that `echo` prints, you need to put a `$` on the front (the technical term for this is 'prepend `$`').

You can define your own environment variables: `export MYCOLOUR=green`

If you are using `csh` or `tcsh`, there is a different command: `setenv MYCOLOUR green`

Then try this command: `echo My favourite colour is $MYCOLOUR`.

If you start another terminal and try to `echo $MYCOLOUR`, it won't work, unless you define the environment variable again. Each new shell _session_ comes with a default set of environment variables. We'll see how to deal with this later.

Setting environment variables is 50% of the work. All the stuff that gets printed by `env` is used to find programs on your system and to tell those programs how to work with your system. 

## Files and directories

It's useful to run some standard commands every time you create a new shell session. You can set this up by editing some standard files in your _home directory_.

## Shell configuration

## Other things you'll need to know sooner or later

These aren't basic, but they're valuable topics to learn about.

- `make` and Makefiles
- Compilers, linkers and `$LD_LIBRARY_PATH`

## Driving Test

Different people use different systems and tolerate different degrees of chaos in how they organise those systems. To check that you can do these things well enough to proceed with everything else in the course, and accomplish something useful at the same time, here is a challenge.

### Challenge: installing the SExtractor software.