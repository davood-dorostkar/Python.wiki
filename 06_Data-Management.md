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
### ASCII
convert string to its ascii codes
```
for character in "1 0.1 0.2 0.3 0.4":
    ascii_values.append(ord(character))
print('\n', ascii_values)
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
## Check data type
```
a = [1, 2, 3, 4]
isinstance(a, list)
   True
isinstance(a[0], list)
   False
isinstance(a[0], int)
   True
b = [[1,2,3], [4, 5, 6], [7, 8, 9]]
isinstance(b[0], list)
   True
```