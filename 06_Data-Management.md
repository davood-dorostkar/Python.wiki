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
### Include index in the loop
Non-pythonic:
```
for idx in range(len(mylist)):
    print(mylist[idx])
```
Pythonic:
```
for idx, item in enumerate(mylist):
    print(idx)
    print(item)
```
## Sorting
### Natural (human) sorting
```
def atoi(text):
    return int(text) if text.isdigit() else text


def natural_keys(text):
    return [atoi(c) for c in re.split(r'(\d+)', text)]

listOfImages.sort(key=natural_keys)
```
## JSON
convert a json string into a real dictionary:
```
newDict = jsonString.decode("utf-8")
newDict = json.loads(newDict)
```
now you can get values by key names:
```
newDict['mykey']
```