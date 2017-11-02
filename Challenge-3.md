# Reading files and processing text 

The following code writes a file in which each line is supposed to be valid Python code. Run it in a Jupyter notebook cell (or elsewhere) to create the file.

```
with open('my_table_challenge.txt','w') as f:
    f.write('# Each non-comment line in this file is supposed\n# to be either a tuple or a list\n')
    f.write('(1,2,3,4)\n') 
    f.write('[a,b,c,d]\n')
    f.write('# OK, the next line is neither list nor tuple...\n')
    f.write('"Something or other"\n')
    f.write('[9,10,11,12]\n')
    f.write('(7)\n')
    f.write('(a,None,x,None)\n')
```

**Challenge:** Write a short program that reports whether each line in the file can be interpreted as a Python list or a tuple. Your program should report this exactly as follows (there is a tab-space `\t` after each `:`):

```
Line 0 is a tuple:	('1', '2', '3', '4')
Line 1 is a list:	['a', 'b', 'c', 'd']
Line 2 is not a valid tuple or list:	Something or other
Line 3 is a list:	['9', '10', '11', '12']
Line 4 is not a valid tuple or list:	7
Line 5 is a tuple:	('a', 'None', 'x', 'None')

File has 6 non-comment lines, 2 tuples and 2 lists
```

Remember that everything you read directly will be a string. There is no need in this exercise to actually **convert** the lists to Python lists etc., only to check if they **look** like Python lists (clue: what characters define a list? What distinguishes a tuple?). The point of this exercise is writing a bit of code that does some non-trivial string processing of each line in a file.

[[Solution|Challenge 3 Solution]]