### Include index in the loop
Non-pythonic:
```py
for idx in range(len(mylist)):
    print(mylist[idx])
```
Pythonic:
```py
for idx, item in enumerate(mylist):
    print(idx)
    print(item)
```
### Check if last item in loop
Note: `write` can only receive strings, so you should first convert the value with `f'{value}'`
```py
for j, value in enumerate(label):
    newFile.write(f'{value}')
    if j != len(label) - 1:
        newFile.write(' ')
```
### Get all member variable names and values of an instance
```py
for key, value in instance.__dict__.items():
    print(key," ", value)
```