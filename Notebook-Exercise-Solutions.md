Some of these may only be uploaded a week or so after the sessions...

### DataInDataOut.ipynb

Table-reading exercise:

```python
data  = list()
with open('my_table_challenge.txt','r') as f:
    for line in f.readlines():
        line = line.strip()
        if line.startswith('#'): 
            continue
        elif line.startswith('[') and line.endswith(']'):
            data.append(line.strip('[]').split(','))
        elif line.startswith('(') and line.endswith(')'):
            if ',' in line:
                data.append(tuple(line.strip('()').split(',')))
            else:
                data.append(line.strip('()'))
        else:
            data.append(line)
            
for i,d in enumerate(data):
    if isinstance(d,tuple):
        msg   = 'Line %d is a tuple:\t%s'%(i,d)
    elif isinstance(d,list):
        msg   = 'Line %d is a list:\t%s'%(i,d)
    else:
        msg   = 'Line %d is not a valid tuple or list:\t%s'%(i,d)
    print(msg)

ntuple = sum([isinstance(d,tuple) for d in data])
nlist  = sum([isinstance(d,list) for d in data])
print('')
print('File has %d non-comment lines, %d tuples and %d lists'%(len(data),ntuple,nlist))
```