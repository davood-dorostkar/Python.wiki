## Dictionary
### Remove item from Dict
```
dict.del('item')
```
or
```
dict.pop('item')
```
### Loops in dictionary
```
for key, value in dict:
```
## Strings
### Check beginning of string
```
if str.startswith("label")
```
### Split
```
txt = "apple#banana#cherry#orange"
x = txt.split("#")
print(x)

## ['apple', 'banana', 'cherry', 'orange']
```
## Lists
### Last element
```
mylist[-1]
```
If there is a single element list, you can get it out with:
```
mylist = ['name']
[element] = mylist
```